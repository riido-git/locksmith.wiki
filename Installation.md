# Installation

This guide walks you through adding Locksmith to your Spring Boot project.

## Maven

Add the Locksmith starter to your `pom.xml`:

```xml
<dependency>
    <groupId>in.riido</groupId>
    <artifactId>locksmith-spring-boot-starter</artifactId>
    <version>2.1.0</version>
</dependency>
```

Locksmith is available on [Maven Central](https://central.sonatype.com/artifact/in.riido/locksmith-spring-boot-starter).

## Required Dependencies

Locksmith requires Redisson and AspectJ. Add these to your project:

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson</artifactId>
    <version>4.1.0</version>
</dependency>

<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
</dependency>
```

> **Note:** AspectJ version is managed by Spring Boot's dependency management, so you don't need to specify a version.

## Gradle

For Gradle projects, add to your `build.gradle`:

```groovy
implementation 'in.riido:locksmith-spring-boot-starter:2.1.0'
implementation 'org.redisson:redisson:4.1.0'
implementation 'org.aspectj:aspectjweaver'
```

Or in Kotlin DSL (`build.gradle.kts`):

```kotlin
implementation("in.riido:locksmith-spring-boot-starter:2.1.0")
implementation("org.redisson:redisson:4.1.0")
implementation("org.aspectj:aspectjweaver")
```

## Complete pom.xml Example

Here's a complete example with all dependencies:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.1.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.1.0
                             http://maven.apache.org/xsd/maven-4.1.0.xsd">
    <modelVersion>4.1.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.1</version>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring Boot Starter -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>

        <!-- Locksmith -->
        <dependency>
            <groupId>in.riido</groupId>
            <artifactId>locksmith-spring-boot-starter</artifactId>
            <version>2.1.0</version>
        </dependency>

        <!-- Redisson (required) -->
        <dependency>
            <groupId>org.redisson</groupId>
            <artifactId>redisson</artifactId>
            <version>4.1.0</version>
        </dependency>

        <!-- AspectJ (required) -->
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjweaver</artifactId>
        </dependency>
    </dependencies>
</project>
```

## Verify Installation

After adding dependencies, verify the installation by checking that auto-configuration works:

```java
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

When you start your application, you should see in the logs:

```
INFO  Initializing locksmith with properties: LocksmithProperties[lock=LockProperties[leaseTime=PT10M, ...], semaphore=SemaphoreProperties[leaseTime=PT5M, ...]]
```

## Compatibility Matrix

| Locksmith | Spring Boot | Java | Redisson |
|-----------|-------------|------|----------|
| 2.1.x     | 4.0.x       | 17+  | 4.0.x+   |
| 2.0.x     | 4.0.x       | 17+  | 4.0.x    |
| 1.4.x     | 4.0.x       | 17+  | 4.0.x    |
| 1.3.x     | 4.0.x       | 17+  | 4.0.x    |

## Migration from v1.x

If upgrading from Locksmith v1.x, note these configuration changes:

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

See [Configuration](Configuration) for complete details.

## Next Steps

1. [Configure Redis connection](Configuration)
2. [Add your first distributed lock](Distributed-Locks)
3. [Add your first distributed semaphore](Distributed-Semaphores)
4. [Add rate limiting](Rate-Limiting)
