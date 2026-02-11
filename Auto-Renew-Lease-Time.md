# Auto-Renew Lease Timehttps://github.com/riido-git/locksmith/wiki/Auto-Renew-Lease-Time/_history

The `autoRenew` feature automatically extends your lock's lease time during method execution, eliminating premature lock expiration for long-running or unpredictable tasks.

## The Problem

With a fixed lease time, you face a dilemma:

- **Too short**: Lock expires while your method is still running, allowing another instance to acquire it and potentially corrupt data
- **Too long**: If your instance crashes, the lock stays held unnecessarily, blocking other instances

This is especially problematic for tasks with variable execution times - batch jobs processing different data sizes, external API calls with unpredictable latency, or complex computations.

## The Solution

Enable `autoRenew` to let Redisson's watchdog mechanism handle lease management:

```java
@DistributedLock(key = "variable-task", autoRenew = true)
public void processData() {
    // Lock stays valid as long as this method runs
    // No need to guess the right lease time
}
```

## How It Works

When `autoRenew = true`:

1. Locksmith passes `-1` as the lease time to Redisson's `tryLock()` method
2. Redisson activates its **watchdog** - a background scheduler that monitors active locks
3. The watchdog automatically extends the lock's TTL in Redis every `lockWatchdogTimeout / 3` (default: ~10 seconds)
4. When your method completes (or throws), Locksmith releases the lock
5. If your JVM crashes or the thread dies, the watchdog stops and the lock expires after the last renewal

### Watchdog Internals

Redisson's watchdog is a `HashedWheelTimer`-based scheduler that:

- Tracks all locks acquired with `-1` lease time
- Renews each lock by extending its TTL to `lockWatchdogTimeout` (default: 30 seconds)
- Runs renewal every `lockWatchdogTimeout / 3` (~10 seconds)
- Stops tracking a lock when `unlock()` is called or the owning thread terminates

You can configure the watchdog timeout in your Redisson config:

```java
Config config = new Config();
config.setLockWatchdogTimeout(30000); // 30 seconds (default)
```

## Use Cases

### Batch Processing

```java
@DistributedLock(key = "#{'batch-' + #batchId}", autoRenew = true)
public void processBatch(String batchId) {
    // Could take 1 minute or 1 hour depending on batch size
    List<Item> items = loadBatch(batchId);
    for (Item item : items) {
        process(item);
    }
}
```

### External API Calls

```java
@DistributedLock(key = "#{'sync-' + #accountId}", autoRenew = true)
public void syncWithExternalService(String accountId) {
    // External service response time is unpredictable
    ExternalData data = externalApi.fetchAll(accountId);
    localRepository.updateAll(data);
}
```

### Database Migrations

```java
@DistributedLock(key = "db-migration", autoRenew = true)
public void runMigration() {
    // Migration time depends on data volume
    migrationService.execute();
}
```

### Report Generation

```java
@DistributedLock(key = "#{'report-' + #reportType}", autoRenew = true)
public byte[] generateReport(String reportType) {
    // Complex reports with variable data sizes
    return reportBuilder.build(reportType);
}
```

## Trade-offs

### Benefits

- **No guessing**: Don't need to estimate max execution time
- **No premature expiration**: Lock stays valid for the entire method execution
- **Automatic cleanup**: Lock is released on method completion or JVM shutdown
- **Built-in to Redisson**: Leverages battle-tested watchdog mechanism

### Risks

- **Hanging methods**: If your method blocks indefinitely (deadlock, infinite loop), the lock is held until:
  - The thread dies
  - The JVM shuts down
  - Manual intervention (delete the Redis key)

- **Resource usage**: Watchdog adds slight overhead (background timer, periodic Redis calls)

### Mitigation Strategies

For methods that might hang:

```java
@DistributedLock(key = "risky-task", autoRenew = true)
public void riskyTask() {
    ExecutorService executor = Executors.newSingleThreadExecutor();
    Future<?> future = executor.submit(() -> {
        // Actual work here
    });

    try {
        future.get(30, TimeUnit.MINUTES); // Timeout as safety net
    } catch (TimeoutException e) {
        future.cancel(true);
        throw new RuntimeException("Task timed out", e);
    }
}
```

Or use circuit breakers for external calls:

```java
@DistributedLock(key = "external-sync", autoRenew = true)
@CircuitBreaker(name = "externalApi")
public void syncExternal() {
    externalApi.sync();
}
```

## Interaction with Other Settings

### `leaseTime`

When `autoRenew = true`, `leaseTime` is **ignored**. A warning is logged:

```
WARN  autoRenew is enabled for [MyService.myMethod] but leaseTime is also specified.
      leaseTime will be ignored as Redisson's watchdog will manage lease renewal.
```

### `onLeaseExpired`

When `autoRenew = true`, `onLeaseExpired` has **no effect** because the lease never expires during execution. The default `LOG_WARNING` is silently ignored. If explicitly set to `THROW_EXCEPTION`, a warning is logged to alert you that it will have no effect:

```
WARN  autoRenew is enabled for [MyService.myMethod] but onLeaseExpired is set to THROW_EXCEPTION.
      This setting will have no effect as the lock will never expire during execution.
```

### `waitTime` and `mode`

These work normally with `autoRenew`. You can still use `WAIT_AND_SKIP` mode:

```java
@DistributedLock(
    key = "resource",
    autoRenew = true,
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)
public void accessResource() {
    // Wait up to 30s for lock, then auto-renew while executing
}
```

### Lock Types

`autoRenew` works with all lock types:

```java
// Reentrant lock with auto-renew
@DistributedLock(key = "resource", autoRenew = true)
public void exclusiveAccess() { }

// Read lock with auto-renew
@DistributedLock(key = "resource", type = LockType.READ, autoRenew = true)
public Data readData() { }

// Write lock with auto-renew
@DistributedLock(key = "resource", type = LockType.WRITE, autoRenew = true)
public void writeData(Data data) { }
```

## When to Use

| Scenario | Use `autoRenew`? |
|----------|------------------|
| Fixed, short tasks (< 1 min) | No - use explicit `leaseTime` |
| Variable duration tasks | **Yes** |
| External API calls | **Yes** |
| Batch processing | **Yes** |
| Scheduled jobs with predictable runtime | No - use explicit `leaseTime` |
| Tasks that might hang | Yes, but add timeouts |

## When NOT to Use

- **Quick operations**: If your method consistently completes in seconds, use a fixed `leaseTime` to avoid watchdog overhead
- **Fire-and-forget tasks**: If you don't care about lock release timing, a generous fixed `leaseTime` is simpler
- **Environments without reliable Redis**: Watchdog needs consistent Redis connectivity for renewals

## Debugging

Enable debug logging to see lock lifecycle:

```yaml
logging:
  level:
    in.riido.locksmith: DEBUG
    org.redisson: DEBUG
```

You'll see:

```
INFO  Acquiring lock [lock:my-task] for [MyService.myMethod] - type=REENTRANT, mode=SKIP_IMMEDIATELY, leaseTime=PT-0.001S, waitTime=PT1M, autoRenew=true
INFO  Lock [lock:my-task] acquired for [MyService.myMethod]
INFO  Method [MyService.myMethod] executed in 5000ms, returnType=void, hasResult=false
INFO  Lock [lock:my-task] released for [MyService.myMethod]
```

To inspect locks in Redis:

```bash
redis-cli KEYS "lock:*"
redis-cli TTL "lock:my-task"  # See remaining TTL
redis-cli GET "lock:my-task"  # See lock holder info
```

## Version History

- **1.3.0**: Added `autoRenew` attribute
