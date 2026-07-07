# ServiceLoaderURLStreamHandlerFactory

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/net/ServiceLoaderURLStreamHandlerFactory.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/net/ServiceLoaderURLStreamHandlerFactory.java)

## Overview

A `URLStreamHandlerFactory` implementation that uses the JDK's `ServiceLoader`
to load and compose multiple delegates for creating `URLStreamHandler` instances.



`ServiceLoaderURLStreamHandlerFactory` extends from `DelegatingURLStreamHandlerFactory`,
delegating to a composite chain of factories and handlers discovered via service loading.
It ensures extensibility by allowing custom protocol handling through service provider implementations.

### Example Usage
<pre>`// Register the factory globally with the URL class
ServiceLoaderURLStreamHandlerFactory.attach();
`</pre>

### How It Works
1. Loads all available `URLStreamHandlerFactory` implementations using the service loader mechanism.

2. Composes them in prioritized order using a `CompositeURLStreamHandlerFactory`.

3. Adds a fallback handler for extendable protocols, if any are found.

4. Delegates creation of stream handlers to this composed factory chain.

### Declaration

```java
public class ServiceLoaderURLStreamHandlerFactory extends DelegatingURLStreamHandlerFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.15-SNAPSHOT`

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
// Register the factory globally with the URL class
ServiceLoaderURLStreamHandlerFactory.attach();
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
import io.microsphere.net.ServiceLoaderURLStreamHandlerFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `attach` | Attach `ServiceLoaderURLStreamHandlerFactory` into `URL` |

### Method Details

#### `attach`

```java
public static void attach()
```

Attach `ServiceLoaderURLStreamHandlerFactory` into `URL`
`URLUtils#attachURLStreamHandlerFactory(URLStreamHandlerFactory)`

## See Also

- `URLStreamHandlerFactory`
- `ServiceLoader`
- `CompositeURLStreamHandlerFactory`
- `ExtendableProtocolURLStreamHandler`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
