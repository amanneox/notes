## Redis Snapshots (RDB)

**Purpose:** Point-in-time backups that persist data to disk, allowing Redis to restore data to memory on restart.

---

### How It Works

1. **Fork** - Redis forks a child process (uses Copy-on-Write)
2. **Write** - Child process writes the dataset to a temporary file
3. **Replace** - Temporary file replaces the old snapshot

It saves the entire db at once and then finally update the file and creates a compressed binaray file
---

### Configuration

**Automatic:**
- Syntax: `save <seconds> <changes>`
- Example: `save 900 1` (save if 1+ key changes in 900 seconds)

**Manual:**
- `SAVE` - Synchronous, blocks until complete
- `BGSAVE` - Asynchronous, runs in background
- `LASTSAVE` - Returns timestamp of last snapshot

---

### Pros

- Faster than AOF for large datasets
- Minimal runtime performance impact
- Compact single-file format

### Cons

- Increases memory pressure during fork
- Data loss risk if crash occurs between snapshots

---

### Best Practices

- Avoid `SAVE` in production (blocks the main thread)
- Prefer `BGSAVE` for manual snapshots
- Schedule automatic snapshots based on your durability requirements
