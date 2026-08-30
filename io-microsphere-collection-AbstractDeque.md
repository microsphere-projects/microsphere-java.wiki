# AbstractDeque

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/AbstractDeque.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/AbstractDeque.java)

## Overview

Abstract `Deque` implementation that provides default implementations for some of the
operations in the `Deque` interface.



This class extends `AbstractQueue`, which itself extends `java.util.AbstractCollection`,
and hence inherits behaviors such as size, isEmpty, etc. Subclasses need to implement the abstract
methods defined by the deque contract, such as insertion, removal, and access methods.



The default implementations in this class make assumptions about the behavior of other methods,
so subclasses should ensure consistent behavior when overriding any of these methods.

### Example Usage
<pre>`public class SimpleDeque extends AbstractDeque {
    private final List list = new ArrayList<>();

    public void addFirst(E e) {
        list.add(0, e);
    `

    public void addLast(E e) {
        list.add(e);
    }

    public E peekFirst() {
        return list.isEmpty() ? null : list.get(0);
    }

    public E peekLast() {
        return list.isEmpty() ? null : list.get(list.size() - 1);
    }

    public E pollFirst() {
        return list.isEmpty() ? null : list.remove(0);
    }

    public E pollLast() {
        return list.isEmpty() ? null : list.remove(list.size() - 1);
    }

    public boolean removeFirstOccurrence(Object o) {
        return list.remove(o);
    }

    public boolean removeLastOccurrence(Object o) {
        int index = list.lastIndexOf(o);
        if (index != -1) {
            list.remove(index);
            return true;
        }
        return false;
    }
}
 }</pre>

### Declaration

```java
public abstract class AbstractDeque<E> extends AbstractQueue<E> implements Deque<E>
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
public class SimpleDeque<E> extends AbstractDeque<E> {
    private final List<E> list = new ArrayList<>();

    public void addFirst(E e) {
        list.add(0, e);
    }

    public void addLast(E e) {
        list.add(e);
    }

    public E peekFirst() {
        return list.isEmpty() ? null : list.get(0);
    }

    public E peekLast() {
        return list.isEmpty() ? null : list.get(list.size() - 1);
    }

    public E pollFirst() {
        return list.isEmpty() ? null : list.remove(0);
    }

    public E pollLast() {
        return list.isEmpty() ? null : list.remove(list.size() - 1);
    }

    public boolean removeFirstOccurrence(Object o) {
        return list.remove(o);
    }

    public boolean removeLastOccurrence(Object o) {
        int index = list.lastIndexOf(o);
        if (index != -1) {
            list.remove(index);
            return true;
        }
        return false;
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
import io.microsphere.collection.AbstractDeque;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addFirst` |  |
| `addLast` |  |
| `removeFirst` |  |
| `removeLast` |  |
| `removeFirstOccurrence` |  |
| `push` |  |
| `pop` |  |
| `offer` |  |
| `poll` |  |
| `peek` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
