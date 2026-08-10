# TrueClassFilter

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/filter/TrueClassFilter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/filter/TrueClassFilter.java)

## Overview

A `ClassFilter` implementation that always returns `true`.



This class is a singleton and provides a consistent filtering behavior
across the application lifecycle. It is typically used when all classes
need to be accepted without any filtering logic.


### Example Usage
<pre>`// Get the singleton instance
ClassFilter filter = TrueClassFilter.INSTANCE;

// Test against any Class object
boolean result = filter.accept(String.class); // returns true
`</pre>

### Declaration

```java
public class TrueClassFilter implements ClassFilter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.18-SNAPSHOT`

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
// Get the singleton instance
ClassFilter filter = TrueClassFilter.INSTANCE;

// Test against any Class object
boolean result = filter.accept(String.class); // returns true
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
import io.microsphere.filter.TrueClassFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `accept` |  |

## See Also

- `ClassFilter`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
