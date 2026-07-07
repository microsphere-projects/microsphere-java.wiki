# DelegatingBlockingQueue

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.concurrent` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/concurrent/DelegatingBlockingQueue.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/concurrent/DelegatingBlockingQueue.java)

## Overview

A delegating implementation of `BlockingQueue` that wraps another
`BlockingQueue` instance and forwards all method calls to it.



This class can be used as a base class for decorators that add functionality
to a `BlockingQueue`, such as adding instrumentation, validation,
or other cross-cutting concerns.


### Example Usage
<pre>`BlockingQueue delegate = new LinkedBlockingQueue<>();
DelegatingBlockingQueue queue = new DelegatingBlockingQueue<>(delegate);

queue.put("item");              // Adds an element to the queue
String item = queue.take();     // Retrieves and removes an element
`</pre>

### Declaration

```java
public class DelegatingBlockingQueue<E> implements BlockingQueue<E>, DelegatingWrapper
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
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
BlockingQueue<String> delegate = new LinkedBlockingQueue<>();
DelegatingBlockingQueue<String> queue = new DelegatingBlockingQueue<>(delegate);

queue.put("item");              // Adds an element to the queue
String item = queue.take();     // Retrieves and removes an element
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
import io.microsphere.concurrent.DelegatingBlockingQueue;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `iterator` |  |
| `toArray` |  |
| `toArray` |  |
| `containsAll` |  |
| `addAll` |  |
| `removeAll` |  |
| `removeIf` |  |
| `retainAll` |  |
| `clear` |  |
| `spliterator` |  |
| `stream` |  |
| `parallelStream` |  |
| `add` |  |
| `offer` |  |
| `put` |  |
| `offer` |  |
| `take` |  |
| `poll` |  |
| `remainingCapacity` |  |
| `remove` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
