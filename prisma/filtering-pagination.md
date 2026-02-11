## Filtering and Pagination

---

### Where Clauses

**Basic operators:**
```typescript
const users = await prisma.user.findMany({
  where: {
    email: 'john@example.com'
  }
})
```

**Comparison operators:**
```typescript
const posts = await prisma.post.findMany({
  where: {
    views: {
      gt: 100      // greater than
      // gte: 100  // greater than or equal
      // lt: 100   // less than
      // lte: 100  // less than or equal
    }
  }
})
```

**String operators:**
```typescript
const users = await prisma.user.findMany({
  where: {
    name: {
      contains: 'John'    // Contains substring
      // startsWith: 'John'
      // endsWith: 'Doe'
      // equals: 'John Doe'
    }
  }
})
```

**Multiple conditions:**
```typescript
// AND (default)
const users = await prisma.user.findMany({
  where: {
    AND: [
      { status: 'active' },
      { createdAt: { gt: lastWeek } }
    ]
  }
})

// OR
const users = await prisma.user.findMany({
  where: {
    OR: [
      { role: 'ADMIN' },
      { role: 'MODERATOR' }
    ]
  }
})

// NOT
const users = await prisma.user.findMany({
  where: {
    NOT: {
      status: 'banned'
    }
  }
})
```

**Array operators:**
```typescript
const posts = await prisma.post.findMany({
  where: {
    tags: {
      has: 'javascript'        // Contains value
      // hasEvery: ['js', 'ts'] // Contains all
      // hasSome: ['js', 'py']  // Contains any
    }
  }
})
```

---

### Pagination

**Offset-based:**
```typescript
const users = await prisma.user.findMany({
  skip: 10,   // Skip first 10
  take: 10    // Take next 10 (page 2)
})
```

**Cursor-based (for large datasets):**
```typescript
const users = await prisma.user.findMany({
  take: 10,
  cursor: {
    id: lastUserId  // Start after this user
  },
  skip: 1  // Skip the cursor itself
})
```

---

### Sorting

```typescript
const users = await prisma.user.findMany({
  orderBy: {
    createdAt: 'desc'  // or 'asc'
  }
})

// Multiple sort fields
const users = await prisma.user.findMany({
  orderBy: [
    { role: 'asc' },
    { createdAt: 'desc' }
  ]
})
```

---

### Combining Everything

```typescript
const posts = await prisma.post.findMany({
  where: {
    published: true,
    views: { gt: 100 }
  },
  orderBy: {
    createdAt: 'desc'
  },
  skip: 20,
  take: 10,
  include: {
    author: {
      select: {
        name: true
      }
    }
  }
})
```
