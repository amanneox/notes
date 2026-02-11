## Prisma Schema Basics

The `schema.prisma` file is the heart of Prisma. It defines:
- Data models
- Database connection
- Generators (Prisma Client)

---

### File Structure

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id    Int    @id @default(autoincrement())
  email String @unique
}
```

---

### Field Types

**Scalar Types:**
- `String` - Text
- `Int` - Integer
- `BigInt` - Large integers
- `Float` - Decimal numbers
- `Decimal` - Precision decimals (money)
- `Boolean` - true/false
- `DateTime` - Timestamps
- `Json` - JSON data
- `Bytes` - Binary data

**Modifiers:**
- `?` - Optional (nullable)
- `[]` - List (array)

```prisma
model Product {
  id          Int     @id @default(autoincrement())
  name        String
  description String? // Optional
  tags        String[] // Array of strings
}
```

---

### Field Attributes

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `@id` | Primary key | `id Int @id` |
| `@default` | Default value | `@default(uuid())` |
| `@unique` | Unique constraint | `email String @unique` |
| `@map` | Map to different column name | `@map("created_at")` |
| `@updatedAt` | Auto-update timestamp | `updatedAt DateTime @updatedAt` |

---

### Default Values

```prisma
model User {
  id        String   @id @default(uuid())
  createdAt DateTime @default(now())
  role      Role     @default(USER)
  count     Int      @default(0)
}

enum Role {
  USER
  ADMIN
}
```

---

### Database Mapping

Override default table/column names:

```prisma
model UserProfile {
  id       Int    @id @default(autoincrement())
  fullName String @map("full_name")

  @@map("user_profiles") // Table name
}
```

---

### Indexes

```prisma
model Post {
  id       Int    @id @default(autoincrement())
  title    String
  authorId Int

  @@index([authorId])
  @@unique([title, authorId])
}
```
