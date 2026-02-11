## Redis Sentinel

**Purpose:** High availability solution for Redis providing monitoring, notification, auto-failover, and configuration management.

---

### Core Functions

1. **Monitoring** - Continuously checks master and replica health
2. **Notification** - Alerts when something goes wrong
3. **Auto-failover** - Promotes replica to master if master fails
4. **Configuration provider** - Clients ask Sentinels for current master address

---

### Architecture

- Minimum 3 Sentinel nodes recommended (quorum-based decisions)
- Monitors one or more Redis master-replica sets
- Sentinels communicate with each other and Redis instances

---

### Key Commands

| Command | Purpose |
|---------|---------|
| `SENTINEL monitor <name> <ip> <port> <quorum>` | Add master to monitor |
| `SENTINEL failover <name>` | Manual failover |
| `SENTINEL get-master-addr-by-name <name>` | Get current master address |
| `SENTINEL replicas <name>` | List replicas for master |

---

### Failover Process

1. Sentinel detects master is down (subjective + objective check)
2. Elects leader Sentinel (if quorum agrees)
3. Leader selects best replica (priority, data freshness)
4. Promotes replica to master
5. Reconfigures other replicas to new master
6. Updates clients with new master address

---

### Client Connection

Clients do not connect directly to Redis. They:

1. Connect to Sentinels
2. Request current master address
3. Connect to the returned master
4. Re-query on connection failure

---

### Configuration Example

```
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
```

---

### Best Practices

- Run at least 3 Sentinels on independent machines
- Set `down-after-milliseconds` based on your network latency
- Use `parallel-syncs` to control replica reconnection speed
- Clients must support Sentinel protocol

---

### Limitations

- Not for horizontal scaling (use Cluster for that)
- Failover has brief downtime (seconds)
- Split-brain possible if Sentinels lose quorum
