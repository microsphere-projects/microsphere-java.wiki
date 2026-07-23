# ReversedDeque

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/ReversedDeque.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/ReversedDeque.java)

## Overview

Reverse ordered `Deque` based on JDK 21 `java.util.ReverseOrderDequeView`

### Declaration

```java
public class ReversedDeque<E> extends DelegatingDeque<E>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.16-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 8 | ✅ Compatible |
| Java 11 | ✅ Compatible |
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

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
import io.microsphere.collection.ReversedDeque;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `of` |  |
| `forEach` |  |
| `iterator` |  |
| `spliterator` |  |
| `add` |  |
| `addAll` |  |
| `remove` |  |
| `removeAll` |  |
| `retainAll` |  |
| `toArray` |  |
| `toArray` |  |
| `addFirst` |  |
| `addLast` |  |
| `descendingIterator` |  |
| `element` |  |
| `getFirst` |  |
| `getLast` |  |
| `offer` |  |
| `offerFirst` |  |
| `offerLast` |  |

## See Also

- `Deque`
- `java.util.ReverseOrderDequeView`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
