# GenericEvent

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/event/GenericEvent.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/event/GenericEvent.java)

## Overview

A generic implementation of the `Event` class that allows for type-safe event handling.



This class extends the base `Event` class and provides a way to carry an arbitrary source object
associated with the event. The source can be accessed in a type-safe manner using the `#getSource()` method.


### Example Usage
<pre>
// Create a new GenericEvent with a String source
GenericEvent event = new GenericEvent<>("Hello, World!");

// Access the source with its original type
String source = event.getSource(); // No casting needed

// Get the timestamp when the event was created
long timestamp = event.getTimestamp();
</pre>

### Declaration

```java
public class GenericEvent<S> extends Event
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
// Create a new GenericEvent with a String source
GenericEvent<String> event = new GenericEvent<>("Hello, World!");

// Access the source with its original type
String source = event.getSource(); // No casting needed

// Get the timestamp when the event was created
long timestamp = event.getTimestamp();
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
import io.microsphere.event.GenericEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getSource` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
