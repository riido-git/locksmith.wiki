# Lock Acquisition Modes

Locksmith provides two modes for handling lock, semaphore permit, and rate limit acquisition: immediate skip or wait-and-skip.

## Available Modes

| Mode | Behavior |
|------|----------|
| `SKIP_IMMEDIATELY` | Fail instantly if lock is held (default) |
| `WAIT_AND_SKIP` | Wait up to `waitTime` before failing |

## SKIP_IMMEDIATELY (Default)

The default mode tries to acquire the lock once. If it's held, the skip handler is invoked immediately:

```java
@DistributedLock(key = "resource")  // mode defaults to SKIP_IMMEDIATELY
public void accessResource() {
    // If lock is held, LockNotAcquiredException thrown immediately
}

// Explicit declaration
@DistributedLock(key = "resource", mode = AcquisitionMode.SKIP_IMMEDIATELY)
public void accessResource() { }
```

### Timeline

```
Instance A                    Instance B
    │                             │
    ▼                             ▼
 Acquire Lock ───────────────► Try Lock
    │                             │
    │ (executing)                 ▼
    │                         DENIED
    │                             │
    ▼                             ▼
 Release Lock                Skip Handler
```

### When to Use

- High-throughput operations where waiting adds latency
- Fire-and-forget scheduled tasks
- Operations that can be retried by the client
- When you want fast failure

## WAIT_AND_SKIP

This mode waits for the lock to become available before giving up:

```java
@DistributedLock(
    key = "resource",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
public void accessResource() {
    // Waits up to 30 seconds for the lock
    // After 30s, invokes skip handler
}
```

### Timeline

```
Instance A                    Instance B
    │                             │
    ▼                             ▼
 Acquire Lock ───────────────► Try Lock
    │                             │
    │ (executing)                 ▼
    │                         WAITING...
    │                             │
    │ (still executing)           │ (still waiting)
    │                             │
    ▼                             │
 Release Lock ───────────────────►│
                                  ▼
                              ACQUIRED
                                  │
                                  ▼
                              (executing)
```

### Timeout Timeline

```
Instance A                    Instance B
    │                             │
    ▼                             ▼
 Acquire Lock ───────────────► Try Lock
    │                             │
    │ (executing for long time)   ▼
    │                         WAITING...
    │                             │
    │                         ... 30 seconds pass ...
    │                             │
    │                             ▼
    │                         TIMEOUT
    │                             │
    ▼                             ▼
 (still executing)           Skip Handler
```

### When to Use

- Critical operations that should wait for resources
- When throughput matters more than latency
- Operations that are expensive to retry
- User-facing requests that expect completion

## Wait Time Configuration

### Global Default

Set in `application.yml`:

```yaml
locksmith:
  lock:
    wait-time: 60s  # Default wait time for locks
  semaphore:
    wait-time: 60s  # Default wait time for semaphores
  rate-limit:
    wait-time: 60s  # Default wait time for rate limits
```

### Per-Method Override

```java
// Use global default (60s)
@DistributedLock(
    key = "resource",
    mode = AcquisitionMode.WAIT_AND_SKIP
)
public void method1() { }

// Override to 30 seconds
@DistributedLock(
    key = "resource",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
public void method2() { }

// Override to 5 minutes
@DistributedLock(
    key = "resource",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "5m"
)
public void method3() { }
```

## Combining with Skip Handlers

Both modes work with any skip handler:

```java
// Wait then throw exception
@DistributedLock(
    key = "critical",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)  // Throws LockNotAcquiredException after 30s
public void critical() { }

// Wait then return null
@DistributedLock(
    key = "optional",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "5s",
    skipHandler = LockReturnDefaultHandler.class
)
public String optional() { }

// Wait then custom handling
@DistributedLock(
    key = "fallback",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "10s",
    skipHandler = FallbackHandler.class
)
public Data getData() { }
```

## Real-World Examples

### Payment Processing

```java
@Service
public class PaymentService {

    // Critical: wait for lock, fail if timeout
    @DistributedLock(
        key = "#{'payment-' + #orderId}",
        mode = AcquisitionMode.WAIT_AND_SKIP,
        waitTime = "30s"
    )
    public PaymentResult processPayment(String orderId, BigDecimal amount) {
        // Payments are critical - worth waiting for
        return processPaymentInternal(orderId, amount);
    }
}
```

### Cache Refresh

```java
@Service
public class CacheService {

    // Non-critical: skip immediately
    @DistributedLock(
        key = "cache-refresh",
        mode = AcquisitionMode.SKIP_IMMEDIATELY,
        skipHandler = LockReturnDefaultHandler.class
    )
    public void refreshCache() {
        // If another instance is refreshing, skip
        loadDataIntoCache();
    }
}
```

### Report Generation

```java
@Service
public class ReportService {

    // User-facing: wait reasonable time
    @DistributedLock(
        key = "#{'report-' + #reportType}",
        mode = AcquisitionMode.WAIT_AND_SKIP,
        waitTime = "2m"
    )
    public Report generateReport(String reportType) {
        // User is waiting - give it 2 minutes
        return buildReport(reportType);
    }
}
```

### Scheduled Task

```java
@Component
public class ScheduledJobs {

    // Scheduled: skip immediately, don't wait
    @Scheduled(cron = "0 */5 * * * *")  // Every 5 minutes
    @DistributedLock(
        key = "metrics-collection",
        mode = AcquisitionMode.SKIP_IMMEDIATELY,
        skipHandler = LockReturnDefaultHandler.class
    )
    public void collectMetrics() {
        // If still running from last execution, skip this run
        gatherAndStoreMetrics();
    }
}
```

## Performance Considerations

### SKIP_IMMEDIATELY

- **Latency**: Near-zero added latency
- **Throughput**: Maximum throughput
- **Redis calls**: 1 call (tryLock)

### WAIT_AND_SKIP

- **Latency**: Up to `waitTime` added latency
- **Throughput**: Reduced during contention
- **Redis calls**: Multiple (polling or pub/sub)

### Choosing Wait Time

| Scenario | Suggested Wait Time |
|----------|---------------------|
| Quick operations (<1s) | 5-10s |
| Normal operations (1-10s) | 30s |
| Long operations (>10s) | 1-2m |
| Batch/background jobs | 5m+ |

## Thread Interruption

If a thread is interrupted while waiting for a lock:

```java
@DistributedLock(
    key = "resource",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
public void interruptibleTask() {
    // If thread.interrupt() is called while waiting:
    // 1. Waiting stops immediately
    // 2. Thread's interrupted flag is restored
    // 3. Skip handler is invoked
}
```

Locksmith logs a warning:

```
WARN  Thread interrupted while waiting for lock [lock:resource] in [MyService.interruptibleTask]
```

## Next Steps

- [Lock Types](Lock-Types) - Read/Write locks for different access patterns
- [Skip Handlers](Skip-Handlers) - Custom handling when lock acquisition fails
