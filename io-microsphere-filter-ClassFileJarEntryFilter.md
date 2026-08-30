# ClassFileJarEntryFilter

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/filter/ClassFileJarEntryFilter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/filter/ClassFileJarEntryFilter.java)

## Overview

A `JarEntryFilter` implementation that filters only Java class files in a JAR.



This filter checks whether a given `JarEntry` represents a Java class file by:

    - Ensuring it is not a directory
    - Checking if its name ends with the ".class" extension


### Example Usage
<pre>`JarFile jarFile = new JarFile("example.jar");
Enumeration entries = jarFile.stream()
    .filter(ClassFileJarEntryFilter.INSTANCE::accept)
    .iterator();
`</pre>

### Declaration

```java
public class ClassFileJarEntryFilter implements JarEntryFilter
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

```java
JarFile jarFile = new JarFile("example.jar");
Enumeration<JarEntry> entries = jarFile.stream()
    .filter(ClassFileJarEntryFilter.INSTANCE::accept)
    .iterator();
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
import io.microsphere.filter.ClassFileJarEntryFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `accept` |  |

## See Also

- `JarEntryFilter`
- `JarEntry`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
