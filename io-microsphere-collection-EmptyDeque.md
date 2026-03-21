# EmptyDeque

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/EmptyDeque.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/EmptyDeque.java)

## Overview

An empty and immutable `Deque` implementation that throws `UnsupportedOperationException`
for methods that attempt to modify the deque, and returns appropriate default values for read-only operations.



This class is a singleton implementation, and it's serializable. It's useful as a placeholder or
default value where an empty deque is needed without creating a new instance every time.

### Example Usage
<pre>`Deque deque = EmptyDeque.INSTANCE;

// Reading from the deque
System.out.println(deque.isEmpty()); // true
System.out.println(deque.size());    // 0

// Iterating over elements (no output)
for (String element : deque) {
    System.out.println(element);
`

// Attempting to modify will throw an exception
try {
    deque.add("test");
} catch (UnsupportedOperationException e) {
    System.out.println("Modification not allowed: " + e.getMessage());
}
}</pre>

### Declaration

```java
public class EmptyDeque<E> extends AbstractDeque<E> implements Serializable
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
Deque<String> deque = EmptyDeque.INSTANCE;

// Reading from the deque
System.out.println(deque.isEmpty()); // true
System.out.println(deque.size());    // 0

// Iterating over elements (no output)
for (String element : deque) {
    System.out.println(element);
}

// Attempting to modify will throw an exception
try {
    deque.add("test");
} catch (UnsupportedOperationException e) {
    System.out.println("Modification not allowed: " + e.getMessage());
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
import io.microsphere.collection.EmptyDeque;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `iterator` |  |
| `descendingIterator` |  |
| `offerFirst` |  |
| `offerLast` |  |
| `pollFirst` |  |
| `pollLast` |  |
| `getFirst` |  |
| `getLast` |  |
| `peekFirst` |  |
| `peekLast` |  |
| `removeLastOccurrence` |  |
| `remove` |  |
| `size` |  |

## See Also

- `AbstractDeque`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
