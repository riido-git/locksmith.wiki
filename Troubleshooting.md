# Troubleshooting

Common issues and solutions when using Locksmith.

> **Note:** This guide is updated for Locksmith v3.0+. Configuration uses nested structure (`locksmith.lock.*`, `locksmith.semaphore.*`, and `locksmith.rate-limit.*`). For SpEL expression syntax, use `#{...}` wrapper.

---

## Lock Issues

### Lock Not Acquired

#### Symptom

`LockNotAcquiredException` thrown unexpectedly.

#### Causes & Solutions

**1. Another instance holds the lock**

This is normal behavior. The lock is working correctly.

```java
// Option 1: Wait for lock
@DistributedLock(
    key = "task",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)

// Option 2: Skip silently
@DistributedLock(key = "task", skipHandler = LockReturnDefaultHandler.class)

// Option 3: Handle exception
try {
    service.task();
} catch (LockNotAcquiredException e) {
    // Retry later or return cached value
}
```

**2. Previous instance crashed, lock not released**

Lock will auto-release after lease time expires.

```bash
# Check lock TTL in Redis
redis-cli TTL "lock:my-task"
```

Reduce lease time if this happens frequently:

```yaml
locksmith:
  lock:
    lease-time: 5m  # Shorter lease
```

**3. Key collision**

Different operations using same key accidentally:

```java
// Bad - same key for different operations
@DistributedLock(key = "task")
public void createUser() { }

@DistributedLock(key = "task")  // Collides!
public void deleteUser() { }

// Good - unique keys
@DistributedLock(key = "create-user")
public void createUser() { }

@DistributedLock(key = "delete-user")
public void deleteUser() { }
```

---

### Lock Expires During Execution

#### Symptom

Warning: "Lock lease may have expired during execution"

#### Causes & Solutions

**1. Lease time too short**

Increase lease time:

```java
@DistributedLock(key = "task", leaseTime = "30m")  // Increase from default
```

**2. Unpredictable execution time**

Use auto-renew:

```java
@DistributedLock(key = "task", autoRenew = true)
```

**3. Method hangs**

Add timeouts to external calls:

```java
@DistributedLock(key = "api-call", leaseTime = "5m")
public Data fetchFromApi() {
    return webClient.get()
        .uri("/data")
        .retrieve()
        .bodyToMono(Data.class)
        .timeout(Duration.ofMinutes(2))  // Add timeout
        .block();
}
```

**4. Control lease expiration behavior**

Choose how to handle lease expiration:

```java
// Log warning (default)
@DistributedLock(
    key = "task",
    leaseTime = "5m",
    onLeaseExpired = LeaseExpirationBehavior.LOG_WARNING
)

// Throw exception if execution exceeds lease time
@DistributedLock(
    key = "critical-task",
    leaseTime = "10m",
    onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
)

// Ignore lease expiration (not recommended)
@DistributedLock(
    key = "best-effort",
    onLeaseExpired = LeaseExpirationBehavior.IGNORE
)
```

---

### Read/Write Lock Issues

#### Symptom

Read/write locks not working as expected.

#### Causes & Solutions

**1. Using different keys for read and write operations**

```java
// Wrong - different keys won't coordinate
@DistributedLock(key = "read-data", type = LockType.READ)
public Data read() { }

@DistributedLock(key = "write-data", type = LockType.WRITE)
public void write(Data data) { }

// Correct - same key ensures coordination
@DistributedLock(key = "data", type = LockType.READ)
public Data read() { }

@DistributedLock(key = "data", type = LockType.WRITE)
public void write(Data data) { }
```

**2. Forgetting to specify lock type**

```java
// Wrong - defaults to REENTRANT, blocks all access
@DistributedLock(key = "data")  // type = LockType.REENTRANT (default)
public Data read() { }

// Correct - specify READ type for concurrent reads
@DistributedLock(key = "data", type = LockType.READ)
public Data read() { }
```

---

## Semaphore Issues

### Permit Not Acquired

#### Symptom

`SemaphoreNotAcquiredException` thrown unexpectedly.

#### Causes & Solutions

**1. All permits are in use**

This is normal behavior. The semaphore is working correctly.

```java
// Option 1: Wait for permit
@DistributedSemaphore(
    key = "pool",
    permits = 5,
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)

// Option 2: Skip silently
@DistributedSemaphore(
    key = "pool",
    permits = 5,
    skipHandler = SemaphoreReturnDefaultHandler.class
)

// Option 3: Handle exception
try {
    service.task();
} catch (SemaphoreNotAcquiredException e) {
    // Retry later or return cached value
}
```

**2. Permits too low for workload**

Increase permit count:

```java
@DistributedSemaphore(key = "pool", permits = 10)  // Increase from 5
```

> **Note:** Changing permits requires deleting the existing semaphore in Redis. See "Changing Permit Count" below.

---

### Permit Count Mismatch

#### Symptom

Warning: "Semaphore exists with X permits, but this instance configured Y permits"

#### Cause

The first server to use a semaphore key sets its permit count. Later deployments with different permit counts see this warning.

#### Solution

To change the permit count:

1. Delete the semaphore keys in Redis:

```bash
redis-cli DEL "semaphore:my-pool"
redis-cli DEL "semaphore:my-pool:meta"
```

2. Redeploy **all** instances with the new permit count

> **Warning:** Between deleting the Redis keys and completing the redeployment, any running instance that calls the annotated method will reinitialize the semaphore — potentially with the old permit count. Perform this during a maintenance window, or stop all instances before deleting keys.

---

### Permit Expires During Execution

#### Symptom

Warning: "Semaphore permit lease may have expired during execution"

More concurrent executions than expected.

#### Causes & Solutions

**1. Lease time too short**

Increase lease time:

```java
@DistributedSemaphore(key = "pool", permits = 5, leaseTime = "30m")
```

Or configure globally:

```yaml
locksmith:
  semaphore:
    lease-time: 30m
```

**2. Method takes longer than expected**

Add timeouts to external calls or increase lease time.

**3. Control lease expiration behavior**

```java
@DistributedSemaphore(
    key = "critical-task",
    permits = 5,
    leaseTime = "10m",
    onLeaseExpired = LeaseExpirationBehavior.THROW_EXCEPTION
)
```

---

### SemaphoreConfigurationException

#### Symptom

`SemaphoreConfigurationException: Semaphore key 'X' is used with inconsistent permits`

#### Cause

The same semaphore key is used with different permit values within the same codebase:

```java
// Wrong - same key, different permits
@DistributedSemaphore(key = "api-pool", permits = 5)
public void method1() { }

@DistributedSemaphore(key = "api-pool", permits = 10)  // Throws exception!
public void method2() { }
```

#### Solution

Ensure all usages of the same key have the same permit count:

```java
// Correct - same key, same permits
@DistributedSemaphore(key = "api-pool", permits = 5)
public void method1() { }

@DistributedSemaphore(key = "api-pool", permits = 5)
public void method2() { }
```

---

## Rate Limit Issues

### Rate Limit Exceeded

#### Symptom

`RateLimitExceededException` thrown unexpectedly.

#### Causes & Solutions

**1. Too many requests within the time window**

This is normal behavior. The rate limit is working correctly.

```java
// Option 1: Wait for permit
@RateLimit(
    key = "api",
    permits = 100,
    interval = "1m",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "5s"
)

// Option 2: Skip silently
@RateLimit(
    key = "api",
    permits = 100,
    interval = "1m",
    skipHandler = RateLimitReturnDefaultHandler.class
)

// Option 3: Handle exception
try {
    service.api();
} catch (RateLimitExceededException e) {
    // Return cached value, queue for later, etc.
}
```

**2. Permits too low for workload**

Increase the permit count:

```java
@RateLimit(key = "api", permits = 1000, interval = "1m")  // Increase from 100
```

**3. Wrong rate type for use case**

Choose the appropriate rate type:

```java
// Shared limit across all instances (default)
@RateLimit(key = "external-api", permits = 100, interval = "1m", type = RateType.OVERALL)

// Each instance gets its own quota
@RateLimit(key = "internal-api", permits = 100, interval = "1m", type = RateType.PER_CLIENT)
```

---

### Rate Limit Not Working as Expected

#### Symptom

More requests going through than expected.

#### Causes & Solutions

**1. Using PER_CLIENT when OVERALL is needed**

```java
// Wrong - each of 5 instances gets 100/min = 500 total
@RateLimit(key = "external-api", permits = 100, interval = "1m", type = RateType.PER_CLIENT)

// Correct - 100/min shared across all instances
@RateLimit(key = "external-api", permits = 100, interval = "1m", type = RateType.OVERALL)
```

**2. Different keys for same resource**

```java
// Wrong - different keys = different rate limiters
@RateLimit(key = "api-v1", permits = 100, interval = "1m")
public void method1() { }

@RateLimit(key = "api-v2", permits = 100, interval = "1m")  // Separate limit!
public void method2() { }

// Correct - same key for same resource
@RateLimit(key = "external-api", permits = 100, interval = "1m")
public void method1() { }

@RateLimit(key = "external-api", permits = 100, interval = "1m")
public void method2() { }
```

---

### RateLimitConfigurationException

#### Symptom

`RateLimitConfigurationException` thrown at startup or on first request.

#### Causes & Solutions

**1. Invalid permits value**

```java
// Wrong - permits must be positive
@RateLimit(key = "api", permits = 0)
@RateLimit(key = "api", permits = -1)

// Correct
@RateLimit(key = "api", permits = 100)
```

**2. Invalid interval value**

```java
// Wrong - interval must be positive
@RateLimit(key = "api", permits = 10, interval = "0s")
@RateLimit(key = "api", permits = 10, interval = "-1s")

// Correct
@RateLimit(key = "api", permits = 10, interval = "1m")
```

**3. Rate limiter configuration mismatch across deployments**

Warning: "Rate limiter exists with different settings"

The first instance to use a rate limiter key sets its configuration in Redis. If a later deployment uses the same key with different `permits`, `interval`, or `type`, a warning is logged and the existing configuration is preserved.

To change the configuration:

1. Delete the rate limiter keys in Redis:

```bash
redis-cli DEL "ratelimit:my-api"
redis-cli DEL "ratelimit:my-api:rate-meta"
```

2. Redeploy all instances with the new configuration

---

## Common Issues

### SpEL Expression Errors

#### Symptom

`SpelEvaluationException` or `IllegalArgumentException`

> **Important:** SpEL expressions must be wrapped in `#{...}` syntax. Without this wrapper, keys are treated as literal strings.

#### Causes & Solutions

**1. Missing #{...} wrapper**

```java
// Wrong - missing wrapper, treated as literal
@DistributedLock(key = "#userId")            // Key is literally "#userId"
@DistributedSemaphore(key = "'user-' + #id", permits = 5)  // Key is literally "'user-' + #id"

// Correct - SpEL expressions must be wrapped
@DistributedLock(key = "#{#userId}")
@DistributedSemaphore(key = "#{'user-' + #id}", permits = 5)
```

**2. Null parameter**

```java
@DistributedLock(key = "#{#userId}")
public void process(String userId) { }

// Called with: process(null)
// Error: SpEL expression evaluated to null
```

Solution: Validate parameters or use null-safe expressions:

```java
@DistributedLock(key = "#{#userId ?: 'default'}")
public void process(String userId) { }
```

**3. Invalid property access**

```java
@DistributedLock(key = "#{#user.id}")
public void process(User user) { }

// If User doesn't have getId() method
// Error: Property or field 'id' cannot be found
```

Solution: Verify property exists and is accessible.

---

### Redis Connection Issues

#### Symptom

`RedisConnectionException` or timeouts

#### Causes & Solutions

**1. Redis not running**

```bash
# Check Redis
redis-cli ping
# Should return: PONG
```

**2. Wrong connection details**

```java
@Bean
public RedissonClient redissonClient() {
    Config config = new Config();
    config.useSingleServer()
          .setAddress("redis://correct-host:6379")  // Verify host/port
          .setPassword("correct-password");          // Verify password
    return Redisson.create(config);
}
```

**3. Connection pool exhausted**

Increase pool size:

```java
config.useSingleServer()
      .setConnectionPoolSize(128)        // Increase
      .setConnectionMinimumIdleSize(32); // Increase
```

---

### Aspect Not Working

#### Symptom

Method executes without acquiring lock/permit.

#### Causes & Solutions

**1. Missing AspectJ dependency**

```xml
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
</dependency>
```

**2. Self-invocation**

Spring AOP doesn't intercept self-calls:

```java
@Service
public class MyService {

    public void caller() {
        this.locked();  // NOT intercepted!
    }

    @DistributedLock(key = "task")
    public void locked() { }
}
```

Solution: Inject self:

```java
@Service
public class MyService {

    @Autowired
    private MyService self;

    public void caller() {
        self.locked();  // Intercepted!
    }

    @DistributedLock(key = "task")
    public void locked() { }
}
```

**3. Not a Spring bean**

Only Spring-managed beans are intercepted:

```java
// Not managed by Spring - won't work
MyService service = new MyService();
service.locked();

// Spring-managed - works
@Autowired MyService service;
service.locked();
```

**4. Private method**

Spring AOP requires public methods:

```java
// Won't work
@DistributedLock(key = "task")
private void task() { }

// Works
@DistributedLock(key = "task")
public void task() { }
```

---

## Debug Logging

Enable debug logs to troubleshoot:

```yaml
logging:
  level:
    in.riido.locksmith: DEBUG
    org.redisson: DEBUG
```

Or enable Locksmith's debug mode:

```yaml
locksmith:
  lock:
    debug: true
  semaphore:
    debug: true
  rate-limit:
    debug: true
```

You'll see:

```
INFO  Acquiring lock [lock:my-task] for [MyService.myMethod] - type=REENTRANT, mode=SKIP_IMMEDIATELY, leaseTime=PT10M, waitTime=PT1M, autoRenew=false
INFO  Lock [lock:my-task] acquired for [MyService.myMethod]
INFO  Method [MyService.myMethod] executed in 150ms, returnType=String, hasResult=true
INFO  Lock [lock:my-task] released for [MyService.myMethod]

INFO  Acquiring permit from [semaphore:my-pool] for [MyService.myMethod] - permits=5, mode=SKIP_IMMEDIATELY, leaseTime=PT5M, waitTime=PT1M
INFO  Permit [abc123] acquired from [semaphore:my-pool] for [MyService.myMethod]
INFO  Method [MyService.myMethod] executed in 200ms, returnType=void, hasResult=false
INFO  Permit [abc123] released from [semaphore:my-pool] for [MyService.myMethod]

INFO  Checking rate limit [ratelimit:api] for [MyService.api] - permits=100, interval=PT1M, mode=SKIP_IMMEDIATELY, waitTime=PT1M
INFO  Rate limit permit acquired for [ratelimit:api] in [MyService.api]
INFO  Method [MyService.api] executed in 50ms, returnType=Response, hasResult=true
```

---

## Redis Inspection

Check locks and semaphores directly in Redis:

### Locks

```bash
# List all locks
redis-cli KEYS "lock:*"

# Check specific lock
redis-cli GET "lock:my-task"

# Check TTL
redis-cli TTL "lock:my-task"

# Delete stuck lock (use carefully!)
redis-cli DEL "lock:my-task"
```

### Semaphores

```bash
# List all semaphores
redis-cli KEYS "semaphore:*"

# Check semaphore metadata (permit count)
redis-cli GET "semaphore:my-pool:meta"

# Check available permits
redis-cli ZCARD "semaphore:my-pool"

# Delete semaphore (use carefully!)
redis-cli DEL "semaphore:my-pool"
redis-cli DEL "semaphore:my-pool:meta"
```

### Rate Limiters

```bash
# List all rate limiters
redis-cli KEYS "ratelimit:*"

# Check rate limiter configuration
redis-cli HGETALL "ratelimit:my-api"

# Delete rate limiter (use carefully!)
redis-cli DEL "ratelimit:my-api"
```

---

## Common Mistakes

### 1. Forgetting #{...} wrapper for SpEL

```java
// Literal keys (no SpEL evaluation) - these all work fine
@DistributedLock(key = "my-task")
@DistributedSemaphore(key = "my-pool", permits = 5)
@DistributedLock(key = "order#456")  // # is allowed in literal keys

// SpEL expressions - MUST be wrapped in #{...}
@DistributedLock(key = "#{#userId}")           // Correct
@DistributedLock(key = "#userId")              // Wrong - treated as literal

@DistributedSemaphore(key = "#{'user-' + #id}", permits = 3)  // Correct
@DistributedSemaphore(key = "'user-' + #id", permits = 3)     // Wrong - treated as literal
```

### 2. Different keys for same resource

```java
// Wrong - different keys won't coordinate
@DistributedLock(key = "#{'read-' + #docId}", type = LockType.READ)
public Doc read(String docId) { }

@DistributedLock(key = "#{'write-' + #docId}", type = LockType.WRITE)
public void write(String docId, Doc doc) { }

// Correct - same key for same resource
@DistributedLock(key = "#{'doc-' + #docId}", type = LockType.READ)
public Doc read(String docId) { }

@DistributedLock(key = "#{'doc-' + #docId}", type = LockType.WRITE)
public void write(String docId, Doc doc) { }
```

### 3. Inconsistent semaphore permits

```java
// Wrong - same key, different permits
@DistributedSemaphore(key = "api", permits = 5)
public void method1() { }

@DistributedSemaphore(key = "api", permits = 10)  // SemaphoreConfigurationException!
public void method2() { }

// Correct - same key, same permits
@DistributedSemaphore(key = "api", permits = 5)
public void method1() { }

@DistributedSemaphore(key = "api", permits = 5)
public void method2() { }
```

### 4. Not handling exceptions

```java
// Silent failure - user never knows
@DistributedLock(key = "task", skipHandler = LockReturnDefaultHandler.class)
public Data getData() {
    return repository.find();
}

// Better - log when skipped
import in.riido.locksmith.models.LockContext;

public class LoggingHandler implements LockSkipHandler {
    public Object handle(LockContext ctx) {
        log.warn("Skipped {} due to lock", ctx.methodName());
        return null;
    }
}
```

### 5. Too long lease time

```java
// Bad - crashed instance blocks for 1 hour
@DistributedLock(key = "task", leaseTime = "1h")

// Better - use auto-renew for long tasks (locks only)
@DistributedLock(key = "task", autoRenew = true)

// For semaphores - set appropriate lease time
@DistributedSemaphore(key = "pool", permits = 5, leaseTime = "10m")
```

---

## Getting Help

If you're still stuck:

1. Check [GitHub Issues](https://github.com/riido-git/locksmith/issues)
2. Enable DEBUG logging and check output
3. Inspect Redis state directly
4. Open a new issue with:
   - Locksmith version
   - Spring Boot version
   - Redisson version
   - Error message/stack trace
   - Minimal reproduction code
