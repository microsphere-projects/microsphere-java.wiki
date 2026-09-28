# ManagementUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.management` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/management/ManagementUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/management/ManagementUtils.java)

## Overview

Utility class for management-related operations

### Declaration

```java
public abstract class ManagementUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.20-SNAPSHOT`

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

### Method Examples

#### `getCurrentProcessId`

```java
// Get the current process ID
long pid = ManagementUtils.getCurrentProcessId();
if (pid != -1) {
    System.out.println("Current Process ID: " + pid);
} else {
    System.out.println("Failed to resolve process ID.");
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
import io.microsphere.management.ManagementUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getCurrentProcessId` | Get the process ID of current JVM |

### Method Details

#### `getCurrentProcessId`

```java
public static long getCurrentProcessId()
```

Get the process ID of current JVM

### Example Usage
<pre>`// Get the current process ID
long pid = ManagementUtils.getCurrentProcessId();
if (pid != -1) {
    System.out.println("Current Process ID: " + pid);
` else {
    System.out.println("Failed to resolve process ID.");
}
}</pre>




This class uses the ServiceLoader pattern to discover and load all available implementations of
`ProcessIdResolver`, and selects the most appropriate one based on support and priority.
If no resolver can determine the process ID, it defaults to `io.microsphere.process.ProcessIdResolver#UNKNOWN_PROCESS_ID`.

## See Also

- `ProcessIdResolver`
- `ServiceLoaderUtils`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
