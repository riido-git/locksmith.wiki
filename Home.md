# Locksmith

**Locksmith** is a Spring Boot starter for Redis-based distributed locking using annotations. It ensures only one instance across all servers executes a method at a time.

## Why Distributed Locking?

In distributed systems, multiple instances of your application run simultaneously. Without coordination, they might:

- Process the same scheduled job multiple times
- Corrupt shared data with concurrent writes
- Overwhelm external APIs with duplicate requests
- Create race conditions in critical business logic

Locksmith solves this by providing a simple `@DistributedLock` annotation that acquires a Redis lock before method execution.

## Features

| Feature | Description |
|---------|-------------|
| [Simple Annotation](Basic-Usage) | Just add `@DistributedLock` to any method |
| [Dynamic Keys](Dynamic-Keys-with-SpEL) | Use SpEL expressions for runtime lock keys |
| [Lock Types](Lock-Types) | Reentrant, Read, and Write locks |
| [Auto-Renew](Auto-Renew-Lease-Time) | Automatic lease extension for long tasks |
| [Acquisition Modes](Lock-Acquisition-Modes) | Skip immediately or wait for lock |
| [Lease Detection](Lease-Expiration-Detection) | Catch methods exceeding lock duration |
| [Skip Handlers](Skip-Handlers) | Custom logic when lock acquisition fails |

## Quick Example

```java
@Service
public class PaymentService {

    @DistributedLock(key = "#{'payment-' + #orderId}")
    public void processPayment(String orderId) {
        // Only one instance processes this order at a time
        // Even if called simultaneously on multiple servers
    }
}
```

## How It Works

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Instance A    │     │   Instance B    │     │   Instance C    │
│                 │     │                 │     │                 │
│ processPayment()│     │ processPayment()│     │ processPayment()│
│       │         │     │       │         │     │       │         │
│       ▼         │     │       ▼         │     │       ▼         │
│  Try Lock ──────┼─────┼───────┼─────────┼─────┼───────┼         │
└────────┼────────┘     └───────┼─────────┘     └───────┼─────────┘
         │                      │                       │
         ▼                      ▼                       ▼
    ┌─────────────────────────────────────────────────────────┐
    │                         Redis                           │
    │                                                         │
    │   Lock: payment-order123                                │
    │   Holder: Instance A                                    │
    │   TTL: 10 minutes                                       │
    │                                                         │
    └─────────────────────────────────────────────────────────┘
         │                      │                       │
         ▼                      ▼                       ▼
    ┌─────────┐           ┌─────────┐             ┌─────────┐
    │ACQUIRED │           │ DENIED  │             │ DENIED  │
    │Execute  │           │ Skip or │             │ Skip or │
    │ Method  │           │  Wait   │             │  Wait   │
    └─────────┘           └─────────┘             └─────────┘
```

1. Method with `@DistributedLock` is called
2. Locksmith intercepts and tries to acquire a Redis lock
3. If acquired: execute method, then release lock
4. If not acquired: invoke skip handler (throw exception, return null, custom logic)

## Requirements

- Java 17 or higher
- Spring Boot 4.0 or higher
- Redis server
- Redisson 4.0 or higher

## Getting Started

1. **[Installation](Installation)** - Add dependencies to your project
2. **[Configuration](Configuration)** - Set up Redis and defaults
3. **[Basic Usage](Basic-Usage)** - Your first distributed lock

## Wiki Pages

### Core Concepts
- [Installation](Installation)
- [Configuration](Configuration)
- [Basic Usage](Basic-Usage)
- [Annotation Reference](Annotation-Reference)

### Features
- [Dynamic Keys with SpEL](Dynamic-Keys-with-SpEL)
- [Lock Acquisition Modes](Lock-Acquisition-Modes)
- [Lock Types](Lock-Types)
- [Auto-Renew Lease Time](Auto-Renew-Lease-Time)
- [Lease Expiration Detection](Lease-Expiration-Detection)
- [Skip Handlers](Skip-Handlers)

### Help
- [Troubleshooting](Troubleshooting)

## License

Apache License 2.0
