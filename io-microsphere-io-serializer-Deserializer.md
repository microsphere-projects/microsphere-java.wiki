# Deserializer

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/serializer/Deserializer.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/serializer/Deserializer.java)

## Overview

A functional interface for deserializing byte arrays into objects of type `T`.



Implementations of this interface must be thread-safe.


### Example Usage
<pre>`Deserializer deserializer = bytes -> new String(bytes, StandardCharsets.UTF_8);
String data = deserializer.deserialize("Hello, World!".getBytes(StandardCharsets.UTF_8));
System.out.println(data); // Output: Hello, World!
`</pre>

### Declaration

```java
public interface Deserializer<T>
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
Deserializer<String> deserializer = bytes -> new String(bytes, StandardCharsets.UTF_8);
String data = deserializer.deserialize("Hello, World!".getBytes(StandardCharsets.UTF_8));
System.out.println(data); // Output: Hello, World!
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
import io.microsphere.io.serializer.Deserializer;
```

## See Also

- `Serializer`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
