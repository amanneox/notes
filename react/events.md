# React Events & Fundamentals

## Synthetic Events

React wraps native browser events in SyntheticEvent objects for cross-browser consistency.

```javascript
function Form() {
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    console.log(e.type);           // "click"
    console.log(e.target);         // The DOM element that triggered event
    console.log(e.currentTarget);  // The DOM element handler is attached to
    console.log(e.nativeEvent);    // The underlying native browser event
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    console.log(e.target.value);   // Input value
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();  // Prevent page reload
  };

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} />
      <button onClick={handleClick}>Submit</button>
    </form>
  );
}
```

### Common Event Types

```javascript
// Mouse events
onClick, onDoubleClick, onMouseEnter, onMouseLeave, onMouseMove, onContextMenu

// Keyboard events
onKeyDown, onKeyUp, onKeyPress (deprecated)

// Form events
onChange, onSubmit, onFocus, onBlur, onInput

// Touch events
onTouchStart, onTouchMove, onTouchEnd

// Clipboard events
onCopy, onCut, onPaste

// Drag events
onDrag, onDragStart, onDragEnd, onDrop, onDragOver
```

---

## Event Delegation

React doesn't attach event listeners to individual DOM nodes. It uses a single listener at the root.

```javascript
// You write:
<ul>
  {items.map(item => (
    <li key={item.id} onClick={() => handleClick(item.id)}>
      {item.name}
    </li>
  ))}
</ul>

// React does NOT create 1000 listeners for 1000 items
// It attaches ONE listener at the root and uses event bubbling

// This is why React events are efficient even with many elements
```

**React 17+ change**: Events are attached to the root DOM container, not `document`. This allows multiple React roots on the same page without event conflicts.

```javascript
// React 16: events attached to document
// React 17+: events attached to root container

const root = document.getElementById('root');
// All React events are delegated to this root element
```

---

## Event Propagation

```javascript
function Parent() {
  return (
    <div onClick={() => console.log('Parent clicked')}>
      <button onClick={(e) => {
        console.log('Button clicked');
        // e.stopPropagation(); // Uncomment to prevent parent handler
      }}>
        Click me
      </button>
    </div>
  );
}

// Output when clicking button:
// "Button clicked"
// "Parent clicked"   ← Event bubbles up

// With stopPropagation:
// "Button clicked"   ← Only this
```

### Capture Phase

```javascript
function Component() {
  return (
    <div onClickCapture={() => console.log('1: Parent capture')}>
      <button
        onClickCapture={() => console.log('2: Button capture')}
        onClick={() => console.log('3: Button bubble')}
      >
        Click
      </button>
    </div>
  );
}

// Order: 1 → 2 → 3
// Capture goes top-down, bubble goes bottom-up
```

---

## Passing Arguments to Event Handlers

```javascript
// ❌ Creates a new function every render
<button onClick={() => handleDelete(item.id)}>Delete</button>

// This is usually fine, but if the list is large and items are memoized:

// ✅ Option 1: Use data attributes
function TodoItem({ id, text }) {
  return (
    <button data-id={id} onClick={handleClick}>
      Delete {text}
    </button>
  );
}

function TodoList({ items }) {
  const handleClick = (e) => {
    const id = e.currentTarget.dataset.id;
    deleteTodo(id);
  };

  return items.map(item => (
    <TodoItem key={item.id} {...item} />
  ));
}

// ✅ Option 2: Move handler into child (most common)
const TodoItem = memo(function TodoItem({ id, text, onDelete }) {
  const handleClick = () => onDelete(id);
  return <button onClick={handleClick}>Delete {text}</button>;
});

function TodoList({ items }) {
  const handleDelete = useCallback((id) => {
    setItems(prev => prev.filter(item => item.id !== id));
  }, []);

  return items.map(item => (
    <TodoItem key={item.id} id={item.id} text={item.text} onDelete={handleDelete} />
  ));
}
```

---

## React.Fragment

Lets you group elements without adding extra DOM nodes.

```javascript
// ❌ Unnecessary div wrapper
function Columns() {
  return (
    <div>  {/* This div breaks <table> layout! */}
      <td>Hello</td>
      <td>World</td>
    </div>
  );
}

// ✅ Fragment - no extra DOM node
function Columns() {
  return (
    <>
      <td>Hello</td>
      <td>World</td>
    </>
  );
}

// Fragment with key (can't use shorthand <>)
function Glossary({ items }) {
  return (
    <dl>
      {items.map(item => (
        <React.Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </React.Fragment>
      ))}
    </dl>
  );
}
```

---

## Component Lifecycle (Class → Hooks Mapping)

For interview questions about lifecycle methods:

```
Class Component              →  Hooks Equivalent
─────────────────────────────────────────────────
constructor                  →  useState (initial state)
componentDidMount            →  useEffect(() => {}, [])
componentDidUpdate           →  useEffect(() => {}, [deps])
componentWillUnmount         →  useEffect(() => { return cleanup }, [])
shouldComponentUpdate        →  React.memo
getDerivedStateFromProps     →  Update state during render
getDerivedStateFromError     →  No hook equivalent (use class)
componentDidCatch            →  No hook equivalent (use class)
```

```javascript
// Class component lifecycle
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  componentDidMount() {
    document.title = `Count: ${this.state.count}`;
  }

  componentDidUpdate(prevProps, prevState) {
    if (prevState.count !== this.state.count) {
      document.title = `Count: ${this.state.count}`;
    }
  }

  componentWillUnmount() {
    document.title = 'React App';
  }

  render() {
    return <button onClick={() => this.setState({ count: this.state.count + 1 })}>
      {this.state.count}
    </button>;
  }
}

// Equivalent functional component
function MyComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
    return () => { document.title = 'React App'; };
  }, [count]);

  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

---

## Prop Drilling & Solutions

When props are passed through many layers of components that don't use them.

```javascript
// ❌ Prop drilling
function App() {
  const [user, setUser] = useState(null);
  return <Layout user={user} />;
}
function Layout({ user }) {
  return <Sidebar user={user} />;      // Layout doesn't use user
}
function Sidebar({ user }) {
  return <UserInfo user={user} />;     // Sidebar doesn't use user
}
function UserInfo({ user }) {
  return <p>{user.name}</p>;           // Only this component needs it
}
```

### Solutions

```javascript
// 1. Context API
const UserContext = createContext();
function App() {
  const [user, setUser] = useState(null);
  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}
function UserInfo() {
  const user = useContext(UserContext);
  return <p>{user.name}</p>;
}

// 2. Component composition (passing components as props)
function App() {
  const [user, setUser] = useState(null);
  return (
    <Layout sidebar={<Sidebar userInfo={<UserInfo user={user} />} />} />
  );
}
function Layout({ sidebar }) {
  return <div>{sidebar}</div>;  // Doesn't know about user
}

// 3. Children pattern
function App() {
  const [user, setUser] = useState(null);
  return (
    <Layout>
      <Sidebar>
        <UserInfo user={user} />
      </Sidebar>
    </Layout>
  );
}

// 4. State management library (Zustand, Redux, Jotai)
// When many components across the tree need the same data
```

---

## Interview Questions

**Q: What are synthetic events?**
React's cross-browser wrapper around native DOM events. They have the same interface but work consistently across browsers. React pools and reuses event objects for performance.

**Q: How does React handle event delegation?**
React attaches a single event listener at the root container (React 17+) instead of on each element. Events bubble up to the root where React dispatches them to the correct handler.

**Q: What is prop drilling and how do you fix it?**
Passing props through intermediate components that don't use them. Fix with Context API, component composition (children/render props), or state management libraries.

**Q: Class lifecycle → hooks mapping?**
componentDidMount = `useEffect(() => {}, [])`, componentDidUpdate = `useEffect(() => {}, [deps])`, componentWillUnmount = cleanup function in useEffect. Error boundaries still need classes.

---

## Key Takeaways

- Synthetic events provide cross-browser consistency
- React uses event delegation at the root (not per element)
- Use `e.stopPropagation()` carefully, understand bubbling vs capture
- Fragments avoid unnecessary DOM nodes
- Know the class lifecycle → hooks mapping
- Solve prop drilling with context, composition, or state libraries
- `onClickCapture` for capture phase, `onClick` for bubble phase
