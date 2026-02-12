# Zustand Interview Prep

## What is Zustand?

Zustand is a small, fast, unopinionated state management library for React. Created by the Pmndrs collective (the team behind Jotai and React Spring). The name means "state" in German.

**Key selling points:** ~1KB gzipped, no providers needed, works outside React, minimal boilerplate.

---

## Core Concepts

### Store Creation

Uses a `create` function that takes a callback receiving `set` and `get`:

```js
import { create } from 'zustand'

const useStore = create((set, get) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
  getDoubled: () => get().count * 2,
}))
```

### Consuming the Store

The store itself is a React hook. You select slices to avoid unnecessary re-renders:

```js
function Counter() {
  const count = useStore((state) => state.count)
  const increment = useStore((state) => state.increment)
  return <button onClick={increment}>{count}</button>
}
```

### How `set` Works

- **Shallow merges** by default (unlike `useState` which replaces)
- Pass a **function** to access previous state
- Pass an **object** for simple updates

```js
set({ count: 10 })                           // direct value
set((state) => ({ count: state.count + 1 }))  // functional update
set({ count: 10 }, true)                      // replace entire state (2nd arg = replace)
```

---

## Preventing Unnecessary Re-renders

This is one of the most important concepts and a frequent interview topic.

```js
// ❌ Bad — subscribes to entire store, re-renders on ANY change
const state = useStore()

// ✅ Good — select only what you need
const count = useStore((s) => s.count)

// ✅ Multiple values — use useShallow to compare by shallow equality
import { useShallow } from 'zustand/react/shallow'

const { name, age } = useStore(
  useShallow((s) => ({ name: s.name, age: s.age }))
)
```

**How it works under the hood:** Zustand uses selector-based subscriptions with `Object.is` equality checks by default. Components only re-render when the selected value actually changes.

---

## Async Actions

No special middleware needed — just use `async/await` inside your actions:

```js
const useStore = create((set) => ({
  users: [],
  loading: false,
  error: null,

  fetchUsers: async () => {
    set({ loading: true, error: null })
    try {
      const res = await fetch('/api/users')
      const users = await res.json()
      set({ users, loading: false })
    } catch (err) {
      set({ error: err.message, loading: false })
    }
  },
}))
```

---

## Middleware

Zustand supports composable middleware via function wrapping.

### `persist` — Save state to storage

```js
import { persist } from 'zustand/middleware'

const useStore = create(
  persist(
    (set) => ({
      theme: 'light',
      toggleTheme: () => set((s) => ({
        theme: s.theme === 'light' ? 'dark' : 'light'
      })),
    }),
    {
      name: 'theme-storage',       // localStorage key
      storage: createJSONStorage(() => sessionStorage), // optional custom storage
      partialize: (state) => ({ theme: state.theme }),  // persist only certain fields
    }
  )
)
```

### `devtools` — Redux DevTools integration

```js
import { devtools } from 'zustand/middleware'

const useStore = create(
  devtools(
    (set) => ({
      count: 0,
      increment: () => set((s) => ({ count: s.count + 1 }), false, 'increment'),
      //                                                      ^       ^
      //                                               replace?   action name for devtools
    }),
    { name: 'MyStore' }
  )
)
```

### `immer` — Mutable-style updates

```js
import { immer } from 'zustand/middleware/immer'

const useStore = create(
  immer((set) => ({
    nested: { deep: { value: 0 } },
    update: () => set((state) => {
      state.nested.deep.value += 1  // mutate directly thanks to Immer
    }),
  }))
)
```

### Combining Middleware

Middleware is composable — wrap them from outside in:

```js
const useStore = create(
  devtools(
    persist(
      immer((set) => ({
        // ...state and actions
      })),
      { name: 'my-store' }
    )
  )
)
```

---

## Slices Pattern

For larger apps, split your store into slices:

```js
// fishSlice.js
const createFishSlice = (set) => ({
  fishes: 0,
  addFish: () => set((s) => ({ fishes: s.fishes + 1 })),
})

// bearSlice.js
const createBearSlice = (set) => ({
  bears: 0,
  addBear: () => set((s) => ({ bears: s.bears + 1 })),
})

// store.js
const useStore = create((...a) => ({
  ...createFishSlice(...a),
  ...createBearSlice(...a),
}))
```

Slices can access each other via `get()`:

```js
const createBearSlice = (set, get) => ({
  bears: 0,
  eatFish: () => set((s) => ({
    fishes: get().fishes - 1,
    bears: s.bears, // bears stay the same
  })),
})
```

---

## Using Zustand Outside React

One of Zustand's superpowers — the store is usable anywhere:

```js
// Read state
const currentCount = useStore.getState().count

// Update state
useStore.setState({ count: 10 })

// Subscribe to changes (returns unsubscribe function)
const unsub = useStore.subscribe((state, prevState) => {
  console.log('State changed:', state)
})

// Subscribe with selector (using subscribeWithSelector middleware)
const unsub = useStore.subscribe(
  (s) => s.count,
  (count, prevCount) => console.log('Count changed:', count)
)
```

This is useful for utility functions, API interceptors, WebSocket handlers, etc.

---

## Transient Updates

For high-frequency updates (mouse position, animations) where you don't want React re-renders:

```js
const useStore = create((set) => ({
  mouseX: 0,
  mouseY: 0,
  setMouse: (x, y) => set({ mouseX: x, mouseY: y }),
}))

// Subscribe directly to DOM updates, bypassing React
function Canvas() {
  const ref = useRef()

  useEffect(() => {
    const unsub = useStore.subscribe((state) => {
      ref.current.style.transform = `translate(${state.mouseX}px, ${state.mouseY}px)`
    })
    return unsub
  }, [])

  return <div ref={ref} />
}
```

---

## Zustand vs Alternatives

| Feature | Zustand | Redux Toolkit | Jotai | Context API |
| --- | --- | --- | --- | --- |
| **Bundle size** | ~1KB | ~12KB | ~3KB | Built-in |
| **Boilerplate** | Minimal | Moderate | Minimal | Low |
| **Re-render control** | Selectors | Selectors | Atomic | Poor (all consumers) |
| **Provider required** | No | Yes | Yes | Yes |
| **DevTools** | Via middleware | Built-in | Plugin | No |
| **Outside React** | Yes | Yes (store) | No | No |
| **Learning curve** | Low | Medium | Low | Low |
| **Async** | Built-in | Thunk/RTK Query | Built-in | Manual |
| **Mental model** | Single store, selectors | Single store, reducers | Atomic (bottom-up) | Context tree |

### When to choose Zustand

- You want simplicity with good performance
- You need to access state outside React (utils, interceptors)
- You want to avoid provider hell
- Your state is moderate in complexity

### When to choose something else

- **Redux Toolkit**: Very large apps, teams that need strict patterns and conventions
- **Jotai**: Highly granular, atom-based state (bottom-up approach)
- **Context API**: Truly simple, rarely-changing state (theme, locale)

---

## Common Interview Questions & Answers

### 1. How does Zustand prevent re-renders?

Zustand uses selector-based subscriptions. Each component subscribes to only the slice of state it selects. On state change, Zustand compares the old and new selected values using `Object.is`. If they're the same, the component does not re-render. For object/array selectors, you can use `useShallow` for shallow comparison.

### 2. When would you choose Zustand over React Context?

- Context re-renders **all** consumers when value changes — Zustand only re-renders affected selectors
- Zustand works **outside React** (API layers, utilities)
- Zustand has built-in **middleware** for persistence, devtools, immer
- No need for **providers** wrapping your tree

### 3. How is `set` different from React's `setState`?

Zustand's `set` does a **shallow merge** by default (like class component `setState`), while React's `useState` setter **replaces** the value entirely. You can opt into full replacement with `set(newState, true)`.

### 4. Can you use multiple stores?

Yes, and it's encouraged for separation of concerns. Unlike Redux's single-store philosophy, Zustand stores are lightweight and independent. Each store is its own hook.

### 5. How do you handle computed/derived state?

Use `get()` inside actions, or compute in the selector:

```js
// Option 1: Compute in selector
const fullName = useStore((s) => `${s.firstName} ${s.lastName}`)

// Option 2: Use get() in store
const useStore = create((set, get) => ({
  firstName: 'John',
  lastName: 'Doe',
  getFullName: () => `${get().firstName} ${get().lastName}`,
}))
```

### 6. How does Zustand compare to Redux internally?

Both use a **pub-sub pattern** with selectors. The key difference is Zustand eliminates Redux's ceremony: no action types, no action creators, no reducers, no dispatch, and no required provider. Under the hood, Zustand uses `useSyncExternalStore` (React 18+) to safely integrate with React's rendering.

### 7. What is `subscribeWithSelector`?

A middleware that lets you subscribe to specific slices of state outside React:

```js
import { subscribeWithSelector } from 'zustand/middleware'

const useStore = create(
  subscribeWithSelector((set) => ({ count: 0 }))
)

// Only fires when count changes
useStore.subscribe(
  (s) => s.count,
  (count) => console.log('Count is now', count)
)
```

### 8. How do you test Zustand stores?

```js
// Reset store between tests
beforeEach(() => {
  useStore.setState({ count: 0 })
})

test('increment works', () => {
  useStore.getState().increment()
  expect(useStore.getState().count).toBe(1)
})
```

No mocking needed — test the store directly using `getState()` and `setState()`.

---

## Quick Reference Cheat Sheet

```js
import { create } from 'zustand'
import { persist, devtools } from 'zustand/middleware'
import { immer } from 'zustand/middleware/immer'
import { useShallow } from 'zustand/react/shallow'

// Create store
const useStore = create((set, get) => ({ ... }))

// Read state in component
const value = useStore((s) => s.value)

// Read multiple with shallow compare
const { a, b } = useStore(useShallow((s) => ({ a: s.a, b: s.b })))

// Read outside React
useStore.getState()

// Write outside React
useStore.setState({ key: value })

// Subscribe outside React
const unsub = useStore.subscribe(callback)

// Destroy store
useStore.destroy()
```
