# Skip Handlers

Skip handlers define what happens when a lock cannot be acquired. Locksmith provides built-in handlers and supports custom implementations.

## How It Works

When lock acquisition fails:

1. Locksmith creates a `LockContext` with method details
2. The configured skip handler's `handle()` method is invoked
3. The handler returns a value (or throws an exception)
4. That value becomes the method's return value

```
Lock Acquisition Failed
         │
         ▼
   ┌─────────────┐
   │ LockContext │
   │ - lockKey   │
   │ - method    │
   │ - args      │
   │ - returnType│
   └─────────────┘
         │
         ▼
   ┌─────────────┐
   │ SkipHandler │
   │  .handle()  │
   └─────────────┘
         │
         ▼
   Return Value or Exception
```

## Built-in Handlers

### ThrowExceptionHandler (Default)

Throws `LockNotAcquiredException`:

```java
@DistributedLock(key = "task")  // Uses ThrowExceptionHandler by default
public void task() { }

// Equivalent to:
@DistributedLock(key = "task", skipHandler = ThrowExceptionHandler.class)
public void task() { }
```

Calling code must handle the exception:

```java
try {
    service.task();
} catch (LockNotAcquiredException e) {
    log.warn("Lock not acquired: {}", e.getLockKey());
    // Retry, return cached value, etc.
}
```

### ReturnDefaultHandler

Returns type-appropriate default values:

```java
@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
public String getData() {
    return fetchData();
}
// If lock not acquired: returns null
```

Default values by type:

| Return Type | Default Value |
|-------------|---------------|
| Objects | `null` |
| `boolean` / `Boolean` | `false` |
| `byte` / `Byte` | `0` |
| `short` / `Short` | `0` |
| `int` / `Integer` | `0` |
| `long` / `Long` | `0L` |
| `float` / `Float` | `0.0f` |
| `double` / `Double` | `0.0` |
| `char` / `Character` | `'\0'` |
| `void` | `null` |

Examples:

```java
@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
public List<User> getUsers() { }  // Returns null

@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
public int getCount() { }  // Returns 0

@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
public boolean isEnabled() { }  // Returns false

@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
public void process() { }  // Returns null (void)
```

## LockContext

The context passed to skip handlers:

```java
public record LockContext(
    String lockKey,      // Full Redis key: "lock:my-task"
    String methodName,   // Formatted: "MyService.myMethod"
    Method method,       // java.lang.reflect.Method
    Object[] args,       // Method arguments
    Class<?> returnType  // Method return type
) { }
```

## Custom Skip Handlers

Implement `LockSkipHandler` for custom behavior:

```java
public interface LockSkipHandler {
    Object handle(LockContext context);
}
```

### Example: Fallback Value

```java
public class FallbackValueHandler implements LockSkipHandler {

    @Override
    public Object handle(LockContext context) {
        if (context.returnType() == List.class) {
            return Collections.emptyList();
        }
        if (context.returnType() == Optional.class) {
            return Optional.empty();
        }
        return null;
    }
}

@DistributedLock(key = "users", skipHandler = FallbackValueHandler.class)
public List<User> getUsers() {
    return userRepository.findAll();
}
// If lock not acquired: returns empty list instead of null
```

### Example: Cached Value

```java
public class CachedValueHandler implements LockSkipHandler {

    private final Cache cache;

    public CachedValueHandler(Cache cache) {
        this.cache = cache;
    }

    @Override
    public Object handle(LockContext context) {
        String cacheKey = context.lockKey();
        return cache.get(cacheKey);
    }
}
```

> **Note:** Custom handlers are instantiated via reflection using a no-arg constructor. For dependency injection, see "Spring Integration" below.

### Example: Alerting

```java
public class AlertingHandler implements LockSkipHandler {

    private static final Logger log = LoggerFactory.getLogger(AlertingHandler.class);

    @Override
    public Object handle(LockContext context) {
        // Log for monitoring
        log.warn("Lock acquisition failed: {} for method {}",
            context.lockKey(), context.methodName());

        // Send metric
        Metrics.counter("lock.acquisition.failed",
            "key", context.lockKey()).increment();

        // Still throw exception
        throw new LockNotAcquiredException(context.lockKey(), context.methodName());
    }
}
```

### Example: Retry with Delay

```java
public class RetryHandler implements LockSkipHandler {

    @Override
    public Object handle(LockContext context) {
        throw new RetryableException("Lock not acquired, retry later");
    }
}

// Used with @Retryable
@Retryable(value = RetryableException.class, maxAttempts = 3, backoff = @Backoff(delay = 1000))
@DistributedLock(key = "task", skipHandler = RetryHandler.class)
public void task() { }
```

### Example: Method-Specific Logic

```java
public class SmartHandler implements LockSkipHandler {

    @Override
    public Object handle(LockContext context) {
        String methodName = context.method().getName();

        switch (methodName) {
            case "getUsers":
                return Collections.emptyList();
            case "getCount":
                return 0;
            case "isEnabled":
                return false;
            default:
                throw new LockNotAcquiredException(
                    context.lockKey(), context.methodName());
        }
    }
}
```

### Example: Using Method Arguments

```java
public class ArgumentAwareHandler implements LockSkipHandler {

    @Override
    public Object handle(LockContext context) {
        Object[] args = context.args();

        if (args.length > 0 && args[0] instanceof String userId) {
            log.warn("Could not acquire lock for user: {}", userId);
            return getCachedUserData(userId);
        }

        return null;
    }

    private Object getCachedUserData(String userId) {
        // Fetch from cache
        return null;
    }
}
```

## Spring Integration

For handlers that need Spring beans, use `@Component`:

```java
@Component
public class SpringAwareHandler implements LockSkipHandler {

    private final CacheManager cacheManager;
    private final MetricRegistry metrics;

    public SpringAwareHandler(CacheManager cacheManager, MetricRegistry metrics) {
        this.cacheManager = cacheManager;
        this.metrics = metrics;
    }

    @Override
    public Object handle(LockContext context) {
        metrics.counter("lock.skipped").increment();
        Cache cache = cacheManager.getCache("fallback");
        return cache.get(context.lockKey(), context.returnType());
    }
}
```

> **Current Limitation:** Locksmith instantiates handlers via reflection. For Spring integration, create a static holder or use a lookup pattern.

## Real-World Patterns

### Pattern: Graceful Degradation

```java
public class GracefulDegradationHandler implements LockSkipHandler {

    @Override
    public Object handle(LockContext context) {
        log.info("Gracefully degrading {} due to lock contention",
            context.methodName());

        // Return stale data, cached value, or partial result
        return getStaleData(context);
    }

    private Object getStaleData(LockContext context) {
        // Implementation
        return null;
    }
}
```

### Pattern: Circuit Breaker Integration

```java
public class CircuitBreakerHandler implements LockSkipHandler {

    private final CircuitBreaker circuitBreaker;

    @Override
    public Object handle(LockContext context) {
        // Trip circuit breaker after repeated failures
        circuitBreaker.recordFailure();

        if (circuitBreaker.isOpen()) {
            return getFallback(context);
        }

        throw new LockNotAcquiredException(context.lockKey(), context.methodName());
    }
}
```

### Pattern: Queue for Later

```java
public class QueueForLaterHandler implements LockSkipHandler {

    private final Queue<Runnable> retryQueue;

    @Override
    public Object handle(LockContext context) {
        // Queue the operation for later retry
        retryQueue.add(() -> {
            // Re-invoke the method
        });

        log.info("Queued {} for later execution", context.methodName());
        return null;
    }
}
```

## Best Practices

### 1. Choose Handler Based on Use Case

| Scenario | Handler |
|----------|---------|
| Critical operations | `ThrowExceptionHandler` |
| Scheduled jobs | `ReturnDefaultHandler` |
| User-facing with fallback | Custom handler |
| Monitoring required | Custom handler with metrics |

### 2. Keep Handlers Fast

```java
// Good - fast
public Object handle(LockContext context) {
    return cachedValue;
}

// Bad - slow
public Object handle(LockContext context) {
    return expensiveRemoteCall();  // Don't do this!
}
```

### 3. Handle All Return Types

```java
public Object handle(LockContext context) {
    Class<?> type = context.returnType();

    if (type == void.class) return null;
    if (type == Optional.class) return Optional.empty();
    if (List.class.isAssignableFrom(type)) return Collections.emptyList();
    if (Map.class.isAssignableFrom(type)) return Collections.emptyMap();
    // ... handle other types

    return null;  // Fallback
}
```

### 4. Log Appropriately

```java
public Object handle(LockContext context) {
    // INFO for expected skips
    log.info("Skipping {} - lock held", context.methodName());

    // WARN for unexpected situations
    log.warn("Could not acquire critical lock: {}", context.lockKey());

    return null;
}
```

## Next Steps

- [Annotation Reference](Annotation-Reference) - Complete attribute documentation
- [Troubleshooting](Troubleshooting) - Common issues and solutions
