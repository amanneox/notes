## Redis Transactions

**Purpose:** Execute a group of commands atomically as a single unit.

---

### How It Works

Redis transactions are not traditional ACID transactions. They provide **isolation** but not rollback on failure.

**Flow:**

1. **MULTI** - Start a transaction block
2. **Queue commands** - Commands are buffered, not executed
3. **EXEC** - Execute all queued commands atomically
4. **DISCARD** - Abort transaction, discard queued commands

---

### Basic Example

```
MULTI
SET balance:100 500
DECRBY balance:100 100
INCRBY balance:200 100
EXEC
```

---

### Key Commands

| Command | Purpose |
|---------|---------|
| `MULTI` | Start transaction |
| `EXEC` | Execute queued commands |
| `DISCARD` | Cancel transaction |
| `WATCH` | Optimistic locking - monitor keys for changes |
| `UNWATCH` | Stop watching keys |

---

### Optimistic Locking with WATCH

Prevents race conditions by aborting if watched keys change:

```
WATCH inventory:item:50
GET inventory:item:50
MULTI
DECRBY inventory:item:50 1
EXEC
```

If another client modifies `inventory:item:50` before `EXEC`, the transaction fails (returns nil). Retry logic required.

---

### Important Behaviors

- Commands are queued, not executed until `EXEC`
- Syntax errors during queueing fail the entire transaction
- Runtime errors do not rollback - other commands still execute
- No rollback support by design (simpler and faster)

---

### When to Use

- Atomic increments/decrements across multiple keys
- Read-modify-write patterns with `WATCH`

### When Not to Use

- Complex business logic requiring rollbacks
- Long-running operations (blocks other clients)
