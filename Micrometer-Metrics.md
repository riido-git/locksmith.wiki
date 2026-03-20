# Micrometer Metrics

Locksmith provides optional integration with [Micrometer](https://micrometer.io/) for monitoring distributed lock, semaphore, and rate limit operations. When enabled, metrics are automatically recorded for all operations.

## Requirements

- Micrometer core on the classpath (`io.micrometer:micrometer-core`)
- A `MeterRegistry` bean available in the Spring context
- Metrics explicitly enabled via configuration properties

## Enabling Metrics

Metrics are opt-in and must be enabled separately for locks, semaphores, and rate limits:

### application.yml

```yaml
locksmith:
  lock:
    metrics-enabled: true
  semaphore:
    metrics-enabled: true
  rate-limit:
    metrics-enabled: true
```

### application.properties

```properties
locksmith.lock.metrics-enabled=true
locksmith.semaphore.metrics-enabled=true
locksmith.rate-limit.metrics-enabled=true
```

## Lock Metrics

When `locksmith.lock.metrics-enabled=true`, the following metrics are registered:

| Metric | Type | Description |
|--------|------|-------------|
| `locksmith.lock.acquired` | Counter | Number of successful lock acquisitions |
| `locksmith.lock.skipped` | Counter | Number of skipped lock acquisitions (tagged by `reason`) |
| `locksmith.lock.lease.expired` | Counter | Number of lease expirations detected |
| `locksmith.lock.acquisition.time` | Timer | Time taken to acquire the lock |
| `locksmith.lock.held.time` | Timer | Duration the lock was held |
| `locksmith.lock.autorenew.active` | Gauge | Currently active auto-renewed locks |

### Skip Reason Tags

The `locksmith.lock.skipped` counter is tagged with `reason`:

| Tag Value | Description |
|-----------|-------------|
| `timeout` | Lock acquisition skipped after waiting (WAIT_AND_SKIP mode) |
| `immediate` | Lock acquisition skipped immediately (SKIP_IMMEDIATELY mode) |

## Semaphore Metrics

When `locksmith.semaphore.metrics-enabled=true`, the following metrics are registered:

| Metric | Type | Description |
|--------|------|-------------|
| `locksmith.semaphore.acquired` | Counter | Number of successful permit acquisitions |
| `locksmith.semaphore.skipped` | Counter | Number of skipped permit acquisitions (tagged by `reason`) |
| `locksmith.semaphore.lease.expired` | Counter | Number of lease expirations detected |
| `locksmith.semaphore.acquisition.time` | Timer | Time taken to acquire the permit |
| `locksmith.semaphore.held.time` | Timer | Duration the permit was held |

### Skip Reason Tags

The `locksmith.semaphore.skipped` counter is tagged with `reason`:

| Tag Value | Description |
|-----------|-------------|
| `timeout` | Permit acquisition skipped after waiting (WAIT_AND_SKIP mode) |
| `immediate` | Permit acquisition skipped immediately (SKIP_IMMEDIATELY mode) |

## Rate Limit Metrics

When `locksmith.rate-limit.metrics-enabled=true`, the following metrics are registered:

| Metric | Type | Description |
|--------|------|-------------|
| `locksmith.rate.limit.acquired` | Counter | Number of successful permit acquisitions |
| `locksmith.rate.limit.exceeded` | Counter | Number of rate limit exceeded events (tagged by `reason`) |
| `locksmith.rate.limit.acquisition.time` | Timer | Time taken to acquire the permit |
| `locksmith.rate.limit.execution.time` | Timer | Method execution time after permit acquired |

### Exceeded Reason Tags

The `locksmith.rate.limit.exceeded` counter is tagged with `reason`:

| Tag Value | Description |
|-----------|-------------|
| `timeout` | Rate limit exceeded after waiting (WAIT_AND_SKIP mode) |
| `immediate` | Rate limit exceeded immediately (SKIP_IMMEDIATELY mode) |

## Usage with Spring Boot Actuator

If you're using Spring Boot Actuator with a metrics endpoint, Locksmith metrics will automatically appear:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: metrics
```

Access metrics via:

```
GET /actuator/metrics/locksmith.lock.acquired
GET /actuator/metrics/locksmith.lock.skipped?tag=reason:timeout
GET /actuator/metrics/locksmith.semaphore.acquired
GET /actuator/metrics/locksmith.rate.limit.acquired
GET /actuator/metrics/locksmith.rate.limit.exceeded?tag=reason:immediate
```

## Usage with Prometheus

With the Prometheus registry on the classpath, metrics are automatically exported:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Metrics will appear in Prometheus format at `/actuator/prometheus`:

```
# HELP locksmith_lock_acquired_total Number of successful lock acquisitions
# TYPE locksmith_lock_acquired_total counter
locksmith_lock_acquired_total 42.0

# HELP locksmith_lock_skipped_total Number of lock acquisitions skipped
# TYPE locksmith_lock_skipped_total counter
locksmith_lock_skipped_total{reason="timeout"} 3.0
locksmith_lock_skipped_total{reason="immediate"} 7.0

# HELP locksmith_rate_limit_acquired_total Number of successful rate limit permits
# TYPE locksmith_rate_limit_acquired_total counter
locksmith_rate_limit_acquired_total 1000.0

# HELP locksmith_rate_limit_exceeded_total Number of rate limit exceeded events
# TYPE locksmith_rate_limit_exceeded_total counter
locksmith_rate_limit_exceeded_total{reason="immediate"} 50.0
```

## Grafana Dashboard Example

Here's sample PromQL queries for monitoring:

```promql
# Lock acquisition success rate
rate(locksmith_lock_acquired_total[5m]) /
(rate(locksmith_lock_acquired_total[5m]) + rate(locksmith_lock_skipped_total[5m]))

# Average lock held time
rate(locksmith_lock_held_time_seconds_sum[5m]) /
rate(locksmith_lock_held_time_seconds_count[5m])

# Active auto-renewed locks
locksmith_lock_autorenew_active

# Rate limit success rate
rate(locksmith_rate_limit_acquired_total[5m]) /
(rate(locksmith_rate_limit_acquired_total[5m]) + rate(locksmith_rate_limit_exceeded_total[5m]))

# Rate limit exceeded events per second
rate(locksmith_rate_limit_exceeded_total[5m])
```

## Programmatic Access

Metrics are also recorded when using the programmatic template API:

```java
@Service
public class MyService {

    private final LocksmithLockTemplate lockTemplate;

    public MyService(LocksmithLockTemplate lockTemplate) {
        this.lockTemplate = lockTemplate;
    }

    public void doWork() {
        lockTemplate.withKey("my-key")
            .leaseTime(Duration.ofMinutes(5))
            .execute(() -> {
                // Metrics are automatically recorded
            });
    }
}
```

## Custom Metrics Bean

You can provide your own `LockMetrics`, `SemaphoreMetrics`, or `RateLimitMetrics` bean to customize metric registration:

```java
@Configuration
public class MetricsConfig {

    @Bean
    public LockMetrics lockMetrics(MeterRegistry registry) {
        // Custom implementation or decorated instance
        return new LockMetrics(registry);
    }
}
```

## Graceful Degradation

If Micrometer is not on the classpath, Locksmith operates normally without metrics. No errors are thrown - metrics collection is simply skipped.

Similarly, if metrics are not enabled via properties, the metric beans are not created and no overhead is incurred.

## Complete Example

```yaml
# application.yml
spring:
  application:
    name: my-service

locksmith:
  lock:
    lease-time: 10m
    wait-time: 30s
    key-prefix: "my-service:lock:"
    metrics-enabled: true
  semaphore:
    lease-time: 5m
    wait-time: 30s
    key-prefix: "my-service:sem:"
    metrics-enabled: true
  rate-limit:
    wait-time: 30s
    key-prefix: "my-service:rl:"
    metrics-enabled: true

management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  metrics:
    tags:
      application: ${spring.application.name}
```

## Next Steps

- [Configuration](Configuration) - Full configuration reference
- [Lease Expiration Detection](Lease-Expiration-Detection) - Understanding lease expiration metrics
- [Troubleshooting](Troubleshooting) - Common issues and solutions
