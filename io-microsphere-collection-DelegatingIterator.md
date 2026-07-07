# DelegatingIterator

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/DelegatingIterator.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/DelegatingIterator.java)

## Overview

A delegating implementation of the `Iterator` interface that forwards all method calls to a delegate iterator.
This class is useful when you want to wrap an existing iterator and potentially override some of its behavior.

### Example Usage
<pre>`List list = Arrays.asList("a", "b", "c");
Iterator iterator = new DelegatingIterator<>(list.iterator());
while (iterator.hasNext()) {
    System.out.println(iterator.next());
`
}</pre>

### Declaration

```java
public class DelegatingIterator<E> implements Iterator<E>, DelegatingWrapper
```

**Author:** Mercy

## Version Information

- **Introduced in:** `0.3.15-SNAPSHOT` (current)
- **Current Project Version:** `0.3.15-SNAPSHOT`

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
List<String> list = Arrays.asList("a", "b", "c");
Iterator<String> iterator = new DelegatingIterator<>(list.iterator());
while (iterator.hasNext()) {
    System.out.println(iterator.next());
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
import io.microsphere.collection.DelegatingIterator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `hasNext` |  |
| `next` |  |
| `remove` |  |
| `forEachRemaining` |  |
| `getDelegate` |  |

## See Also

- `Iterator`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
