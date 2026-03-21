# AbstractEventDispatcher

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/event/AbstractEventDispatcher.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/event/AbstractEventDispatcher.java)

## Overview

Abstract implementation of `EventDispatcher` that provides common functionality for dispatching events to
registered listeners.



This class manages the registration and removal of event listeners, maintains a cache of listeners organized by event
type, and supports dispatching events using a specified execution strategy (e.g., sequential or parallel). It also
supports sorting of listeners based on their priority via the `Prioritized` interface.

### Key Features

    - **Listener Registration:** Supports adding and removing event listeners with type safety.
    - **Event Dispatching:** Dispatches events to all relevant listeners using an execution strategy defined by an `Executor`.
    - **Listener Priority:** Listeners are sorted by priority before being notified of an event. Higher priority listeners (lower integer value) are executed first.
    - **Caching:** Maintains a thread-safe mapping from event types to listeners for efficient dispatching.
    - **Service Loading:** Optionally loads listeners via Java's SPI mechanism (`ServiceLoader`).


### Example Usage
<pre>`public class MyEvent extends Event {`

public interface MyEventListener extends EventListener {
    void onEvent(MyEvent event);
}

// Create a dispatcher with direct (sequential) execution
AbstractEventDispatcher dispatcher = new DirectEventDispatcher();

// Register a listener
dispatcher.addEventListener((MyEventListener) event -> System.out.println("Event received!"));

// Dispatch an event
dispatcher.dispatch(new MyEvent());
}</pre>

### Extending This Class


Subclasses must provide a concrete implementation of the `#getExecutor()` method that defines how events should be dispatched.

### Declaration

```java
public abstract class AbstractEventDispatcher implements EventDispatcher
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
public class MyEvent extends Event {}

public interface MyEventListener extends EventListener<MyEvent> {
    void onEvent(MyEvent event);
}

// Create a dispatcher with direct (sequential) execution
AbstractEventDispatcher dispatcher = new DirectEventDispatcher();

// Register a listener
dispatcher.addEventListener((MyEventListener) event -> System.out.println("Event received!"));

// Dispatch an event
dispatcher.dispatch(new MyEvent());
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
import io.microsphere.event.AbstractEventDispatcher;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getExecutor` | Constructor with an instance of `Executor` |

## See Also

- `EventDispatcher`
- `EventListener`
- `Event`
- `Listenable`
- `Prioritized`
- `ServiceLoader`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
