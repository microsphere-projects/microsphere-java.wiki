# DelegatingURLConnection

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/net/DelegatingURLConnection.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/net/DelegatingURLConnection.java)

## Overview

A delegating implementation of `URLConnection` that forwards all method calls to a provided delegate instance.
This class can be used as a base class for creating specialized URLConnection wrappers that need to intercept or modify
behavior of the underlying connection without changing its core functionality.

### Example Usage
<pre>`URL url = new URL("http://example.com");
URLConnection connection = url.openConnection();
DelegatingURLConnection wrapper = new DelegatingURLConnection(connection) {`;
}</pre>

### Declaration

```java
public class DelegatingURLConnection extends URLConnection
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.16-SNAPSHOT`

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
URL url = new URL("http://example.com");
URLConnection connection = url.openConnection();
DelegatingURLConnection wrapper = new DelegatingURLConnection(connection) {};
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
import io.microsphere.net.DelegatingURLConnection;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `connect` |  |
| `setConnectTimeout` |  |
| `getConnectTimeout` |  |
| `setReadTimeout` |  |
| `getReadTimeout` |  |
| `getURL` |  |
| `getContentLength` |  |
| `getContentLengthLong` |  |
| `getContentType` |  |
| `getContentEncoding` |  |
| `getExpiration` |  |
| `getDate` |  |
| `getLastModified` |  |
| `getHeaderField` |  |
| `getHeaderFieldInt` |  |
| `getHeaderFieldLong` |  |
| `getHeaderFieldDate` |  |
| `getHeaderFieldKey` |  |
| `getHeaderField` |  |
| `getContent` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
