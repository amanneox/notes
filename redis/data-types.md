## Redis Data Types

Redis is a data structure store, not just a key-value store. Choosing the right type matters for performance and correctness.

---

### 1. String

Simple key-value, max 512 MB.

```
SET user:100 "john"
GET user:100
INCR view_count
MGET user:100 user:101 user:102
```

Use for: Caching, counters, session data, simple values

---

### 2. List

Linked list, ordered, duplicates allowed.

```
LPUSH queue:jobs "job_1"
RPUSH queue:jobs "job_2"
LPOP queue:jobs
LRANGE queue:jobs 0 -1
```

Use for: Queues, timelines, activity feeds

---

### 3. Set

Unordered collection, unique elements.

```
SADD tags:post:500 "redis" "database" "cache"
SISMEMBER tags:post:500 "redis"
SINTER tags:post:500 tags:post:501
SUNION user:100:friends user:101:friends
```

Use for: Tags, relationships, uniqueness checks

---

### 4. Sorted Set

Set with scores, ordered by score.

```
ZADD leaderboard 100 "player_a"
ZADD leaderboard 250 "player_b"
ZRANGE leaderboard 0 9 WITHSCORES
ZREVRANK leaderboard "player_a"
```

Use for: Leaderboards, time-series data, rate limiting

---

### 5. Hash

Field-value pairs within a key.

```
HSET user:100 name "john" age "30" city "nyc"
HGET user:100 name
HGETALL user:100
HMSET user:101 name "jane" age "25"
HINCRBY user:100 login_count 1
```

Use for: Objects, user profiles, configurations

---

### 6. Bitmap

Bit-level operations on strings.

```
SETBIT online:2024-01-15 42 1
GETBIT online:2024-01-15 42
BITCOUNT online:2024-01-15
```

Use for: Daily active users, presence tracking, feature flags

---

### 7. HyperLogLog

Probabilistic unique count, fixed memory.

```
PFADD visitors:page:home "user_a"
PFADD visitors:page:home "user_b"
PFCOUNT visitors:page:home
```

Use for: Cardinality estimation, massive scale unique counts

---

### 8. Stream

Append-only log, consumer groups.

```
XADD events:* "*" type "login" user_id "100"
XRANGE events:0 - +
XREAD COUNT 10 STREAMS events 0
```

Use for: Event sourcing, message queues, audit logs

---

### 9. Geospatial

Coordinates and radius queries.

```
GEOADD cities 13.361389 38.115556 "palermo"
GEODIST cities "palermo" "catania"
GEORADIUS cities 15 37 200 km
```

Use for: Location-based services, nearby search

---

### Choosing Guide

| Need | Type |
|------|------|
| Simple value | String |
| Queue | List |
| Unique items | Set |
| Ranked data | Sorted Set |
| Object/Entity | Hash |
| Massive unique count | HyperLogLog |
| Event log | Stream |
| Coordinates | Geospatial |
| Boolean flags | Bitmap |
