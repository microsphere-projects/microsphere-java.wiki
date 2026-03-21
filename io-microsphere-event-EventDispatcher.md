# EventDispatcher

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/event/EventDispatcher.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/event/EventDispatcher.java)

## Overview

An interface that defines the contract for dispatching events to registered listeners.



The EventDispatcher is responsible for managing and notifying event listeners when an event occurs.
It provides methods for adding/removing listeners and dispatching events in a specific execution context.


### Example Usage
#### Example 1: Using Default Dispatcher (Sequential Execution)
<pre>`EventDispatcher dispatcher = EventDispatcher.newDefault();
dispatcher.addEventListener(myListener);
dispatcher.dispatch(new MyEvent());
`</pre>

#### Example 2: Using Parallel Dispatcher with Custom Executor
<pre>`Executor executor = Executors.newFixedThreadPool(4);
EventDispatcher dispatcher = EventDispatcher.parallel(executor);
dispatcher.addEventListener(myListener);
dispatcher.dispatch(new MyEvent());
`</pre>

#### Example 3: Adding Multiple Listeners
<pre>`dispatcher.addEventListeners(listener1, listener2, listener3);
`</pre>

### Declaration

```java
public interface EventDispatcher extends Listenable<EventListener<?>>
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

### Example 1

```java
EventDispatcher dispatcher = EventDispatcher.newDefault();
dispatcher.addEventListener(myListener);
dispatcher.dispatch(new MyEvent());
```

### Example 2

```java
Executor executor = Executors.newFixedThreadPool(4);
EventDispatcher dispatcher = EventDispatcher.parallel(executor);
dispatcher.addEventListener(myListener);
dispatcher.dispatch(new MyEvent());
```

### Example 3

```java
dispatcher.addEventListeners(listener1, listener2, listener3);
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
import io.microsphere.event.EventDispatcher;
```

## See Also

- `Event`
- `EventListener`
- `DirectEventDispatcher`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
