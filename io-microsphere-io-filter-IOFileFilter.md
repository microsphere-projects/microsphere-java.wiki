# IOFileFilter

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/filter/IOFileFilter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/filter/IOFileFilter.java)

## Overview

A compound interface that combines the functionalities of `FileFilter` and
`FilenameFilter`. Implementations of this interface can be used to filter both
`File` objects directly and files based on their parent directory and name.

### Example Usage



Example 1: Filtering only directories:


<pre>
IOFileFilter directoryFilter = file -> file.isDirectory();
</pre>




Example 2: Filtering files ending with ".txt":


<pre>
IOFileFilter textFileFilter = (dir, name) -> name.endsWith(".txt");
</pre>

### Declaration

```java
public interface IOFileFilter extends FileFilter, FilenameFilter
```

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

### Example 1

```java
IOFileFilter directoryFilter = file -> file.isDirectory();
```

### Example 2

```java
IOFileFilter textFileFilter = (dir, name) -> name.endsWith(".txt");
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
import io.microsphere.io.filter.IOFileFilter;
```

## See Also

- `FileFilter`
- `FilenameFilter`
- `Filter`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
