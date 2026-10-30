# MultipleType

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/MultipleType.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/MultipleType.java)

## Overview

Represents a composite type that encapsulates multiple `Type` instances.



This class is useful when dealing with scenarios requiring the combination of multiple types,
such as generic type resolution or complex type signatures in reflective operations.


### Example Usage
<pre>`// Create a MultipleType instance from two types:
MultipleType typePair = MultipleType.of(String.class, Integer.class);

// Create a MultipleType instance from three types:
MultipleType typeCombo = MultipleType.of(String.class, Integer.class, List.class);
`</pre>

### Declaration

```java
public class MultipleType
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.21-SNAPSHOT`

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
// Create a MultipleType instance from two types:
MultipleType typePair = MultipleType.of(String.class, Integer.class);

// Create a MultipleType instance from three types:
MultipleType typeCombo = MultipleType.of(String.class, Integer.class, List.class);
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
import io.microsphere.reflect.MultipleType;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `of` |  |
| `of` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
