# StandardURLStreamHandlerFactory

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/net/StandardURLStreamHandlerFactory.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/net/StandardURLStreamHandlerFactory.java)

## Overview

Standard implementation of `URLStreamHandlerFactory` that creates a new instance of
URLStreamHandler for a given protocol.



This class uses reflection to access the internal JDK mechanism for retrieving the default
factory since JDK 9+, and falls back to loading the handler class via its fully qualified name
for JDK 8 and below.

### Example Usage
<pre>`URLStreamHandlerFactory factory = new StandardURLStreamHandlerFactory();
URL.setURLStreamHandlerFactory(factory);
`</pre>



This will allow the application to handle custom protocols by locating the appropriate
URLStreamHandler implementation, typically in the package defined by
`io.microsphere.net.URLUtils#DEFAULT_HANDLER_PACKAGE_PREFIX`.

### Declaration

```java
public class StandardURLStreamHandlerFactory implements URLStreamHandlerFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.19-SNAPSHOT`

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
URLStreamHandlerFactory factory = new StandardURLStreamHandlerFactory();
URL.setURLStreamHandlerFactory(factory);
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
import io.microsphere.net.StandardURLStreamHandlerFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createURLStreamHandler` |  |

## See Also

- `java.net.URL#getURLStreamHandler(String)`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
