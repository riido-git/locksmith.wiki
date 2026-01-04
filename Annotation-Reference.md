# Annotation Reference

Complete reference for `@DistributedLock` and related types.

## @DistributedLock

The main annotation for distributed locking.

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DistributedLock {
    String key();
    LockType type() default LockType.REENTRANT;
    LockAcquisitionMode mode() default LockAcquisitionMode.SKIP_IMMEDIATELY;
    String leaseTime() default "";
    String waitTime() default "";
    boolean autoRenew() default false;
    Class<? extends LockSkipHandler> skipHandler() default ThrowExceptionHandler.class;
    LeaseExpirationBehavior onLeaseExpired() default LeaseExpirationBehavior.LOG_WARNING;
}
```

## Attributes

### key (required)

The lock identifier. Supports SpEL expressions.

```java
// Static key
@DistributedLock(key = "my-lock")

// Dynamic key with SpEL
@DistributedLock(key = "#{#userId}")
@DistributedLock(key = "#{'order-' + #orderId}")
@DistributedLock(key = "#{#user.id}")
```

The final Redis key is: `{keyPrefix}{key}`

| Config Prefix | Annotation Key | Redis Key |
|---------------|----------------|-----------|
| `lock:` | `task` | `lock:task` |
| `myapp:` | `user-123` | `myapp:user-123` |
| `lock:` | `#orderId` (="ABC") | `lock:ABC` |

See: [Dynamic Keys with SpEL](Dynamic-Keys-with-SpEL)

---

### type

The type of lock to acquire.

| Value | Description |
|-------|-------------|
| `REENTRANT` | Exclusive lock, same thread can re-enter (default) |
| `READ` | Shared lock, multiple readers allowed |
| `WRITE` | Exclusive lock, blocks readers and writers |

```java
@DistributedLock(key = "resource", type = LockType.REENTRANT)
@DistributedLock(key = "resource", type = LockType.READ)
@DistributedLock(key = "resource", type = LockType.WRITE)
```

See: [Lock Types](Lock-Types)

---

### mode

How to handle lock acquisition.

| Value | Description |
|-------|-------------|
| `SKIP_IMMEDIATELY` | Fail instantly if lock is held (default) |
| `WAIT_AND_SKIP` | Wait up to `waitTime` before failing |

```java
// Fail immediately
@DistributedLock(key = "task", mode = LockAcquisitionMode.SKIP_IMMEDIATELY)

// Wait then fail
@DistributedLock(
    key = "task",
    mode = LockAcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
```

See: [Lock Acquisition Modes](Lock-Acquisition-Modes)

---

### leaseTime

How long the lock is held before auto-release.

| Value | Meaning |
|-------|---------|
| `""` (empty) | Use global config (default) |
| Duration string | Override for this method |

```java
@DistributedLock(key = "task")                    // Uses config default
@DistributedLock(key = "task", leaseTime = "5m")  // 5 minutes
@DistributedLock(key = "task", leaseTime = "30s") // 30 seconds
@DistributedLock(key = "task", leaseTime = "PT1H") // 1 hour (ISO-8601)
```

Duration formats:
- Simple: `500ms`, `30s`, `5m`, `1h`
- ISO-8601: `PT30S`, `PT5M`, `PT1H`

> **Note:** Ignored when `autoRenew = true`

---

### waitTime

How long to wait in `WAIT_AND_SKIP` mode.

| Value | Meaning |
|-------|---------|
| `""` (empty) | Use global config (default) |
| Duration string | Override for this method |

```java
@DistributedLock(
    key = "task",
    mode = LockAcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
```

Only effective when `mode = WAIT_AND_SKIP`.

---

### autoRenew

Enable automatic lease renewal via Redisson's watchdog.

| Value | Description |
|-------|-------------|
| `false` | Use fixed lease time (default) |
| `true` | Auto-extend lock during execution |

```java
@DistributedLock(key = "long-task", autoRenew = true)
```

When enabled:
- `leaseTime` is ignored
- `onLeaseExpired` has no effect
- Lock is held until method completes

See: [Auto-Renew Lease Time](Auto-Renew-Lease-Time)

---

### skipHandler

Handler invoked when lock acquisition fails.

| Value | Description |
|-------|-------------|
| `ThrowExceptionHandler.class` | Throw `LockNotAcquiredException` (default) |
| `ReturnDefaultHandler.class` | Return null/0/false |
| Custom class | Your implementation |

```java
@DistributedLock(key = "task")  // Throws exception
@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
@DistributedLock(key = "task", skipHandler = MyCustomHandler.class)
```

See: [Skip Handlers](Skip-Handlers)

---

### onLeaseExpired

Behavior when execution exceeds lease time.

| Value | Description |
|-------|-------------|
| `LOG_WARNING` | Log a warning message (default) |
| `THROW_EXCEPTION` | Throw `LeaseExpiredException` |
| `IGNORE` | Silently ignore |

```java
@DistributedLock(key = "task", onLeaseExpired = LeaseExpirationBehavior.LOG_WARNING)
@DistributedLock(key = "task", onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION)
@DistributedLock(key = "task", onLeaseExpired = LeaseExpirationBehavior.IGNORE)
```

> **Note:** Has no effect when `autoRenew = true`

See: [Lease Expiration Detection](Lease-Expiration-Detection)

---

## Enums

### LockType

```java
public enum LockType {
    REENTRANT,  // Exclusive, reentrant lock
    READ,       // Shared read lock
    WRITE       // Exclusive write lock
}
```

### LockAcquisitionMode

```java
public enum LockAcquisitionMode {
    SKIP_IMMEDIATELY,  // Fail instantly if locked
    WAIT_AND_SKIP      // Wait up to waitTime
}
```

### LeaseExpirationBehavior

```java
public enum LeaseExpirationBehavior {
    LOG_WARNING,     // Log warning message
    THROW_EXCEPTION, // Throw LeaseExpiredException
    IGNORE           // Do nothing
}
```

---

## Interfaces

### LockSkipHandler

```java
public interface LockSkipHandler {
    /**
     * Handle lock acquisition failure.
     *
     * @param context Information about the lock and method
     * @return Value to return from the method, or throw exception
     */
    Object handle(LockContext context);
}
```

### LockContext

```java
public record LockContext(
    String lockKey,       // Full Redis key
    String methodName,    // Formatted method name
    Method method,        // Reflection Method object
    Object[] args,        // Method arguments
    Class<?> returnType   // Method return type
) { }
```

---

## Exceptions

### LockNotAcquiredException

Thrown by `ThrowExceptionHandler` when lock acquisition fails.

```java
public class LockNotAcquiredException extends RuntimeException {
    public String getLockKey() { }
    public String getMethodName() { }
}
```

### LeaseExpiredException

Thrown when `onLeaseExpired = THROW_EXCEPTION` and execution exceeds lease time.

```java
public class LeaseExpiredException extends RuntimeException {
    public String getLockKey() { }
    public String getMethodName() { }
    public long getLeaseTimeMs() { }
    public long getExecutionTimeMs() { }
}
```

---

## Configuration Properties

```java
public record LocksmithProperties(
    Duration leaseTime,  // Default: 10 minutes
    Duration waitTime,   // Default: 60 seconds
    String keyPrefix     // Default: "lock:"
) { }
```

YAML configuration:

```yaml
locksmith:
  lease-time: 10m
  wait-time: 60s
  key-prefix: "lock:"
```

See: [Configuration](Configuration)

---

## Complete Example

```java
@Service
public class OrderService {

    @DistributedLock(
        key = "#{'order-' + #orderId}",
        type = LockType.REENTRANT,
        mode = LockAcquisitionMode.WAIT_AND_SKIP,
        waitTime = "30s",
        leaseTime = "10m",
        skipHandler = ThrowExceptionHandler.class,
        onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
    )
    public Order processOrder(String orderId) {
        // Process with all options specified
        return doProcess(orderId);
    }

    // Minimal form with defaults
    @DistributedLock(key = "#{'order-' + #orderId}")
    public Order processOrderSimple(String orderId) {
        return doProcess(orderId);
    }
}
```
