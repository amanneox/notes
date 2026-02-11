# Day 2: Advanced Patterns & Architecture

## Part 1: Custom Hooks Mastery (3-4 hours)

### 1.1 Building Custom Hooks - Best Practices

**Hook Naming Convention:**
```javascript
// ✅ Always start with "use"
function useWindowSize() { }
function useLocalStorage() { }
function useDebounce() { }

// ❌ Not hooks
function getWindowSize() { }  // Regular function
function WindowSize() { }     // Component
```

**Rules for Custom Hooks:**
1. Must start with "use"
2. Can call other hooks
3. Must follow Rules of Hooks (only at top level, only in React functions)
4. Return values/functions users need

**Basic Structure:**
```javascript
function useCustomHook(initialValue) {
  // 1. State management
  const [state, setState] = useState(initialValue);
  
  // 2. Side effects
  useEffect(() => {
    // Setup
    return () => {
      // Cleanup
    };
  }, [/* dependencies */]);
  
  // 3. Helper functions
  const helpers = useCallback(() => {
    // Logic
  }, []);
  
  // 4. Return what consumers need
  return [state, helpers]; // or { state, helpers }
}
```

---

### 1.2 Essential Custom Hooks to Master

#### **1. useDebounce**
```javascript
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    // Set up timer
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);
    
    // Cancel previous timer on value change
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debouncedValue;
}

// Usage
function Search() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 500);
  
  useEffect(() => {
    if (debouncedQuery) {
      // Search only after user stops typing for 500ms
      searchAPI(debouncedQuery);
    }
  }, [debouncedQuery]);
  
  return (
    <input 
      value={query}
      onChange={e => setQuery(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

#### **2. usePrevious**
```javascript
function usePrevious(value) {
  const ref = useRef();
  
  useEffect(() => {
    ref.current = value;
  }, [value]);
  
  return ref.current;
}

// Usage
function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);
  
  return (
    <div>
      <p>Current: {count}</p>
      <p>Previous: {prevCount}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

#### **3. useLocalStorage**
```javascript
function useLocalStorage(key, initialValue) {
  // Get initial value from localStorage or use initialValue
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });
  
  // Return wrapped version of useState's setter
  const setValue = useCallback((value) => {
    try {
      // Allow value to be a function (like useState)
      const valueToStore = value instanceof Function 
        ? value(storedValue) 
        : value;
      
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
    } catch (error) {
      console.error(error);
    }
  }, [key, storedValue]);
  
  // Sync across tabs
  useEffect(() => {
    const handleStorageChange = (e) => {
      if (e.key === key && e.newValue) {
        setStoredValue(JSON.parse(e.newValue));
      }
    };
    
    window.addEventListener('storage', handleStorageChange);
    return () => window.removeEventListener('storage', handleStorageChange);
  }, [key]);
  
  return [storedValue, setValue];
}

// Usage
function Theme() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  );
}
```

#### **4. useAsync**
```javascript
function useAsync(asyncFunction, immediate = true) {
  const [status, setStatus] = useState('idle');
  const [value, setValue] = useState(null);
  const [error, setError] = useState(null);
  
  const execute = useCallback((...params) => {
    setStatus('pending');
    setValue(null);
    setError(null);
    
    return asyncFunction(...params)
      .then(response => {
        setValue(response);
        setStatus('success');
        return response;
      })
      .catch(error => {
        setError(error);
        setStatus('error');
        throw error;
      });
  }, [asyncFunction]);
  
  useEffect(() => {
    if (immediate) {
      execute();
    }
  }, [execute, immediate]);
  
  return { execute, status, value, error };
}

// Usage
function UserProfile({ userId }) {
  const { value: user, status, error } = useAsync(
    () => fetchUser(userId),
    true
  );
  
  if (status === 'pending') return <div>Loading...</div>;
  if (status === 'error') return <div>Error: {error.message}</div>;
  if (status === 'success') return <div>{user.name}</div>;
}
```

#### **5. useIntersectionObserver**
```javascript
function useIntersectionObserver(ref, options = {}) {
  const [isIntersecting, setIsIntersecting] = useState(false);
  const [entry, setEntry] = useState(null);
  
  useEffect(() => {
    const element = ref.current;
    if (!element) return;
    
    const observer = new IntersectionObserver(([entry]) => {
      setIsIntersecting(entry.isIntersecting);
      setEntry(entry);
    }, options);
    
    observer.observe(element);
    
    return () => {
      observer.disconnect();
    };
  }, [ref, options.threshold, options.root, options.rootMargin]);
  
  return { isIntersecting, entry };
}

// Usage - Infinite Scroll
function InfiniteScroll() {
  const [items, setItems] = useState([]);
  const loadMoreRef = useRef();
  const { isIntersecting } = useIntersectionObserver(loadMoreRef);
  
  useEffect(() => {
    if (isIntersecting) {
      loadMore();
    }
  }, [isIntersecting]);
  
  return (
    <div>
      {items.map(item => <Item key={item.id} {...item} />)}
      <div ref={loadMoreRef}>Loading more...</div>
    </div>
  );
}

// Usage - Lazy Load Images
function LazyImage({ src, alt }) {
  const imgRef = useRef();
  const { isIntersecting } = useIntersectionObserver(imgRef, {
    threshold: 0.1,
    triggerOnce: true
  });
  
  return (
    <img
      ref={imgRef}
      src={isIntersecting ? src : 'placeholder.jpg'}
      alt={alt}
    />
  );
}
```

#### **6. useOnClickOutside**
```javascript
function useOnClickOutside(ref, handler) {
  useEffect(() => {
    const listener = (event) => {
      // Do nothing if clicking ref's element or descendent elements
      if (!ref.current || ref.current.contains(event.target)) {
        return;
      }
      handler(event);
    };
    
    document.addEventListener('mousedown', listener);
    document.addEventListener('touchstart', listener);
    
    return () => {
      document.removeEventListener('mousedown', listener);
      document.removeEventListener('touchstart', listener);
    };
  }, [ref, handler]);
}

// Usage - Close Modal
function Modal({ isOpen, onClose, children }) {
  const modalRef = useRef();
  useOnClickOutside(modalRef, onClose);
  
  if (!isOpen) return null;
  
  return (
    <div className="modal-overlay">
      <div ref={modalRef} className="modal-content">
        {children}
      </div>
    </div>
  );
}
```

#### **7. useMediaQuery**
```javascript
function useMediaQuery(query) {
  const [matches, setMatches] = useState(
    () => window.matchMedia(query).matches
  );
  
  useEffect(() => {
    const mediaQuery = window.matchMedia(query);
    
    const handler = (event) => setMatches(event.matches);
    
    // Modern browsers
    if (mediaQuery.addEventListener) {
      mediaQuery.addEventListener('change', handler);
      return () => mediaQuery.removeEventListener('change', handler);
    } else {
      // Fallback for older browsers
      mediaQuery.addListener(handler);
      return () => mediaQuery.removeListener(handler);
    }
  }, [query]);
  
  return matches;
}

// Usage
function ResponsiveLayout() {
  const isMobile = useMediaQuery('(max-width: 768px)');
  const isTablet = useMediaQuery('(min-width: 769px) and (max-width: 1024px)');
  const isDesktop = useMediaQuery('(min-width: 1025px)');
  
  if (isMobile) return <MobileLayout />;
  if (isTablet) return <TabletLayout />;
  if (isDesktop) return <DesktopLayout />;
}
```

#### **8. useKeyPress**
```javascript
function useKeyPress(targetKey, callback) {
  const callbackRef = useRef(callback);
  
  // Keep callback ref up to date
  useEffect(() => {
    callbackRef.current = callback;
  }, [callback]);
  
  useEffect(() => {
    const handler = (event) => {
      if (event.key === targetKey) {
        callbackRef.current(event);
      }
    };
    
    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, [targetKey]);
}

// Usage
function SearchModal({ isOpen, onClose }) {
  useKeyPress('Escape', () => {
    if (isOpen) onClose();
  });
  
  useKeyPress('k', (e) => {
    if (e.metaKey || e.ctrlKey) {
      e.preventDefault();
      setIsOpen(true);
    }
  });
  
  return <div>...</div>;
}
```

---

### 1.3 Advanced Hook Patterns

#### **Composing Multiple Hooks**
```javascript
function useForm(initialValues, validate) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  
  // Compose with other hooks
  const debouncedValues = useDebounce(values, 300);
  const prevValues = usePrevious(values);
  
  useEffect(() => {
    if (debouncedValues !== prevValues) {
      const validationErrors = validate(debouncedValues);
      setErrors(validationErrors);
    }
  }, [debouncedValues, prevValues, validate]);
  
  const handleChange = useCallback((name, value) => {
    setValues(prev => ({ ...prev, [name]: value }));
  }, []);
  
  const handleBlur = useCallback((name) => {
    setTouched(prev => ({ ...prev, [name]: true }));
  }, []);
  
  const handleSubmit = useCallback(async (onSubmit) => {
    setIsSubmitting(true);
    try {
      await onSubmit(values);
    } finally {
      setIsSubmitting(false);
    }
  }, [values]);
  
  return {
    values,
    errors,
    touched,
    isSubmitting,
    handleChange,
    handleBlur,
    handleSubmit
  };
}
```

#### **Hook Factory Pattern**
```javascript
// Create similar hooks with different configs
function createFetchHook(defaultOptions = {}) {
  return function useFetch(url, options = {}) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);
    
    const mergedOptions = { ...defaultOptions, ...options };
    
    useEffect(() => {
      let cancelled = false;
      
      fetch(url, mergedOptions)
        .then(res => res.json())
        .then(data => {
          if (!cancelled) {
            setData(data);
            setLoading(false);
          }
        })
        .catch(err => {
          if (!cancelled) {
            setError(err);
            setLoading(false);
          }
        });
      
      return () => {
        cancelled = true;
      };
    }, [url]);
    
    return { data, loading, error };
  };
}

// Create specialized hooks
const useAuthenticatedFetch = createFetchHook({
  headers: {
    'Authorization': `Bearer ${getToken()}`
  }
});

const useJSONFetch = createFetchHook({
  headers: {
    'Content-Type': 'application/json'
  }
});
```

---

## Part 2: State Management Patterns (3-4 hours)

### 2.1 useReducer + Context Pattern

**When to Use useReducer:**
- Complex state logic with multiple sub-values
- Next state depends on previous state
- State transitions follow specific rules
- Want to separate state logic from components

**Basic Pattern:**
```javascript
// 1. Define actions
const ACTIONS = {
  ADD_TODO: 'add_todo',
  TOGGLE_TODO: 'toggle_todo',
  DELETE_TODO: 'delete_todo',
  SET_FILTER: 'set_filter'
};

// 2. Create reducer
function todosReducer(state, action) {
  switch (action.type) {
    case ACTIONS.ADD_TODO:
      return {
        ...state,
        todos: [...state.todos, {
          id: Date.now(),
          text: action.payload,
          completed: false
        }]
      };
    
    case ACTIONS.TOGGLE_TODO:
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed }
            : todo
        )
      };
    
    case ACTIONS.DELETE_TODO:
      return {
        ...state,
        todos: state.todos.filter(todo => todo.id !== action.payload)
      };
    
    case ACTIONS.SET_FILTER:
      return {
        ...state,
        filter: action.payload
      };
    
    default:
      return state;
  }
}

// 3. Use in component
function TodoApp() {
  const [state, dispatch] = useReducer(todosReducer, {
    todos: [],
    filter: 'all'
  });
  
  const addTodo = (text) => {
    dispatch({ type: ACTIONS.ADD_TODO, payload: text });
  };
  
  const toggleTodo = (id) => {
    dispatch({ type: ACTIONS.TOGGLE_TODO, payload: id });
  };
  
  return (
    <div>
      <AddTodoForm onSubmit={addTodo} />
      <TodoList todos={state.todos} onToggle={toggleTodo} />
    </div>
  );
}
```

**Complex Reducer with Middleware:**
```javascript
// Reducer with logging and async actions
function createReducerWithMiddleware(reducer, middleware = []) {
  return function enhancedReducer(state, action) {
    // Run pre-middleware
    middleware.forEach(mw => {
      if (mw.before) mw.before(state, action);
    });
    
    // Run reducer
    const newState = reducer(state, action);
    
    // Run post-middleware
    middleware.forEach(mw => {
      if (mw.after) mw.after(newState, action);
    });
    
    return newState;
  };
}

// Logger middleware
const logger = {
  before: (state, action) => {
    console.group(action.type);
    console.log('Previous State:', state);
    console.log('Action:', action);
  },
  after: (state, action) => {
    console.log('Next State:', state);
    console.groupEnd();
  }
};

// Usage
const enhancedReducer = createReducerWithMiddleware(todosReducer, [logger]);
const [state, dispatch] = useReducer(enhancedReducer, initialState);
```

**Combining Reducer with Context:**
```javascript
// State context
const TodoStateContext = createContext();
const TodoDispatchContext = createContext();

// Provider
function TodoProvider({ children }) {
  const [state, dispatch] = useReducer(todosReducer, {
    todos: [],
    filter: 'all'
  });
  
  return (
    <TodoStateContext.Provider value={state}>
      <TodoDispatchContext.Provider value={dispatch}>
        {children}
      </TodoDispatchContext.Provider>
    </TodoStateContext.Provider>
  );
}

// Custom hooks for consuming
function useTodoState() {
  const context = useContext(TodoStateContext);
  if (context === undefined) {
    throw new Error('useTodoState must be used within TodoProvider');
  }
  return context;
}

function useTodoDispatch() {
  const context = useContext(TodoDispatchContext);
  if (context === undefined) {
    throw new Error('useTodoDispatch must be used within TodoProvider');
  }
  return context;
}

// Action creators
function useTodoActions() {
  const dispatch = useTodoDispatch();
  
  return useMemo(() => ({
    addTodo: (text) => dispatch({ type: ACTIONS.ADD_TODO, payload: text }),
    toggleTodo: (id) => dispatch({ type: ACTIONS.TOGGLE_TODO, payload: id }),
    deleteTodo: (id) => dispatch({ type: ACTIONS.DELETE_TODO, payload: id }),
    setFilter: (filter) => dispatch({ type: ACTIONS.SET_FILTER, payload: filter })
  }), [dispatch]);
}

// Usage in components
function TodoList() {
  const { todos, filter } = useTodoState();
  const { toggleTodo, deleteTodo } = useTodoActions();
  
  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });
  
  return (
    <ul>
      {filteredTodos.map(todo => (
        <li key={todo.id}>
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => toggleTodo(todo.id)}
          />
          {todo.text}
          <button onClick={() => deleteTodo(todo.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

### 2.2 State Colocation

**Problem: State Too High Up**
```javascript
// ❌ State at app level for component-specific needs
function App() {
  const [modalOpen, setModalOpen] = useState(false);
  const [selectedUser, setSelectedUser] = useState(null);
  const [formData, setFormData] = useState({});
  const [errors, setErrors] = useState({});
  
  return (
    <div>
      <UserList onSelectUser={setSelectedUser} />
      <UserModal
        isOpen={modalOpen}
        onClose={() => setModalOpen(false)}
        user={selectedUser}
        formData={formData}
        setFormData={setFormData}
        errors={errors}
        setErrors={setErrors}
      />
    </div>
  );
}
```

**Solution: Colocate State**
```javascript
// ✅ State lives where it's used
function App() {
  return (
    <div>
      <UserList />
    </div>
  );
}

function UserList() {
  const [selectedUser, setSelectedUser] = useState(null);
  const [modalOpen, setModalOpen] = useState(false);
  
  const handleSelectUser = (user) => {
    setSelectedUser(user);
    setModalOpen(true);
  };
  
  return (
    <>
      {/* ... list UI ... */}
      <UserModal
        isOpen={modalOpen}
        onClose={() => setModalOpen(false)}
        user={selectedUser}
      />
    </>
  );
}

function UserModal({ isOpen, onClose, user }) {
  // Form state only exists when modal is open
  const [formData, setFormData] = useState(user);
  const [errors, setErrors] = useState({});
  
  // State automatically resets when modal closes
  return (
    <Modal isOpen={isOpen} onClose={onClose}>
      {/* ... form UI ... */}
    </Modal>
  );
}
```

**Benefits:**
1. Easier to understand (state near usage)
2. Automatic cleanup (state resets when component unmounts)
3. Better performance (fewer re-renders)
4. Easier testing (component is self-contained)

---

### 2.3 Server State vs Client State

**Understanding the Difference:**
```javascript
// Server State (from API)
// - Stored remotely
// - Needs fetching/caching
// - Can be stale
// - Owned by server
const userData = await fetch('/api/user');

// Client State (UI state)
// - Stored locally
// - Synchronous
// - Always fresh
// - Owned by client
const [theme, setTheme] = useState('light');
const [sidebarOpen, setSidebarOpen] = useState(false);
```

**Manual Approach (Avoid This):**
```javascript
// ❌ Treating server state like client state
function UserProfile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetch('/api/user')
      .then(res => res.json())
      .then(setUser)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);
  
  // Problems:
  // - No caching
  // - No background updates
  // - No deduplication
  // - No retry logic
  // - Duplicate code everywhere
}
```

**React Query Pattern (Learn the Concepts):**
```javascript
// ✅ Specialized tools for server state
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function UserProfile() {
  // Automatic caching, refetching, background updates
  const { data: user, isLoading, error } = useQuery({
    queryKey: ['user'],
    queryFn: () => fetch('/api/user').then(res => res.json()),
    staleTime: 5 * 60 * 1000, // Consider fresh for 5 minutes
    cacheTime: 10 * 60 * 1000, // Keep in cache for 10 minutes
  });
  
  const queryClient = useQueryClient();
  
  const updateUser = useMutation({
    mutationFn: (updates) => 
      fetch('/api/user', {
        method: 'PATCH',
        body: JSON.stringify(updates)
      }),
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ['user'] });
    }
  });
  
  if (isLoading) return <Loading />;
  if (error) return <Error error={error} />;
  
  return <div>{user.name}</div>;
}
```

**Key Concepts (Know for Interview):**
- **Caching**: Store fetched data, reuse across components
- **Deduplication**: Multiple components request same data → single fetch
- **Background updates**: Refetch in background when data becomes stale
- **Optimistic updates**: Update UI before server confirms
- **Retry logic**: Auto-retry failed requests
- **Pagination/Infinite scroll**: Built-in patterns

---

### 2.4 Optimistic Updates

**Pattern for Better UX:**
```javascript
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [optimisticTodos, setOptimisticTodos] = useState([]);
  
  const addTodo = async (text) => {
    const tempId = `temp-${Date.now()}`;
    const newTodo = { id: tempId, text, completed: false };
    
    // 1. Update UI immediately (optimistic)
    setOptimisticTodos(prev => [...prev, newTodo]);
    
    try {
      // 2. Send to server
      const created = await fetch('/api/todos', {
        method: 'POST',
        body: JSON.stringify({ text })
      }).then(res => res.json());
      
      // 3. Replace temp with real data
      setOptimisticTodos(prev => 
        prev.filter(t => t.id !== tempId)
      );
      setTodos(prev => [...prev, created]);
      
    } catch (error) {
      // 4. Rollback on error
      setOptimisticTodos(prev => 
        prev.filter(t => t.id !== tempId)
      );
      alert('Failed to add todo');
    }
  };
  
  const displayTodos = [...todos, ...optimisticTodos];
  
  return (
    <ul>
      {displayTodos.map(todo => (
        <li key={todo.id} className={todo.id.startsWith('temp') ? 'pending' : ''}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

---

## Practice Problems for Day 2

### Problem 1: Build useToggle Hook
```javascript
// Create a reusable toggle hook
function useToggle(initialValue = false) {
  // Your implementation here
  // Should return: [value, toggle, setTrue, setFalse]
}

// Usage
function Modal() {
  const [isOpen, toggle, open, close] = useToggle(false);
  
  return (
    <>
      <button onClick={open}>Open Modal</button>
      {isOpen && (
        <div>
          Modal Content
          <button onClick={close}>Close</button>
        </div>
      )}
    </>
  );
}
```

### Problem 2: Build useFetch Hook with Caching
```javascript
// Create a fetch hook that caches results
function useFetch(url, options) {
  // Should:
  // 1. Cache responses by URL
  // 2. Return cached data immediately if available
  // 3. Refetch in background if stale (> 5 minutes)
  // 4. Handle loading and error states
  // 5. Cancel requests on unmount
}
```

### Problem 3: Refactor to useReducer
```javascript
// Refactor this complex state to useReducer
function ShoppingCart() {
  const [items, setItems] = useState([]);
  const [quantities, setQuantities] = useState({});
  const [discounts, setDiscounts] = useState({});
  const [coupon, setCoupon] = useState(null);
  const [shipping, setShipping] = useState('standard');
  
  const addItem = (item) => {
    setItems([...items, item]);
    setQuantities({ ...quantities, [item.id]: 1 });
  };
  
  const updateQuantity = (itemId, quantity) => {
    setQuantities({ ...quantities, [itemId]: quantity });
  };
  
  const applyDiscount = (itemId, discount) => {
    setDiscounts({ ...discounts, [itemId]: discount });
  };
  
  // ... more logic
}

// Convert to useReducer with action creators
```

---

## Key Takeaways for Day 2

✅ **Custom Hooks**: Extract reusable stateful logic
✅ **Hook Composition**: Combine multiple hooks for complex logic
✅ **useReducer**: Better for complex state with many transitions
✅ **Context Pattern**: Split state/dispatch, use with reducers
✅ **State Colocation**: Keep state close to where it's used
✅ **Server vs Client State**: Different strategies for different data
✅ **Optimistic Updates**: Update UI before server confirms
✅ **Hook Dependencies**: Critical for correctness, use exhaustive-deps lint rule
✅ **Ref Pattern**: Escape hatch for mutable values that don't trigger renders
✅ **Cleanup Functions**: Always clean up side effects

Tomorrow: Real-World Challenges & Interview Practice!
