# Rate Limiting

This guide covers using `@RateLimit` for controlling request throughput across multiple servers.

## What is Rate Limiting?

Rate limiting controls how many requests can be processed within a time window. Unlike locks (one at a time) or semaphores (N concurrent), rate limiting controls throughput over time:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Instance A    │     │   Instance B    │     │   Instance C    │
│                 │     │                 │     │                 │
│   handleApi()   │     │   handleApi()   │     │   handleApi()   │
│       │         │     │       │         │     │       │         │
│       ▼         │     │       ▼         │     │       ▼         │
│  Get Permit ────┼─────┼───────┼─────────┼─────┼───────┼         │
└────────┼────────┘     └───────┼─────────┘     └───────┼─────────┘
         │                      │                       │
         ▼                      ▼                       ▼
    ┌─────────────────────────────────────────────────────────┐
    │                         Redis                           │
    │                                                         │
    │   Rate Limiter: api-endpoint                            │
    │   Permits: 100 per minute                               │
    │   Used this window: 75                                  │
    │   Available: 25                                         │
    │                                                         │
    └─────────────────────────────────────────────────────────┘
         │                      │                       │
         ▼                      ▼                       ▼
    ┌─────────┐           ┌─────────┐             ┌─────────┐
    │ACQUIRED │           │ACQUIRED │             │ACQUIRED │
    │Execute  │           │Execute  │             │Execute  │
    │ Method  │           │ Method  │             │ Method  │
    └─────────┘           └─────────┘             └─────────┘
```

## When to Use Rate Limiting

Use `@RateLimit` when you need to:

- **Protect APIs from abuse** - Limit requests per user or endpoint
- **Respect external API limits** - Stay within third-party rate limits
- **Prevent resource exhaustion** - Control database query rates
- **Fair resource allocation** - Ensure equitable access across clients

| Use Case | Annotation |
|----------|------------|
| Only one at a time | `@DistributedLock` |
| Up to N concurrent | `@DistributedSemaphore` |
| X requests per time window | `@RateLimit` |

## Your First Rate Limit

Add `@RateLimit` to any Spring-managed bean method:

```java
@Service
public class ApiService {

    @RateLimit(key = "external-api", permits = 100, interval = "1m")
    public Response callExternalApi() {
        // At most 100 calls per minute across all instances
        return httpClient.get("https://api.example.com/data");
    }
}
```

When `callExternalApi()` is called:

1. Locksmith tries to acquire a permit from rate limiter `ratelimit:external-api` in Redis
2. If a permit is available within the current window, the method executes
3. If the rate limit is exceeded, `RateLimitExceededException` is thrown

## Rate Limit Key

The `key` attribute identifies the rate limiter. All instances using the same key share the same rate limit:

```java
// These two methods share the same rate limit (100/minute total)
@RateLimit(key = "api-quota", permits = 100, interval = "1m")
public void method1() { }

@RateLimit(key = "api-quota", permits = 100, interval = "1m")
public void method2() { }

// This method has its own independent rate limit
@RateLimit(key = "other-api", permits = 50, interval = "1m")
public void method3() { }
```

## Handling Rate Limit Exceeded

By default, if the rate limit is exceeded, `RateLimitExceededException` is thrown:

```java
try {
    apiService.callExternalApi();
} catch (RateLimitExceededException e) {
    System.out.println("Rate limit exceeded for: " + e.getRateLimitKey());
    // Handle accordingly - return cached result, queue for later, etc.
}
```

## Silent Skip with RateLimitReturnDefaultHandler

For scheduled tasks or fire-and-forget operations, you might want to silently skip if rate limit is exceeded:

```java
@Service
public class BatchService {

    @RateLimit(
        key = "batch-api",
        permits = 10,
        interval = "1s",
        skipHandler = RateLimitReturnDefaultHandler.class
    )
    public void processBatch() {
        // At most 10 calls per second
        // Additional calls silently skip (return null)
    }
}
```

`RateLimitReturnDefaultHandler` returns:
- `null` for object types
- `0` for numeric primitives
- `false` for boolean
- `'\0'` for char
- `Optional.empty()` for Optional

## Permits and Interval

Configure the rate using `permits` (count) and `interval` (time window):

```java
// 10 requests per second (default)
@RateLimit(key = "api")
public void api1() { }

// 100 requests per minute
@RateLimit(key = "api", permits = 100, interval = "1m")
public void api2() { }

// 1000 requests per hour
@RateLimit(key = "api", permits = 1000, interval = "1h")
public void api3() { }

// 5 requests per 500 milliseconds
@RateLimit(key = "api", permits = 5, interval = "500ms")
public void api4() { }
```

## Rate Types

Locksmith supports two rate limiting modes:

### OVERALL (Default)

Permits are shared across all Redisson client instances (all application instances):

```java
@RateLimit(key = "global-api", permits = 100, interval = "1m")
// or explicitly:
@RateLimit(key = "global-api", permits = 100, interval = "1m", type = RateType.OVERALL)
public void globallyRateLimited() {
    // 100 requests per minute across ALL instances combined
}
```

### PER_CLIENT

Each Redisson client instance gets its own independent quota:

```java
@RateLimit(
    key = "instance-api",
    permits = 100,
    interval = "1m",
    type = RateType.PER_CLIENT
)
public void perInstanceRateLimited() {
    // Each application instance gets 100 requests per minute
    // 3 instances = 300 requests/minute total capacity
}
```

### Choosing a Rate Type

| Scenario | Rate Type |
|----------|-----------|
| External API with global quota | `OVERALL` |
| Per-instance resource limits | `PER_CLIENT` |
| Fair distribution across instances | `PER_CLIENT` |
| Strict global limits | `OVERALL` |

## Dynamic Keys with SpEL

Use Spring Expression Language (SpEL) for per-user or per-resource rate limits:

```java
// Per-user rate limiting
@RateLimit(key = "#{#userId}", permits = 100, interval = "1m")
public void processUserRequest(String userId) {
    // Each user gets 100 requests per minute
}

// Per-tenant rate limiting
@RateLimit(key = "#{#request.tenantId}", permits = 1000, interval = "1h")
public void processTenantRequest(Request request) {
    // Each tenant gets 1000 requests per hour
}

// Combined key
@RateLimit(key = "#{'api-' + #region}", permits = 50, interval = "1m")
public void callRegionalApi(String region) {
    // Each region has its own rate limit
}
```

See [Dynamic Keys with SpEL](Dynamic-Keys-with-SpEL) for complete syntax reference.

## Wait for Permit

Use `WAIT_AND_SKIP` mode to wait for an available permit before giving up:

```java
@RateLimit(
    key = "resource-api",
    permits = 10,
    interval = "1s",
    mode = AcquisitionMode.WAIT_AND_SKIP,
    waitTime = "5s"
)
public void accessResourceApi() {
    // Will wait up to 5 seconds for a permit
}
```

See [Lock Acquisition Modes](Lock-Acquisition-Modes) for details.

## Custom Skip Handlers

For advanced rate limit exceeded handling, implement `RateLimitSkipHandler`:

```java
import in.riido.locksmith.models.RateLimitContext;

public class QueueingRateLimitHandler implements RateLimitSkipHandler {

    @Override
    public Object handle(RateLimitContext context) {
        // Queue the request for later processing
        queueService.enqueue(context.args());

        return new ApiResponse(429, "Request queued for later processing");
    }
}

@RateLimit(
    key = "critical-api",
    permits = 100,
    interval = "1m",
    skipHandler = QueueingRateLimitHandler.class
)
public ApiResponse criticalApi() { }
```

The `RateLimitContext` provides:
- `rateLimitKey()` - The Redis rate limiter key
- `methodName()` - The formatted method name
- `method()` - The intercepted Method
- `args()` - The method arguments
- `returnType()` - The method's return type

Built-in handlers:
- `RateLimitThrowExceptionHandler` (default) - Throws `RateLimitExceededException`
- `RateLimitReturnDefaultHandler` - Returns default values: `false` for boolean, `0` for numeric primitives, `Optional.empty()` for Optional, `null` for objects

See [Skip Handlers](Skip-Handlers) for more patterns.

## Common Patterns

### API Endpoint Protection

```java
@RestController
public class ApiController {

    @GetMapping("/data")
    @RateLimit(key = "public-api", permits = 1000, interval = "1m")
    public List<Data> getData() {
        // 1000 requests per minute for the public API
        return dataService.findAll();
    }
}
```

### Per-User API Limits

```java
@RestController
public class UserApiController {

    @GetMapping("/user/{userId}/data")
    @RateLimit(key = "#{'user-' + #userId}", permits = 100, interval = "1m")
    public UserData getUserData(@PathVariable String userId) {
        // Each user gets 100 requests per minute
        return userService.getData(userId);
    }
}
```

### External API Rate Limiting

```java
@Service
public class PaymentGateway {

    @RateLimit(key = "payment-provider", permits = 50, interval = "1s")
    public PaymentResult processPayment(Payment payment) {
        // Respect payment provider's rate limit of 50 TPS
        return paymentClient.charge(payment);
    }
}
```

### Tiered Rate Limits

```java
@Service
public class TieredApiService {

    @RateLimit(key = "#{'free-' + #userId}", permits = 100, interval = "1h")
    public Data freeUserRequest(String userId) {
        // Free users: 100 requests/hour
    }

    @RateLimit(key = "#{'premium-' + #userId}", permits = 1000, interval = "1h")
    public Data premiumUserRequest(String userId) {
        // Premium users: 1000 requests/hour
    }
}
```

### Scheduled Task Rate Limiting

```java
@Component
public class ScheduledTasks {

    @Scheduled(fixedRate = 100)  // Every 100ms
    @RateLimit(
        key = "external-sync",
        permits = 10,
        interval = "1s",
        skipHandler = RateLimitReturnDefaultHandler.class
    )
    public void syncWithExternalService() {
        // Even with aggressive scheduling, limited to 10/second
        externalService.sync();
    }
}
```

## @RateLimit Attributes Reference

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `key` | String | (required) | Rate limiter key - literal or SpEL expression wrapped in `#{...}` |
| `permits` | long | `10` | Number of permits per interval |
| `interval` | String | `"1s"` | Time interval for permits (e.g., "1m", "1h") |
| `type` | RateType | `OVERALL` | Rate limit scope (`OVERALL` or `PER_CLIENT`) |
| `mode` | AcquisitionMode | `SKIP_IMMEDIATELY` | Permit acquisition behavior |
| `waitTime` | String | `""` (use config) | Wait duration for WAIT_AND_SKIP mode |
| `skipHandler` | Class | `RateLimitThrowExceptionHandler` | Custom failure handler |

## What's Next

- [Dynamic Keys with SpEL](Dynamic-Keys-with-SpEL) - Use method parameters in rate limit keys
- [Lock Acquisition Modes](Lock-Acquisition-Modes) - Wait for permit instead of failing immediately
- [Skip Handlers](Skip-Handlers) - Custom logic when rate limit is exceeded
- [Programmatic Templates](Programmatic-Templates) - Use `LocksmithRateLimitTemplate` for programmatic access
- [Micrometer Metrics](Micrometer-Metrics) - Monitor rate limit operations
