# Programmatic Templates

While annotations provide a declarative approach, sometimes you need programmatic control over lock and semaphore operations. Locksmith provides template classes for these scenarios.

## When to Use Templates

Use the programmatic API when:

- Lock/semaphore keys are determined at runtime in complex ways
- You need fine-grained control over acquisition and release timing
- Annotations don't fit your use case (e.g., non-method boundaries)
- You want to conditionally acquire locks based on runtime state

## LocksmithLockTemplate

The `LocksmithLockTemplate` provides programmatic access to distributed locks.

### Injection

Both templates are auto-configured and can be injected:

```java
@Service
public class MyService {

    private final LocksmithLockTemplate lockTemplate;

    public MyService(LocksmithLockTemplate lockTemplate) {
        this.lockTemplate = lockTemplate;
    }
}
```

### Simple Usage

#### Try-Finally Pattern

```java
if (lockTemplate.tryLock("my-resource")) {
    try {
        // Critical section - only one instance executes this
        processResource();
    } finally {
        lockTemplate.unlock("my-resource");
    }
} else {
    // Lock not acquired - handle accordingly
    log.info("Resource is busy");
}
```

#### Callback Pattern (Recommended)

The callback pattern ensures the lock is always released, even if an exception occurs:

```java
String result = lockTemplate.executeWithLock("my-resource", () -> {
    // Critical section
    return processResource();
});

if (result == null) {
    // Lock was not acquired
    log.info("Could not acquire lock");
}
```

#### Check Lock Status

```java
boolean isLocked = lockTemplate.isLocked("my-resource");
```

### Builder API for Advanced Options

Use the builder when you need custom timing, lock types, or auto-renewal:

#### Custom Wait and Lease Time

```java
boolean acquired = lockTemplate.forKey("my-resource")
    .waitTime(Duration.ofSeconds(5))    // Wait up to 5 seconds
    .leaseTime(Duration.ofMinutes(2))   // Hold for up to 2 minutes
    .tryLock();
```

#### Lock Types

```java
// Read lock - multiple readers allowed
lockTemplate.forKey("shared-data")
    .lockType(LockType.READ)
    .execute(() -> readData());

// Write lock - exclusive access
lockTemplate.forKey("shared-data")
    .lockType(LockType.WRITE)
    .execute(() -> writeData());
```

#### Auto-Renewal

For long-running operations where you can't predict the duration:

```java
String result = lockTemplate.forKey("long-running-job")
    .autoRenew()  // Lock will be automatically renewed while held
    .execute(() -> {
        // Long-running operation - lock won't expire
        return processLargeDataset();
    });
```

#### Full Builder Example

```java
boolean acquired = lockTemplate.forKey("my-resource")
    .waitTime(Duration.ofSeconds(10))
    .leaseTime(Duration.ofMinutes(5))
    .lockType(LockType.WRITE)
    .tryLock();

if (acquired) {
    try {
        // Do work
    } finally {
        lockTemplate.forKey("my-resource")
            .lockType(LockType.WRITE)
            .unlock();
    }
}
```

## LocksmithSemaphoreTemplate

The `LocksmithSemaphoreTemplate` provides programmatic access to distributed semaphores.

### Injection

```java
@Service
public class ApiService {

    private final LocksmithSemaphoreTemplate semaphoreTemplate;

    public ApiService(LocksmithSemaphoreTemplate semaphoreTemplate) {
        this.semaphoreTemplate = semaphoreTemplate;
    }
}
```

### Simple Usage

#### Try-Finally Pattern

```java
// Limit to 5 concurrent executions across all instances
String permitId = semaphoreTemplate.tryAcquirePermit("api-calls", 5);
if (permitId != null) {
    try {
        // At most 5 instances execute this simultaneously
        callExternalApi();
    } finally {
        semaphoreTemplate.releasePermit("api-calls", permitId);
    }
} else {
    // No permit available
    log.info("API rate limit reached");
}
```

#### Callback Pattern (Recommended)

```java
String result = semaphoreTemplate.executeWithPermit("api-calls", 5, () -> {
    // At most 5 concurrent executions
    return callExternalApi();
});

if (result == null) {
    // Permit was not acquired
    log.info("Rate limit reached");
}
```

### Builder API for Advanced Options

#### Custom Wait and Lease Time

```java
String permitId = semaphoreTemplate.forKey("api-calls", 5)
    .waitTime(Duration.ofSeconds(30))   // Wait up to 30 seconds for a permit
    .leaseTime(Duration.ofMinutes(1))   // Permit expires after 1 minute
    .tryAcquire();
```

#### Execute with Custom Timing

```java
String result = semaphoreTemplate.forKey("api-calls", 5)
    .waitTime(Duration.ofSeconds(10))
    .leaseTime(Duration.ofMinutes(2))
    .execute(() -> {
        return callExternalApi();
    });
```

## Key Prefixes

Both templates automatically apply the configured key prefixes. For example:

```yaml
locksmith:
  lock:
    key-prefix: "myapp:lock:"
  semaphore:
    key-prefix: "myapp:sem:"
```

When you call `lockTemplate.tryLock("orders")`, the actual Redis key will be `myapp:lock:orders`.

## Thread Safety

Both templates are thread-safe and can be safely shared across threads. They are also compatible with virtual threads (Project Loom).

## Comparison: Annotations vs Templates

| Feature | Annotations | Templates |
|---------|:-----------:|:---------:|
| Declarative | Yes | No |
| Dynamic keys at runtime | Via SpEL | Full control |
| Fine-grained timing control | Limited | Full control |
| Non-method boundaries | No | Yes |
| Automatic resource cleanup | Yes | With callback pattern |
| Code readability | High | Medium |

### When to Use Each

**Use annotations** (`@DistributedLock`, `@DistributedSemaphore`) for:
- Method-level locking with known keys
- Simple SpEL expressions for dynamic keys
- Clean, declarative code

**Use templates** (`LocksmithLockTemplate`, `LocksmithSemaphoreTemplate`) for:
- Complex key generation logic
- Conditional locking based on runtime state
- Non-method boundaries (e.g., within loops, across method calls)
- Maximum control over timing and behavior

## See Also

- [Distributed Locks](Distributed-Locks) - Annotation-based locking
- [Distributed Semaphores](Distributed-Semaphores) - Annotation-based semaphores
- [Lock Types](Lock-Types) - REENTRANT, READ, and WRITE locks
- [Auto-Renew Lease Time](Auto-Renew-Lease-Time) - Automatic lease extension
- [Configuration](Configuration) - Configure defaults and key prefixes