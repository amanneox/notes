## Why Use a Message Queue?

**Problem:** Synchronous service communication wastes resources. When Service A calls Service B, it waits idle until B responds. This creates tight coupling and poor resource utilization.

**Solution:** Message queues enable asynchronous communication. Service A publishes a message and continues. Service B processes when ready.

---

### Benefits

- **Decoupling** - Services do not need to know about each other
- **Scalability** - Add more consumers without changing producers
- **Resilience** - Messages persist even if consumers are down
- **Load leveling** - Absorb traffic spikes without overwhelming backends
- **Reliability** - Failed processing can be retried

---

## RabbitMQ

- Uses AMQP (Advanced Message Queuing Protocol)
- Dedicated message broker
- Push-based (broker pushes messages to consumers)
- Framework agnostic (works with any language)
- Higher throughput (purpose-built for messaging)
- Complete feature set (routing, exchanges, dead letter queues)

### Best for

- Multi-language environment
- Complex routing logic needed
- Highest throughput required
- Mature ecosystem preferred

---

## BullMQ

- Redis-based (uses Redis as backend)
- Job queue library (not a standalone broker)
- Pull-based (workers poll Redis for jobs)
- TypeScript/Node.js focused
- Simpler feature set
- Minimal infrastructure (no extra broker to maintain)

### Best for

- Already using Redis
- TypeScript/Node.js stack
- Simple job queues sufficient
- Want minimal infrastructure

---

### Key Trade-off

RabbitMQ is a complete message broker. BullMQ is a job queue library that uses Redis as its backend. Choose based on your complexity needs and existing infrastructure.
