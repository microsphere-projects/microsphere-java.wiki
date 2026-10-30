# UnmodifiableIterator

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/UnmodifiableIterator.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/UnmodifiableIterator.java)

## Overview

An `Iterator` that is unmodifiable, meaning the elements cannot be removed.
This class extends the `ReadOnlyIterator`, which throws an exception when the
remove operation is attempted.

### Example Usage
<pre>
  List list = Arrays.asList("one", "two", "three");
  Iterator unmodifiableIterator = new UnmodifiableIterator<>(list.iterator());

  while (unmodifiableIterator.hasNext()) {
      System.out.println(unmodifiableIterator.next());
  }

  // Attempting to remove will throw an IllegalStateException
  try {
      unmodifiableIterator.remove();
  } catch (IllegalStateException e) {
      System.out.println("Cannot remove elements from an unmodifiable iterator.");
  }
</pre>

### Declaration

```java
public class UnmodifiableIterator<E> extends ReadOnlyIterator<E>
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
List<String> list = Arrays.asList("one", "two", "three");
  Iterator<String> unmodifiableIterator = new UnmodifiableIterator<>(list.iterator());

  while (unmodifiableIterator.hasNext()) {
      System.out.println(unmodifiableIterator.next());
  }

  // Attempting to remove will throw an IllegalStateException
  try {
      unmodifiableIterator.remove();
  } catch (IllegalStateException e) {
      System.out.println("Cannot remove elements from an unmodifiable iterator.");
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
import io.microsphere.collection.UnmodifiableIterator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `hasNext` |  |
| `next` |  |
| `forEachRemaining` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
