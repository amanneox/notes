# React 18 & 19 Features

## React 18 Features

### 1. Concurrent Rendering

React can prepare multiple versions of the UI at the same time. It can pause, resume, or abandon renders.

```javascript
// Concurrent rendering is opt-in via createRoot
import { createRoot } from 'react-dom/client';

// ✅ React 18 - enables concurrent features
const root = createRoot(document.getElementById('root'));
root.render(<App />);

// ❌ Legacy mode - no concurrent features
ReactDOM.render(<App />, document.getElementById('root'));
```

---

### 2. useTransition

Marks state updates as non-urgent. React keeps the UI responsive during expensive transitions.

```javascript
import { useTransition } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e) => {
    const value = e.target.value;

    // Urgent: update the input immediately
    setQuery(value);

    // Non-urgent: can be interrupted if user types again
    startTransition(() => {
      const filtered = heavyFilterOperation(value);
      setResults(filtered);
    });
  };

  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <ResultsList results={results} />
    </div>
  );
}
```

**Key points:**
- `isPending` - boolean to show loading indicator
- `startTransition` - wraps non-urgent updates
- User input stays responsive even during heavy computation
- React can interrupt transition renders if new input arrives

---

### 3. useDeferredValue

Defers re-rendering a non-urgent part of the UI. Similar to debouncing, but integrated with React's scheduler.

```javascript
import { useDeferredValue } from 'react';

function SearchResults({ query }) {
  // deferredQuery lags behind query during heavy renders
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  // This expensive render won't block the input
  const results = useMemo(
    () => heavySearch(deferredQuery),
    [deferredQuery]
  );

  return (
    <div style={{ opacity: isStale ? 0.7 : 1 }}>
      {results.map(item => <ResultItem key={item.id} item={item} />)}
    </div>
  );
}

function SearchPage() {
  const [query, setQuery] = useState('');

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
      />
      <SearchResults query={query} />
    </div>
  );
}
```

**useTransition vs useDeferredValue:**
- `useTransition`: You control when the state update happens (wraps the setter)
- `useDeferredValue`: You defer reading a value (wraps the value itself)
- Use `useTransition` when you own the state update
- Use `useDeferredValue` when you receive the value as a prop

---

### 4. Suspense for Data Fetching

Suspense lets components "wait" for something before rendering.

```javascript
import { Suspense } from 'react';

// Component that suspends (throws a promise)
// Frameworks like React Query, Relay, Next.js handle this for you
function UserProfile({ userId }) {
  // This "suspends" - throws a promise until data is ready
  const user = use(fetchUser(userId)); // React 19 use() hook

  return <div>{user.name}</div>;
}

function App() {
  return (
    <Suspense fallback={<Skeleton />}>
      <UserProfile userId={1} />
    </Suspense>
  );
}

// Nested Suspense boundaries
function Dashboard() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Header />
      <Suspense fallback={<SidebarSkeleton />}>
        <Sidebar />
      </Suspense>
      <Suspense fallback={<ContentSkeleton />}>
        <MainContent />
      </Suspense>
    </Suspense>
  );
}
```

### Suspense with React Query

```javascript
import { useSuspenseQuery } from '@tanstack/react-query';

function UserProfile({ userId }) {
  // Automatically suspends - no loading/error states needed
  const { data: user } = useSuspenseQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });

  // data is guaranteed to exist here
  return <div>{user.name}</div>;
}

function App() {
  return (
    <ErrorBoundary fallback={<ErrorPage />}>
      <Suspense fallback={<Loading />}>
        <UserProfile userId={1} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

---

### 5. useId

Generates unique IDs that are stable across server and client (SSR-safe).

```javascript
import { useId } from 'react';

function FormField({ label }) {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </div>
  );
}

// Multiple IDs from one call
function PasswordField() {
  const id = useId();

  return (
    <div>
      <label htmlFor={`${id}-password`}>Password</label>
      <input id={`${id}-password`} type="password" aria-describedby={`${id}-hint`} />
      <p id={`${id}-hint`}>Must be 8+ characters</p>
    </div>
  );
}
```

**Why not Math.random() or counter?**
- `Math.random()` differs between server and client (hydration mismatch)
- Global counter resets on server renders
- `useId` generates the same ID on server and client

---

### 6. useSyncExternalStore

Subscribe to external stores (non-React state) safely with concurrent rendering.

```javascript
import { useSyncExternalStore } from 'react';

// Subscribe to browser online status
function useOnlineStatus() {
  return useSyncExternalStore(
    // subscribe function
    (callback) => {
      window.addEventListener('online', callback);
      window.addEventListener('offline', callback);
      return () => {
        window.removeEventListener('online', callback);
        window.removeEventListener('offline', callback);
      };
    },
    // getSnapshot - return current value
    () => navigator.onLine,
    // getServerSnapshot (for SSR)
    () => true
  );
}

function StatusBar() {
  const isOnline = useOnlineStatus();
  return <div>{isOnline ? 'Online' : 'Offline'}</div>;
}

// Subscribe to a custom store
const store = {
  state: { count: 0 },
  listeners: new Set(),
  increment() {
    this.state = { ...this.state, count: this.state.count + 1 };
    this.listeners.forEach(l => l());
  },
  subscribe(listener) {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  },
  getSnapshot() {
    return this.state;
  }
};

function Counter() {
  const state = useSyncExternalStore(
    store.subscribe.bind(store),
    store.getSnapshot.bind(store)
  );
  return <button onClick={() => store.increment()}>{state.count}</button>;
}
```

---

## React 19 Features

### 1. use() Hook

Read resources (promises, context) during render. Can be called conditionally (unlike other hooks).

```javascript
import { use } from 'react';

// Reading a promise
function UserProfile({ userPromise }) {
  const user = use(userPromise); // Suspends until resolved
  return <div>{user.name}</div>;
}

// Reading context (alternative to useContext)
function ThemedButton() {
  const theme = use(ThemeContext); // Same as useContext(ThemeContext)
  return <button className={theme}>Click</button>;
}

// Can be called conditionally!
function User({ id, shouldLoad }) {
  if (shouldLoad) {
    const user = use(fetchUser(id)); // ✅ OK in a conditional!
    return <div>{user.name}</div>;
  }
  return <div>Not loading</div>;
}
```

---

### 2. Server Components (RSC)

Components that run only on the server. They can directly access databases, file systems, and never ship JavaScript to the client.

```javascript
// Server Component (default in Next.js App Router)
// - Runs on the server only
// - Can use async/await directly
// - Cannot use state, effects, or event handlers
// - Zero bundle size

async function UserList() {
  const users = await db.query('SELECT * FROM users'); // Direct DB access!

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name}
          <LikeButton userId={user.id} /> {/* Client component */}
        </li>
      ))}
    </ul>
  );
}

// Client Component - must be marked with "use client"
'use client';

function LikeButton({ userId }) {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? '❤️' : '🤍'}
    </button>
  );
}
```

**Server vs Client Component rules:**
| | Server Component | Client Component |
|---|---|---|
| Render on server | Yes | Yes (SSR) + client |
| Use state/effects | No | Yes |
| Use browser APIs | No | Yes |
| Direct DB/file access | Yes | No |
| Import client components | Yes | Yes |
| Import server components | Yes | No (can pass as children) |

### Passing Server Components to Client Components

```javascript
// ✅ Pass as children
// Server Component
async function Page() {
  const data = await fetchData();
  return (
    <ClientWrapper>
      <ServerChild data={data} /> {/* Passed as children */}
    </ClientWrapper>
  );
}

// Client Component
'use client';
function ClientWrapper({ children }) {
  const [show, setShow] = useState(true);
  return show ? children : null;
}

// ❌ Cannot import server component inside client component
'use client';
import ServerComponent from './ServerComponent'; // Error!
```

---

### 3. Server Actions

Functions that run on the server, called from client components.

```javascript
// Server Action (in a separate file or inline with "use server")
'use server';

async function createPost(formData) {
  const title = formData.get('title');
  const content = formData.get('content');

  await db.insert('posts', { title, content });
  revalidatePath('/posts');
}

// Client Component using the action
'use client';

function PostForm() {
  return (
    <form action={createPost}>
      <input name="title" />
      <textarea name="content" />
      <button type="submit">Create Post</button>
    </form>
  );
}

// With useActionState (React 19)
'use client';
import { useActionState } from 'react';

function PostForm() {
  const [state, formAction, isPending] = useActionState(createPost, null);

  return (
    <form action={formAction}>
      <input name="title" />
      <textarea name="content" />
      <button disabled={isPending}>
        {isPending ? 'Creating...' : 'Create Post'}
      </button>
      {state?.error && <p>{state.error}</p>}
    </form>
  );
}
```

---

### 4. useOptimistic (React 19)

Show optimistic state while an async action is in progress.

```javascript
import { useOptimistic } from 'react';

function TodoList({ todos, addTodoAction }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    // Merge function: how to combine current state with optimistic value
    (currentTodos, newTodo) => [
      ...currentTodos,
      { ...newTodo, sending: true }
    ]
  );

  async function handleSubmit(formData) {
    const title = formData.get('title');
    addOptimisticTodo({ title, id: Date.now() }); // Show immediately
    await addTodoAction(title); // Actually save (reverts if fails)
  }

  return (
    <div>
      <form action={handleSubmit}>
        <input name="title" />
        <button>Add</button>
      </form>
      <ul>
        {optimisticTodos.map(todo => (
          <li key={todo.id} style={{ opacity: todo.sending ? 0.5 : 1 }}>
            {todo.title}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

### 5. ref as a Prop (React 19)

No more `forwardRef` needed. `ref` is just a regular prop.

```javascript
// React 19 - ref is a regular prop
function CustomInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}

// Usage - works without forwardRef!
function Parent() {
  const inputRef = useRef();
  return <CustomInput ref={inputRef} placeholder="Type..." />;
}
```

---

## Interview Questions

**Q: What is concurrent rendering?**
- React can work on multiple renders at once, pause low-priority work, and keep the UI responsive. Enabled by `createRoot`.

**Q: useTransition vs useDeferredValue?**
- `useTransition` wraps the state setter (you control when)
- `useDeferredValue` wraps the value (you defer reading it)
- Both keep the UI responsive during expensive updates

**Q: What are Server Components?**
- Components that execute on the server, never ship JS to the client
- Can access databases and file systems directly
- Cannot use hooks or event handlers
- Reduce bundle size and improve performance

**Q: How do Server Components differ from SSR?**
- SSR renders the initial HTML on server, then hydrates on client (full JS sent)
- Server Components never send their JS to client at all
- Server Components can be re-fetched without losing client state

---

## Key Takeaways

- React 18: concurrent rendering, useTransition, useDeferredValue, Suspense, useId, automatic batching
- React 19: use() hook, Server Components, Server Actions, useOptimistic, ref as prop
- Concurrent rendering = React can pause/resume/interrupt renders
- Server Components = zero-JS components that run on server only
- These features are increasingly asked about in interviews
