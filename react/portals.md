# React Portals

## What Are Portals?

Portals render children into a DOM node that exists outside the parent component's DOM hierarchy, while preserving React's event bubbling and context.

```javascript
import { createPortal } from 'react-dom';

function Modal({ children, isOpen }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay">
      <div className="modal-content">
        {children}
      </div>
    </div>,
    document.getElementById('modal-root')  // Renders here in DOM
  );
}

// In index.html:
// <div id="root"></div>
// <div id="modal-root"></div>
```

**Key insight**: Even though the modal renders in `#modal-root` in the DOM, it still behaves as a child of its React parent for:
- Event bubbling
- Context
- State management

---

## Why Portals?

### Problem: CSS Overflow/Z-Index Issues

```javascript
// ❌ Modal gets clipped by parent's overflow: hidden
function Card() {
  const [showTooltip, setShowTooltip] = useState(false);

  return (
    <div style={{ overflow: 'hidden', position: 'relative' }}>
      <button onMouseEnter={() => setShowTooltip(true)}>
        Hover me
      </button>
      {showTooltip && (
        <div className="tooltip">
          This tooltip gets clipped by overflow: hidden!
        </div>
      )}
    </div>
  );
}

// ✅ Portal escapes the overflow context
function Card() {
  const [showTooltip, setShowTooltip] = useState(false);

  return (
    <div style={{ overflow: 'hidden' }}>
      <button onMouseEnter={() => setShowTooltip(true)}>
        Hover me
      </button>
      {showTooltip && createPortal(
        <div className="tooltip">
          This tooltip renders above everything!
        </div>,
        document.body
      )}
    </div>
  );
}
```

---

## Common Use Cases

### 1. Modal Dialog

```javascript
function Modal({ isOpen, onClose, title, children }) {
  useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = 'hidden'; // Prevent background scroll
    }
    return () => {
      document.body.style.overflow = '';
    };
  }, [isOpen]);

  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div
        className="modal-content"
        onClick={(e) => e.stopPropagation()} // Prevent close on content click
        role="dialog"
        aria-modal="true"
        aria-label={title}
      >
        <h2>{title}</h2>
        {children}
        <button onClick={onClose}>Close</button>
      </div>
    </div>,
    document.getElementById('modal-root')
  );
}

// Usage
function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen(true)}>Open Modal</button>
      <Modal isOpen={isOpen} onClose={() => setIsOpen(false)} title="My Modal">
        <p>Modal content here</p>
      </Modal>
    </div>
  );
}
```

### 2. Tooltip

```javascript
function Tooltip({ children, text, targetRef }) {
  const [position, setPosition] = useState({ top: 0, left: 0 });
  const [visible, setVisible] = useState(false);

  const show = () => {
    const rect = targetRef.current.getBoundingClientRect();
    setPosition({
      top: rect.top - 30 + window.scrollY,
      left: rect.left + rect.width / 2 + window.scrollX
    });
    setVisible(true);
  };

  return (
    <>
      <span
        ref={targetRef}
        onMouseEnter={show}
        onMouseLeave={() => setVisible(false)}
      >
        {children}
      </span>
      {visible && createPortal(
        <div
          className="tooltip"
          style={{ position: 'absolute', top: position.top, left: position.left }}
        >
          {text}
        </div>,
        document.body
      )}
    </>
  );
}
```

### 3. Toast Notifications

```javascript
const ToastContext = createContext();

function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([]);

  const addToast = useCallback((message, type = 'info') => {
    const id = Date.now();
    setToasts(prev => [...prev, { id, message, type }]);
    setTimeout(() => {
      setToasts(prev => prev.filter(t => t.id !== id));
    }, 3000);
  }, []);

  return (
    <ToastContext.Provider value={addToast}>
      {children}
      {createPortal(
        <div className="toast-container">
          {toasts.map(toast => (
            <div key={toast.id} className={`toast toast-${toast.type}`}>
              {toast.message}
            </div>
          ))}
        </div>,
        document.body
      )}
    </ToastContext.Provider>
  );
}

// Usage anywhere in the app
function SaveButton() {
  const addToast = useContext(ToastContext);

  const handleSave = async () => {
    try {
      await save();
      addToast('Saved successfully!', 'success');
    } catch {
      addToast('Failed to save', 'error');
    }
  };

  return <button onClick={handleSave}>Save</button>;
}
```

---

## Event Bubbling Through Portals

Events bubble through the React tree, NOT the DOM tree.

```javascript
function Parent() {
  // This WILL catch clicks from the portal!
  const handleClick = () => {
    console.log('Parent caught click from portal');
  };

  return (
    <div onClick={handleClick}>
      <p>Parent content</p>
      {createPortal(
        <button>Click me (I'm in a portal)</button>,
        document.getElementById('portal-root')
      )}
    </div>
  );
}

// Even though the button is in #portal-root in the DOM,
// the click event bubbles up through the React component tree
// and is caught by Parent's onClick
```

---

## Interview Questions

**Q: What problem do portals solve?**
- CSS stacking context issues (z-index, overflow: hidden)
- Rendering UI that visually "breaks out" of its container (modals, tooltips, dropdowns)

**Q: Do portals break event bubbling?**
- No. Events bubble through the React tree, not the DOM tree. A portal child's events still bubble up to React ancestors.

**Q: What's the difference between a portal and just appending to document.body?**
- Portals maintain the React component tree (context, events, state)
- Manual DOM manipulation doesn't integrate with React's lifecycle

---

## Key Takeaways

- `createPortal(child, domNode)` renders outside parent DOM but inside React tree
- Events bubble through React tree, not DOM tree
- Use for modals, tooltips, toasts, dropdowns
- Solves overflow/z-index issues
- Context and state work normally through portals
