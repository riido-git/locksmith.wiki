# Configuration

Locksmith requires a Redis connection and supports customization of default behavior for both locks and semaphores.

## Redis Connection

Locksmith uses Redisson for Redis connectivity. You must provide a `RedissonClient` bean:

### Single Server

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer()
              .setAddress("redis://localhost:6379")
              .setPassword("your-password")  // if required
              .setDatabase(0);
        return Redisson.create(config);
    }
}
```

### Sentinel (High Availability)

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSentinelServers()
              .setMasterName("mymaster")
              .addSentinelAddress(
                  "redis://sentinel1:26379",
                  "redis://sentinel2:26379",
                  "redis://sentinel3:26379"
              )
              .setPassword("your-password");
        return Redisson.create(config);
    }
}
```

### Cluster

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useClusterServers()
              .addNodeAddress(
                  "redis://node1:6379",
                  "redis://node2:6379",
                  "redis://node3:6379"
              )
              .setPassword("your-password");
        return Redisson.create(config);
    }
}
```

### From YAML File

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedissonClient redissonClient() throws IOException {
        Config config = Config.fromYAML(new File("redisson.yaml"));
        return Redisson.create(config);
    }
}
```

**redisson.yaml:**
```yaml
singleServerConfig:
  address: "redis://localhost:6379"
  password: null
  database: 0
  connectionMinimumIdleSize: 10
  connectionPoolSize: 64
  idleConnectionTimeout: 10000
  connectTimeout: 10000
  timeout: 3000
  retryAttempts: 3
  retryInterval: 1500
```

## Locksmith Properties

Configure default behavior in `application.properties` or `application.yml`. Locksmith v2.0 uses a nested structure for separate lock and semaphore configuration.

### application.yml

```yaml
locksmith:
  lock:
    lease-time: 10m       # Default lock duration
    wait-time: 60s        # Default wait time for WAIT_AND_SKIP mode
    key-prefix: "lock:"   # Prefix for all lock keys in Redis
    debug: false          # Enable debug logging
    metrics-enabled: false  # Enable Micrometer metrics
  semaphore:
    lease-time: 5m        # Default permit lease duration
    wait-time: 60s        # Default wait time for WAIT_AND_SKIP mode
    key-prefix: "semaphore:"  # Prefix for all semaphore keys in Redis
    debug: false          # Enable debug logging
    metrics-enabled: false  # Enable Micrometer metrics
```

### application.properties

```properties
# Lock configuration
locksmith.lock.lease-time=10m
locksmith.lock.wait-time=60s
locksmith.lock.key-prefix=lock:
locksmith.lock.debug=false
locksmith.lock.metrics-enabled=false

# Semaphore configuration
locksmith.semaphore.lease-time=5m
locksmith.semaphore.wait-time=60s
locksmith.semaphore.key-prefix=semaphore:
locksmith.semaphore.debug=false
locksmith.semaphore.metrics-enabled=false
```

## Property Reference

### Lock Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `locksmith.lock.lease-time` | Duration | `10m` | How long a lock is held before auto-release |
| `locksmith.lock.wait-time` | Duration | `60s` | How long to wait in WAIT_AND_SKIP mode |
| `locksmith.lock.key-prefix` | String | `lock:` | Prefix added to all lock keys in Redis |
| `locksmith.lock.debug` | Boolean | `false` | Enable detailed debug logging |
| `locksmith.lock.metrics-enabled` | Boolean | `false` | Enable [Micrometer metrics](Micrometer-Metrics) for locks |

### Semaphore Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `locksmith.semaphore.lease-time` | Duration | `5m` | How long a permit is held before auto-release |
| `locksmith.semaphore.wait-time` | Duration | `60s` | How long to wait in WAIT_AND_SKIP mode |
| `locksmith.semaphore.key-prefix` | String | `semaphore:` | Prefix added to all semaphore keys in Redis |
| `locksmith.semaphore.debug` | Boolean | `false` | Enable detailed debug logging |
| `locksmith.semaphore.metrics-enabled` | Boolean | `false` | Enable [Micrometer metrics](Micrometer-Metrics) for semaphores |

## Duration Format

Locksmith supports multiple duration formats:

### Simple Format

```yaml
locksmith:
  lock:
    lease-time: 30s      # 30 seconds
    wait-time: 5m        # 5 minutes
  semaphore:
    lease-time: 2m       # 2 minutes
```

| Unit | Example | Description |
|------|---------|-------------|
| `ms` | `500ms` | Milliseconds |
| `s`  | `30s`   | Seconds |
| `m`  | `10m`   | Minutes |
| `h`  | `1h`    | Hours |

### ISO-8601 Format

```yaml
locksmith:
  lock:
    lease-time: PT10M    # 10 minutes
    wait-time: PT30S     # 30 seconds
```

## Per-Method Override

You can override defaults on individual methods:

### Locks

```java
// Uses global defaults
@DistributedLock(key = "task1")
public void task1() { }

// Override lease time
@DistributedLock(key = "task2", leaseTime = "30m")
public void task2() { }

// Override wait time
@DistributedLock(
    key = "task3",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "2m"
)
public void task3() { }
```

### Semaphores

```java
// Uses global defaults
@DistributedSemaphore(key = "pool1", permits = 5)
public void pool1() { }

// Override lease time
@DistributedSemaphore(key = "pool2", permits = 10, leaseTime = "30m")
public void pool2() { }

// Override wait time
@DistributedSemaphore(
    key = "pool3",
    permits = 3,
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "2m"
)
public void pool3() { }
```

## Key Prefix Strategy

Prefixes are prepended to all keys:

```yaml
locksmith:
  lock:
    key-prefix: "myapp:lock:"
  semaphore:
    key-prefix: "myapp:sem:"
```

With this config:
- `@DistributedLock(key = "task")` → Redis key: `myapp:lock:task`
- `@DistributedSemaphore(key = "pool", permits = 5)` → Redis key: `myapp:sem:pool`

### Multi-Environment Setup

Use different prefixes per environment to prevent conflicts:

```yaml
# application-dev.yml
locksmith:
  lock:
    key-prefix: "dev:lock:"
  semaphore:
    key-prefix: "dev:sem:"

# application-prod.yml
locksmith:
  lock:
    key-prefix: "prod:lock:"
  semaphore:
    key-prefix: "prod:sem:"
```

## Redisson Watchdog Configuration

For [auto-renew](Auto-Renew-Lease-Time) feature (locks only), you can configure Redisson's watchdog:

```java
@Bean
public RedissonClient redissonClient() {
    Config config = new Config();
    config.setLockWatchdogTimeout(30000);  // 30 seconds (default)
    config.useSingleServer()
          .setAddress("redis://localhost:6379");
    return Redisson.create(config);
}
```

The watchdog renews locks every `lockWatchdogTimeout / 3` (~10 seconds by default).

## Debug Mode

Enable debug logging for detailed operation information:

```yaml
locksmith:
  lock:
    debug: true
  semaphore:
    debug: true
```

Debug output includes:
- Key resolution details
- Acquisition attempts and results
- Timing information
- Release confirmations

You can also enable Spring's debug logging:

```yaml
logging:
  level:
    in.riido.locksmith: DEBUG
    org.redisson: DEBUG
```

## Validation

Locksmith validates configuration at startup:

| Property | Validation | Fallback |
|----------|------------|----------|
| `lease-time` | Must be positive | 10m (locks), 5m (semaphores) |
| `wait-time` | Must be non-negative | 60 seconds |
| `key-prefix` | Must not be blank | `lock:` or `semaphore:` |
| `debug` | Must be boolean | `false` |

Invalid values are logged as warnings and replaced with defaults:

```
WARN  Invalid leaseTime: PT0S. Using default: PT10M
```

## Complete Example

```yaml
# application.yml
spring:
  application:
    name: my-service

locksmith:
  lock:
    lease-time: 15m
    wait-time: 30s
    key-prefix: "my-service:lock:"
    debug: false
  semaphore:
    lease-time: 10m
    wait-time: 30s
    key-prefix: "my-service:sem:"
    debug: false

logging:
  level:
    in.riido.locksmith: INFO
```

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.setLockWatchdogTimeout(30000);
        config.useSingleServer()
              .setAddress("redis://localhost:6379")
              .setConnectionPoolSize(64)
              .setConnectionMinimumIdleSize(10);
        return Redisson.create(config);
    }
}
```

## Migration from v1.x

If upgrading from Locksmith v1.x, update your configuration:

**Before (v1.x):**
```yaml
locksmith:
  lease-time: 10m
  wait-time: 60s
  key-prefix: "lock:"
```

**After (v2.0):**
```yaml
locksmith:
  lock:
    lease-time: 10m
    wait-time: 60s
    key-prefix: "lock:"
  semaphore:
    lease-time: 5m
    wait-time: 60s
    key-prefix: "semaphore:"
```

## Next Steps

- [Distributed Locks](Distributed-Locks) - Start using distributed locks
- [Distributed Semaphores](Distributed-Semaphores) - Start using distributed semaphores
- [Annotation Reference](Annotation-Reference) - All annotation options
