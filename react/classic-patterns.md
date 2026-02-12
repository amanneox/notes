# Classic React Patterns: HOC, Render Props, Compound Components

## Higher-Order Components (HOCs)

A function that takes a component and returns a new enhanced component.

```javascript
// HOC pattern: function that wraps a component
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { user, loading } = useAuth();

    if (loading) return <Spinner />;
    if (!user) return <Navigate to="/login" />;

    return <WrappedComponent {...props} user={user} />;
  };
}

// Usage
function Dashboard({ user }) {
  return <h1>Welcome, {user.name}</h1>;
}

const ProtectedDashboard = withAuth(Dashboard);
// <ProtectedDashboard /> automatically handles auth
```

### Common HOC Examples

```javascript
// withLoading HOC
function withLoading(WrappedComponent) {
  return function WithLoadingComponent({ isLoading, ...props }) {
    if (isLoading) return <Spinner />;
    return <WrappedComponent {...props} />;
  };
}

// withTheme HOC
function withTheme(WrappedComponent) {
  return function WithThemeComponent(props) {
    const theme = useContext(ThemeContext);
    return <WrappedComponent {...props} theme={theme} />;
  };
}

// Composing HOCs
const EnhancedComponent = withAuth(withTheme(withLoading(MyComponent)));
// Reads right-to-left: MyComponent → withLoading → withTheme → withAuth
```

### HOC Pitfalls

```javascript
// ❌ Pitfall 1: Lost static methods
function withLogging(WrappedComponent) {
  function Enhanced(props) {
    useEffect(() => { console.log('Rendered:', WrappedComponent.name); }, []);
    return <WrappedComponent {...props} />;
  }
  // Static methods from WrappedComponent are lost!
  // Fix: use hoist-non-react-statics library
  return Enhanced;
}

// ❌ Pitfall 2: Ref forwarding needed
function withTooltip(WrappedComponent) {
  // Must use forwardRef to pass refs through
  return forwardRef(function WithTooltip(props, ref) {
    return <WrappedComponent {...props} ref={ref} />;
  });
}

// ❌ Pitfall 3: Don't create HOCs inside render
function App() {
  // This creates a NEW component type every render!
  const Enhanced = withAuth(Dashboard); // ❌
  return <Enhanced />;
}
// ✅ Create outside the component
const Enhanced = withAuth(Dashboard);
function App() {
  return <Enhanced />;
}
```

---

## Render Props

A component that takes a function as a prop (or children) and calls it to determine what to render.

```javascript
// Render prop pattern
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };
    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, []);

  return render(position);
}

// Usage
function App() {
  return (
    <MouseTracker
      render={({ x, y }) => (
        <div>Mouse is at ({x}, {y})</div>
      )}
    />
  );
}

// Children as render prop (more common)
function MouseTracker({ children }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  // ... same logic
  return children(position);
}

<MouseTracker>
  {({ x, y }) => <div>Mouse is at ({x}, {y})</div>}
</MouseTracker>
```

### Real-World: Toggle Render Prop

```javascript
function Toggle({ children }) {
  const [on, setOn] = useState(false);
  const toggle = () => setOn(prev => !prev);

  return children({ on, toggle });
}

// Consumer decides the UI
<Toggle>
  {({ on, toggle }) => (
    <div>
      <button onClick={toggle}>{on ? 'ON' : 'OFF'}</button>
      {on && <div>Content is visible!</div>}
    </div>
  )}
</Toggle>
```

---

## HOC vs Render Props vs Hooks

```javascript
// Same functionality, three patterns:

// 1. HOC
const withWindowSize = (Component) => (props) => {
  const size = useWindowSizeInternal();
  return <Component {...props} windowSize={size} />;
};
const Enhanced = withWindowSize(MyComponent);

// 2. Render Prop
function WindowSize({ children }) {
  const size = useWindowSizeInternal();
  return children(size);
}
<WindowSize>
  {(size) => <div>Width: {size.width}</div>}
</WindowSize>

// 3. Custom Hook (modern, preferred)
function MyComponent() {
  const size = useWindowSize();
  return <div>Width: {size.width}</div>;
}
```

**When to use which:**
- **Hooks** (default choice) - cleanest, most composable
- **Render Props** - when you need to dynamically decide what to render based on shared state
- **HOCs** - when wrapping with cross-cutting concerns (auth, logging) across many components, or in class component codebases

---

## Compound Components Pattern

Components that work together to form a complete UI, sharing implicit state.

```javascript
// Basic compound component
const Toggle = createContext();

function ToggleRoot({ children }) {
  const [on, setOn] = useState(false);
  const toggle = () => setOn(prev => !prev);

  return (
    <Toggle.Provider value={{ on, toggle }}>
      {children}
    </Toggle.Provider>
  );
}

function ToggleOn({ children }) {
  const { on } = useContext(Toggle);
  return on ? children : null;
}

function ToggleOff({ children }) {
  const { on } = useContext(Toggle);
  return on ? null : children;
}

function ToggleButton() {
  const { on, toggle } = useContext(Toggle);
  return <button onClick={toggle}>{on ? 'ON' : 'OFF'}</button>;
}

// Attach sub-components
ToggleRoot.On = ToggleOn;
ToggleRoot.Off = ToggleOff;
ToggleRoot.Button = ToggleButton;

// Usage - consumer controls layout, component controls logic
function App() {
  return (
    <ToggleRoot>
      <ToggleRoot.On>Content is visible!</ToggleRoot.On>
      <ToggleRoot.Off>Content is hidden</ToggleRoot.Off>
      <ToggleRoot.Button />
    </ToggleRoot>
  );
}
```

### Real-World: Accordion

```javascript
const AccordionContext = createContext();
const ItemContext = createContext();

function Accordion({ children, allowMultiple = false }) {
  const [openItems, setOpenItems] = useState(new Set());

  const toggleItem = (id) => {
    setOpenItems(prev => {
      const next = new Set(prev);
      if (next.has(id)) {
        next.delete(id);
      } else {
        if (!allowMultiple) next.clear();
        next.add(id);
      }
      return next;
    });
  };

  return (
    <AccordionContext.Provider value={{ openItems, toggleItem }}>
      <div className="accordion">{children}</div>
    </AccordionContext.Provider>
  );
}

function AccordionItem({ children, id }) {
  const { openItems } = useContext(AccordionContext);
  const isOpen = openItems.has(id);

  return (
    <ItemContext.Provider value={{ id, isOpen }}>
      <div className="accordion-item">{children}</div>
    </ItemContext.Provider>
  );
}

function AccordionHeader({ children }) {
  const { id } = useContext(ItemContext);
  const { toggleItem } = useContext(AccordionContext);

  return (
    <button className="accordion-header" onClick={() => toggleItem(id)}>
      {children}
    </button>
  );
}

function AccordionPanel({ children }) {
  const { isOpen } = useContext(ItemContext);
  if (!isOpen) return null;
  return <div className="accordion-panel">{children}</div>;
}

// Attach sub-components
Accordion.Item = AccordionItem;
Accordion.Header = AccordionHeader;
Accordion.Panel = AccordionPanel;

// Usage
function FAQ() {
  return (
    <Accordion>
      <Accordion.Item id="1">
        <Accordion.Header>What is React?</Accordion.Header>
        <Accordion.Panel>A UI library by Meta.</Accordion.Panel>
      </Accordion.Item>
      <Accordion.Item id="2">
        <Accordion.Header>What are hooks?</Accordion.Header>
        <Accordion.Panel>Functions that let you use state in functional components.</Accordion.Panel>
      </Accordion.Item>
    </Accordion>
  );
}
```

---

## Composition vs Inheritance

React strongly favors composition over inheritance.

```javascript
// ❌ Inheritance (don't do this in React)
class SpecialButton extends Button {
  render() {
    return <button className="special">{this.props.children}</button>;
  }
}

// ✅ Composition - using children
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function UserCard({ user }) {
  return (
    <Card>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </Card>
  );
}

// ✅ Composition - using named slots via props
function Layout({ sidebar, header, children }) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<Layout
  header={<Nav />}
  sidebar={<SideMenu />}
>
  <MainContent />
</Layout>

// ✅ Composition - specialization
function Button({ variant = 'default', children, ...props }) {
  return (
    <button className={`btn btn-${variant}`} {...props}>
      {children}
    </button>
  );
}

function PrimaryButton(props) {
  return <Button variant="primary" {...props} />;
}

function DangerButton(props) {
  return <Button variant="danger" {...props} />;
}
```

---

## Interview Questions

**Q: HOC vs Custom Hook?**
- Hooks are simpler, more composable, no wrapper hell
- HOCs are useful for cross-cutting concerns in class codebases
- Hooks can't wrap a component in JSX; HOCs can add wrappers

**Q: What is the compound component pattern?**
- Related components share implicit state via context
- Consumer controls layout, component controls logic
- Examples: `<Select>/<Option>`, `<Tabs>/<Tab>/<TabPanel>`, `<Accordion>/<Item>`

**Q: Why does React prefer composition over inheritance?**
- Components are more flexible and reusable
- Avoids tight coupling and fragile hierarchies
- Props and children provide all the flexibility you need

---

## Key Takeaways

- HOCs wrap components to add behavior (being replaced by hooks)
- Render props share code via function-as-children
- Hooks are the modern default for code reuse
- Compound components = implicit shared state via context
- Always prefer composition over inheritance in React
