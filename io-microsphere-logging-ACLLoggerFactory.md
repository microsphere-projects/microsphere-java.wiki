# ACLLoggerFactory

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.logging` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/logging/ACLLoggerFactory.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/logging/ACLLoggerFactory.java)

## Overview

`LoggerFactory` implementation for Apache Commons Logging (ACL).



`ACLLoggerFactory` provides a bridge to the Apache Commons Logging framework,
creating and managing instances of the `Logger` interface backed by ACL's
`org.apache.commons.logging.Log`.

### Example Usage
Normally, this factory is automatically discovered and used when Apache Commons Logging
is present on the classpath. However, it can also be explicitly set as the logging
provider:

<pre>`// Explicitly setting ACLLoggerFactory as the logging provider
LoggerFactory factory = new ACLLoggerFactory();
Logger logger = factory.createLogger("com.example.MyClass");
logger.info("This is an info message.");
`</pre>

### Integration with Prioritized Interface
This factory has a defined priority level (`#getPriority()`) that determines its
precedence among other available logging frameworks. The higher the number, the lower
the priority.

### Declaration

```java
public class ACLLoggerFactory extends LoggerFactory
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
// Explicitly setting ACLLoggerFactory as the logging provider
LoggerFactory factory = new ACLLoggerFactory();
Logger logger = factory.createLogger("com.example.MyClass");
logger.info("This is an info message.");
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
import io.microsphere.logging.ACLLoggerFactory;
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

## See Also

- `LoggerFactory`
- `org.apache.commons.logging.Log`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
