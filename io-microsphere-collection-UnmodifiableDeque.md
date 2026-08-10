# UnmodifiableDeque

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/UnmodifiableDeque.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/UnmodifiableDeque.java)

## Overview

An unmodifiable view of a `Deque`. This implementation decorates a given deque and prevents any
modification operations from succeeding. All mutation methods, such as `#addFirst`, `#addLast`,
`#push`, and others, throw an `UnsupportedOperationException`.




The behavior of this class is undefined if the underlying deque is modified directly while this view exists.
It is intended to be used for creating immutable snapshots of deques where modification attempts are not allowed.





### Example Usage


<pre>`Deque mutableDeque = new LinkedList<>();
mutableDeque.addFirst("World");
Deque unmodifiableDeque = new UnmodifiableDeque<>(mutableDeque);
unmodifiableDeque.addFirst("Hello"); // throws UnsupportedOperationException
 `</pre>




This class is serializable if the underlying deque is serializable.

### Declaration

```java
public class UnmodifiableDeque<E> extends UnmodifiableQueue<E> implements Deque<E>, Serializable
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
Deque<String> mutableDeque = new LinkedList<>();
mutableDeque.addFirst("World");
Deque<String> unmodifiableDeque = new UnmodifiableDeque<>(mutableDeque);
unmodifiableDeque.addFirst("Hello"); // throws UnsupportedOperationException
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
import io.microsphere.collection.UnmodifiableDeque;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addFirst` |  |
| `addLast` |  |
| `offerFirst` |  |
| `offerLast` |  |
| `removeFirst` |  |
| `removeLast` |  |
| `pollFirst` |  |
| `pollLast` |  |
| `getFirst` |  |
| `getLast` |  |
| `peekFirst` |  |
| `peekLast` |  |
| `removeFirstOccurrence` |  |
| `removeLastOccurrence` |  |
| `push` |  |
| `pop` |  |
| `descendingIterator` |  |

## See Also

- `Deque`
- `CollectionUtils#unmodifiableIterator(Iterator)`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
