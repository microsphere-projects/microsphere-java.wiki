# ValueHolder

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ValueHolder.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ValueHolder.java)

## Overview

A container class to hold a mutable value of any type. This class is not thread-safe.



It provides methods to set, get, and reset the value, as well as utility methods like
`#equals(Object)`, `#hashCode()`, and `#toString()` for general usage.

### Example Usage
<pre>`// Create an empty ValueHolder for String type
ValueHolder stringHolder = new ValueHolder<>();
stringHolder.setValue("Hello");
System.out.println(stringHolder.getValue());  // Output: Hello

// Create a ValueHolder with an initial value using factory method
ValueHolder intHolder = ValueHolder.of(123);
System.out.println(intHolder.getValue());     // Output: 123

// Reset the value back to null
intHolder.reset();
System.out.println(intHolder.getValue());     // Output: null
`</pre>

### Declaration

```java
public class ValueHolder<V>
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
// Create an empty ValueHolder for String type
ValueHolder<String> stringHolder = new ValueHolder<>();
stringHolder.setValue("Hello");
System.out.println(stringHolder.getValue());  // Output: Hello

// Create a ValueHolder with an initial value using factory method
ValueHolder<Integer> intHolder = ValueHolder.of(123);
System.out.println(intHolder.getValue());     // Output: 123

// Reset the value back to null
intHolder.reset();
System.out.println(intHolder.getValue());     // Output: null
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
import io.microsphere.util.ValueHolder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getValue` |  |
| `setValue` |  |
| `reset` |  |
| `of` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
