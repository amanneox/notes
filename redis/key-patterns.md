## Redis Key Naming Patterns

---

### 1. Flat Pattern

Simple keys without structure:

```
user1
product1
session_abc123
```

Best for: Small datasets, simple lookups

---

### 2. Hierarchical Pattern

Colon-separated namespace for organization:

```
user:100
user:100:profile
product:500:details
cart:user:100:items
```

Best for: Organizing related data, easier scanning

---

### Querying with Patterns

| Pattern | Matches |
|---------|---------|
| `user:*` | All user keys |
| `user:100:*` | All sub-keys for user 100 |
| `*:email` | Any key ending with email |

Note: `KEYS` is blocking. Use `SCAN` in production.

---

### Best Practices

- Keep keys short - long keys consume more memory
- Use consistent delimiters (prefer `:`)
- Include data type when helpful: `user:100:json`, `count:visits:int`
- Always set `EXPIRE` on temporary keys:
  ```
  EXPIRE tmp:upload:abc 3600
  ```
- Never leave keys without expiration unless truly permanent
