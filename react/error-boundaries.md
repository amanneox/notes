# Error Boundaries

## What Are Error Boundaries?

Components that catch JavaScript errors in their child component tree, log those errors, and display a fallback UI instead of crashing the entire app.

**Key limitation**: Error boundaries are class components. There is no hook equivalent for `getDerivedStateFromError` or `componentDidCatch`.

---

## Basic Error Boundary

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null, errorInfo: null };
  }

  // Called during render phase - update state to show fallback
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  // Called during commit phase - for logging
  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error);
    console.error('Component stack:', errorInfo.componentStack);

    // Send to error reporting service
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ErrorBoundary fallback={<p>Something broke!</p>}>
      <BuggyComponent />
    </ErrorBoundary>
  );
}
```

---

## Production-Ready Error Boundary

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    // Log to external service (Sentry, DataDog, etc.)
    if (this.props.onError) {
      this.props.onError(error, errorInfo);
    }
  }

  resetError = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      // Allow custom fallback with reset capability
      if (typeof this.props.fallback === 'function') {
        return this.props.fallback({
          error: this.state.error,
          reset: this.resetError
        });
      }
      return this.props.fallback || <DefaultErrorUI onReset={this.resetError} />;
    }
    return this.props.children;
  }
}

function DefaultErrorUI({ onReset }) {
  return (
    <div style={{ padding: '20px', textAlign: 'center' }}>
      <h2>Something went wrong</h2>
      <p>We're sorry for the inconvenience.</p>
      <button onClick={onReset}>Try Again</button>
    </div>
  );
}

// Usage with render prop fallback
<ErrorBoundary
  fallback={({ error, reset }) => (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={reset}>Retry</button>
    </div>
  )}
  onError={(error, info) => {
    Sentry.captureException(error, { extra: info });
  }}
>
  <App />
</ErrorBoundary>
```

---

## Granular Error Boundaries

Don't wrap your entire app in a single boundary. Use multiple boundaries at different levels.

```javascript
function App() {
  return (
    <ErrorBoundary fallback={<AppCrashPage />}>
      {/* App-level: catches catastrophic errors */}

      <Header /> {/* If header crashes, whole app shows error */}

      <main>
        <ErrorBoundary fallback={<p>Sidebar unavailable</p>}>
          <Sidebar /> {/* Sidebar crash doesn't affect main content */}
        </ErrorBoundary>

        <ErrorBoundary fallback={<p>Failed to load content</p>}>
          <MainContent /> {/* Main content crash doesn't affect sidebar */}
        </ErrorBoundary>
      </main>

      <ErrorBoundary fallback={null}>
        <Analytics /> {/* Analytics crash is invisible to user */}
      </ErrorBoundary>
    </ErrorBoundary>
  );
}
```

### Per-Widget Error Boundaries

```javascript
function Dashboard() {
  const widgets = ['Revenue', 'Users', 'Orders', 'Traffic'];

  return (
    <div className="dashboard-grid">
      {widgets.map(widget => (
        <ErrorBoundary
          key={widget}
          fallback={<WidgetError name={widget} />}
        >
          <Widget name={widget} />
        </ErrorBoundary>
      ))}
    </div>
  );
}

// One widget crashing doesn't affect others
```

---

## What Error Boundaries DON'T Catch

```javascript
// 1. Event handlers - use try/catch instead
function Button() {
  const handleClick = () => {
    try {
      riskyOperation();
    } catch (error) {
      // Handle error in state
      setError(error);
    }
  };
  return <button onClick={handleClick}>Click</button>;
}

// 2. Async code (setTimeout, promises, async/await)
function Component() {
  useEffect(() => {
    // ❌ Error boundary won't catch this
    fetchData().catch(error => {
      setError(error); // Handle manually
    });
  }, []);
}

// 3. Server-side rendering (SSR)

// 4. Errors in the error boundary itself
```

**Summary of what they catch:**
- Errors during rendering
- Errors in lifecycle methods
- Errors in constructors of child components

---

## Using with React Query / Suspense

```javascript
// React Query can throw errors to boundaries
import { QueryErrorResetBoundary } from '@tanstack/react-query';

function App() {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          fallback={({ error, reset: resetBoundary }) => (
            <div>
              <p>{error.message}</p>
              <button onClick={() => {
                reset();           // Reset React Query state
                resetBoundary();   // Reset error boundary
              }}>
                Retry
              </button>
            </div>
          )}
        >
          <Suspense fallback={<Loading />}>
            <UserProfile />
          </Suspense>
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

---

## react-error-boundary Library

The most popular library for error boundaries (avoids writing class components).

```javascript
import { ErrorBoundary, useErrorBoundary } from 'react-error-boundary';

// Declarative usage
function App() {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onError={(error, info) => logError(error, info)}
      onReset={(details) => {
        // Reset app state when user clicks "Try Again"
      }}
      resetKeys={[userId]} // Auto-reset when these values change
    >
      <MainApp />
    </ErrorBoundary>
  );
}

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try Again</button>
    </div>
  );
}

// Programmatic usage in event handlers
function UserProfile() {
  const { showBoundary } = useErrorBoundary();

  const handleSave = async () => {
    try {
      await saveUser(data);
    } catch (error) {
      showBoundary(error); // Manually trigger the error boundary!
    }
  };

  return <button onClick={handleSave}>Save</button>;
}
```

---

## Interview Questions

**Q: Why are error boundaries class components?**
- `getDerivedStateFromError` and `componentDidCatch` have no hook equivalents
- React team hasn't added hook support yet
- Use `react-error-boundary` library for a hooks-friendly API

**Q: Where should you place error boundaries?**
- Around route-level components
- Around independently-failing features (widgets, sidebars)
- Around third-party components you don't control
- NOT around every single component (overkill)

**Q: How do you handle errors in event handlers?**
- Use try/catch inside the handler
- Store error in state and conditionally render error UI
- Or use `useErrorBoundary()` from react-error-boundary to forward to boundary

---

## Key Takeaways

- Error boundaries catch render-phase errors in child trees
- They do NOT catch event handlers, async code, or SSR errors
- Use granular boundaries - don't wrap everything in one
- Provide reset/retry functionality for good UX
- Use `react-error-boundary` library in real projects
- Combine with Suspense for loading + error handling
