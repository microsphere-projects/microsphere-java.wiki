# Sfl4jLoggerFactory

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.logging` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/logging/Sfl4jLoggerFactory.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/logging/Sfl4jLoggerFactory.java)

## Overview

The `LoggerFactory` implementation for creating and managing SLF4J-based `Logger` instances.



SLF4J (Simple Logging Facade for Java) is a popular logging abstraction that allows the end-user to plug in their desired logging framework at deployment time.
This factory checks for the availability of the SLF4J logging infrastructure and creates corresponding logger instances.

### Configuration


This factory has a fixed priority level of `Prioritized#NORMAL_PRIORITY`, meaning it will be used if no higher-priority logger factory is available.

### Example Usage
<pre>`// Get a logger instance by class
Logger logger = LoggerFactory.getLogger(MyClass.class);

// Log a message
logger.info("This is an info message");
`</pre>

### Declaration

```java
public class Sfl4jLoggerFactory extends LoggerFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.20-SNAPSHOT`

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
// Get a logger instance by class
Logger logger = LoggerFactory.getLogger(MyClass.class);

// Log a message
logger.info("This is an info message");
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
import io.microsphere.logging.Sfl4jLoggerFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createLogger` |  |
| `getPriority` |  |
| `isTraceEnabled` |  |
| `trace` |  |
| `trace` |  |
| `trace` |  |
| `isDebugEnabled` |  |
| `debug` |  |
| `debug` |  |
| `debug` |  |
| `isInfoEnabled` |  |
| `info` |  |
| `info` |  |
| `info` |  |
| `isWarnEnabled` |  |
| `warn` |  |
| `warn` |  |
| `warn` |  |
| `isErrorEnabled` |  |
| `error` |  |

## See Also

- `LoggerFactory`
- `org.slf4j.Logger`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
