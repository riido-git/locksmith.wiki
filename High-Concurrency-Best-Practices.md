# High Concurrency Best Practices

This guide covers best practices for using Locksmith (locks, semaphores, and rate limiters) in highly concurrent applications, including virtual threads (Java 21+), high-throughput scenarios, and extreme load conditions.

---

## Understanding Lock Contention

When multiple threads compete for the same lock, only one can hold it at a time. The others must wait. This creates **contention**.

### The Thundering Herd Problem

When a lock is released, all waiting threads wake up simultaneously:

```
Thread 1 holds lock
Threads 2-50 waiting...

Lock released → All 49 threads wake up → 1 wins → 48 re-subscribe
Lock released → All 48 threads wake up → 1 wins → 47 re-subscribe
...repeat 50 times
```

This creates significant overhead beyond your actual work time.

### Impact on Wait Time

With high contention, the 30-second wait time may be exhausted waiting for internal resources, not the actual lock:

| Threads per Key | Overhead Factor | Effective Wait Time |
|-----------------|-----------------|---------------------|
| 5 | Low | ~30s available |
| 20 | Medium | ~20s available |
| 50+ | High | May timeout |

---

## Key Distribution Strategy

**The most important optimization is reducing threads per key.**

### Bad: High Contention

```java
// 500 threads competing for 10 locks = 50 threads per key
for (int i = 0; i < 500; i++) {
    String key = "task-" + (i % 10);  // Only 10 unique keys!
    executor.submit(() -> service.process(key));
}
```

### Good: Distributed Keys

```java
// 500 threads competing for 100 locks = 5 threads per key
for (int i = 0; i < 500; i++) {
    String key = "task-" + (i % 100);  // 100 unique keys
    executor.submit(() -> service.process(key));
}
```

### Best: Natural Key Distribution

Use business identifiers that naturally distribute load:

```java
@DistributedLock(key = "#{'order-' + #orderId}")
public void processOrder(String orderId) {
    // Each order gets its own lock - minimal contention
}

@DistributedLock(key = "#{'user-' + #userId}")
public void updateUserProfile(String userId) {
    // Each user gets its own lock
}
```

---

## Redisson Connection Pool Tuning

For high-concurrency applications, tune Redisson's connection pools:

### Default Values (May Be Insufficient)

| Setting | Default | Issue at High Concurrency |
|---------|---------|---------------------------|
| `connectionPoolSize` | 64 | Threads wait for connections |
| `subscriptionConnectionPoolSize` | 50 | Pub/Sub notifications delayed |
| `subscriptionsPerConnection` | 5 | Limited concurrent lock waiters |

### Recommended Configuration

```java
Config config = new Config();
config.useSingleServer()
    .setAddress("redis://localhost:6379")
    // Increase connection pools for high concurrency
    .setConnectionPoolSize(256)
    .setConnectionMinimumIdleSize(64)
    // Increase subscription capacity for lock waiting
    .setSubscriptionConnectionPoolSize(256)
    .setSubscriptionsPerConnection(50);
```

### Spring Boot Configuration

```yaml
spring:
  redis:
    redisson:
      config: |
        singleServerConfig:
          address: "redis://localhost:6379"
          connectionPoolSize: 256
          connectionMinimumIdleSize: 64
          subscriptionConnectionPoolSize: 256
          subscriptionsPerConnection: 50
```

### Sizing Guidelines

| Concurrent Threads | connectionPoolSize | subscriptionConnectionPoolSize |
|-------------------|--------------------|---------------------------------|
| < 100 | 64 (default) | 50 (default) |
| 100-500 | 128 | 128 |
| 500-1000 | 256 | 256 |
| 1000+ | 512+ | 512+ |

---

## Virtual Threads (Java 21+)

Virtual threads work well with Locksmith, but require attention to contention.

### Virtual Thread Advantages

- Thousands of concurrent operations possible
- Efficient waiting (no thread blocking)
- Low memory overhead

### Virtual Thread Considerations

1. **Connection pool sizing matters more** - Virtual threads can create thousands of concurrent Redis operations

2. **Carrier thread pinning** - Redisson uses some synchronized blocks internally. Under extreme load, this can cause carrier thread exhaustion.

3. **Monitor for timeouts** - If you see `LockNotAcquiredException` with virtual threads, check contention levels first.

### Recommended Virtual Thread Setup

```java
// Use virtual threads
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

// Ensure adequate connection pools
Config config = new Config();
config.useSingleServer()
    .setConnectionPoolSize(256)
    .setSubscriptionConnectionPoolSize(256)
    .setSubscriptionsPerConnection(100);

// Distribute keys to reduce contention
for (int i = 0; i < taskCount; i++) {
    String key = "task-" + (i % keyCount);  // keyCount should be high
    executor.submit(() -> service.process(key));
}
```

---

## Handling Lock Acquisition Failures

In high-concurrency scenarios, some lock acquisitions may fail. Handle this gracefully:

### Option 1: Use Non-Throwing Skip Handler

```java
@DistributedLock(
    key = "#{#key}",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s",
    skipHandler = LockReturnDefaultHandler.class  // Returns null/default instead of throwing
)
public void process(String key) {
    // Method body
}
```

### Option 2: Catch and Handle Exceptions

```java
try {
    service.process(key);
    successCount.incrementAndGet();
} catch (LockNotAcquiredException e) {
    // Log, retry later, or use fallback
    skippedCount.incrementAndGet();
}
```

### Option 3: Accept Partial Success in Tests

For stress tests, don't assert 100% success:

```java
// Instead of:
assertEquals(taskCount, completedCount.get());

// Use:
assertTrue(completedCount.get() >= taskCount * 0.95,
    "At least 95% of tasks should complete");
```

---

## Debugging High-Concurrency Issues

### Symptoms of Contention Problems

| Symptom | Likely Cause |
|---------|--------------|
| `LockNotAcquiredException` despite long wait time | Too many threads per key |
| Threads stuck in `Semaphore.tryAcquire` | Connection pool exhausted |
| Timeouts much shorter than configured | Internal resource contention |

### Capturing Thread Dumps

For virtual threads, use `jcmd`:

```bash
# Find JVM process
jps | grep YourApp

# Dump all threads including virtual threads
jcmd <PID> Thread.dump_to_file -format=text /tmp/threads.txt
```

### What to Look For

1. **Semaphore waits** - Threads blocked on `java.util.concurrent.Semaphore`
   - Solution: Increase connection pool sizes

2. **Many threads on same lock key** - High contention
   - Solution: Increase key diversity

3. **ForkJoinPool workers all busy** - Carrier thread exhaustion
   - Solution: Reduce concurrent operations or check for pinning

---

## Quick Reference

### Concurrency Checklist

- [ ] Keys distributed across many unique values
- [ ] Connection pools sized for expected concurrency
- [ ] Subscription pools sized for lock waiters
- [ ] Skip handler chosen (throw vs. return default)
- [ ] Reasonable wait times configured
- [ ] Exception handling in place

### Recommended Ratios

| Metric | Recommended |
|--------|-------------|
| Threads per lock key | ≤ 10 |
| Connection pool / concurrent threads | ≥ 0.5 |
| Subscription pool / waiting threads | ≥ 0.5 |
| Wait time / expected hold time | ≥ 10x |

---

## See Also

- [Configuration](Configuration) - Full configuration reference
- [Lock Acquisition Modes](Lock-Acquisition-Modes) - SKIP_IMMEDIATELY vs WAIT_AND_SKIP
- [Skip Handlers](Skip-Handlers) - Custom failure handling
- [Rate Limiting](Rate-Limiting) - Control request throughput
- [Troubleshooting](Troubleshooting) - Common issues and solutions
