# StandardFileWatchService

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/StandardFileWatchService.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/StandardFileWatchService.java)

## Overview

/**
Standard implementation of the `FileWatchService` interface using JDK 7's
`WatchService` API. This class monitors files or directories for creation,
modification, and deletion events.

### Key Features

    - Supports watching individual files or entire directories.
    - Allows filtering based on event types: CREATED, MODIFIED, DELETED.
    - Uses a thread-safe design to handle concurrent listeners and events.
    - Provides auto-closeable behavior via the `#close()` method.


### Example Usage
<pre>`// Example 1: Watching a single file for modification events
FileWatchService watchService = new StandardFileWatchService();
File fileToWatch = new File("/path/to/file.txt");
FileChangedListener listener = event -> System.out.println("File changed: " + event.getFile());

watchService.watch(fileToWatch, listener, FileChangedEvent.Kind.MODIFIED);

// Example 2: Watching a directory for all types of events with multiple listeners
File dirToWatch = new File("/path/to/directory");
List listeners = Arrays.asList(
    event -> System.out.println("Listener 1 triggered: " + event),
    event -> System.out.println("Listener 2 triggered: " + event)
);

watchService.watch(dirToWatch, listeners); // All kinds by default
`</pre>




Make sure to call `#close()` when you're done using the service to release resources.

### Declaration

```java
public class StandardFileWatchService implements FileWatchService, AutoCloseable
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
// Example 1: Watching a single file for modification events
FileWatchService watchService = new StandardFileWatchService();
File fileToWatch = new File("/path/to/file.txt");
FileChangedListener listener = event -> System.out.println("File changed: " + event.getFile());

watchService.watch(fileToWatch, listener, FileChangedEvent.Kind.MODIFIED);

// Example 2: Watching a directory for all types of events with multiple listeners
File dirToWatch = new File("/path/to/directory");
List<FileChangedListener> listeners = Arrays.asList(
    event -> System.out.println("Listener 1 triggered: " + event),
    event -> System.out.println("Listener 2 triggered: " + event)
);

watchService.watch(dirToWatch, listeners); // All kinds by default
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
import io.microsphere.io.StandardFileWatchService;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `start` |  |
| `stop` |  |
| `isStarted` |  |
| `close` |  |
| `watch` |  |

## See Also

- `WatchService`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
