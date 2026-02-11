# Day 1: Core Mastery & Edge Cases

## Part 1: React Internals & Re-rendering (3-4 hours)

### 1.1 Reconciliation Algorithm

**What is Reconciliation?**
React's diffing algorithm that determines what actually needs to update in the DOM. It's the process of comparing the previous virtual DOM tree with the new one.

**Key Concepts:**
- React assumes components with different types will produce different trees
- Keys help React identify which items have changed, been added, or removed
- React tries to minimize DOM operations (expensive) by doing smart comparisons

**The Two-Pass Algorithm:**
```javascript
// Pass 1: Mark phase - traverse tree, mark what changed
// Pass 2: Commit phase - apply changes to actual DOM

// Example: Understanding when React re-renders
function Parent() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <Child /> {/* Re-renders even though props didn't change! */}
    </div>
  );
}

// Why? Parent re-renders → all children re-render by default
// Solution: React.memo, move state closer, or split components
```

**Interview Question:** "Why does this component re-render unnecessarily?"
```javascript
function ExpensiveList({ items }) {
  // This creates a NEW object every render
  const config = { sortBy: 'name', order: 'asc' };
  
  return <DataTable items={items} config={config} />;
}

// Even with React.memo on DataTable, it re-renders every time
// because config is a new object reference each time
```

**Solution:**
```javascript
// Option 1: Move outside component
const CONFIG = { sortBy: 'name', order: 'asc' };

// Option 2: useMemo
const config = useMemo(() => ({ sortBy: 'name', order: 'asc' }), []);

// Option 3: If it needs to be dynamic
const config = useMemo(
  () => ({ sortBy: sortBy, order: order }), 
  [sortBy, order]
);
```

---

### 1.2 Fiber Architecture

**What is Fiber?**
React 16+ internal architecture that enables:
- Incremental rendering (pause and resume work)
- Priority-based updates
- Better error boundaries
- Concurrent features (React 18+)

**Before Fiber (Stack Reconciler):**
- Synchronous, recursive
- Once started, couldn't be interrupted
- Long updates blocked the main thread

**With Fiber:**
- Work split into units (fibers)
- Can pause/resume/abort work
- Different priorities for different updates

**Practical Impact for Developers:**
```javascript
// High priority: User input
// Low priority: Data fetching, animations

// React 18 - automatic batching
function handleClick() {
  setCount(c => c + 1);    // Batched
  setFlag(f => !f);        // Batched
  setItems([...items]);    // Batched
  // Only ONE re-render!
}

// React 17 - only batched in event handlers
setTimeout(() => {
  setCount(c => c + 1);    // Separate render
  setFlag(f => !f);        // Separate render
}, 1000);

// React 18 - batched everywhere
setTimeout(() => {
  setCount(c => c + 1);    // Batched
  setFlag(f => !f);        // Batched
  // ONE re-render!
}, 1000);
```

**Interview Question:** "How does React 18's concurrent rendering work?"
```javascript
// Transitions - mark updates as non-urgent
import { startTransition } from 'react';

function SearchResults() {
  const [input, setInput] = useState('');
  const [results, setResults] = useState([]);

  function handleChange(e) {
    // Urgent: Update input immediately
    setInput(e.target.value);
    
    // Non-urgent: Can be interrupted
    startTransition(() => {
      setResults(searchData(e.target.value));
    });
  }
  
  // Input stays responsive even if searchData is slow!
}
```

---

### 1.3 Batching Deep Dive

**Automatic Batching (React 18):**
```javascript
// All these scenarios now batch:

// 1. Event handlers (always batched)
function handleClick() {
  setCount(c => c + 1);
  setFlag(f => !f);
  // 1 render
}

// 2. Promises (NEW in React 18)
fetch('/api').then(() => {
  setData(newData);
  setLoading(false);
  // 1 render
});

// 3. setTimeout (NEW in React 18)
setTimeout(() => {
  setCount(c => c + 1);
  setFlag(f => !f);
  // 1 render
}, 1000);

// 4. Native event handlers (NEW in React 18)
element.addEventListener('click', () => {
  setCount(c => c + 1);
  setFlag(f => !f);
  // 1 render
});
```

**Opting Out of Batching:**
```javascript
import { flushSync } from 'react-dom';

function handleClick() {
  flushSync(() => {
    setCount(c => c + 1);
  }); // Render immediately
  
  flushSync(() => {
    setFlag(f => !f);
  }); // Another immediate render
  
  // Total: 2 renders (not recommended unless necessary)
}

// Use case: Need to read DOM immediately after update
flushSync(() => {
  setItems([...items, newItem]);
});
const height = ref.current.scrollHeight; // Needs updated DOM
```

---

### 1.4 useEffect vs useLayoutEffect

**Execution Timing:**
```javascript
function Component() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    console.log('useEffect - after paint');
    // Runs AFTER browser paints the screen
    // Non-blocking, asynchronous
  });
  
  useLayoutEffect(() => {
    console.log('useLayoutEffect - before paint');
    // Runs BEFORE browser paints
    // Synchronous, can block painting
  });
  
  console.log('Render');
}

// Order:
// 1. "Render"
// 2. "useLayoutEffect - before paint"
// 3. Browser paints
// 4. "useEffect - after paint"
```

**When to Use useLayoutEffect:**
```javascript
// 1. Measuring DOM elements
function Tooltip() {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  const ref = useRef();
  
  useLayoutEffect(() => {
    const rect = ref.current.getBoundingClientRect();
    setPosition({
      x: rect.left + rect.width / 2,
      y: rect.top - 10
    });
  }, []); // Runs before paint, no flicker
  
  return <div ref={ref}>Hover me</div>;
}

// 2. DOM mutations that would cause visual flicker
function AnimatedBox() {
  const ref = useRef();
  
  useLayoutEffect(() => {
    // Set initial state before user sees it
    ref.current.style.opacity = '0';
    ref.current.style.transform = 'translateY(100px)';
    
    requestAnimationFrame(() => {
      ref.current.style.opacity = '1';
      ref.current.style.transform = 'translateY(0)';
    });
  }, []);
  
  return <div ref={ref}>Animated content</div>;
}

// 3. Synchronizing with external systems that need immediate updates
function VideoPlayer({ src }) {
  const videoRef = useRef();
  
  useLayoutEffect(() => {
    videoRef.current.src = src;
    videoRef.current.load();
  }, [src]);
  
  return <video ref={videoRef} />;
}
```

**Default to useEffect unless:**
- You need to read layout from the DOM and synchronously re-render
- You need to mutate the DOM in a way that would be visible to users
- You're integrating with a library that needs synchronous updates

---

### 1.5 Closure Traps in useEffect

**The Problem:**
```javascript
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      console.log(count); // Always logs 0!
      // count is "stale" - captured from first render
    }, 1000);
    
    return () => clearInterval(id);
  }, []); // Empty deps = effect never re-runs
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

**Solution 1: Functional Updates**
```javascript
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      setCount(c => c + 1); // ✅ Always gets latest value
    }, 1000);
    
    return () => clearInterval(id);
  }, []); // Can stay empty!
  
  return <div>Count: {count}</div>;
}
```

**Solution 2: useRef**
```javascript
function Timer() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);
  
  // Keep ref in sync
  useEffect(() => {
    countRef.current = count;
  }, [count]);
  
  useEffect(() => {
    const id = setInterval(() => {
      console.log(countRef.current); // ✅ Always current
    }, 1000);
    
    return () => clearInterval(id);
  }, []); // Empty deps OK
  
  return <div>Count: {count}</div>;
}
```

**Solution 3: Add to Dependencies**
```javascript
function Timer() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    const id = setInterval(() => {
      console.log(count); // ✅ Gets latest value
    }, 1000);
    
    return () => clearInterval(id);
  }, [count]); // Re-runs when count changes
  
  // Downside: Effect cleanup/setup on every count change
  
  return <div>Count: {count}</div>;
}
```

**Complex Closure Example:**
```javascript
function Chat({ roomId }) {
  const [message, setMessage] = useState('');
  
  useEffect(() => {
    const socket = connectToChat(roomId);
    
    socket.on('message', (msg) => {
      // ❌ This captures message from when effect ran
      console.log('Current draft:', message);
    });
    
    return () => socket.disconnect();
  }, [roomId]); // message not in deps
  
  // Solution: Use ref or separate effect
}
```

---

### 1.6 Keys Deep Dive

**Why Keys Matter:**
```javascript
// Without proper keys
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={index}>{todo.text}</li>
        // ❌ Using index as key causes issues
      ))}
    </ul>
  );
}

// Problem: If you delete first item, React thinks:
// - Index 0 changed text (was item 1, now item 2)
// - Index 1 changed text (was item 2, now item 3)
// - Index 2 was removed

// With stable keys
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
        // ✅ React knows exactly what changed
      ))}
    </ul>
  );
}

// React now knows: item with id=1 was removed
```

**Input State Preservation:**
```javascript
function UserList({ users }) {
  return (
    <div>
      {users.map((user, index) => (
        <UserForm key={index} user={user} />
        // ❌ If list reorders, form state moves to wrong user!
      ))}
    </div>
  );
}

// Scenario:
// 1. User types in form for "Alice" (index 0)
// 2. List reorders, "Bob" is now index 0
// 3. Form state (text input) stays at index 0
// 4. User's typing now appears in Bob's form!

// Fix with stable keys
function UserList({ users }) {
  return (
    <div>
      {users.map(user => (
        <UserForm key={user.id} user={user} />
        // ✅ Each user keeps their form state
      ))}
    </div>
  );
}
```

**When Index as Key is OK:**
```javascript
// Static list that never changes
const NAVIGATION = ['Home', 'About', 'Contact'];
<ul>
  {NAVIGATION.map((item, index) => (
    <li key={index}>{item}</li>
    // ✅ OK - list never changes order/content
  ))}
</ul>

// List that only appends to end (never reorders/removes)
<ul>
  {messages.map((msg, index) => (
    <li key={index}>{msg}</li>
    // ⚠️ Acceptable if you never delete/reorder
  ))}
</ul>
```

**Performance Impact:**
```javascript
// Bad: Creating new key every render
{items.map((item, index) => (
  <Item key={Math.random()} item={item} />
  // ❌ React unmounts and remounts every time!
))}

// Good: Stable unique identifier
{items.map(item => (
  <Item key={item.id} item={item} />
  // ✅ React reuses components efficiently
))}
```

---

## Part 2: Performance Optimization (3-4 hours)

### 2.1 React.memo

**Basic Usage:**
```javascript
// Without memo - re-renders on every parent render
function ExpensiveChild({ data }) {
  console.log('ExpensiveChild rendered');
  return <div>{/* expensive computation */}</div>;
}

// With memo - only re-renders when props change
const ExpensiveChild = React.memo(function ExpensiveChild({ data }) {
  console.log('ExpensiveChild rendered');
  return <div>{/* expensive computation */}</div>;
});

// Parent component
function Parent() {
  const [count, setCount] = useState(0);
  const data = { value: 'static' }; // ❌ New object every render!
  
  return (
    <>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <ExpensiveChild data={data} /> {/* Still re-renders! */}
    </>
  );
}
```

**Why memo "fails":**
```javascript
// Problem: Reference equality check
function Parent() {
  const data = { value: 'static' }; // New object
  const handler = () => {}; // New function
  const array = [1, 2, 3]; // New array
  
  return <MemoChild data={data} onClick={handler} items={array} />;
  // All props are "different" every render (reference equality)
}

// Solution: Stable references
function Parent() {
  const data = useMemo(() => ({ value: 'static' }), []);
  const handler = useCallback(() => {}, []);
  const array = useMemo(() => [1, 2, 3], []);
  
  return <MemoChild data={data} onClick={handler} items={array} />;
  // ✅ Props only change when dependencies change
}
```

**Custom Comparison:**
```javascript
const MemoChild = React.memo(
  function Child({ user, theme }) {
    return <div>...</div>;
  },
  (prevProps, nextProps) => {
    // Return true if props are equal (don't re-render)
    // Return false if props changed (do re-render)
    return (
      prevProps.user.id === nextProps.user.id &&
      prevProps.theme === nextProps.theme
    );
  }
);
```

**When NOT to use memo:**
```javascript
// 1. Props change frequently anyway
<Counter count={count} /> // Changes every second

// 2. Component is already fast
<Button onClick={handler}>Click me</Button>

// 3. Props are always new references you can't stabilize
<List items={data.map(transform)} />

// 4. Component is near the leaves (few children)
<Icon name="user" />
```

---

### 2.2 useMemo vs useCallback

**useMemo - Memoize VALUES:**
```javascript
function ProductList({ products, filter }) {
  // Expensive computation
  const filteredProducts = useMemo(() => {
    console.log('Filtering products...');
    return products.filter(p => 
      p.category === filter.category &&
      p.price >= filter.minPrice &&
      p.price <= filter.maxPrice
    );
  }, [products, filter]); // Only recompute when these change
  
  return <div>{/* render filteredProducts */}</div>;
}

// Without useMemo: filters on EVERY render (even if filter didn't change)
// With useMemo: only filters when products or filter change
```

**useCallback - Memoize FUNCTIONS:**
```javascript
function Parent() {
  const [count, setCount] = useState(0);
  
  // ❌ New function every render
  const handleClick = () => {
    console.log('Clicked');
  };
  
  // ✅ Same function reference across renders
  const handleClick = useCallback(() => {
    console.log('Clicked');
  }, []); // No dependencies = never changes
  
  return <MemoChild onClick={handleClick} />;
}

// Equivalent to:
const handleClick = useMemo(() => {
  return () => console.log('Clicked');
}, []);
```

**Dependencies Are Critical:**
```javascript
function Search() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  
  // ❌ Stale closure - always searches with empty query
  const search = useCallback(() => {
    fetchResults(query).then(setResults);
  }, []); // Missing query dependency!
  
  // ✅ Recreates when query changes
  const search = useCallback(() => {
    fetchResults(query).then(setResults);
  }, [query]); // Includes all referenced values
  
  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <button onClick={search}>Search</button>
    </>
  );
}
```

**Common Pattern - Combining Both:**
```javascript
function DataTable({ data, sortColumn }) {
  // Memoize sorting function
  const sortFn = useCallback((a, b) => {
    return a[sortColumn] - b[sortColumn];
  }, [sortColumn]);
  
  // Memoize sorted data
  const sortedData = useMemo(() => {
    return [...data].sort(sortFn);
  }, [data, sortFn]);
  
  // Memoize row renderer
  const renderRow = useCallback((row) => {
    return <TableRow key={row.id} data={row} />;
  }, []);
  
  return <div>{sortedData.map(renderRow)}</div>;
}
```

**When to Use:**
```javascript
// Use useMemo when:
// 1. Expensive calculations
const expensiveValue = useMemo(() => slowFunction(a, b), [a, b]);

// 2. Referential equality matters for child components
const config = useMemo(() => ({ theme, locale }), [theme, locale]);

// 3. Dependency in another hook
const memoizedValue = useMemo(() => compute(x), [x]);
useEffect(() => {
  doSomething(memoizedValue);
}, [memoizedValue]);

// Use useCallback when:
// 1. Passing to memoized child components
const handleClick = useCallback(() => {}, []);
<MemoChild onClick={handleClick} />

// 2. Dependency in another hook
const handleSave = useCallback(() => save(data), [data]);
useEffect(() => {
  window.addEventListener('beforeunload', handleSave);
  return () => window.removeEventListener('beforeunload', handleSave);
}, [handleSave]);

// DON'T use when:
// - Computation is already fast
// - Component re-renders anyway
// - No child components depend on reference equality
```

---

### 2.3 Code Splitting & Lazy Loading

**Basic Lazy Loading:**
```javascript
import { lazy, Suspense } from 'react';

// ❌ Eager import - included in main bundle
import HeavyComponent from './HeavyComponent';

// ✅ Lazy import - separate chunk
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  const [show, setShow] = useState(false);
  
  return (
    <div>
      <button onClick={() => setShow(true)}>Load Heavy Component</button>
      {show && (
        <Suspense fallback={<div>Loading...</div>}>
          <HeavyComponent />
        </Suspense>
      )}
    </div>
  );
}
```

**Route-Based Code Splitting:**
```javascript
import { lazy, Suspense } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

// Split each route into its own chunk
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Dashboard = lazy(() => import('./pages/Dashboard'));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/dashboard" element={<Dashboard />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

**Preloading:**
```javascript
const HeavyModal = lazy(() => import('./HeavyModal'));

function Button() {
  // Preload on hover (before click)
  const preload = () => {
    import('./HeavyModal'); // Starts loading
  };
  
  return (
    <button
      onMouseEnter={preload}
      onFocus={preload}
      onClick={() => setShowModal(true)}
    >
      Open Modal
    </button>
  );
}
```

**Error Boundaries with Lazy:**
```javascript
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Failed to load component. <button onClick={() => window.location.reload()}>Retry</button></h1>;
    }
    return this.props.children;
  }
}

function App() {
  return (
    <ErrorBoundary>
      <Suspense fallback={<Loading />}>
        <LazyComponent />
      </Suspense>
    </ErrorBoundary>
  );
}
```

---

### 2.4 Context Optimization

**The Problem:**
```javascript
// ❌ All consumers re-render when ANY value changes
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [locale, setLocale] = useState('en');
  
  const value = { user, setUser, theme, setTheme, locale, setLocale };
  
  return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
}

// Component only needs theme
function ThemedButton() {
  const { theme } = useContext(AppContext);
  // ❌ Re-renders when user or locale change too!
  return <button className={theme}>Click</button>;
}
```

**Solution 1: Split Contexts:**
```javascript
// ✅ Separate contexts for different concerns
const UserContext = createContext();
const ThemeContext = createContext();
const LocaleContext = createContext();

function Providers({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [locale, setLocale] = useState('en');
  
  return (
    <UserContext.Provider value={{ user, setUser }}>
      <ThemeContext.Provider value={{ theme, setTheme }}>
        <LocaleContext.Provider value={{ locale, setLocale }}>
          {children}
        </LocaleContext.Provider>
      </ThemeContext.Provider>
    </UserContext.Provider>
  );
}

// Only re-renders when theme changes
function ThemedButton() {
  const { theme } = useContext(ThemeContext);
  return <button className={theme}>Click</button>;
}
```

**Solution 2: Split Value and Dispatch:**
```javascript
const StateContext = createContext();
const DispatchContext = createContext();

function Provider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);
  
  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

// Only re-renders when state changes
function Display() {
  const state = useContext(StateContext);
  return <div>{state.count}</div>;
}

// Never re-renders (dispatch is stable)
function Controls() {
  const dispatch = useContext(DispatchContext);
  return <button onClick={() => dispatch({ type: 'increment' })}>+</button>;
}
```

**Solution 3: Selector Pattern:**
```javascript
function useContextSelector(context, selector) {
  const value = useContext(context);
  const selected = selector(value);
  
  // Only trigger re-render if selected value changed
  const [state, setState] = useState(selected);
  
  useEffect(() => {
    const newSelected = selector(value);
    if (newSelected !== state) {
      setState(newSelected);
    }
  }, [value, selector, state]);
  
  return state;
}

// Usage
function ThemedButton() {
  const theme = useContextSelector(
    AppContext,
    state => state.theme
  );
  // Only re-renders when theme changes
  return <button className={theme}>Click</button>;
}
```

---

### 2.5 Virtualization

**The Problem:**
```javascript
// ❌ Rendering 10,000 items = terrible performance
function List({ items }) {
  return (
    <div style={{ height: '500px', overflow: 'auto' }}>
      {items.map(item => (
        <div key={item.id} style={{ height: '50px' }}>
          {item.name}
        </div>
      ))}
    </div>
  );
}
// DOM has 10,000 elements, scroll is sluggish
```

**Solution - react-window:**
```javascript
import { FixedSizeList } from 'react-window';

function List({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );
  
  return (
    <FixedSizeList
      height={500}      // Container height
      itemCount={items.length}
      itemSize={50}     // Each row height
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
// Only renders ~10-15 visible items, rest are virtualized
```

**Variable Height Items:**
```javascript
import { VariableSizeList } from 'react-window';

function List({ items }) {
  const listRef = useRef();
  const rowHeights = useRef({});
  
  const getItemSize = index => rowHeights.current[index] || 50;
  
  const Row = ({ index, style }) => {
    const rowRef = useRef();
    
    useEffect(() => {
      if (rowRef.current) {
        const height = rowRef.current.offsetHeight;
        if (rowHeights.current[index] !== height) {
          rowHeights.current[index] = height;
          listRef.current.resetAfterIndex(index);
        }
      }
    }, [index]);
    
    return (
      <div ref={rowRef} style={style}>
        {items[index].name}
      </div>
    );
  };
  
  return (
    <VariableSizeList
      ref={listRef}
      height={500}
      itemCount={items.length}
      itemSize={getItemSize}
      width="100%"
    >
      {Row}
    </VariableSizeList>
  );
}
```

**Infinite Scroll with Virtualization:**
```javascript
import { FixedSizeList } from 'react-window';
import InfiniteLoader from 'react-window-infinite-loader';

function InfiniteList() {
  const [items, setItems] = useState([]);
  const [hasMore, setHasMore] = useState(true);
  
  const loadMore = async () => {
    const newItems = await fetchItems();
    setItems(prev => [...prev, ...newItems]);
    if (newItems.length === 0) setHasMore(false);
  };
  
  const isItemLoaded = index => index < items.length;
  
  return (
    <InfiniteLoader
      isItemLoaded={isItemLoaded}
      itemCount={hasMore ? items.length + 1 : items.length}
      loadMoreItems={loadMore}
    >
      {({ onItemsRendered, ref }) => (
        <FixedSizeList
          ref={ref}
          onItemsRendered={onItemsRendered}
          height={500}
          itemCount={hasMore ? items.length + 1 : items.length}
          itemSize={50}
          width="100%"
        >
          {({ index, style }) => (
            <div style={style}>
              {isItemLoaded(index) ? items[index].name : 'Loading...'}
            </div>
          )}
        </FixedSizeList>
      )}
    </InfiniteLoader>
  );
}
```

---

## Practice Problems for Day 1

### Problem 1: Fix Unnecessary Re-renders
```javascript
// This component re-renders too often. Optimize it.
function Dashboard() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);
  
  const config = {
    theme: theme,
    user: user,
    apiEndpoint: 'https://api.example.com'
  };
  
  const handleThemeChange = () => {
    setTheme(theme === 'light' ? 'dark' : 'light');
  };
  
  return (
    <div>
      <Sidebar config={config} onThemeChange={handleThemeChange} />
      <MainContent config={config} />
      <NotificationPanel notifications={notifications} />
    </div>
  );
}

// Identify:
// 1. What causes unnecessary re-renders?
// 2. How would you optimize each component?
// 3. What hooks would you use?
```

### Problem 2: Fix Stale Closure
```javascript
// This timer doesn't work correctly. Fix it.
function Stopwatch() {
  const [time, setTime] = useState(0);
  const [isRunning, setIsRunning] = useState(false);
  
  useEffect(() => {
    if (isRunning) {
      const interval = setInterval(() => {
        setTime(time + 1); // What's wrong here?
      }, 1000);
      
      return () => clearInterval(interval);
    }
  }, [isRunning]);
  
  return (
    <div>
      <div>Time: {time}s</div>
      <button onClick={() => setIsRunning(!isRunning)}>
        {isRunning ? 'Stop' : 'Start'}
      </button>
    </div>
  );
}
```

### Problem 3: Optimize List Rendering
```javascript
// This list has performance issues with 1000+ items
function UserList({ users }) {
  const [filter, setFilter] = useState('');
  const [sortBy, setSortBy] = useState('name');
  
  const filteredUsers = users.filter(user => 
    user.name.toLowerCase().includes(filter.toLowerCase())
  );
  
  const sortedUsers = filteredUsers.sort((a, b) => {
    if (sortBy === 'name') return a.name.localeCompare(b.name);
    if (sortBy === 'email') return a.email.localeCompare(b.email);
    if (sortBy === 'role') return a.role.localeCompare(b.role);
  });
  
  return (
    <div>
      <input 
        value={filter} 
        onChange={e => setFilter(e.target.value)}
        placeholder="Filter users..."
      />
      <select value={sortBy} onChange={e => setSortBy(e.target.value)}>
        <option value="name">Name</option>
        <option value="email">Email</option>
        <option value="role">Role</option>
      </select>
      
      <div style={{ height: '600px', overflow: 'auto' }}>
        {sortedUsers.map(user => (
          <UserCard key={user.id} user={user} />
        ))}
      </div>
    </div>
  );
}

// Optimize for:
// 1. Filtering/sorting performance
// 2. Rendering 10,000+ items
// 3. Preventing unnecessary re-renders of UserCard
```

---

## Evening Review Questions

1. **Explain React's reconciliation algorithm to a junior developer.**

2. **What's the difference between Fiber and the old stack reconciler?**

3. **When would you use useLayoutEffect instead of useEffect?**

4. **Why does this code cause an infinite loop?**
   ```javascript
   useEffect(() => {
     setData([...data, newItem]);
   }, [data]);
   ```

5. **Explain the difference between React.memo, useMemo, and useCallback.**

6. **When should you NOT use React.memo?**

7. **How does React 18's automatic batching differ from React 17?**

8. **Why is using index as a key problematic?**

9. **How would you debug unnecessary re-renders in a component?**

10. **Explain the closure trap in this code:**
    ```javascript
    useEffect(() => {
      const id = setInterval(() => {
        console.log(count);
      }, 1000);
      return () => clearInterval(id);
    }, []);
    ```

---

## Key Takeaways for Day 1

✅ **Re-rendering**: Parent re-renders → children re-render (by default)
✅ **Reconciliation**: React's diffing algorithm to minimize DOM updates
✅ **Fiber**: Enables concurrent features, can pause/resume work
✅ **Batching**: Multiple state updates = one render (React 18)
✅ **useEffect**: Runs after paint, use for side effects
✅ **useLayoutEffect**: Runs before paint, use for DOM measurements
✅ **Closures**: Functions capture variables from their creation scope
✅ **React.memo**: Prevents re-renders if props haven't changed
✅ **useMemo**: Memoizes computed values
✅ **useCallback**: Memoizes functions
✅ **Keys**: Help React identify which items changed
✅ **Context**: Split contexts to minimize re-renders
✅ **Virtualization**: Only render visible items for large lists

Tomorrow: Advanced Patterns & Custom Hooks!
