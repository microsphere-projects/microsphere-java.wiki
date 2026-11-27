# Handler

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.net.classpath` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/net/classpath/Handler.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/net/classpath/Handler.java)

## Overview

The "classpath" protocol `URLStreamHandler` based on `ClassLoader`

### Declaration

```java
public class Handler extends ExtendableProtocolURLStreamHandler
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
import io.microsphere.net.classpath.Handler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `openConnection` |  |

## See Also

- `ClassLoader#getResource(String)`
- `ClassLoaderUtils#getDefaultClassLoader()`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
