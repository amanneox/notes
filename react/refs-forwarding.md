# Refs, forwardRef & useImperativeHandle

## useRef Basics

```javascript
// Two main use cases for useRef:

// 1. Accessing DOM elements
function TextInput() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus Input</button>
    </>
  );
}

// 2. Storing mutable values that don't trigger re-renders
function Timer() {
  const intervalRef = useRef(null);
  const [count, setCount] = useState(0);

  const start = () => {
    intervalRef.current = setInterval(() => {
      setCount(c => c + 1);
    }, 1000);
  };

  const stop = () => {
    clearInterval(intervalRef.current);
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

**Key rule**: Changing `ref.current` does NOT trigger a re-render. That's the whole point.

---

## forwardRef - Passing Refs to Child Components

**The problem:**
```javascript
// ❌ This doesn't work - ref is not a regular prop
function CustomInput({ ref, placeholder }) {
  return <input ref={ref} placeholder={placeholder} />;
}

function Parent() {
  const inputRef = useRef();
  return <CustomInput ref={inputRef} placeholder="Type..." />;
  // ref doesn't get passed through!
}
```

**The solution: forwardRef**
```javascript
// ✅ forwardRef passes ref as second argument
const CustomInput = forwardRef(function CustomInput({ placeholder }, ref) {
  return <input ref={ref} placeholder={placeholder} />;
});

function Parent() {
  const inputRef = useRef();

  const focus = () => inputRef.current.focus();

  return (
    <>
      <CustomInput ref={inputRef} placeholder="Type..." />
      <button onClick={focus}>Focus</button>
    </>
  );
}
```

> **Note**: React 19 passes ref as a regular prop, so forwardRef may become unnecessary. But know it for interviews since most codebases still use it.

### Real-World: Reusable Input Component

```javascript
const Input = forwardRef(function Input({ label, error, ...props }, ref) {
  return (
    <div className="form-group">
      {label && <label>{label}</label>}
      <input ref={ref} className={error ? 'error' : ''} {...props} />
      {error && <span className="error-msg">{error}</span>}
    </div>
  );
});

// Parent can now focus, select text, etc.
function LoginForm() {
  const emailRef = useRef();

  useEffect(() => {
    emailRef.current.focus(); // Auto-focus on mount
  }, []);

  return (
    <form>
      <Input ref={emailRef} label="Email" type="email" />
      <Input label="Password" type="password" />
    </form>
  );
}
```

---

## useImperativeHandle - Controlling What Ref Exposes

Instead of exposing the entire DOM node, expose only specific methods.

```javascript
const FancyInput = forwardRef(function FancyInput({ label }, ref) {
  const inputRef = useRef();

  // Only expose these methods to parent
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => { inputRef.current.value = ''; },
    getValue: () => inputRef.current.value,
    shake: () => {
      inputRef.current.classList.add('shake');
      setTimeout(() => inputRef.current.classList.remove('shake'), 500);
    }
  }), []); // Dependencies array - recreate handle when these change

  return <input ref={inputRef} />;
});

// Parent
function Form() {
  const inputRef = useRef();

  const handleSubmit = () => {
    const value = inputRef.current.getValue();
    if (!value) {
      inputRef.current.shake(); // Custom method!
      inputRef.current.focus();
      return;
    }
    // submit...
    inputRef.current.clear();
  };

  return (
    <>
      <FancyInput ref={inputRef} label="Name" />
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

### Real-World: Modal with Imperative API

```javascript
const Modal = forwardRef(function Modal({ children, title }, ref) {
  const [isOpen, setIsOpen] = useState(false);
  const [data, setData] = useState(null);

  useImperativeHandle(ref, () => ({
    open: (initialData) => {
      setData(initialData);
      setIsOpen(true);
    },
    close: () => {
      setIsOpen(false);
      setData(null);
    },
    isOpen: () => isOpen
  }), [isOpen]);

  if (!isOpen) return null;

  return (
    <div className="modal-overlay">
      <div className="modal">
        <h2>{title}</h2>
        {children(data)}
        <button onClick={() => setIsOpen(false)}>Close</button>
      </div>
    </div>
  );
});

// Usage
function App() {
  const modalRef = useRef();

  const handleEdit = (user) => {
    modalRef.current.open(user); // Imperative API!
  };

  return (
    <>
      <button onClick={() => handleEdit({ name: 'John' })}>Edit User</button>
      <Modal ref={modalRef} title="Edit User">
        {(data) => data && <p>Editing: {data.name}</p>}
      </Modal>
    </>
  );
}
```

---

## Callback Refs

For dynamic ref assignment or when you need to run code when a ref attaches/detaches.

```javascript
function MeasuredComponent() {
  const [height, setHeight] = useState(0);

  // Called when element mounts/unmounts
  const measuredRef = useCallback((node) => {
    if (node !== null) {
      setHeight(node.getBoundingClientRect().height);
    }
  }, []);

  return (
    <div>
      <div ref={measuredRef}>Content with dynamic height</div>
      <p>Height: {height}px</p>
    </div>
  );
}
```

### Merging Multiple Refs

```javascript
function useMergedRefs(...refs) {
  return useCallback((node) => {
    refs.forEach(ref => {
      if (typeof ref === 'function') {
        ref(node);
      } else if (ref != null) {
        ref.current = node;
      }
    });
  }, refs);
}

// Usage - component needs both internal ref and forwarded ref
const Input = forwardRef(function Input(props, forwardedRef) {
  const internalRef = useRef();
  const mergedRef = useMergedRefs(internalRef, forwardedRef);

  useEffect(() => {
    // Can use internalRef for internal logic
    console.log(internalRef.current.offsetWidth);
  }, []);

  return <input ref={mergedRef} {...props} />;
});
```

---

## Interview Questions

**Q: What's the difference between useRef and useState?**
- `useState` triggers re-render on update, `useRef` does not
- `useRef.current` is mutable, state should be treated as immutable
- Use `useRef` for DOM access and values that don't affect rendering

**Q: When would you use useImperativeHandle?**
- Building component libraries where you want a clean API
- Hiding internal DOM structure from parent components
- Providing custom methods (like `scrollToTop`, `reset`, `validate`)

**Q: Why not just pass a ref prop directly?**
- `ref` is a reserved prop in React (like `key`), it doesn't get passed through
- `forwardRef` explicitly opts into ref forwarding
- React 19 changes this, making ref a regular prop

---

## Key Takeaways

- `useRef` - DOM access + mutable values without re-renders
- `forwardRef` - pass refs through custom components
- `useImperativeHandle` - control what the parent can do via ref
- Callback refs - run code when ref attaches/detaches
- Prefer declarative patterns over imperative refs when possible
