## Prisma Client CRUD Operations

Prisma Client provides a type-safe API for database operations.

---

### Setup

```typescript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()
```

---

### Create

**Single record:**
```typescript
const user = await prisma.user.create({
  data: {
    email: 'john@example.com',
    name: 'John'
  }
})
```

**Multiple records:**
```typescript
const users = await prisma.user.createMany({
  data: [
    { email: 'john@example.com', name: 'John' },
    { email: 'jane@example.com', name: 'Jane' }
  ]
})
```

**With relations:**
```typescript
const user = await prisma.user.create({
  data: {
    email: 'john@example.com',
    posts: {
      create: [
        { title: 'Post 1' },
        { title: 'Post 2' }
      ]
    }
  }
})
```

---

### Read

**Find by ID:**
```typescript
const user = await prisma.user.findUnique({
  where: { id: 1 }
})
```

**Find by unique field:**
```typescript
const user = await prisma.user.findUnique({
  where: { email: 'john@example.com' }
})
```

**Find many (all):**
```typescript
const users = await prisma.user.findMany()
```

**Find first:**
```typescript
const user = await prisma.user.findFirst({
  where: { name: 'John' }
})
```

**Find or throw:**
```typescript
const user = await prisma.user.findUniqueOrThrow({
  where: { id: 1 }
})
```

---

### Update

**Single record:**
```typescript
const user = await prisma.user.update({
  where: { id: 1 },
  data: { name: 'Johnny' }
})
```

**Update many:**
```typescript
const count = await prisma.user.updateMany({
  where: { status: 'inactive' },
  data: { status: 'archived' }
})
```

**Upsert (update or create):**
```typescript
const user = await prisma.user.upsert({
  where: { email: 'john@example.com' },
  update: { name: 'Johnny' },
  create: { email: 'john@example.com', name: 'John' }
})
```

---

### Delete

**Single record:**
```typescript
const user = await prisma.user.delete({
  where: { id: 1 }
})
```

**Delete many:**
```typescript
const count = await prisma.user.deleteMany({
  where: { status: 'inactive' }
})
```

---

### Count

```typescript
const count = await prisma.user.count()

const activeCount = await prisma.user.count({
  where: { status: 'active' }
})
```

---

### Select Specific Fields

```typescript
const users = await prisma.user.findMany({
  select: {
    id: true,
    email: true
    // name is not selected
  }
})
```
