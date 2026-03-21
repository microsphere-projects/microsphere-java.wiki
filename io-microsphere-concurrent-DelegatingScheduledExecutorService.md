# DelegatingScheduledExecutorService

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.concurrent` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/concurrent/DelegatingScheduledExecutorService.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/concurrent/DelegatingScheduledExecutorService.java)

## Overview

A delegating implementation of `ScheduledExecutorService` that forwards all method calls to a provided
delegate instance. This class can be extended or used directly to wrap an existing `ScheduledExecutorService`,
allowing for additional behavior to be added (e.g., monitoring, logging) without modifying the underlying executor.

### Example Usage
<pre>`ScheduledExecutorService realExecutor = Executors.newScheduledThreadPool(2);
DelegatingScheduledExecutorService delegatingExecutor = new DelegatingScheduledExecutorService(realExecutor);

// Schedule a task to run after 1 second
delegatingExecutor.schedule(() -> System.out.println("Task executed!"), 1, TimeUnit.SECONDS);

// Schedule a fixed-rate task
delegatingExecutor.scheduleAtFixedRate(() -> System.out.println("Fixed rate task"), 0, 1, TimeUnit.SECONDS);

// Shutdown the executor gracefully
delegatingExecutor.shutdown();
`</pre>



This class is thread-safe and allows the delegate to be changed dynamically via
`#setDelegate(ScheduledExecutorService)`.

### Declaration

```java
public class DelegatingScheduledExecutorService implements ScheduledExecutorService
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.10-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 8 | ✅ Compatible |
| Java 11 | ✅ Compatible |
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
ScheduledExecutorService realExecutor = Executors.newScheduledThreadPool(2);
DelegatingScheduledExecutorService delegatingExecutor = new DelegatingScheduledExecutorService(realExecutor);

// Schedule a task to run after 1 second
delegatingExecutor.schedule(() -> System.out.println("Task executed!"), 1, TimeUnit.SECONDS);

// Schedule a fixed-rate task
delegatingExecutor.scheduleAtFixedRate(() -> System.out.println("Fixed rate task"), 0, 1, TimeUnit.SECONDS);

// Shutdown the executor gracefully
delegatingExecutor.shutdown();
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-java-core</artifactId>
    <version>${microsphere-java.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-java-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-java#getting-started) guide.

### Import

```java
import io.microsphere.concurrent.DelegatingScheduledExecutorService;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setDelegate` |  |
| `getDelegate` |  |
| `schedule` |  |
| `schedule` |  |
| `scheduleAtFixedRate` |  |
| `scheduleWithFixedDelay` |  |
| `shutdown` |  |
| `shutdownNow` |  |
| `isShutdown` |  |
| `isTerminated` |  |
| `awaitTermination` |  |
| `submit` |  |
| `submit` |  |
| `submit` |  |
| `invokeAll` |  |
| `invokeAll` |  |
| `invokeAny` |  |
| `invokeAny` |  |
| `execute` |  |

## See Also

- `ScheduledExecutorService`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
