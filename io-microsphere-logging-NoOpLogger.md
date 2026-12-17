# NoOpLogger

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.logging`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/logging/NoOpLogger.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/logging/NoOpLogger.java)

## Overview

A no-operation implementation of the `Logger` interface.



This logger performs no actions when logging methods are called, effectively silencing all log output.
It is useful in scenarios where logging is required to be completely disabled without modifying the application's
logging configuration.

### Example Usage
<pre>`// Create a NoOpLogger instance
Logger logger = new NoOpLogger("exampleLogger");

// Logging messages will have no effect
logger.info("This message will not be logged.");
logger.error("An error occurred", new Exception("Sample exception"));
`</pre>



**Note:** This class is thread-safe and can be used concurrently from multiple threads.

### Declaration

```java
final class NoOpLogger extends AbstractLogger
```

## Version Information

- **Introduced in:** `0.3.23-SNAPSHOT` (current)
- **Current Project Version:** `0.3.23-SNAPSHOT`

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
// Create a NoOpLogger instance
Logger logger = new NoOpLogger("exampleLogger");

// Logging messages will have no effect
logger.info("This message will not be logged.");
logger.error("An error occurred", new Exception("Sample exception"));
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
import io.microsphere.logging.NoOpLogger;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isTraceEnabled` |  |
| `trace` |  |
| `trace` |  |
| `isDebugEnabled` |  |
| `debug` |  |
| `debug` |  |
| `isInfoEnabled` |  |
| `info` |  |
| `info` |  |
| `isWarnEnabled` |  |
| `warn` |  |
| `warn` |  |
| `isErrorEnabled` |  |
| `error` |  |
| `error` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
