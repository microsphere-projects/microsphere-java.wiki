# ReadOnlyIterator

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/ReadOnlyIterator.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/ReadOnlyIterator.java)

## Overview

A skeletal implementation of the `Iterator` interface, designed to support
read-only iteration. This class provides a default implementation for the
`#remove()` method, which throws an `IllegalStateException`,
indicating that removal is not supported.

### Example Usage
<pre>`public class MyReadOnlyIterator extends ReadOnlyIterator {
    private String[] data = {"apple", "banana", "cherry"`;
    private int index = 0;

### Declaration

```java
public abstract class ReadOnlyIterator<E> implements Iterator<E>
```

## Version Information

- **Introduced in:** `0.3.19-SNAPSHOT` (current)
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
public class MyReadOnlyIterator extends ReadOnlyIterator<String> {
    private String[] data = {"apple", "banana", "cherry"};
    private int index = 0;

    @Override
    public boolean hasNext() {
        return index < data.length;
    }

    @Override
    public String next() {
        return data[index++];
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
import io.microsphere.collection.ReadOnlyIterator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `remove` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
