# Lease Expiration Detection

Locksmith can detect when a method's execution time exceeds the configured lease duration, which may indicate the lock or semaphore permit expired during execution. This feature is available for both `@DistributedLock` and `@DistributedSemaphore`.

## The Problem

Consider this scenario:

```java
@DistributedLock(key = "task", leaseTime = "5m")
public void longTask() {
    step1();  // 2 minutes
    step2();  // 3 minutes
    step3();  // 2 minutes - LOCK EXPIRED!
    step4();  // Another instance might be running now
}
```

After 5 minutes, the lock expires in Redis. Another instance can acquire it, leading to concurrent execution.

## Detection Behavior

Locksmith checks execution time after your method completes and compares it to the lease time:

```java
@DistributedLock(
    key = "task",
    leaseTime = "5m",
    onLeaseExpired = LeaseExpirationBehavior.LOG_WARNING  // default
)
public void task() {
    // Takes 7 minutes to complete
}
// After completion: "Lock lease may have expired during execution..."
```

## Behavior Options

| Behavior | Action |
|----------|--------|
| `LOG_WARNING` | Log a warning message (default) |
| `THROW_EXCEPTION` | Throw `LeaseExpiredException` after method completes |
| `IGNORE` | Silently ignore |

### LOG_WARNING (Default)

Logs a warning when execution exceeds lease time:

```java
@DistributedLock(key = "task", leaseTime = "5m")
public void task() {
    // Takes 7 minutes
}
```

Log output:
```
WARN  Lock [lock:task] lease may have expired during execution of [MyService.task].
      Lease time: 300000ms, Execution time: 420000ms.
      Consider increasing the lease time.
```

### THROW_EXCEPTION

Throws `LeaseExpiredException` after the method completes successfully:

```java
@DistributedLock(
    key = "critical-task",
    leaseTime = "10m",
    onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
)
public void criticalTask() {
    // Takes 15 minutes
}
// Throws LeaseExpiredException after completion
```

Handle the exception:

```java
try {
    service.criticalTask();
} catch (LeaseExpiredException e) {
    log.error("Lock expired during execution!");
    log.error("Method: {}", e.getMethodName());
    log.error("Lock key: {}", e.getLockKey());
    log.error("Lease time: {}ms", e.getLeaseTimeMs());
    log.error("Execution time: {}ms", e.getExecutionTimeMs());

    // Compensating actions
    rollbackChanges();
    notifyAdmin();
}
```

### IGNORE

Silently ignores lease expiration:

```java
@DistributedLock(
    key = "best-effort",
    leaseTime = "5m",
    onLeaseExpired = LeaseExpirationBehavior.IGNORE
)
public void bestEffort() {
    // No warning or exception even if exceeds lease time
}
```

## LeaseExpiredException

The exception provides details about the expiration:

```java
public class LeaseExpiredException extends RuntimeException {

    public String getLockKey() { }        // e.g., "lock:task"
    public String getMethodName() { }     // e.g., "MyService.task"
    public long getLeaseTimeMs() { }      // e.g., 300000 (5 minutes)
    public long getExecutionTimeMs() { }  // e.g., 420000 (7 minutes)
}
```

## Real-World Examples

### Critical Financial Operations

```java
@Service
public class PaymentService {

    @DistributedLock(
        key = "#{'payment-' + #orderId}",
        leaseTime = "5m",
        onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
    )
    public PaymentResult processPayment(String orderId) {
        // If this takes > 5 minutes, we need to know
        return executePayment(orderId);
    }
}

// Controller
@PostMapping("/payments/{orderId}")
public ResponseEntity<?> pay(@PathVariable String orderId) {
    try {
        return ResponseEntity.ok(paymentService.processPayment(orderId));
    } catch (LeaseExpiredException e) {
        // Payment might have been processed twice!
        return ResponseEntity.status(409)
            .body("Payment may have been duplicated. Please verify.");
    }
}
```

### Background Jobs with Monitoring

```java
@Service
public class BatchService {

    @DistributedLock(
        key = "nightly-batch",
        leaseTime = "1h",
        onLeaseExpired = LeaseExpirationBehavior.LOG_WARNING
    )
    public void runNightlyBatch() {
        // Warning logged if exceeds 1 hour
        // Ops team monitors logs for this warning
        processAllRecords();
    }
}
```

### Idempotent Operations

```java
@Service
public class IdempotentService {

    @DistributedLock(
        key = "#{'sync-' + #resourceId}",
        leaseTime = "10m",
        onLeaseExpired = LeaseExpirationBehavior.IGNORE
    )
    public void syncResource(String resourceId) {
        // Operation is idempotent - safe if runs twice
        // No need for warning or exception
        fetchAndSaveResource(resourceId);
    }
}
```

## Better Solution: Auto-Renew

For unpredictable task durations, consider using [Auto-Renew](Auto-Renew-Lease-Time) instead of increasing lease time:

```java
// Instead of:
@DistributedLock(key = "task", leaseTime = "30m")  // Guessing max time

// Use:
@DistributedLock(key = "task", autoRenew = true)  // Automatic extension
```

With `autoRenew = true`:
- Lock never expires during execution
- `onLeaseExpired` has no effect
- No need to estimate max execution time

## Comparison

| Approach | Use When |
|----------|----------|
| Fixed `leaseTime` | Execution time is predictable |
| `onLeaseExpired = THROW_EXCEPTION` | Need to detect and handle expiration |
| `onLeaseExpired = LOG_WARNING` | Want visibility but not failure |
| `onLeaseExpired = IGNORE` | Operation is idempotent/safe |
| `autoRenew = true` | Execution time is unpredictable |

## Interaction with Auto-Renew

When `autoRenew = true`, the lease never expires, so `onLeaseExpired` is ignored:

```java
@DistributedLock(
    key = "task",
    autoRenew = true,
    onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION  // Ignored!
)
public void task() { }
```

Locksmith logs a warning if you specify both:

```
WARN  autoRenew is enabled for [MyService.task] but onLeaseExpired is set to THROW_EXCEPTION.
      This setting will have no effect as the lock will never expire during execution.
```

## Timing Accuracy

Detection happens after method completion:

```
Timeline:
├── 0:00   Lock acquired (lease: 5 min)
├── 5:00   Lock expires in Redis (undetected)
├── 5:01   Another instance might acquire lock
├── 7:00   Method completes
└── 7:00   Locksmith detects: 7 min > 5 min lease
```

> **Note:** Detection is post-hoc. It cannot prevent concurrent execution, only notify you that it might have occurred.

## Semaphore Lease Expiration

The same detection mechanism works for `@DistributedSemaphore`. When a method's execution exceeds the permit's lease time, the configured `onLeaseExpired` behavior is triggered:

```java
@DistributedSemaphore(
    key = "api-pool",
    permits = 5,
    leaseTime = "5m",
    onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
)
public void callExternalApi() {
    // If this takes > 5 minutes, SemaphoreLeaseExpiredException is thrown
}
```

Handle the exception:

```java
try {
    service.callExternalApi();
} catch (SemaphoreLeaseExpiredException e) {
    log.error("Permit expired during execution: {} took {}ms but lease was {}ms",
        e.getMethodName(), e.getExecutionTimeMs(), e.getLeaseTimeMs());
}
```

> **Note:** Unlike locks, semaphores do not support `autoRenew`. Set the lease time generously for long-running operations.

## Best Practices

### 1. Set Realistic Lease Times

```java
// Bad - too short
@DistributedLock(key = "task", leaseTime = "30s")  // Task takes 2 min

// Bad - too long
@DistributedLock(key = "task", leaseTime = "1h")   // Task takes 2 min

// Good - with buffer
@DistributedLock(key = "task", leaseTime = "5m")   // Task takes 2 min
```

### 2. Use THROW_EXCEPTION for Critical Operations

```java
@DistributedLock(
    key = "financial-transaction",
    leaseTime = "10m",
    onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
)
public void processTransaction() { }
```

### 3. Monitor LOG_WARNING in Production

Set up alerts for lease expiration warnings:

```yaml
# Alert rule example
- alert: LockLeaseExpired
  expr: count(log_messages{message=~".*lease may have expired.*"}) > 0
  for: 0m
  labels:
    severity: warning
```

### 4. Consider Auto-Renew for Variable Duration

```java
// Variable duration: use auto-renew
@DistributedLock(key = "#{'batch-' + #batchId}", autoRenew = true)
public void processBatch(String batchId) {
    // Could be 1 minute or 1 hour depending on batch size
}
```

## Next Steps

- [Auto-Renew Lease Time](Auto-Renew-Lease-Time) - Automatic lease extension
- [Skip Handlers](Skip-Handlers) - Custom lock failure handling
