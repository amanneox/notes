# React Accessibility (a11y)

## Why It Matters in Interviews

Top companies (Google, Meta, Amazon, Microsoft) actively test for accessibility knowledge. It signals senior-level thinking about users and code quality.

---

## Semantic HTML in React

Use the correct HTML elements instead of styling divs.

```javascript
// ❌ Div soup
<div onClick={handleClick}>Click me</div>
<div className="heading">Title</div>
<div className="list">
  <div>Item 1</div>
  <div>Item 2</div>
</div>

// ✅ Semantic elements
<button onClick={handleClick}>Click me</button>
<h2>Title</h2>
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

**Why?**
- Screen readers announce elements by their role
- `<button>` is keyboard focusable and activatable by Enter/Space
- `<div>` with onClick has none of these behaviors by default

---

## ARIA Attributes

Use ARIA when semantic HTML isn't enough.

```javascript
// Roles - tell screen readers what an element is
<div role="alert">Error: Invalid email</div>
<div role="dialog" aria-modal="true">Modal content</div>
<nav role="navigation" aria-label="Main navigation">...</nav>

// States
<button aria-expanded={isOpen}>Menu</button>
<input aria-invalid={hasError} aria-describedby="error-msg" />
<div aria-busy={isLoading}>Content</div>
<li aria-selected={isSelected}>Option</li>

// Properties
<input aria-label="Search" />           {/* When no visible label */}
<input aria-labelledby="label-id" />    {/* References another element */}
<input aria-describedby="hint-id" />    {/* Additional description */}
<div aria-live="polite">                {/* Announces changes */}
  {notifications.length} new messages
</div>
```

### ARIA Live Regions

Announce dynamic content changes to screen readers.

```javascript
function Notifications() {
  const [messages, setMessages] = useState([]);

  return (
    <div>
      {/* polite: waits until screen reader finishes current speech */}
      {/* assertive: interrupts immediately */}
      <div aria-live="polite" aria-atomic="true">
        {messages.length > 0 && `${messages.length} new notifications`}
      </div>
    </div>
  );
}

// Form validation feedback
function Form() {
  const [error, setError] = useState('');

  return (
    <form>
      <input aria-invalid={!!error} aria-describedby="email-error" />
      <div id="email-error" role="alert">
        {error}  {/* Screen reader announces when error appears */}
      </div>
    </form>
  );
}
```

---

## Keyboard Navigation

All interactive elements must be usable with keyboard only.

```javascript
// Focus management in modals
function Modal({ isOpen, onClose, children }) {
  const modalRef = useRef();
  const previousFocusRef = useRef();

  useEffect(() => {
    if (isOpen) {
      // Save current focus
      previousFocusRef.current = document.activeElement;
      // Move focus into modal
      modalRef.current?.focus();
    }

    return () => {
      // Restore focus when modal closes
      previousFocusRef.current?.focus();
    };
  }, [isOpen]);

  // Trap focus inside modal
  const handleKeyDown = (e) => {
    if (e.key === 'Escape') {
      onClose();
      return;
    }

    if (e.key === 'Tab') {
      const focusable = modalRef.current.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      const first = focusable[0];
      const last = focusable[focusable.length - 1];

      if (e.shiftKey && document.activeElement === first) {
        e.preventDefault();
        last.focus();
      } else if (!e.shiftKey && document.activeElement === last) {
        e.preventDefault();
        first.focus();
      }
    }
  };

  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div
        ref={modalRef}
        role="dialog"
        aria-modal="true"
        aria-label="Modal"
        tabIndex={-1}
        onKeyDown={handleKeyDown}
        onClick={(e) => e.stopPropagation()}
      >
        {children}
        <button onClick={onClose}>Close</button>
      </div>
    </div>,
    document.body
  );
}
```

### Skip Navigation Link

```javascript
function App() {
  return (
    <>
      {/* First focusable element - visible only on focus */}
      <a href="#main-content" className="skip-link">
        Skip to main content
      </a>
      <Header />
      <Nav />
      <main id="main-content" tabIndex={-1}>
        <Content />
      </main>
    </>
  );
}

// CSS
// .skip-link {
//   position: absolute;
//   left: -9999px;
// }
// .skip-link:focus {
//   left: 0;
//   z-index: 100;
// }
```

---

## Accessible Components

### Accessible Form

```javascript
function SignupForm() {
  const [errors, setErrors] = useState({});

  return (
    <form aria-label="Sign up form" onSubmit={handleSubmit}>
      {/* Visible label linked to input */}
      <div>
        <label htmlFor="email">Email *</label>
        <input
          id="email"
          type="email"
          required
          aria-required="true"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : undefined}
        />
        {errors.email && (
          <span id="email-error" role="alert">{errors.email}</span>
        )}
      </div>

      {/* Fieldset for grouped inputs */}
      <fieldset>
        <legend>Notification preferences</legend>
        <label>
          <input type="checkbox" name="email-notif" />
          Email notifications
        </label>
        <label>
          <input type="checkbox" name="sms-notif" />
          SMS notifications
        </label>
      </fieldset>

      <button type="submit">Create Account</button>
    </form>
  );
}
```

### Accessible Tabs

```javascript
function Tabs({ tabs }) {
  const [activeIndex, setActiveIndex] = useState(0);

  const handleKeyDown = (e, index) => {
    let newIndex;
    switch (e.key) {
      case 'ArrowRight':
        newIndex = (index + 1) % tabs.length;
        break;
      case 'ArrowLeft':
        newIndex = (index - 1 + tabs.length) % tabs.length;
        break;
      case 'Home':
        newIndex = 0;
        break;
      case 'End':
        newIndex = tabs.length - 1;
        break;
      default:
        return;
    }
    e.preventDefault();
    setActiveIndex(newIndex);
  };

  return (
    <div>
      <div role="tablist" aria-label="Content tabs">
        {tabs.map((tab, index) => (
          <button
            key={tab.id}
            role="tab"
            id={`tab-${tab.id}`}
            aria-selected={index === activeIndex}
            aria-controls={`panel-${tab.id}`}
            tabIndex={index === activeIndex ? 0 : -1}
            onClick={() => setActiveIndex(index)}
            onKeyDown={(e) => handleKeyDown(e, index)}
          >
            {tab.label}
          </button>
        ))}
      </div>

      {tabs.map((tab, index) => (
        <div
          key={tab.id}
          role="tabpanel"
          id={`panel-${tab.id}`}
          aria-labelledby={`tab-${tab.id}`}
          hidden={index !== activeIndex}
        >
          {tab.content}
        </div>
      ))}
    </div>
  );
}
```

### Accessible Image/Icon Button

```javascript
// Icon-only buttons need labels
function IconButton({ icon, label, onClick }) {
  return (
    <button onClick={onClick} aria-label={label}>
      {icon} {/* SVG or icon font */}
    </button>
  );
}

<IconButton icon={<TrashIcon />} label="Delete item" onClick={handleDelete} />

// Decorative images
<img src="decoration.png" alt="" role="presentation" />

// Meaningful images
<img src="chart.png" alt="Sales chart showing 40% growth in Q4 2024" />
```

---

## Testing Accessibility

```javascript
// Using jest-axe for automated checks
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

test('form has no accessibility violations', async () => {
  const { container } = render(<LoginForm />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});

// Testing with screen readers in mind
test('error is announced to screen readers', async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  await user.click(screen.getByRole('button', { name: /submit/i }));

  // role="alert" gets announced automatically
  expect(screen.getByRole('alert')).toHaveTextContent('Email is required');
});

// Testing keyboard navigation
test('tabs are navigable with arrow keys', async () => {
  const user = userEvent.setup();
  render(<Tabs tabs={mockTabs} />);

  const firstTab = screen.getByRole('tab', { name: 'Tab 1' });
  firstTab.focus();

  await user.keyboard('{ArrowRight}');
  expect(screen.getByRole('tab', { name: 'Tab 2' })).toHaveFocus();
});
```

---

## Quick Reference: Common ARIA Patterns

| Component | Key ARIA | Keyboard |
|-----------|----------|----------|
| **Button** | `<button>` (built-in) | Enter, Space |
| **Modal** | `role="dialog"`, `aria-modal` | Escape to close, focus trap |
| **Tabs** | `role="tablist/tab/tabpanel"` | Arrow keys, Home/End |
| **Menu** | `role="menu/menuitem"` | Arrow keys, Escape |
| **Alert** | `role="alert"` or `aria-live` | Auto-announced |
| **Toggle** | `aria-pressed` or `aria-checked` | Space |
| **Tooltip** | `role="tooltip"`, `aria-describedby` | Shows on focus |
| **Accordion** | `aria-expanded`, `aria-controls` | Enter/Space |

---

## Key Takeaways

- Use semantic HTML first, ARIA second
- All interactive elements must be keyboard accessible
- Manage focus in modals (trap focus, restore on close)
- Use `aria-live` for dynamic content announcements
- Link labels to inputs with `htmlFor`/`id`
- Test with jest-axe and keyboard-only navigation
- `role="alert"` auto-announces to screen readers
- Never use `div` with `onClick` without `role="button"`, `tabIndex`, and keyboard handlers
