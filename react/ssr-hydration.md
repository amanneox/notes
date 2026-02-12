# SSR, Hydration & Next.js

## Server-Side Rendering (SSR)

### What is SSR?

The server generates the full HTML for a page, sends it to the browser, then React "hydrates" it to make it interactive.

```
Client-Side Rendering (CSR):
Browser gets empty HTML → Downloads JS → Executes JS → Renders UI
User sees blank page for seconds

Server-Side Rendering (SSR):
Server renders HTML → Browser shows HTML immediately → Downloads JS → Hydrates
User sees content almost instantly
```

### Why SSR?

| Benefit | Explanation |
|---------|-------------|
| **SEO** | Search engines can crawl the fully rendered HTML |
| **First Contentful Paint** | Users see content before JS loads |
| **Performance on slow devices** | Server does the heavy rendering |
| **Social media previews** | og:tags work because HTML is pre-rendered |

---

## Hydration

The process where React attaches event listeners and state to the server-rendered HTML, making it interactive.

```javascript
// Server renders this HTML:
// <button>Clicked 0 times</button>

// Hydration:
// 1. React receives the server HTML
// 2. Builds virtual DOM that matches the HTML
// 3. Attaches event listeners (onClick, etc.)
// 4. Component is now interactive

// React 18 hydration
import { hydrateRoot } from 'react-dom/client';

hydrateRoot(document.getElementById('root'), <App />);
```

### Hydration Errors

When server HTML doesn't match what React expects on the client.

```javascript
// ❌ Hydration mismatch - different content on server vs client
function Component() {
  return <p>{Date.now()}</p>; // Different every time!
}

// ❌ Using browser-only APIs during render
function Component() {
  return <p>Width: {window.innerWidth}</p>; // window doesn't exist on server
}

// ✅ Fix: useEffect for client-only values
function Component() {
  const [width, setWidth] = useState(0); // Same on server and client

  useEffect(() => {
    setWidth(window.innerWidth); // Runs only on client
  }, []);

  return <p>Width: {width}</p>;
}

// ✅ Fix: suppressHydrationWarning for intentional mismatches
function Timestamp() {
  return <time suppressHydrationWarning>{new Date().toISOString()}</time>;
}
```

---

## Rendering Strategies

### Static Site Generation (SSG)

HTML generated at **build time**. Best for content that rarely changes.

```javascript
// Next.js Pages Router
export async function getStaticProps() {
  const posts = await fetchBlogPosts();
  return {
    props: { posts },
    revalidate: 3600 // ISR: regenerate every hour
  };
}

// Next.js App Router (default for Server Components)
async function BlogPage() {
  const posts = await fetchBlogPosts(); // Fetched at build time by default
  return <PostList posts={posts} />;
}
```

### Server-Side Rendering (SSR)

HTML generated on **every request**. For personalized or frequently changing data.

```javascript
// Next.js Pages Router
export async function getServerSideProps(context) {
  const { req, params } = context;
  const user = await getUser(req.cookies.token);
  return { props: { user } };
}

// Next.js App Router - opt into SSR
async function DashboardPage() {
  const data = await fetch('https://api.example.com/data', {
    cache: 'no-store' // Forces SSR on every request
  });
  return <Dashboard data={data} />;
}
```

### Incremental Static Regeneration (ISR)

Static pages that revalidate in the background after a time interval.

```javascript
// Next.js App Router
async function ProductPage({ params }) {
  const product = await fetch(`https://api.example.com/products/${params.id}`, {
    next: { revalidate: 60 } // Revalidate every 60 seconds
  });
  return <Product data={product} />;
}
```

### Streaming SSR (React 18+)

Send HTML in chunks as components resolve, instead of waiting for everything.

```javascript
// Components wrapped in Suspense stream independently
function Page() {
  return (
    <div>
      <Header />  {/* Sent immediately */}
      <Suspense fallback={<Skeleton />}>
        <SlowContent />  {/* Streamed when ready */}
      </Suspense>
      <Footer />  {/* Sent immediately */}
    </div>
  );
}
// User sees Header and Footer first, SlowContent appears when ready
```

---

## Next.js App Router (Key Concepts)

### File-Based Routing

```
app/
├── layout.tsx          → Root layout (wraps all pages)
├── page.tsx            → / (home page)
├── about/
│   └── page.tsx        → /about
├── blog/
│   ├── page.tsx        → /blog
│   └── [slug]/
│       └── page.tsx    → /blog/my-post (dynamic route)
├── api/
│   └── users/
│       └── route.ts    → /api/users (API route)
└── loading.tsx         → Loading UI (auto Suspense boundary)
    error.tsx           → Error UI (auto Error Boundary)
    not-found.tsx       → 404 page
```

### Layouts

```javascript
// app/layout.tsx - Root layout (required)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>Navigation</nav>
        {children}  {/* Page content renders here */}
      </body>
    </html>
  );
}

// app/dashboard/layout.tsx - Nested layout
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="dashboard">
      <Sidebar />
      <main>{children}</main>
    </div>
  );
}

// Layouts persist across navigations - state is preserved!
```

### Server Components vs Client Components in Next.js

```javascript
// Server Component (default) - no directive needed
async function ProductList() {
  const products = await db.query('SELECT * FROM products');
  return (
    <ul>
      {products.map(p => (
        <li key={p.id}>
          {p.name} - ${p.price}
          <AddToCartButton productId={p.id} />
        </li>
      ))}
    </ul>
  );
}

// Client Component - must add "use client"
'use client';

import { useState } from 'react';

function AddToCartButton({ productId }: { productId: string }) {
  const [added, setAdded] = useState(false);

  return (
    <button onClick={() => setAdded(true)}>
      {added ? 'Added!' : 'Add to Cart'}
    </button>
  );
}
```

### Data Fetching Patterns

```javascript
// Parallel data fetching (faster)
async function Dashboard() {
  // Start all fetches simultaneously
  const [users, orders, revenue] = await Promise.all([
    fetchUsers(),
    fetchOrders(),
    fetchRevenue()
  ]);

  return (
    <div>
      <UserCount count={users.length} />
      <OrderList orders={orders} />
      <RevenueChart data={revenue} />
    </div>
  );
}

// Sequential (when one depends on another)
async function UserProfile({ userId }: { userId: string }) {
  const user = await fetchUser(userId);
  const posts = await fetchPostsByAuthor(user.id); // Needs user.id

  return <Profile user={user} posts={posts} />;
}
```

---

## Interview Questions

**Q: What is hydration?**
React takes server-rendered HTML and attaches event listeners and state to make it interactive. The virtual DOM must match the server HTML exactly.

**Q: SSG vs SSR vs ISR?**
- SSG: HTML at build time (fastest, for static content)
- SSR: HTML on every request (for dynamic/personalized content)
- ISR: SSG with background revalidation (best of both)

**Q: What causes hydration errors?**
- Using `Date.now()`, `Math.random()` during render
- Accessing `window`, `document`, `localStorage` during render
- Server and client rendering different content

**Q: When would you use CSR over SSR?**
- Dashboards behind auth (SEO doesn't matter)
- Highly interactive apps (real-time editors)
- When server infrastructure isn't available

**Q: What are Server Components?**
- Run on server only, zero JS sent to client
- Can access databases/filesystems directly
- Different from SSR - SSR sends JS for hydration, RSC sends none

---

## Key Takeaways

- SSR sends pre-rendered HTML for faster first paint and SEO
- Hydration makes server HTML interactive (must match exactly)
- Next.js App Router uses Server Components by default
- Use `"use client"` only for components that need interactivity
- SSG for static, SSR for dynamic, ISR for static with updates
- Streaming SSR sends HTML in chunks (React 18+)
- Avoid browser APIs during render to prevent hydration mismatches
