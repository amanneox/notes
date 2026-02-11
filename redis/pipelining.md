## Redis Pipelining

**Purpose:** Send multiple commands to Redis without waiting for responses, reducing round-trip time (RTT) overhead.

---

### The Problem

Without pipelining:

```
Client: SET a 1      --->
Client: wait         <--- Server: OK
Client: SET b 2      --->
Client: wait         <--- Server: OK
Client: SET c 3      --->
Client: wait         <--- Server: OK
```

3 round trips = 3x latency

---

### How Pipelining Works

With pipelining:

```
Client: SET a 1      --->
Client: SET b 2      --->
Client: SET c 3      --->
Client: wait         <--- Server: OK, OK, OK
```

1 round trip for all commands

---

### Code Examples

**Redis CLI:**

```bash
redis-cli --pipe
SET a 1
SET b 2
SET c 3
```

**Python (redis-py):**

```python
pipe = r.pipeline()
pipe.set('a', 1)
pipe.set('b', 2)
pipe.set('c', 3)
pipe.execute()  # Sends all at once
```

**Node.js (ioredis):**

```javascript
const pipeline = redis.pipeline();
pipeline.set('a', 1);
pipeline.set('b', 2);
pipeline.set('c', 3);
await pipeline.exec();
```

---

### Performance Impact

| Scenario | Latency |
|----------|---------|
| 1000 commands sequential | 1000 x RTT |
| 1000 commands pipelined | 1 x RTT + processing time |

Typical speedup: 5-10x on same machine, much higher over network.

---

### When to Use

- Bulk imports or exports
- Multiple independent commands
- High-latency network connections
- Batch updates

---

### When Not to Use

- Commands that depend on previous results
- Need immediate feedback per command
- Memory-constrained clients (responses buffered)

---

### Important Notes

- Does not make Redis faster, only reduces network overhead
- Commands execute sequentially, not in parallel
- All responses return at once (memory buffer on client)
- Errors in individual commands do not stop the pipeline

---

### Pipeline vs Transactions

| Feature | Pipeline | Transaction (MULTI) |
|---------|----------|---------------------|
| Purpose | Reduce RTT | Atomic execution |
| Isolation | No | Yes |
| Rollback | No | No |
| Use case | Batch operations | Atomic updates |

---

### Best Practices

- Batch 100-1000 commands per pipeline (balance latency vs memory)
- Use pipelines for independent commands only
- Monitor client memory when pipelining large batches
- Consider `redis-cli --pipe` for bulk data loading
