# IterableAdapter

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/IterableAdapter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/IterableAdapter.java)

## Overview

An adapter that wraps an `Iterator` and provides an `Iterable` interface.



This allows the iteration over a sequence of elements using the enhanced for loop (for-each loop)
or other constructs that expect an `Iterable`.




### Example Usage
<pre>`Iterator iterator = Arrays.asList("one", "two", "three").iterator();
    Iterable iterable = new IterableAdapter<>(iterator);

    for (String value : iterable) {
        System.out.println(value);
    `
 }</pre>

### Declaration

```java
public class IterableAdapter<T> implements Iterable<T>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.23-SNAPSHOT`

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
Iterator<String> iterator = Arrays.asList("one", "two", "three").iterator();
    Iterable<String> iterable = new IterableAdapter<>(iterator);

    for (String value : iterable) {
        System.out.println(value);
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
import io.microsphere.collection.IterableAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `iterator` |  |

## See Also

- `CollectionUtils#toIterable(Iterator)`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
