# EnumSerializer

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/serializer/EnumSerializer.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/serializer/EnumSerializer.java)

## Overview

`Enum` `Serializer` and `Deserializer` Class



The serialization is based on the `Enum#ordinal()` of the enum constant, which is
compact but positional: if the enum constants are reordered or removed, the serialized bytes
silently map to different constants. If the enum type evolves, the stability of the constant
order must be guaranteed, or a name-based serialization should be used instead.

### Declaration

```java
public class EnumSerializer<E extends Enum> implements Serializer<E>, Deserializer<E>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.34-SNAPSHOT`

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
import io.microsphere.io.serializer.EnumSerializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `serialize` |  |
| `deserialize` |  |
| `getEnumType` |  |
| `getBytesLength` |  |
| `getTargetType` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
