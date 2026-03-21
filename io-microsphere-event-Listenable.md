# Listenable

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/event/Listenable.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/event/Listenable.java)

## Overview

A component that allows registration and management of `EventListener` instances.
Implementations of this interface provide methods to add, remove, and retrieve event listeners,
and may support additional features such as ordering based on listener priority.

### Example Usage
<pre>
public class MyListenable implements Listenable {
    // Implementation details...
}

Listenable listenable = new MyListenable();
listenable.addEventListener(new MyEventListener());
</pre>

### Declaration

```java
public interface Listenable<E extends EventListener<?>>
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
public class MyListenable implements Listenable<MyEventListener> {
    // Implementation details...
}

Listenable<MyEventListener> listenable = new MyListenable();
listenable.addEventListener(new MyEventListener());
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
import io.microsphere.event.Listenable;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onEvent` |  |

## See Also

- `EventDispatcher`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
