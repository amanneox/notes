## Prisma Relations

Prisma supports all common database relationships.

---

### One-to-Many

**One User has many Posts:**

```prisma
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
  posts Post[] // Relation field
}

model Post {
  id       Int   @id @default(autoincrement())
  title    String
  author   User  @relation(fields: [authorId], references: [id])
  authorId Int   // Foreign key
}
```

---

### Many-to-Many

**Users and Categories:**

```prisma
model User {
  id         Int        @id @default(autoincrement())
  email      String     @unique
  categories Category[]
}

model Category {
  id    Int    @id @default(autoincrement())
  name  String @unique
  users User[]
}
```

Prisma creates implicit join table automatically.

**Explicit join table (for extra fields):**

```prisma
model User {
  id           Int            @id @default(autoincrement())
  email        String         @unique
  userCategory UserCategory[]
}

model Category {
  id           Int            @id @default(autoincrement())
  name         String         @unique
  userCategory UserCategory[]
}

model UserCategory {
  userId     Int
  categoryId Int
  assignedAt DateTime @default(now())
  
  user     User     @relation(fields: [userId], references: [id])
  category Category @relation(fields: [categoryId], references: [id])
  
  @@id([userId, categoryId])
}
```

---

### One-to-One

**User and Profile:**

```prisma
model User {
  id      Int      @id @default(autoincrement())
  email   String   @unique
  profile Profile?
}

model Profile {
  id     Int    @id @default(autoincrement())
  bio    String?
  user   User   @relation(fields: [userId], references: [id])
  userId Int    @unique // Unique constraint makes it one-to-one
}
```

---

### Self-Relation

**User follows other Users:**

```prisma
model User {
  id        Int     @id @default(autoincrement())
  name      String
  followedBy User[] @relation("UserFollows")
  following  User[] @relation("UserFollows")
}
```

---

### Querying with Relations

**Include related data:**
```typescript
const usersWithPosts = await prisma.user.findMany({
  include: {
    posts: true
  }
})
```

**Nested include:**
```typescript
const users = await prisma.user.findMany({
  include: {
    posts: {
      include: {
        comments: true
      }
    }
  }
})
```

**Select fields from relation:**
```typescript
const users = await prisma.user.findMany({
  include: {
    posts: {
      select: {
        title: true,
        published: true
      }
    }
  }
})
```

**Filter by relation:**
```typescript
const usersWithPosts = await prisma.user.findMany({
  where: {
    posts: {
      some: {
        published: true
      }
    }
  }
})
```

---

### Cascading Deletes

```prisma
model User {
  id    Int    @id @default(autoincrement())
  posts Post[]
}

model Post {
  id       Int  @id @default(autoincrement())
  author   User @relation(fields: [authorId], references: [id], onDelete: Cascade)
  authorId Int
}
```

Options: `Cascade`, `Restrict`, `SetNull`, `NoAction`
