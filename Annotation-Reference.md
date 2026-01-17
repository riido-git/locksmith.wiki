# Annotation Reference

Complete reference for `@DistributedLock`, `@DistributedSemaphore`, and related types.

---

## @DistributedLock

The main annotation for distributed locking.

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DistributedLock {
    String key();
    LockType type() default LockType.REENTRANT;
    AcquisitionMode mode() default AcquisitionMode.SKIP_IMMEDIATELY;
    String leaseTime() default "";
    String waitTime() default "";
    boolean autoRenew() default false;
    Class<? extends LockSkipHandler> skipHandler() default LockThrowExceptionHandler.class;
    LeaseExpirationBehavior onLeaseExpired() default LeaseExpirationBehavior.LOG_WARNING;
}
```

### Lock Attributes

#### key (required)

The lock identifier. Supports SpEL expressions.

```java
// Static key
@DistributedLock(key = "my-lock")

// Dynamic key with SpEL
@DistributedLock(key = "#{#userId}")
@DistributedLock(key = "#{'order-' + #orderId}")
@DistributedLock(key = "#{#user.id}")
```

The final Redis key is: `{locksmith.lock.key-prefix}{key}`

| Config Prefix | Annotation Key | Redis Key |
|---------------|----------------|-----------|
| `lock:` | `task` | `lock:task` |
| `myapp:` | `user-123` | `myapp:user-123` |
| `lock:` | `#orderId` (="ABC") | `lock:ABC` |

See: [Dynamic Keys with SpEL](Dynamic-Keys-with-SpEL)

---

#### type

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

#### mode

How to handle lock acquisition.

| Value | Description |
|-------|-------------|
| `SKIP_IMMEDIATELY` | Fail instantly if lock is held (default) |
| `WAIT_AND_SKIP` | Wait up to `waitTime` before failing |

```java
// Fail immediately
@DistributedLock(key = "task", mode = AcquisitionMode.SKIP_IMMEDIATELY)

// Wait then fail
@DistributedLock(
    key = "task",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
```

See: [Lock Acquisition Modes](Lock-Acquisition-Modes)

---

#### leaseTime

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

#### waitTime

How long to wait in `WAIT_AND_SKIP` mode.

| Value | Meaning |
|-------|---------|
| `""` (empty) | Use global config (default) |
| Duration string | Override for this method |

```java
@DistributedLock(
    key = "task",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
```

Only effective when `mode = WAIT_AND_SKIP`.

---

#### autoRenew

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

#### skipHandler

Handler invoked when lock acquisition fails. Handlers are resolved as Spring beans first (supporting dependency injection), with reflection fallback.

| Value | Description |
|-------|-------------|
| `LockThrowExceptionHandler.class` | Throw `LockNotAcquiredException` (default) |
| `LockReturnDefaultHandler.class` | Return null/0/false/Optional.empty() |
| Custom class | Your implementation (can be a `@Component`) |

```java
@DistributedLock(key = "task")  // Throws exception
@DistributedLock(key = "task", skipHandler = LockReturnDefaultHandler.class)
@DistributedLock(key = "task", skipHandler = MyCustomHandler.class)  // Can be @Component with DI
```

See: [Skip Handlers](Skip-Handlers)

---

#### onLeaseExpired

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

## @DistributedSemaphore

Annotation for permit-based concurrency control.

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DistributedSemaphore {
    String key();
    int permits() default 1;
    AcquisitionMode mode() default AcquisitionMode.SKIP_IMMEDIATELY;
    String leaseTime() default "";
    String waitTime() default "";
    Class<? extends SemaphoreSkipHandler> skipHandler() default SemaphoreThrowExceptionHandler.class;
    LeaseExpirationBehavior onLeaseExpired() default LeaseExpirationBehavior.LOG_WARNING;
}
```

### Semaphore Attributes

#### key (required)

The semaphore identifier. Supports SpEL expressions.

```java
// Static key
@DistributedSemaphore(key = "api-pool", permits = 5)

// Dynamic key with SpEL
@DistributedSemaphore(key = "#{#userId}", permits = 3)
@DistributedSemaphore(key = "#{'tenant-' + #tenantId}", permits = 10)
```

The final Redis key is: `{locksmith.semaphore.key-prefix}{key}`

See: [Dynamic Keys with SpEL](Dynamic-Keys-with-SpEL)

---

#### permits (required)

Maximum number of concurrent executions allowed.

```java
@DistributedSemaphore(key = "pool", permits = 5)   // 5 concurrent
@DistributedSemaphore(key = "pool", permits = 10)  // 10 concurrent
@DistributedSemaphore(key = "pool", permits = 1)   // 1 concurrent (like a lock)
```

> **Important:** Must be a positive integer. When the same key is used across multiple methods, the `permits` value must be consistent.

---

#### mode

How to handle permit acquisition.

| Value | Description |
|-------|-------------|
| `SKIP_IMMEDIATELY` | Fail instantly if no permit available (default) |
| `WAIT_AND_SKIP` | Wait up to `waitTime` before failing |

```java
// Fail immediately
@DistributedSemaphore(key = "pool", permits = 5, mode = AcquisitionMode.SKIP_IMMEDIATELY)

// Wait then fail
@DistributedSemaphore(
    key = "pool",
    permits = 5,
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
```

See: [Lock Acquisition Modes](Lock-Acquisition-Modes)

---

#### leaseTime

How long a permit is held before auto-release.

| Value | Meaning |
|-------|---------|
| `""` (empty) | Use global config (default) |
| Duration string | Override for this method |

```java
@DistributedSemaphore(key = "pool", permits = 5)                    // Uses config default
@DistributedSemaphore(key = "pool", permits = 5, leaseTime = "5m")  // 5 minutes
@DistributedSemaphore(key = "pool", permits = 5, leaseTime = "30s") // 30 seconds
```

---

#### waitTime

How long to wait in `WAIT_AND_SKIP` mode.

| Value | Meaning |
|-------|---------|
| `""` (empty) | Use global config (default) |
| Duration string | Override for this method |

```java
@DistributedSemaphore(
    key = "pool",
    permits = 5,
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
```

Only effective when `mode = WAIT_AND_SKIP`.

---

#### skipHandler

Handler invoked when permit acquisition fails. Handlers are resolved as Spring beans first (supporting dependency injection), with reflection fallback.

| Value | Description |
|-------|-------------|
| `SemaphoreThrowExceptionHandler.class` | Throw `SemaphoreNotAcquiredException` (default) |
| `SemaphoreReturnDefaultHandler.class` | Return null/0/false/Optional.empty() |
| Custom class | Your implementation (can be a `@Component`) |

```java
@DistributedSemaphore(key = "pool", permits = 5)  // Throws exception
@DistributedSemaphore(key = "pool", permits = 5, skipHandler = SemaphoreReturnDefaultHandler.class)
@DistributedSemaphore(key = "pool", permits = 5, skipHandler = MySemaphoreHandler.class)  // Can be @Component with DI
```

See: [Skip Handlers](Skip-Handlers)

---

#### onLeaseExpired

Behavior when execution exceeds lease time.

| Value | Description |
|-------|-------------|
| `LOG_WARNING` | Log a warning message (default) |
| `THROW_EXCEPTION` | Throw `SemaphoreLeaseExpiredException` |
| `IGNORE` | Silently ignore |

```java
@DistributedSemaphore(key = "pool", permits = 5, onLeaseExpired = LeaseExpirationBehavior.LOG_WARNING)
@DistributedSemaphore(key = "pool", permits = 5, onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION)
@DistributedSemaphore(key = "pool", permits = 5, onLeaseExpired = LeaseExpirationBehavior.IGNORE)
```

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

### AcquisitionMode

Used by both `@DistributedLock` and `@DistributedSemaphore`.

```java
public enum AcquisitionMode {
    SKIP_IMMEDIATELY,  // Fail instantly if locked/no permit
    WAIT_AND_SKIP      // Wait up to waitTime
}
```

### LeaseExpirationBehavior

Used by both `@DistributedLock` and `@DistributedSemaphore`.

```java
public enum LeaseExpirationBehavior {
    LOG_WARNING,     // Log warning message
    THROW_EXCEPTION, // Throw LeaseExpiredException/SemaphoreLeaseExpiredException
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
import in.riido.locksmith.models.LockContext;

public record LockContext(
    String lockKey,       // Full Redis key
    String methodName,    // Formatted method name
    Method method,        // Reflection Method object
    Object[] args,        // Method arguments
    Class<?> returnType   // Method return type
) { }
```

### SemaphoreSkipHandler

```java
public interface SemaphoreSkipHandler {
    /**
     * Handle permit acquisition failure.
     *
     * @param context Information about the semaphore and method
     * @return Value to return from the method, or throw exception
     */
    Object handle(SemaphoreContext context);
}
```

### SemaphoreContext

```java
import in.riido.locksmith.models.SemaphoreContext;

public record SemaphoreContext(
    String semaphoreKey,  // Full Redis key
    String methodName,    // Formatted method name
    Method method,        // Reflection Method object
    Object[] args,        // Method arguments
    Class<?> returnType,  // Method return type
    String permitId       // Permit ID if acquired, null otherwise
) { }
```

---

## Exceptions

### LockNotAcquiredException

Thrown by `LockThrowExceptionHandler` when lock acquisition fails.

```java
public class LockNotAcquiredException extends RuntimeException {
    public String getLockKey() { }
    public String getMethodName() { }
}
```

### LeaseExpiredException

Thrown when `onLeaseExpired = THROW_EXCEPTION` and lock execution exceeds lease time.

```java
public class LeaseExpiredException extends RuntimeException {
    public String getLockKey() { }
    public String getMethodName() { }
    public long getLeaseTimeMs() { }
    public long getExecutionTimeMs() { }
}
```

### SemaphoreNotAcquiredException

Thrown by `SemaphoreThrowExceptionHandler` when permit acquisition fails.

```java
public class SemaphoreNotAcquiredException extends RuntimeException {
    public String getSemaphoreKey() { }
    public String getMethodName() { }
}
```

### SemaphoreLeaseExpiredException

Thrown when `onLeaseExpired = THROW_EXCEPTION` and semaphore execution exceeds lease time.

```java
public class SemaphoreLeaseExpiredException extends RuntimeException {
    public String getSemaphoreKey() { }
    public String getMethodName() { }
    public long getLeaseTimeMs() { }
    public long getExecutionTimeMs() { }
}
```

### SemaphoreConfigurationException

Thrown when semaphore configuration is invalid (e.g., same key with different permits).

```java
public class SemaphoreConfigurationException extends RuntimeException {
    public String getSemaphoreKey() { }
}
```

---

## Configuration Properties

```java
public record LocksmithProperties(
    LockProperties lock,
    SemaphoreProperties semaphore
) { }

public record LockProperties(
    Duration leaseTime,  // Default: 10 minutes
    Duration waitTime,   // Default: 60 seconds
    String keyPrefix,    // Default: "lock:"
    Boolean debug        // Default: false
) { }

public record SemaphoreProperties(
    Duration leaseTime,  // Default: 5 minutes
    Duration waitTime,   // Default: 60 seconds
    String keyPrefix,    // Default: "semaphore:"
    Boolean debug        // Default: false
) { }
```

YAML configuration:

```yaml
locksmith:
  lock:
    lease-time: 10m
    wait-time: 60s
    key-prefix: "lock:"
    debug: false
  semaphore:
    lease-time: 5m
    wait-time: 60s
    key-prefix: "semaphore:"
    debug: false
```

See: [Configuration](Configuration)

---

## Complete Examples

### Lock Example

```java
@Service
public class OrderService {

    @DistributedLock(
        key = "#{'order-' + #orderId}",
        type = LockType.REENTRANT,
        mode = AcquisitionMode.WAIT_AND_SKIP,
        waitTime = "30s",
        leaseTime = "10m",
        skipHandler = LockThrowExceptionHandler.class,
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

### Semaphore Example

```java
@Service
public class ApiService {

    @DistributedSemaphore(
        key = "#{'api-' + #region}",
        permits = 10,
        mode = AcquisitionMode.WAIT_AND_SKIP,
        waitTime = "30s",
        leaseTime = "5m",
        skipHandler = SemaphoreThrowExceptionHandler.class,
        onLeaseExpired = LeaseExpirationBehavior.LOG_WARNING
    )
    public Response callApi(String region) {
        // Call with all options specified
        return doApiCall(region);
    }

    // Minimal form with defaults
    @DistributedSemaphore(key = "api-pool", permits = 5)
    public Response callApiSimple() {
        return doApiCall("default");
    }
}
```
