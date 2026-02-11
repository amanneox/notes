## Caching Patterns

Common strategies for using Redis as a cache.

---

### 1. Cache-Aside (Lazy Loading)

Application manages cache manually.

**Read:**
```
1. Check cache
2. If miss, read from database
3. Write to cache
4. Return data
```

**Write:**
```
1. Write to database
2. Delete from cache (not update)
```

Pros: Simple, flexible
Cons: Cache misses cause latency spike

---

### 2. Read-Through

Cache library handles database lookup on miss.

```
1. App requests data from cache
2. Cache checks if data exists
3. If miss, cache loads from database
4. Cache returns data to app
```

Pros: Cleaner application code
Cons: Tighter coupling to cache provider

---

### 3. Write-Through

Data written to cache and database together.

```
1. App writes to cache
2. Cache synchronously writes to database
```

Pros: Strong consistency
Cons: Higher write latency

---

### 4. Write-Behind (Write-Back)

Write to cache first, async write to database.

```
1. App writes to cache
2. Cache acknowledges immediately
3. Cache later writes to database
```

Pros: Fast writes, batch database updates
Cons: Risk of data loss if cache fails before flush

---

### 5. Cache Warming

Pre-populate cache before traffic hits.

```
On startup or schedule:
1. Query database for hot data
2. Load into cache
3. Serve from cache immediately
```

Use for: Predictable hot data, scheduled jobs

---

### Cache Eviction Strategies

| Strategy | When to Use |
|----------|-------------|
| TTL (Time To Live) | Most common, set expiration on all keys |
| LRU | Remove least recently used when full |
| LFU | Remove least frequently used |
| Random | Simple, low overhead |

---

### Cache Stampede (Thundering Herd)

Problem: Cache expires, multiple requests simultaneously hit database.

**Solutions:**

1. **Jitter:** Add randomness to TTL
   ```
   EXPIRE key (300 + random(0, 60))
   ```

2. **Locking:** One process rebuilds, others wait
   ```
   SETNX lock:key "1" EX 10
   # Only winner rebuilds cache
   ```

3. **Early Revalidation:** Refresh before expiration
   ```
   # At 80% of TTL, trigger background refresh
   ```

---

### Best Practices

- Always set TTL on cache entries
- Cache deletion on write, not update (avoid race conditions)
- Monitor cache hit rate (target 90%+)
- Use circuit breakers if cache fails
- Keep cache data small and hot
- Never assume cache has data (fallback to source)
