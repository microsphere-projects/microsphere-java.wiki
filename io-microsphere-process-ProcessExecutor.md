# ProcessExecutor

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.process` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/process/ProcessExecutor.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/process/ProcessExecutor.java)

## Overview

`Process` Executor



Executes operating system commands and manages the execution lifecycle, including handling input/output streams,
monitoring process status, and enforcing timeouts. This class wraps command execution in a structured way to provide
enhanced control and integration with the framework.



The command and its options are passed to `ProcessBuilder` as an argument array, preserved as-is:
whitespace inside an argument (e.g. `"-Dfoo=a b"`) is passed to the process as a single token, and no
shell is involved at all.

### Example Usage
<pre>
    // Execute a simple command with options and capture output
    ProcessExecutor executor = new ProcessExecutor("ls", "-l", "/home");
    ByteArrayOutputStream outputStream = new ByteArrayOutputStream();
    executor.execute(outputStream);
    System.out.println("Command Output: " + outputStream.toString());

    // Execute a command with timeout protection
    try {
        executor.execute(outputStream, 5000); // 5 seconds timeout
    } catch (TimeoutException e) {
        System.err.println("Command timed out!");
    }
</pre>

### Declaration

```java
public class ProcessExecutor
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
// Execute a simple command with options and capture output
    ProcessExecutor executor = new ProcessExecutor("ls", "-l", "/home");
    ByteArrayOutputStream outputStream = new ByteArrayOutputStream();
    executor.execute(outputStream);
    System.out.println("Command Output: " + outputStream.toString());

    // Execute a command with timeout protection
    try {
        executor.execute(outputStream, 5000); // 5 seconds timeout
    } catch (TimeoutException e) {
        System.err.println("Command timed out!");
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
import io.microsphere.process.ProcessExecutor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `execute` | The default proeprty value for the timeout of process execution : 30 seconds |
| `execute` | Execute current process. |
| `execute` | Execute current process. |

### Method Details

#### `execute`

```java
public void execute(@Nonnull OutputStream outputStream)
```

The default proeprty value for the timeout of process execution : 30 seconds
/
public static final String DEFAULT_PROCESS_EXECUTION_TIMEOUT_PROPERTY_VAUE = "30000";

/**
The default value for the timeout of process execution : 30 seconds
/
public static final long DEFAULT_PROCESS_EXECUTION_TIMEOUT = parseLong(DEFAULT_PROCESS_EXECUTION_TIMEOUT_PROPERTY_VAUE);

/**
The property name for the timeout of process execution : "process.execution.timeout"

## See Also

- `ProcessManager`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
