# TypeScript with React

## Component Props

### Basic Props

```typescript
// Inline type
function Greeting({ name, age }: { name: string; age: number }) {
  return <p>{name} is {age}</p>;
}

// Separate interface (preferred for reusability)
interface GreetingProps {
  name: string;
  age: number;
}

function Greeting({ name, age }: GreetingProps) {
  return <p>{name} is {age}</p>;
}
```

### Common Prop Types

```typescript
interface ComponentProps {
  // Primitives
  title: string;
  count: number;
  isActive: boolean;

  // Optional props
  subtitle?: string;

  // Arrays
  items: string[];
  users: User[];

  // Objects
  config: { theme: string; locale: string };

  // Union types
  status: 'loading' | 'success' | 'error';
  size: 'sm' | 'md' | 'lg';

  // Functions
  onClick: () => void;
  onChange: (value: string) => void;
  onSubmit: (data: FormData) => Promise<void>;

  // Event handlers
  onClick: (event: React.MouseEvent<HTMLButtonElement>) => void;
  onChange: (event: React.ChangeEvent<HTMLInputElement>) => void;
  onSubmit: (event: React.FormEvent<HTMLFormElement>) => void;
  onKeyDown: (event: React.KeyboardEvent) => void;

  // Children
  children: React.ReactNode;        // Anything renderable
  renderItem: (item: Item) => React.ReactElement;  // Must return JSX

  // Style
  style?: React.CSSProperties;
  className?: string;
}
```

### Children Types

```typescript
// ReactNode - most flexible (string, number, JSX, null, undefined, array)
interface CardProps {
  children: React.ReactNode;
}

// ReactElement - must be JSX (no strings, numbers, null)
interface WrapperProps {
  children: React.ReactElement;
}

// Function as children (render prop)
interface DataProviderProps {
  children: (data: User[]) => React.ReactNode;
}

// Specific children
interface TabsProps {
  children: React.ReactElement<TabProps> | React.ReactElement<TabProps>[];
}
```

---

## Hooks with TypeScript

### useState

```typescript
// Inferred from initial value
const [count, setCount] = useState(0);           // number
const [name, setName] = useState('');             // string
const [isOpen, setIsOpen] = useState(false);      // boolean

// Explicit type needed when initial value doesn't tell the full story
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<string[]>([]);
const [status, setStatus] = useState<'idle' | 'loading' | 'error'>('idle');

// Interface for complex state
interface FormState {
  name: string;
  email: string;
  errors: Record<string, string>;
}
const [form, setForm] = useState<FormState>({
  name: '',
  email: '',
  errors: {}
});
```

### useRef

```typescript
// DOM refs - initialize with null, type the element
const inputRef = useRef<HTMLInputElement>(null);
const divRef = useRef<HTMLDivElement>(null);
const buttonRef = useRef<HTMLButtonElement>(null);

// Mutable ref (for values, not DOM)
const intervalRef = useRef<number | null>(null);
const prevValueRef = useRef<string>(initialValue);

// Usage
function Component() {
  const inputRef = useRef<HTMLInputElement>(null);

  const focus = () => {
    inputRef.current?.focus(); // Optional chaining since it could be null
  };

  return <input ref={inputRef} />;
}
```

### useReducer

```typescript
// Define state and action types
interface State {
  count: number;
  error: string | null;
}

type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset'; payload: number }
  | { type: 'error'; payload: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + 1 };
    case 'decrement':
      return { ...state, count: state.count - 1 };
    case 'reset':
      return { ...state, count: action.payload, error: null };
    case 'error':
      return { ...state, error: action.payload };
    // TypeScript ensures all cases are handled
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0, error: null });

  dispatch({ type: 'increment' });          // ✅
  dispatch({ type: 'reset', payload: 10 }); // ✅
  dispatch({ type: 'unknown' });             // ❌ TypeScript error!
  dispatch({ type: 'reset' });               // ❌ Missing payload!
}
```

### useContext

```typescript
interface AuthContextType {
  user: User | null;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

// Custom hook with null check
function useAuth(): AuthContextType {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}

// Provider
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = async (credentials: Credentials) => {
    const user = await api.login(credentials);
    setUser(user);
  };

  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}
```

---

## Generic Components

```typescript
// List component that works with any item type
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map(item => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// Usage - TypeScript infers T from items
<List
  items={users}                           // T is User
  renderItem={(user) => <span>{user.name}</span>}  // user is typed as User
  keyExtractor={(user) => user.id}
/>

// Generic select component
interface SelectProps<T> {
  options: T[];
  value: T;
  onChange: (value: T) => void;
  getLabel: (option: T) => string;
  getValue: (option: T) => string;
}

function Select<T>({ options, value, onChange, getLabel, getValue }: SelectProps<T>) {
  return (
    <select
      value={getValue(value)}
      onChange={(e) => {
        const selected = options.find(o => getValue(o) === e.target.value);
        if (selected) onChange(selected);
      }}
    >
      {options.map(option => (
        <option key={getValue(option)} value={getValue(option)}>
          {getLabel(option)}
        </option>
      ))}
    </select>
  );
}
```

---

## Extending HTML Elements

```typescript
// Button that extends native button props
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant: 'primary' | 'secondary' | 'danger';
  isLoading?: boolean;
}

function Button({ variant, isLoading, children, ...rest }: ButtonProps) {
  return (
    <button className={`btn btn-${variant}`} disabled={isLoading} {...rest}>
      {isLoading ? 'Loading...' : children}
    </button>
  );
}

// Now supports all native button props + custom ones
<Button variant="primary" onClick={handleClick} type="submit">
  Save
</Button>

// Input component
interface InputProps extends Omit<React.InputHTMLAttributes<HTMLInputElement>, 'onChange'> {
  label: string;
  error?: string;
  onChange: (value: string) => void; // Simplified onChange
}

function Input({ label, error, onChange, ...rest }: InputProps) {
  return (
    <div>
      <label>{label}</label>
      <input onChange={(e) => onChange(e.target.value)} {...rest} />
      {error && <span className="error">{error}</span>}
    </div>
  );
}
```

---

## forwardRef with TypeScript

```typescript
interface InputProps {
  label: string;
  error?: string;
}

const Input = forwardRef<HTMLInputElement, InputProps>(
  function Input({ label, error }, ref) {
    return (
      <div>
        <label>{label}</label>
        <input ref={ref} />
        {error && <span>{error}</span>}
      </div>
    );
  }
);

// Usage
const ref = useRef<HTMLInputElement>(null);
<Input ref={ref} label="Email" />
```

---

## Discriminated Unions for Props

```typescript
// Component that behaves differently based on a type prop
type NotificationProps =
  | { type: 'success'; message: string }
  | { type: 'error'; message: string; retry: () => void }
  | { type: 'loading' };

function Notification(props: NotificationProps) {
  switch (props.type) {
    case 'success':
      return <div className="success">{props.message}</div>;
    case 'error':
      return (
        <div className="error">
          {props.message}
          <button onClick={props.retry}>Retry</button>
        </div>
      );
    case 'loading':
      return <Spinner />;
  }
}

// TypeScript enforces correct props for each type
<Notification type="success" message="Saved!" />          // ✅
<Notification type="error" message="Failed" retry={fn} /> // ✅
<Notification type="error" message="Failed" />             // ❌ Missing retry!
<Notification type="loading" />                            // ✅
<Notification type="loading" message="..." />              // ❌ No message prop!
```

---

## Utility Types for React

```typescript
// Extract props from a component
type ButtonProps = React.ComponentProps<typeof Button>;
type InputProps = React.ComponentProps<'input'>; // Native element props

// Make all props optional (useful for testing)
type PartialProps = Partial<UserCardProps>;

// Pick specific props
type NameOnly = Pick<UserProps, 'firstName' | 'lastName'>;

// Omit specific props
type WithoutId = Omit<UserProps, 'id'>;

// Record for dynamic keys
type Errors = Record<string, string>;       // { [key: string]: string }
type FormValues = Record<string, unknown>;
```

---

## Key Takeaways

- Type props with interfaces, use discriminated unions for variant behavior
- `useState<Type>` when initial value doesn't reveal the full type
- `useRef<HTMLElement>(null)` for DOM refs
- Use generics for reusable components (`List<T>`, `Select<T>`)
- Extend HTML element props with `React.ButtonHTMLAttributes<HTMLButtonElement>`
- `React.ReactNode` for children, `React.CSSProperties` for style
- Discriminated unions > optional props for mutually exclusive variations
