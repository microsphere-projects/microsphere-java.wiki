# PackageNameClassFilter

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/filter/PackageNameClassFilter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/filter/PackageNameClassFilter.java)

## Overview

`ClassFilter` implementation that filters classes based on their package name.

### Example Usage
<pre>
// Create a filter for classes in the "io.microsphere" package only
PackageNameClassFilter filter = new PackageNameClassFilter("io.microsphere", false);

// Create a filter for classes in the "io.microsphere" package and its sub-packages
PackageNameClassFilter filter = new PackageNameClassFilter("io.microsphere", true);
</pre>

### Declaration

```java
public class PackageNameClassFilter implements ClassFilter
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

## Examples

```java
// Create a filter for classes in the "io.microsphere" package only
PackageNameClassFilter filter = new PackageNameClassFilter("io.microsphere", false);

// Create a filter for classes in the "io.microsphere" package and its sub-packages
PackageNameClassFilter filter = new PackageNameClassFilter("io.microsphere", true);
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
import io.microsphere.filter.PackageNameClassFilter;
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
