# Dynamic Keys with SpEL

Locksmith supports Spring Expression Language (SpEL) for creating dynamic lock keys based on method parameters.

## Why Dynamic Keys?

Static keys lock globally:

```java
// All users blocked while any user's order is processing
@DistributedLock(key = "process-order")
public void processOrder(String userId, String orderId) { }
```

Dynamic keys enable fine-grained locking:

```java
// Only the specific order is locked
@DistributedLock(key = "'order-' + #orderId")
public void processOrder(String userId, String orderId) { }
```

## Basic Parameter Reference

Use `#parameterName` to reference method parameters:

```java
@DistributedLock(key = "#userId")
public void updateUser(String userId) {
    // Lock key: lock:user123
}

@DistributedLock(key = "#orderId")
public void processOrder(Long orderId) {
    // Lock key: lock:12345
}
```

## String Concatenation

Combine literals and parameters with `+`:

```java
@DistributedLock(key = "'user-' + #userId")
public void updateUser(String userId) {
    // Lock key: lock:user-user123
}

@DistributedLock(key = "'order-' + #orderId + '-process'")
public void processOrder(Long orderId) {
    // Lock key: lock:order-12345-process
}
```

> **Note:** String literals in SpEL use single quotes: `'literal'`

## Object Properties

Access object properties with dot notation:

```java
@DistributedLock(key = "#user.id")
public void updateUser(User user) {
    // Lock key: lock:123
}

@DistributedLock(key = "#order.customer.id")
public void processOrder(Order order) {
    // Lock key: lock:456
}

@DistributedLock(key = "'user-' + #user.email")
public void sendEmail(User user) {
    // Lock key: lock:user-john@example.com
}
```

## Multiple Parameters

Combine multiple parameters:

```java
@DistributedLock(key = "#tenantId + '-' + #userId")
public void updateUserInTenant(String tenantId, String userId) {
    // Lock key: lock:tenant1-user123
}

@DistributedLock(key = "'transfer-' + #fromAccount + '-to-' + #toAccount")
public void transfer(String fromAccount, String toAccount, BigDecimal amount) {
    // Lock key: lock:transfer-ACC001-to-ACC002
}
```

## Method Calls

Call methods on parameters:

```java
@DistributedLock(key = "#email.toLowerCase()")
public void processEmail(String email) {
    // Lock key: lock:john@example.com (normalized)
}

@DistributedLock(key = "#list.size()")
public void processList(List<String> list) {
    // Lock key: lock:5
}

@DistributedLock(key = "#date.toLocalDate().toString()")
public void processForDate(LocalDateTime date) {
    // Lock key: lock:2024-01-15
}
```

## Conditional Expressions

Use ternary operator for conditional keys:

```java
@DistributedLock(key = "#premium ? 'premium-' + #userId : 'standard-' + #userId")
public void processUser(String userId, boolean premium) {
    // premium=true:  lock:premium-user123
    // premium=false: lock:standard-user123
}
```

## Null Safety

Handle potentially null values:

```java
// Using Elvis operator
@DistributedLock(key = "#user.nickname ?: #user.id")
public void updateUser(User user) {
    // Uses nickname if present, otherwise id
}

// Using safe navigation
@DistributedLock(key = "#order?.customer?.id ?: 'anonymous'")
public void processOrder(Order order) {
    // Returns 'anonymous' if order, customer, or id is null
}
```

## Array and Collection Access

Access elements by index:

```java
@DistributedLock(key = "#ids[0]")
public void processFirst(List<String> ids) {
    // Lock key: lock:first-id
}

@DistributedLock(key = "#args[0] + '-' + #args[1]")
public void process(String... args) {
    // Lock key: lock:arg1-arg2
}
```

## Map Access

Access map values:

```java
@DistributedLock(key = "#params['orderId']")
public void process(Map<String, String> params) {
    // Lock key: lock:order123
}

@DistributedLock(key = "#context['tenant'] + '-' + #context['user']")
public void processInContext(Map<String, Object> context) {
    // Lock key: lock:tenant1-user123
}
```

## Static Methods and Constants

Reference static members:

```java
@DistributedLock(key = "T(java.util.UUID).randomUUID().toString()")
public void uniqueLock() {
    // Lock key: lock:550e8400-e29b-41d4-a716-446655440000
    // Warning: This creates a new lock every time!
}

@DistributedLock(key = "'version-' + T(com.example.AppVersion).CURRENT")
public void migrate() {
    // Lock key: lock:version-2.0.0
}
```

## Common Patterns

### Per-User Locking

```java
@DistributedLock(key = "'user-profile-' + #userId")
public void updateProfile(String userId, Profile profile) { }

@DistributedLock(key = "'user-settings-' + #user.id")
public void updateSettings(User user, Settings settings) { }
```

### Per-Resource Locking

```java
@DistributedLock(key = "'document-' + #documentId")
public void editDocument(String documentId, String content) { }

@DistributedLock(key = "'file-' + #path.hashCode()")
public void writeFile(Path path, byte[] data) { }
```

### Per-Tenant Locking

```java
@DistributedLock(key = "#tenantId + ':user:' + #userId")
public void updateTenantUser(String tenantId, String userId) {
    // Lock key: lock:tenant1:user:user123
}
```

### Composite Keys

```java
@DistributedLock(key = "'inventory-' + #warehouseId + '-' + #productId")
public void updateInventory(String warehouseId, String productId, int quantity) {
    // Lock key: lock:inventory-WH001-PROD123
}
```

### Date-Based Locking

```java
@DistributedLock(key = "'daily-report-' + T(java.time.LocalDate).now().toString()")
public void generateDailyReport() {
    // Lock key: lock:daily-report-2024-01-15
}

@DistributedLock(key = "'hourly-' + #instant.truncatedTo(T(java.time.temporal.ChronoUnit).HOURS)")
public void hourlyTask(Instant instant) { }
```

## Validation

Locksmith validates SpEL expressions at runtime:

### Null Result

```java
@DistributedLock(key = "#user.id")
public void process(User user) { }

// If user.id is null:
// IllegalArgumentException: SpEL expression '#user.id' evaluated to null
```

### Blank Result

```java
@DistributedLock(key = "#name")
public void process(String name) { }

// If name is "" or "   ":
// IllegalArgumentException: SpEL expression '#name' evaluated to blank string
```

### Invalid Expression

```java
@DistributedLock(key = "#nonexistent")
public void process(String value) { }

// If parameter doesn't exist:
// SpelEvaluationException: Property or field 'nonexistent' cannot be found
```

## Best Practices

### 1. Keep Keys Short but Meaningful

```java
// Good
@DistributedLock(key = "'ord-' + #orderId")

// Verbose but acceptable
@DistributedLock(key = "'order-processing-' + #orderId")

// Too long - wastes Redis memory
@DistributedLock(key = "'order-processing-workflow-step-1-' + #orderId")
```

### 2. Normalize Keys

```java
// Normalize email to prevent duplicates
@DistributedLock(key = "'email-' + #email.toLowerCase().trim()")
public void processEmail(String email) { }
```

### 3. Use Prefixes for Clarity

```java
@DistributedLock(key = "'read:' + #docId")
public Document readDocument(String docId) { }

@DistributedLock(key = "'write:' + #docId")
public void writeDocument(String docId, Document doc) { }
```

### 4. Avoid Non-Deterministic Expressions

```java
// Bad - different key each time
@DistributedLock(key = "T(java.util.UUID).randomUUID()")

// Bad - time-dependent
@DistributedLock(key = "T(System).currentTimeMillis()")

// Good - deterministic based on input
@DistributedLock(key = "#userId")
```

## Next Steps

- [Lock Types](Lock-Types) - Read/Write locks for concurrent access patterns
- [Lock Acquisition Modes](Lock-Acquisition-Modes) - Wait for lock availability
