## What is Prisma?

**Prisma** is a next-generation ORM (Object-Relational Mapping) for Node.js and TypeScript.

---

### Components

1. **Prisma Schema** - Declarative data model and database schema definition
2. **Prisma Client** - Auto-generated, type-safe database client
3. **Prisma Migrate** - Database migration system
4. **Prisma Studio** - Visual database management tool

---

### Why Prisma Over Traditional ORMs

| Traditional ORM | Prisma |
|----------------|--------|
| Classes/decorators define models | Schema file defines models |
| Runtime type safety issues | Compile-time type safety |
| Manual query building | Auto-generated queries |
| Migration conflicts common | Declarative migrations |

---

### Workflow

```
1. Define models in schema.prisma
2. Run migration: npx prisma migrate dev
3. Generate client: npx prisma generate
4. Use PrismaClient in code with full type safety
```

---

### Quick Example

**schema.prisma:**
```prisma
model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String?
  posts Post[]
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  author   User   @relation(fields: [authorId], references: [id])
  authorId Int
}
```

**Using in code:**
```typescript
const user = await prisma.user.create({
  data: {
    email: "john@example.com",
    name: "John",
    posts: {
      create: { title: "Hello World" }
    }
  }
})
```

---

### Key Benefits

- **Type Safety:** Full TypeScript support, autocomplete in IDE
- **Auto-generated Queries:** No manual SQL writing for CRUD
- **Migrations:** Version controlled, reversible schema changes
- **Relations:** Simple syntax for database relationships
- **Raw Queries:** Escape hatch when needed
