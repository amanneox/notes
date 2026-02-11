## Prisma Migrations

Migrations manage database schema changes over time.

---

### Development Workflow

**1. Change schema:**
```prisma
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
  name  String
  // Add new field
  phone String?
}
```

**2. Create and apply migration:**
```bash
npx prisma migrate dev --name add_user_phone
```

This:
- Creates SQL migration file
- Applies to database
- Regenerates Prisma Client

---

### Common Commands

| Command | Purpose |
|---------|---------|
| `migrate dev` | Create and apply migrations in development |
| `migrate dev --name <name>` | Name the migration |
| `migrate deploy` | Apply pending migrations in production |
| `migrate reset` | Drop and recreate database (dev only) |
| `migrate status` | Check migration status |
| `db push` | Prototype quickly without migration files |

---

### Migration File Structure

```sql
-- migrations/20240110120000_add_user_phone/migration.sql

-- AlterTable
ALTER TABLE "User" ADD COLUMN "phone" TEXT;
```

---

### Production Deployment

**Never use `migrate dev` in production.**

```bash
# In CI/CD pipeline
npx prisma migrate deploy
```

This applies pending migrations safely without generating new ones.

---

### Baseline Existing Database

If adding Prisma to existing project:

```bash
npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script > baseline.sql
```

Then mark as applied:
```bash
npx prisma migrate resolve --applied <migration_name>
```

---

### Handling Migration Failures

**If migration fails in production:**

1. Check database state
2. Fix migration file if needed
3. Mark as resolved: `migrate resolve --applied <name>`
4. Or rollback: `migrate resolve --rolled-back <name>`

---

### Schema Drift

When database differs from schema:

```bash
# Introspect database to update schema
npx prisma db pull
```

Then create migration to align.

---

### Seeding

Run seed script after migration:

```bash
npx prisma migrate dev
npx prisma db seed
```

**package.json:**
```json
{
  "prisma": {
    "seed": "ts-node prisma/seed.ts"
  }
}
```
