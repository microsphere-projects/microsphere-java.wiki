# Prioritized

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.lang` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/lang/Prioritized.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/lang/Prioritized.java)

## Overview

`Prioritized` interface can be implemented by objects that
should be sorted, for example the tasks in executable queue.



Implementing classes should typically also implement the `#getPriority()` method
to define their priority value. The priority is used to determine ordering via the
`#compareTo(Prioritized)` method, which compares based on the returned priority values.

### Example Usage
<pre>`public class MyTask implements Prioritized {
    private final int priority;

    public MyTask(int priority) {
        this.priority = priority;
    `

    public int getPriority() {
        return priority;
    }
}

// Sorting a list of Prioritized objects
List tasks = new ArrayList<>();
tasks.add(new MyTask(5));
tasks.add(new MyTask(1));
Collections.sort(tasks);
}</pre>

### Declaration

```java
public interface Prioritized extends Comparable<Prioritized>
```

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.18-SNAPSHOT`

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
public class MyTask implements Prioritized {
    private final int priority;

    public MyTask(int priority) {
        this.priority = priority;
    }

    public int getPriority() {
        return priority;
    }
}

// Sorting a list of Prioritized objects
List<Prioritized> tasks = new ArrayList<>();
tasks.add(new MyTask(5));
tasks.add(new MyTask(1));
Collections.sort(tasks);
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
import io.microsphere.lang.Prioritized;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
