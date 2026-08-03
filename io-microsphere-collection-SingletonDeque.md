# SingletonDeque

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/SingletonDeque.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/SingletonDeque.java)

## Overview

A `Deque` implementation that holds a single, immutable element.



This class provides a lightweight, read-only deque structure containing exactly one element.
All operations that attempt to modify the deque (e.g., add, remove, poll) will throw an
`UnsupportedOperationException` because the deque is designed to be immutable.


### Example Usage
<pre>`SingletonDeque deque = new SingletonDeque<>("Hello");

System.out.println(deque.getFirst()); // Output: Hello
System.out.println(deque.getLast());  // Output: Hello
System.out.println(deque.size());     // Output: 1

try {
    deque.addFirst("World");
` catch (UnsupportedOperationException e) {
    System.out.println("Modification not allowed");
}

Iterator it = deque.iterator();
while (it.hasNext()) {
    System.out.println(it.next()); // Output: Hello
}
}</pre>

### Declaration

```java
public class SingletonDeque<E> extends AbstractDeque<E> implements Serializable
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.17-SNAPSHOT`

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
SingletonDeque<String> deque = new SingletonDeque<>("Hello");

System.out.println(deque.getFirst()); // Output: Hello
System.out.println(deque.getLast());  // Output: Hello
System.out.println(deque.size());     // Output: 1

try {
    deque.addFirst("World");
} catch (UnsupportedOperationException e) {
    System.out.println("Modification not allowed");
}

Iterator<String> it = deque.iterator();
while (it.hasNext()) {
    System.out.println(it.next()); // Output: Hello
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
import io.microsphere.collection.SingletonDeque;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `iterator` |  |
| `descendingIterator` |  |
| `removeFirstOccurrence` |  |
| `offerFirst` |  |
| `offerLast` |  |
| `pollFirst` |  |
| `pollLast` |  |
| `getFirst` |  |
| `getLast` |  |
| `peekFirst` |  |
| `peekLast` |  |
| `removeLastOccurrence` |  |
| `size` |  |

## See Also

- `AbstractDeque`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
