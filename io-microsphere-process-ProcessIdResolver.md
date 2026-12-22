# ProcessIdResolver

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.process` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/process/ProcessIdResolver.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/process/ProcessIdResolver.java)

## Overview

A strategy interface for resolving the current process ID.



Implementations of this interface are responsible for determining the identifier
of the currently running process. Different implementations may be used depending on
the runtime environment or operating system.



`ProcessIdResolver` extends `Prioritized`, allowing implementations to define
a priority value to influence the order in which they are considered when multiple resolvers
are available.

### Example Usage
<pre>`public class MyProcessIdResolver implements ProcessIdResolver {
    public int getPriority() {
        return ProcessIdResolver.NORMAL_PRIORITY;
    `

    public boolean supports() {
        return true; // or conditionally based on environment
    }

    public Long current() {
        return 12345L; // simulate process ID
    }
}</pre>

### Declaration

```java
public interface ProcessIdResolver extends Prioritized
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.34-SNAPSHOT`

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
public class MyProcessIdResolver implements ProcessIdResolver {
    public int getPriority() {
        return ProcessIdResolver.NORMAL_PRIORITY;
    }

    public boolean supports() {
        return true; // or conditionally based on environment
    }

    public Long current() {
        return 12345L; // simulate process ID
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
import io.microsphere.process.ProcessIdResolver;
```

## See Also

- `ModernProcessIdResolver`
- `ClassicProcessIdResolver`
- `VirtualMachineProcessIdResolver`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
