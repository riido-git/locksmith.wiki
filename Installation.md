# Installation

This guide walks you through adding Locksmith to your Spring Boot project.

## Maven

Add the Locksmith starter to your `pom.xml`:

```xml
<dependency>
    <groupId>in.riido</groupId>
    <artifactId>locksmith-spring-boot-starter</artifactId>
    <version>1.3.0</version>
</dependency>
```

Locksmith is available on [Maven Central](https://central.sonatype.com/artifact/in.riido/locksmith-spring-boot-starter).

## Required Dependencies

Locksmith requires Redisson and AspectJ. Add these to your project:

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson</artifactId>
    <version>4.0.0</version>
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
implementation 'in.riido:locksmith-spring-boot-starter:1.3.0'
implementation 'org.redisson:redisson:4.0.0'
implementation 'org.aspectj:aspectjweaver'
```

Or in Kotlin DSL (`build.gradle.kts`):

```kotlin
implementation("in.riido:locksmith-spring-boot-starter:1.3.0")
implementation("org.redisson:redisson:4.0.0")
implementation("org.aspectj:aspectjweaver")
```

## Complete pom.xml Example

Here's a complete example with all dependencies:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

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
            <version>1.3.0</version>
        </dependency>

        <!-- Redisson (required) -->
        <dependency>
            <groupId>org.redisson</groupId>
            <artifactId>redisson</artifactId>
            <version>4.0.0</version>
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
INFO  Initializing locksmith with properties: LocksmithProperties[leaseTime=PT10M, waitTime=PT1M, keyPrefix='lock:']
```

## Compatibility Matrix

| Locksmith | Spring Boot | Java | Redisson |
|-----------|-------------|------|----------|
| 1.3.x     | 4.0.x       | 17+  | 4.0.x    |
| 1.2.x     | 4.0.x       | 17+  | 4.0.x    |

## Next Steps

1. [Configure Redis connection](Configuration)
2. [Add your first lock](Basic-Usage)
