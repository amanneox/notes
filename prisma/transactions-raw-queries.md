## Transactions and Raw Queries

---

### Interactive Transactions

Execute multiple operations atomically. If any fails, all rollback.

```typescript
const result = await prisma.$transaction(async (tx) => {
  // Debit from sender
  const sender = await tx.account.update({
    where: { id: senderId },
    data: { balance: { decrement: amount } }
  })
  
  if (sender.balance < 0) {
    throw new Error('Insufficient funds')
  }
  
  // Credit to receiver
  const receiver = await tx.account.update({
    where: { id: receiverId },
    data: { balance: { increment: amount } }
  })
  
  return { sender, receiver }
})
```

**Key points:**
- Use `tx` instead of `prisma` inside transaction
- Throw error to rollback
- Return value from transaction

---

### Batch Transactions

For independent operations:

```typescript
const [users, posts] = await prisma.$transaction([
  prisma.user.findMany(),
  prisma.post.findMany()
])
```

---

### Transaction Options

```typescript
await prisma.$transaction(
  async (tx) => {
    // operations
  },
  {
    maxWait: 5000,    // Wait up to 5s for transaction slot
    timeout: 10000    // Transaction must complete in 10s
  }
)
```

---

## Raw Queries

Escape hatch when Prisma cannot do what you need.

---

### Query Raw

```typescript
// PostgreSQL
const result = await prisma.$queryRaw`
  SELECT * FROM users WHERE email = ${email}
`

// MySQL
const result = await prisma.$queryRaw`
  SELECT * FROM users WHERE email = ${email}
`
```

**With parameters:**
```typescript
const result = await prisma.$queryRaw`
  SELECT * FROM posts 
  WHERE published = ${true} 
  AND views > ${minViews}
`
```

**Type the result:**
```typescript
interface UserResult {
  id: number
  email: string
}

const users = await prisma.$queryRaw<UserResult[]>`
  SELECT id, email FROM users
`
```

---

### Execute Raw

For INSERT, UPDATE, DELETE:

```typescript
const result = await prisma.$executeRaw`
  UPDATE users SET last_login = NOW() WHERE id = ${userId}
`

// Returns count of affected rows
```

---

### Unsafe Raw Queries

When you need to construct queries dynamically (use with caution):

```typescript
import { Prisma } from '@prisma/client'

const result = await prisma.$queryRawUnsafe(
  'SELECT * FROM users WHERE email = $1',
  email
)
```

Always sanitize inputs when using unsafe queries.

---

### When to Use Raw Queries

- Complex aggregations
- Full-text search
- Window functions
- Database-specific features
- Performance optimization

**Avoid when:** Standard CRUD operations suffice (lose type safety)
