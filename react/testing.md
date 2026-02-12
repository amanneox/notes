# React Testing

## Testing Philosophy

- Test behavior, not implementation
- Test what the user sees and does, not internal state
- If you refactor a component and behavior stays the same, tests should still pass

---

## React Testing Library Basics

```javascript
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

// render - renders component into a virtual DOM
// screen - queries the rendered output
// fireEvent - simulates DOM events (low level)
// userEvent - simulates user interactions (preferred)
// waitFor - waits for async operations
```

---

## Querying Elements

### Priority Order (use the highest applicable)

```javascript
// 1. getByRole - best, matches accessibility tree
screen.getByRole('button', { name: /submit/i });
screen.getByRole('textbox', { name: /email/i });
screen.getByRole('heading', { level: 2 });
screen.getByRole('checkbox', { checked: true });

// 2. getByLabelText - great for form fields
screen.getByLabelText(/email address/i);

// 3. getByPlaceholderText
screen.getByPlaceholderText(/enter your email/i);

// 4. getByText - for non-interactive elements
screen.getByText(/welcome back/i);

// 5. getByDisplayValue - current value of form elements
screen.getByDisplayValue(/john@example.com/i);

// 6. getByAltText - images
screen.getByAltText(/user avatar/i);

// 7. getByTestId - last resort
screen.getByTestId('custom-element');
```

### Query Variants

```javascript
// getBy - throws if not found (use for elements that should exist)
screen.getByText('Hello'); // throws if not found

// queryBy - returns null if not found (use for asserting absence)
expect(screen.queryByText('Error')).not.toBeInTheDocument();

// findBy - returns promise, waits for element (use for async)
const element = await screen.findByText('Loaded data');

// getAllBy, queryAllBy, findAllBy - for multiple elements
const items = screen.getAllByRole('listitem');
expect(items).toHaveLength(3);
```

---

## Testing Examples

### Basic Component Test

```javascript
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

test('renders greeting with name', () => {
  render(<Greeting name="Alice" />);
  expect(screen.getByRole('heading')).toHaveTextContent('Hello, Alice!');
});
```

### Testing User Interactions

```javascript
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

test('increments counter on button click', async () => {
  const user = userEvent.setup();
  render(<Counter />);

  expect(screen.getByText('Count: 0')).toBeInTheDocument();

  await user.click(screen.getByRole('button', { name: /increment/i }));
  expect(screen.getByText('Count: 1')).toBeInTheDocument();

  await user.click(screen.getByRole('button', { name: /increment/i }));
  expect(screen.getByText('Count: 2')).toBeInTheDocument();

  await user.click(screen.getByRole('button', { name: /reset/i }));
  expect(screen.getByText('Count: 0')).toBeInTheDocument();
});
```

### Testing Form Submission

```javascript
function LoginForm({ onSubmit }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  return (
    <form onSubmit={(e) => { e.preventDefault(); onSubmit({ email, password }); }}>
      <label htmlFor="email">Email</label>
      <input id="email" value={email} onChange={e => setEmail(e.target.value)} />

      <label htmlFor="password">Password</label>
      <input id="password" type="password" value={password} onChange={e => setPassword(e.target.value)} />

      <button type="submit">Login</button>
    </form>
  );
}

test('submits form with email and password', async () => {
  const user = userEvent.setup();
  const handleSubmit = jest.fn();
  render(<LoginForm onSubmit={handleSubmit} />);

  await user.type(screen.getByLabelText(/email/i), 'test@example.com');
  await user.type(screen.getByLabelText(/password/i), 'password123');
  await user.click(screen.getByRole('button', { name: /login/i }));

  expect(handleSubmit).toHaveBeenCalledWith({
    email: 'test@example.com',
    password: 'password123'
  });
  expect(handleSubmit).toHaveBeenCalledTimes(1);
});
```

### Testing Async Operations

```javascript
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchUser(userId).then(setUser).catch(setError);
  }, [userId]);

  if (error) return <div role="alert">Failed to load user</div>;
  if (!user) return <div>Loading...</div>;
  return <div>Name: {user.name}</div>;
}

// Mock the API
jest.mock('./api', () => ({
  fetchUser: jest.fn()
}));

test('displays user data after loading', async () => {
  fetchUser.mockResolvedValue({ name: 'Alice' });
  render(<UserProfile userId={1} />);

  // Initially shows loading
  expect(screen.getByText('Loading...')).toBeInTheDocument();

  // Wait for data to appear
  expect(await screen.findByText('Name: Alice')).toBeInTheDocument();
  expect(screen.queryByText('Loading...')).not.toBeInTheDocument();
});

test('displays error on fetch failure', async () => {
  fetchUser.mockRejectedValue(new Error('Network error'));
  render(<UserProfile userId={1} />);

  expect(await screen.findByRole('alert')).toHaveTextContent('Failed to load user');
});
```

### Testing with Context

```javascript
function renderWithProviders(ui, { theme = 'light', ...options } = {}) {
  function Wrapper({ children }) {
    return (
      <ThemeContext.Provider value={theme}>
        <AuthContext.Provider value={{ user: { name: 'Test User' } }}>
          {children}
        </AuthContext.Provider>
      </ThemeContext.Provider>
    );
  }
  return render(ui, { wrapper: Wrapper, ...options });
}

test('renders with theme context', () => {
  renderWithProviders(<ThemedButton />, { theme: 'dark' });
  expect(screen.getByRole('button')).toHaveClass('dark');
});
```

### Testing Custom Hooks

```javascript
import { renderHook, act } from '@testing-library/react';

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  const increment = () => setCount(c => c + 1);
  const decrement = () => setCount(c => c - 1);
  const reset = () => setCount(initialValue);
  return { count, increment, decrement, reset };
}

test('useCounter hook', () => {
  const { result } = renderHook(() => useCounter(10));

  expect(result.current.count).toBe(10);

  act(() => {
    result.current.increment();
  });
  expect(result.current.count).toBe(11);

  act(() => {
    result.current.reset();
  });
  expect(result.current.count).toBe(10);
});

// Test hook with changing props
test('useCounter resets when initialValue changes', () => {
  const { result, rerender } = renderHook(
    ({ initialValue }) => useCounter(initialValue),
    { initialProps: { initialValue: 0 } }
  );

  act(() => { result.current.increment(); });
  expect(result.current.count).toBe(1);

  rerender({ initialValue: 10 });
  act(() => { result.current.reset(); });
  expect(result.current.count).toBe(10);
});
```

---

## Mocking Patterns

### Mock Functions

```javascript
// jest.fn()
const mockFn = jest.fn();
mockFn.mockReturnValue(42);
mockFn.mockResolvedValue({ data: 'test' });
mockFn.mockImplementation((x) => x * 2);

expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledWith('arg1');
expect(mockFn).toHaveBeenCalledTimes(2);
```

### Mock Modules

```javascript
// Mock entire module
jest.mock('./api');

// Mock specific exports
jest.mock('./utils', () => ({
  ...jest.requireActual('./utils'), // Keep other exports
  formatDate: jest.fn(() => '2024-01-01'),
}));

// Mock with MSW (Mock Service Worker) - preferred for API mocking
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'Alice' });
  }),

  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: 1, ...body }, { status: 201 });
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('fetches and displays user', async () => {
  render(<UserProfile userId={1} />);
  expect(await screen.findByText('Alice')).toBeInTheDocument();
});

// Override for specific test
test('handles server error', async () => {
  server.use(
    http.get('/api/users/:id', () => {
      return new HttpResponse(null, { status: 500 });
    })
  );
  render(<UserProfile userId={1} />);
  expect(await screen.findByRole('alert')).toBeInTheDocument();
});
```

---

## Common Testing Mistakes

```javascript
// ❌ Testing implementation details
test('bad: testing state directly', () => {
  const { result } = renderHook(() => useState(0));
  // Don't test internal state - test behavior!
});

// ❌ Using container.querySelector
test('bad: using CSS selectors', () => {
  const { container } = render(<Component />);
  container.querySelector('.btn-primary'); // Fragile!
});

// ✅ Test user-visible behavior
test('good: testing what user sees', async () => {
  const user = userEvent.setup();
  render(<Component />);
  await user.click(screen.getByRole('button', { name: /save/i }));
  expect(screen.getByText(/saved successfully/i)).toBeInTheDocument();
});

// ❌ Wrapping everything in act() manually
// React Testing Library already wraps in act()

// ❌ Using fireEvent when userEvent works
// userEvent is closer to real user behavior (focus, hover, etc.)
```

---

## What to Test vs What Not to Test

**Test:**
- User interactions (clicks, typing, form submission)
- Conditional rendering (loading, error, empty states)
- Component output based on props
- Accessibility (roles, labels)
- Integration between components

**Don't test:**
- Implementation details (state values, private methods)
- Third-party library internals
- Styles/CSS (use visual regression tools instead)
- 1:1 mapping of every line of code

---

## Key Takeaways

- Use React Testing Library, not Enzyme
- Query by role first, testId last
- `userEvent` over `fireEvent`
- Test behavior, not implementation
- Use `findBy` for async elements
- MSW for API mocking
- Custom render functions for providers/context
- `renderHook` for testing custom hooks
