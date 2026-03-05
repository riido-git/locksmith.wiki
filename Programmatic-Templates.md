# Programmatic Templates

While annotations provide a declarative approach, sometimes you need programmatic control over lock, semaphore, and rate limit operations. Locksmith provides template classes for these scenarios.

## When to Use Templates

Use the programmatic API when:

- Lock/semaphore/rate limit keys are determined at runtime in complex ways
- You need fine-grained control over acquisition and release timing
- Annotations don't fit your use case (e.g., non-method boundaries)
- You want to conditionally acquire locks or check rate limits based on runtime state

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

### Try-with-resources (Recommended)

Use `tryLock()` to get a `LockHandle` that auto-releases on close:

```java
try (LockHandle handle = lockTemplate.withKey("my-resource").tryLock()) {
    if (handle.isAcquired()) {
        // Critical section - lock auto-released on close
        processResource();
    } else {
        log.info("Resource is busy");
    }
}
```

### Callback Pattern

The callback pattern acquires the lock, executes your code, and releases automatically:

```java
String result = lockTemplate.withKey("my-resource").execute(() -> {
    // Critical section
    return processResource();
});

if (result == null) {
    // Lock was not acquired
    log.info("Could not acquire lock");
}
```

### Check Lock Status

```java
boolean isLocked = lockTemplate.isLocked("my-resource");
```

### Custom Wait and Lease Time

```java
try (LockHandle handle = lockTemplate.withKey("my-resource")
        .waitTime(Duration.ofSeconds(5))
        .leaseTime(Duration.ofMinutes(2))
        .tryLock()) {
    if (handle.isAcquired()) {
        // Work with custom timing
    }
}
```

### Lock Types

```java
// Read lock - multiple readers allowed
lockTemplate.withKey("shared-data")
    .lockType(LockType.READ)
    .execute(() -> readData());

// Write lock - exclusive access
lockTemplate.withKey("shared-data")
    .lockType(LockType.WRITE)
    .execute(() -> writeData());
```

### Auto-Renewal

For long-running operations where you can't predict the duration:

```java
String result = lockTemplate.withKey("long-running-job")
    .autoRenew()  // Lock will be automatically renewed while held
    .execute(() -> {
        // Long-running operation - lock won't expire
        return processLargeDataset();
    });
```

### Full Builder Example

```java
try (LockHandle handle = lockTemplate.withKey("my-resource")
        .waitTime(Duration.ofSeconds(10))
        .leaseTime(Duration.ofMinutes(5))
        .lockType(LockType.WRITE)
        .tryLock()) {
    if (handle.isAcquired()) {
        // Critical section - lock auto-released on close
    }
}
```

### Manual Unlock

For cases where you need to unlock outside of try-with-resources:

```java
lockTemplate.unlock("my-resource");
lockTemplate.unlock("my-resource", LockType.READ);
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

### Try-with-resources (Recommended)

Use `tryAcquire()` to get a `PermitHandle` that auto-releases on close:

```java
// Limit to 5 concurrent executions across all instances
try (PermitHandle handle = semaphoreTemplate.withKey("api-calls")
        .permits(5)
        .tryAcquire()) {
    if (handle.isAcquired()) {
        // At most 5 instances execute this simultaneously
        callExternalApi();
    } else {
        log.info("API rate limit reached");
    }
}
```

### Callback Pattern

```java
String result = semaphoreTemplate.withKey("api-calls")
    .permits(5)
    .execute(() -> {
        // At most 5 concurrent executions
        return callExternalApi();
    });

if (result == null) {
    // Permit was not acquired
    log.info("Rate limit reached");
}
```

### Custom Wait and Lease Time

```java
try (PermitHandle handle = semaphoreTemplate.withKey("api-calls")
        .permits(5)
        .waitTime(Duration.ofSeconds(30))
        .leaseTime(Duration.ofMinutes(1))
        .tryAcquire()) {
    if (handle.isAcquired()) {
        callExternalApi();
    }
}
```

### Execute with Custom Timing

```java
String result = semaphoreTemplate.withKey("api-calls")
    .permits(5)
    .waitTime(Duration.ofSeconds(10))
    .leaseTime(Duration.ofMinutes(2))
    .execute(() -> {
        return callExternalApi();
    });
```

### Manual Release

For cases where you need to release a permit outside of try-with-resources:

```java
semaphoreTemplate.releasePermit("api-calls", permitId);
```

## LocksmithRateLimitTemplate

The `LocksmithRateLimitTemplate` provides programmatic access to distributed rate limiters.

### Injection

```java
@Service
public class ApiService {

    private final LocksmithRateLimitTemplate rateLimitTemplate;

    public ApiService(LocksmithRateLimitTemplate rateLimitTemplate) {
        this.rateLimitTemplate = rateLimitTemplate;
    }
}
```

### Try-Acquire Pattern

```java
// Check if rate limit allows the request (10 permits per second by default)
if (rateLimitTemplate.withKey("api-endpoint").tryAcquire()) {
    // Within rate limit
    processRequest();
} else {
    // Rate limit exceeded
    log.info("Rate limit exceeded");
}
```

### Callback Pattern

The callback pattern provides cleaner code:

```java
String result = rateLimitTemplate.withKey("api-endpoint").execute(() -> {
    // Rate limited operation
    return processRequest();
});

if (result == null) {
    // Rate limit was exceeded
    log.info("Rate limited");
}
```

### Custom Permits and Interval

```java
boolean acquired = rateLimitTemplate.withKey("api-endpoint")
    .permits(100)                        // 100 requests
    .interval(Duration.ofMinutes(1))     // per minute
    .tryAcquire();
```

### Rate Types

```java
// Overall - shared across all instances (default)
rateLimitTemplate.withKey("global-api")
    .permits(100)
    .interval(Duration.ofMinutes(1))
    .rateType(RateType.OVERALL)
    .execute(() -> callApi());

// Per-client - each instance gets its own quota
rateLimitTemplate.withKey("instance-api")
    .permits(100)
    .interval(Duration.ofMinutes(1))
    .rateType(RateType.PER_CLIENT)
    .execute(() -> callApi());
```

### Wait for Permit

```java
boolean acquired = rateLimitTemplate.withKey("api-endpoint")
    .permits(100)
    .interval(Duration.ofMinutes(1))
    .waitTime(Duration.ofSeconds(5))  // Wait up to 5 seconds for a permit
    .tryAcquire();
```

### Full Builder Example

```java
String result = rateLimitTemplate.withKey("user-api")
    .permits(100)
    .interval(Duration.ofMinutes(1))
    .rateType(RateType.OVERALL)
    .waitTime(Duration.ofSeconds(5))
    .execute(() -> {
        return processUserRequest();
    });
```

## Key Prefixes

All templates automatically apply the configured key prefixes. For example:

```yaml
locksmith:
  lock:
    key-prefix: "myapp:lock:"
  semaphore:
    key-prefix: "myapp:sem:"
  rate-limit:
    key-prefix: "myapp:rl:"
```

- `lockTemplate.withKey("orders").tryLock()` → Redis key: `myapp:lock:orders`
- `semaphoreTemplate.withKey("pool").permits(5).tryAcquire()` → Redis key: `myapp:sem:pool`
- `rateLimitTemplate.withKey("api").tryAcquire()` → Redis key: `myapp:rl:api`

## Thread Safety

All templates are thread-safe and can be safely shared across threads. They are also compatible with virtual threads (Project Loom).

## Comparison: Annotations vs Templates

| Feature | Annotations | Templates |
|---------|:-----------:|:---------:|
| Declarative | Yes | No |
| Dynamic keys at runtime | Via SpEL | Full control |
| Fine-grained timing control | Limited | Full control |
| Non-method boundaries | No | Yes |
| Automatic resource cleanup | Yes | With try-with-resources or callback |
| Code readability | High | Medium |

### When to Use Each

**Use annotations** (`@DistributedLock`, `@DistributedSemaphore`, `@RateLimit`) for:
- Method-level locking/rate limiting with known keys
- Simple SpEL expressions for dynamic keys
- Clean, declarative code

**Use templates** (`LocksmithLockTemplate`, `LocksmithSemaphoreTemplate`, `LocksmithRateLimitTemplate`) for:
- Complex key generation logic
- Conditional locking/rate limiting based on runtime state
- Non-method boundaries (e.g., within loops, across method calls)
- Maximum control over timing and behavior

## See Also

- [Distributed Locks](Distributed-Locks) - Annotation-based locking
- [Distributed Semaphores](Distributed-Semaphores) - Annotation-based semaphores
- [Rate Limiting](Rate-Limiting) - Annotation-based rate limiting
- [Lock Types](Lock-Types) - REENTRANT, READ, and WRITE locks
- [Auto-Renew Lease Time](Auto-Renew-Lease-Time) - Automatic lease extension
- [Configuration](Configuration) - Configure defaults and key prefixes
