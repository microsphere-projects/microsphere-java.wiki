# ConditionalEventListener

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/event/ConditionalEventListener.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/event/ConditionalEventListener.java)

## Overview

A conditional extension of the `EventListener` interface that allows filtering events before handling.



`ConditionalEventListener` provides an additional method, `#accept(Event)`, which is invoked
before the actual event handling (`EventListener#onEvent(Event)`) takes place. If the method returns
`true`, the event will be processed by this listener; otherwise, it will be skipped.

### Example Usage
<pre>`ConditionalEventListener listener = new ConditionalEventListener<>() {
    public boolean accept(MyEvent event) {
        // Only accept events with a specific flag
        return event.isImportant();
    `

    public void onEvent(MyEvent event) {
        System.out.println("Handling important event: " + event);
    }
};
}</pre>



In this example, only events marked as "important" are handled by the listener.

### Declaration

```java
public interface ConditionalEventListener<E extends Event> extends EventListener<E>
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
ConditionalEventListener<MyEvent> listener = new ConditionalEventListener<>() {
    public boolean accept(MyEvent event) {
        // Only accept events with a specific flag
        return event.isImportant();
    }

    public void onEvent(MyEvent event) {
        System.out.println("Handling important event: " + event);
    }
};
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
import io.microsphere.event.ConditionalEventListener;
```

## See Also

- `EventListener`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
