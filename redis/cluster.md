## Redis Cluster

**Purpose:** Horizontal scaling through automatic sharding across multiple Redis nodes.

---

### When to Use Cluster vs Sentinel

| Need | Solution |
|------|----------|
| Data larger than one machine's RAM | Cluster |
| Write scaling beyond single node | Cluster |
| High availability only | Sentinel |
| Complex multi-key operations | Sentinel (single node) |

---

### Architecture

- Multiple master nodes, each with optional replicas
- Data partitioned across 16384 hash slots
- Each key maps to a slot via CRC16 hash
- Clients connect directly to correct node

---

### Hash Slots

Keys are distributed across 16384 slots (0-16383).

```
slot = CRC16(key) % 16384
```

Each master owns a subset of slots:
- Master A: slots 0-5460
- Master B: slots 5461-10922
- Master C: slots 10923-16383

---

### Hash Tags

Force related keys to same slot using curly braces:

```
{user:100}:profile
{user:100}:settings
{user:100}:orders
```

All three keys hash on `user:100`, land in same slot.

Use for: Multi-key operations that must be atomic

---

### Cluster Commands

```
CLUSTER NODES          # List all nodes and their slots
CLUSTER INFO           # Cluster health and state
CLUSTER KEYSLOT key    # Find which slot a key belongs to
```

---

### Client Behavior

1. Client connects to any node
2. Node returns `MOVED slot ip:port` if key is elsewhere
3. Client caches slot-to-node mapping
4. Resends command to correct node

Smart clients maintain a slot cache to minimize redirects.

---

### Failover

- Replica promoted to master if master fails
- Other nodes update slot ownership
- Clients receive `MOVED` or `ASK` redirects during reconfiguration

---

### Limitations

- Multi-key operations must be in same slot (use hash tags)
- No transactions across slots
- Lua scripts must target single slot
- Adding/removing nodes triggers resharding (performance impact)

---

### Best Practices

- Use hash tags for related data you query together
- Plan slot distribution evenly across masters
- Run at least 3 master nodes in production
- Monitor `CLUSTER INFO` for failures
- Test failover before going live
