# DirectoryFileFilter

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/filter/DirectoryFileFilter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/filter/DirectoryFileFilter.java)

## Overview

This filter accepts `File` objects that are directories.

### Example Usage
#### Example 1 - Using the Singleton Instance
<pre>`File dir = new File(".");
File[] files = dir.listFiles(DirectoryFileFilter.INSTANCE);
`</pre>

#### Example 2 - Using the Class Directly
<pre>`File dir = new File(".");
DirectoryFileFilter filter = new DirectoryFileFilter();
File[] files = dir.listFiles(filter);
`</pre>

### Declaration

```java
public class DirectoryFileFilter implements IOFileFilter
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

### Example 1

```java
File dir = new File(".");
File[] files = dir.listFiles(DirectoryFileFilter.INSTANCE);
```

### Example 2

```java
File dir = new File(".");
DirectoryFileFilter filter = new DirectoryFileFilter();
File[] files = dir.listFiles(filter);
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
import io.microsphere.io.filter.DirectoryFileFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `accept` |  |

## See Also

- `IOFileFilter`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
