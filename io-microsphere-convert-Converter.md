# Converter

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.convert` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/convert/Converter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/convert/Converter.java)

## Overview

A functional interface that defines a strategy for converting values from one type (`S`) to another type (`T`).



Implementations of this interface can be used to encapsulate conversion logic between types,
and they may optionally implement the `Prioritized` interface to control ordering when multiple
converters are available.


### Example Usage
<pre>`public class StringToIntegerConverter implements Converter {
    public boolean accept(Class sourceType, Class targetType) {
        return sourceType.isAssignableFrom(String.class) &&
               targetType.isAssignableFrom(Integer.class);
    `

    public Integer convert(String source) {
        return Integer.parseInt(source);
    }
}
}</pre>

### Prioritized Behavior Example
<pre>`public class HighPriorityStringToIntegerConverter implements Converter, Prioritized {
    public int getPriority() {
        return Prioritized.MAX_PRIORITY; // Highest priority
    `

    public boolean accept(Class sourceType, Class targetType) {
        return sourceType.isAssignableFrom(String.class) &&
               targetType.isAssignableFrom(Integer.class);
    }

    public Integer convert(String source) {
        return Integer.parseInt(source);
    }
}
}</pre>

### Declaration

```java
public interface Converter<S, T> extends Prioritized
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

### Example 1

```java
public class StringToIntegerConverter implements Converter<String, Integer> {
    public boolean accept(Class<?> sourceType, Class<?> targetType) {
        return sourceType.isAssignableFrom(String.class) &&
               targetType.isAssignableFrom(Integer.class);
    }

    public Integer convert(String source) {
        return Integer.parseInt(source);
    }
}
```

### Example 2

```java
public class HighPriorityStringToIntegerConverter implements Converter<String, Integer>, Prioritized {
    public int getPriority() {
        return Prioritized.MAX_PRIORITY; // Highest priority
    }

    public boolean accept(Class<?> sourceType, Class<?> targetType) {
        return sourceType.isAssignableFrom(String.class) &&
               targetType.isAssignableFrom(Integer.class);
    }

    public Integer convert(String source) {
        return Integer.parseInt(source);
    }
}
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
import io.microsphere.convert.Converter;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
