# CustomizedThreadFactory

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.concurrent` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/concurrent/CustomizedThreadFactory.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/concurrent/CustomizedThreadFactory.java)

## Overview

A `ThreadFactory` implementation that creates threads with customized attributes,
including name prefix, daemon status, priority, and stack size.

### Example Usage
<pre>`// Create a ThreadFactory with default settings
ThreadFactory factory = CustomizedThreadFactory.newThreadFactory("worker");

// Create a ThreadFactory with custom daemon, priority, and stack size
ThreadFactory customFactory = CustomizedThreadFactory.newThreadFactory("task", false, Thread.MAX_PRIORITY, 1024);
`</pre>

### Declaration

```java
public class CustomizedThreadFactory implements ThreadFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.22-SNAPSHOT`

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
// Create a ThreadFactory with default settings
ThreadFactory factory = CustomizedThreadFactory.newThreadFactory("worker");

// Create a ThreadFactory with custom daemon, priority, and stack size
ThreadFactory customFactory = CustomizedThreadFactory.newThreadFactory("task", false, Thread.MAX_PRIORITY, 1024);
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
import io.microsphere.concurrent.CustomizedThreadFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `newThreadFactory` |  |
| `newThreadFactory` |  |
| `newThreadFactory` |  |
| `newThreadFactory` |  |
| `newThread` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
