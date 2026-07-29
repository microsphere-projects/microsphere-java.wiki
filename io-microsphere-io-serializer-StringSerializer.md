# StringSerializer

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/serializer/StringSerializer.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/serializer/StringSerializer.java)

## Overview

A `Serializer` implementation for converting `String` objects into byte arrays using a specified charset.



This class provides a thread-safe mechanism for serializing strings. By default, it uses UTF-8 encoding if no specific
charset is provided during construction.

### Example Usage
<pre>`// Using the default UTF-8 charset
Serializer serializer = new StringSerializer();
byte[] bytes = serializer.serialize("Hello, World!");

// Using a custom charset
Serializer serializerWithCharset = new StringSerializer(StandardCharsets.ISO_8859_1);
byte[] customEncodedBytes = serializerWithCharset.serialize("Sample Text");
`</pre>

### Declaration

```java
public class StringSerializer implements Serializer<String>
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
// Using the default UTF-8 charset
Serializer<String> serializer = new StringSerializer();
byte[] bytes = serializer.serialize("Hello, World!");

// Using a custom charset
Serializer<String> serializerWithCharset = new StringSerializer(StandardCharsets.ISO_8859_1);
byte[] customEncodedBytes = serializerWithCharset.serialize("Sample Text");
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
import io.microsphere.io.serializer.StringSerializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `serialize` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
