# Configuration

Locksmith requires a Redis connection and supports customization of default lock behavior.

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

Configure default lock behavior in `application.properties` or `application.yml`:

### application.yml

```yaml
locksmith:
  lease-time: 10m      # Default lock duration
  wait-time: 60s       # Default wait time for WAIT_AND_SKIP mode
  key-prefix: "lock:"  # Prefix for all Redis lock keys
```

### application.properties

```properties
locksmith.lease-time=10m
locksmith.wait-time=60s
locksmith.key-prefix=lock:
```

## Property Reference

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `locksmith.lease-time` | Duration | `10m` | How long a lock is held before auto-release |
| `locksmith.wait-time` | Duration | `60s` | How long to wait in WAIT_AND_SKIP mode |
| `locksmith.key-prefix` | String | `lock:` | Prefix added to all lock keys in Redis |

## Duration Format

Locksmith supports multiple duration formats:

### Simple Format

```yaml
locksmith:
  lease-time: 30s      # 30 seconds
  wait-time: 5m        # 5 minutes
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
  lease-time: PT10M    # 10 minutes
  wait-time: PT30S     # 30 seconds
```

## Per-Method Override

You can override defaults on individual methods:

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
    mode = LockAcquisitionMode.WAIT_AND_SKIP,
    waitTime = "2m"
)
public void task3() { }
```

## Key Prefix Strategy

The `key-prefix` is prepended to all lock keys:

```yaml
locksmith:
  key-prefix: "myapp:lock:"
```

With this config:
- `@DistributedLock(key = "task")` → Redis key: `myapp:lock:task`
- `@DistributedLock(key = "user-123")` → Redis key: `myapp:lock:user-123`

### Multi-Environment Setup

Use different prefixes per environment to prevent lock conflicts:

```yaml
# application-dev.yml
locksmith:
  key-prefix: "dev:lock:"

# application-prod.yml
locksmith:
  key-prefix: "prod:lock:"
```

## Redisson Watchdog Configuration

For [auto-renew](Auto-Renew-Lease-Time) feature, you can configure Redisson's watchdog:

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

## Validation

Locksmith validates configuration at startup:

| Property | Validation | Fallback |
|----------|------------|----------|
| `lease-time` | Must be positive | 10 minutes |
| `wait-time` | Must be non-negative | 60 seconds |
| `key-prefix` | Must not be blank | `lock:` |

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
  lease-time: 15m
  wait-time: 30s
  key-prefix: "my-service:lock:"

logging:
  level:
    in.riido.locksmith: DEBUG  # Enable debug logging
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

## Next Steps

- [Basic Usage](Basic-Usage) - Start using distributed locks
- [Annotation Reference](Annotation-Reference) - All annotation options
