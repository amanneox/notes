## Redis Replication

**Purpose:** Create copies of data across multiple Redis instances for read scaling and fault tolerance.

---

### Architecture

- One master (handles writes)
- One or more replicas (sync from master, serve reads)
- Asynchronous replication by default

---

### How It Works

**Initial Sync:**
1. Replica connects to master
2. Master forks and creates RDB snapshot
3. Master sends RDB to replica
4. Replica loads RDB into memory
5. Master streams subsequent writes to replica

**Ongoing Sync:**
- Master buffers write commands in memory
- Sends commands to connected replicas
- Replicas apply commands to stay in sync

---

### Configuration

**Replica config (redis.conf):**

```
replicaof 192.168.1.10 6379
masterauth <password>
```

**Runtime command:**

```
REPLICAOF 192.168.1.10 6379
REPLICAOF NO ONE  # Promote to master
```

---

### Read-Only Mode

Replicas reject writes by default (`replica-read-only yes`). Prevents accidental data divergence.

---

### Replication Offset

Each byte in the replication stream has an offset. Used to track sync lag and resume interrupted syncs.

Check with:
```
INFO replication
```

---

### Partial Resynchronization

If connection drops briefly, replica requests continuation from offset instead of full sync. Requires `repl-backlog-size` configured on master.

---

### Key Commands

| Command | Purpose |
|---------|---------|
| `REPLICAOF` | Configure or remove replication |
| `INFO replication` | View replication status |
| `ROLE` | Check if instance is master or replica |

---

### Replication Lag

Replicas may fall behind master under heavy write load. Monitor with:

```
INFO replication  # offset difference
```

Applications reading from replicas must tolerate stale data.

---

### Best Practices

- Use replication for read scaling, not durability
- Monitor replication lag in production
- Configure `repl-backlog-size` based on network stability
- Use chained replication sparingly (increases lag)
- Always use `REPLICAOF NO ONE` before promoting replica to master

---

### Limitations

- Replication is asynchronous (data loss window on failover)
- Writes only go to master
- No automatic failover (use Sentinel for that)
- All replicas receive same data (no sharding)
