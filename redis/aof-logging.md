## Redis AOF (Append-Only File)

**Purpose:** Persistence mechanism that provides higher durability by logging every write command to a file. Redis replays these commands on restart to reconstruct the dataset.

---

### How It Works

1. **Fork** - Redis forks a child process
2. **Write** - Child process writes to a temporary file
3. **Buffer** - Parent process buffers new commands during the rewrite
4. **Replace** - Atomic replacement of the old AOF file

---

### Sync Policies

- **always** - Sync on every write (safest, slowest)
- **everysec** - Sync once per second (default, good balance)
- **no** - Let OS decide when to sync (fastest, least safe)

---

### Pros

- Higher durability than RDB snapshots
- Append-only log is human-readable
- Can be replayed for recovery or debugging

### Cons

- Larger file size than RDB
- Slower restart times (must replay all commands)
- Slower than RDB for large datasets

---

### Best Practices

- Use `everysec` for most workloads (good durability without major performance hit)
- Enable AOF rewrite to compact the log file periodically
- Consider using both AOF and RDB together for maximum protection
