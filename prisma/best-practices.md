## Prisma Best Practices

---

### 1. Use a Single Prisma Client Instance

**Singleton pattern:**
```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = global as unknown as { prisma: PrismaClient }

export const prisma = globalForPrisma.prisma || new PrismaClient()

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

Import from this file everywhere instead of creating new instances.

---

### 2. Handle Connection Lifecycle

```typescript
// Graceful shutdown
process.on('SIGINT', async () => {
  await prisma.$disconnect()
  process.exit(0)
})
```

---

### 3. Use Select to Reduce Data Transfer

```typescript
// Bad - fetches all fields
const user = await prisma.user.findUnique({ where: { id: 1 } })

// Good - only fetch needed fields
const user = await prisma.user.findUnique({
  where: { id: 1 },
  select: { id: true, email: true }
})
```

---

### 4. Pagination for Large Datasets

```typescript
// Bad - fetches everything
const allUsers = await prisma.user.findMany()

// Good - paginated
const users = await prisma.user.findMany({
  skip: (page - 1) * pageSize,
  take: pageSize
})
```

---

### 5. Use Transactions for Related Writes

```typescript
// Bad - partial data on failure
await prisma.order.create({ data: orderData })
await prisma.inventory.update({ data: inventoryData })

// Good - atomic
await prisma.$transaction(async (tx) => {
  await tx.order.create({ data: orderData })
  await tx.inventory.update({ data: inventoryData })
})
```

---

### 6. Index Foreign Keys

```prisma
model Post {
  id       Int  @id @default(autoincrement())
  authorId Int
  author   User @relation(fields: [authorId], references: [id])
  
  @@index([authorId])
}
```

---

### 7. Use Database Enums

```prisma
// Good - database enforces values
enum Status {
  PENDING
  ACTIVE
  ARCHIVED
}

model User {
  id     Int    @id @default(autoincrement())
  status Status @default(PENDING)
}

// Bad - no enforcement
model User {
  id     Int    @id @default(autoincrement())
  status String @default("pending")
}
```

---

### 8. Error Handling

```typescript
import { Prisma } from '@prisma/client'

try {
  await prisma.user.create({ data: userData })
} catch (error) {
  if (error instanceof Prisma.PrismaClientKnownRequestError) {
    if (error.code === 'P2002') {
      // Unique constraint violation
      console.log('Email already exists')
    }
  }
}
```

Common error codes:
- `P2002` - Unique constraint violation
- `P2003` - Foreign key constraint failed
- `P2025` - Record not found

---

### 9. Environment-Based Configuration

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

```env
# .env
DATABASE_URL="postgresql://user:pass@localhost:5432/mydb"
```

---

### 10. Version Control

- Commit `schema.prisma` and migration files
- Do not commit `.env` file
- Regenerate client in CI/CD: `prisma generate`
