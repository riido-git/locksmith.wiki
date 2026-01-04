# Troubleshooting

Common issues and solutions when using Locksmith.

> **Note:** This guide is updated for Locksmith v1.4.3+. For SpEL expression syntax, use `#{...}` wrapper (e.g., `"#{#userId}"`). Earlier versions used a different syntax.

## Lock Not Acquired

### Symptom

`LockNotAcquiredException` thrown unexpectedly.

### Causes & Solutions

**1. Another instance holds the lock**

This is normal behavior. The lock is working correctly.

```java
// Option 1: Wait for lock
@DistributedLock(
    key = "task",
    mode = LockAcquisitionMode.WAIT_AND_SKIP,
    waitTime = "30s"
)

// Option 2: Skip silently
@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)

// Option 3: Handle exception
try {
    service.task();
} catch (LockNotAcquiredException e) {
    // Retry later or return cached value
}
```

**2. Previous instance crashed, lock not released**

Lock will auto-release after lease time expires.

```java
// Check lock TTL in Redis
redis-cli TTL "lock:my-task"
```

Reduce lease time if this happens frequently:

```yaml
locksmith:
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

## Lock Expires During Execution

### Symptom

Warning: "Lock lease may have expired during execution"

### Causes & Solutions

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

Handle `LeaseExpiredException`:

```java
try {
    service.criticalTask();
} catch (LeaseExpiredException e) {
    log.error("Lock expired: {} took {}ms but lease was {}ms",
        e.getMethodName(), e.getExecutionTimeMs(), e.getLeaseTimeMs());
}
```

---

## SpEL Expression Errors

### Symptom

`SpelEvaluationException` or `IllegalArgumentException`

> **Important:** SpEL expressions must be wrapped in `#{...}` syntax. Without this wrapper, keys are treated as literal strings.
>
> - SpEL: `@DistributedLock(key = "#{#userId}")`
> - Literal (wrong): `@DistributedLock(key = "#userId")` (evaluates to string "#userId")
> - Literal (correct): `@DistributedLock(key = "order#123")` (# is allowed in literals)

### Causes & Solutions

**1. Null parameter**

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

**2. Invalid property access**

```java
@DistributedLock(key = "#{#user.id}")
public void process(User user) { }

// If User doesn't have getId() method
// Error: Property or field 'id' cannot be found
```

Solution: Verify property exists and is accessible.

**3. Syntax error**

```java
// Wrong - missing #{...} wrapper for SpEL
@DistributedLock(key = "'user-' + #id")

// Correct - SpEL expressions must be wrapped in #{...}
@DistributedLock(key = "#{'user-' + #id}")
```

---

## Redis Connection Issues

### Symptom

`RedisConnectionException` or timeouts

### Causes & Solutions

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

**3. Network issues**

Check connectivity:

```bash
telnet redis-host 6379
```

**4. Connection pool exhausted**

Increase pool size:

```java
config.useSingleServer()
      .setConnectionPoolSize(128)        // Increase
      .setConnectionMinimumIdleSize(32); // Increase
```

---

## Aspect Not Working

### Symptom

Method executes without acquiring lock.

### Causes & Solutions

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

Solution: Inject self or use `AopContext`:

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

## Read/Write Lock Issues

### Symptom

Read/write locks not working as expected - readers blocking each other or writers not blocking readers.

### Causes & Solutions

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

**3. Using dynamic keys with read/write locks**

```java
// Ensure both read and write operations resolve to the same key
@DistributedLock(key = "#{'doc-' + #docId}", type = LockType.READ)
public Doc read(String docId) { }

@DistributedLock(key = "#{'doc-' + #docId}", type = LockType.WRITE)
public void write(String docId, Doc doc) { }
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

You'll see:

```
DEBUG Attempting to acquire lock [lock:my-task] for [MyService.myMethod]
DEBUG Lock [lock:my-task] acquired for [MyService.myMethod]
DEBUG Lock [lock:my-task] released for [MyService.myMethod]
```

---

## Redis Inspection

Check locks directly in Redis:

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

---

## Common Mistakes

### 1. Different keys for same resource

```java
// Wrong
@DistributedLock(key = "#{'read-' + #docId}")
public Doc read(String docId) { }

@DistributedLock(key = "#{'write-' + #docId}")
public void write(String docId, Doc doc) { }

// Correct - same key for same resource
@DistributedLock(key = "#{'doc-' + #docId}", type = LockType.READ)
public Doc read(String docId) { }

@DistributedLock(key = "#{'doc-' + #docId}", type = LockType.WRITE)
public void write(String docId, Doc doc) { }
```

### 2. Forgetting #{...} wrapper for SpEL expressions

```java
// Literal keys (no SpEL evaluation) - these all work fine
@DistributedLock(key = "my-task")
@DistributedLock(key = "task-123")
@DistributedLock(key = "order#456")  // # is allowed in literal keys

// SpEL expressions - MUST be wrapped in #{...}
@DistributedLock(key = "#{#userId}")           // Correct
@DistributedLock(key = "#userId")              // Wrong - treated as literal "#userId"

@DistributedLock(key = "#{'user-' + #id}")    // Correct
@DistributedLock(key = "'user-' + #id")        // Wrong - treated as literal "'user-' + #id"

// Remember: Only keys wrapped in #{...} are evaluated as SpEL expressions
```

### 3. Not handling exceptions

```java
// Silent failure - user never knows
@DistributedLock(key = "task", skipHandler = ReturnDefaultHandler.class)
public Data getData() {
    return repository.find();
}

// Better - log when skipped
public class LoggingHandler implements LockSkipHandler {
    public Object handle(LockContext ctx) {
        log.warn("Skipped {} due to lock", ctx.methodName());
        return null;
    }
}
```

### 4. Too long lease time

```java
// Bad - crashed instance blocks for 1 hour
@DistributedLock(key = "task", leaseTime = "1h")

// Better - use auto-renew for long tasks
@DistributedLock(key = "task", autoRenew = true)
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
