# VirtualMachineProcessIdResolver

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.process` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/process/VirtualMachineProcessIdResolver.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/process/VirtualMachineProcessIdResolver.java)

## Overview

A `ProcessIdResolver` implementation for retrieving the process ID using the SUN JVM internal APIs.



This resolver utilizes reflection to access the internal fields and methods of the JVM, specifically
targeting the `sun.management.VMManagementImpl` class which provides a method to retrieve the native
process ID.

### How It Works


The process ID is obtained via reflection by accessing the hidden "jvm" field in the `RuntimeMXBean`
instance, and then invoking the `getProcessId()` method on that internal object. This approach is
specific to the HotSpot JVM and may not be available on all JVM implementations.

### Example Usage
<pre>`ProcessIdResolver resolver = new VirtualMachineProcessIdResolver();
if (resolver.supports()) {
    Long pid = resolver.current();
    System.out.println("Current Process ID: " + pid);
`
}</pre>

### Priority


This resolver has a priority level of `#getPriority()`, making it preferred over some other resolvers
but not the highest priority. The priority helps determine which resolver should be used when multiple
resolvers are available.

### Declaration

```java
public class VirtualMachineProcessIdResolver implements ProcessIdResolver
```

**Author:** Mercy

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
ProcessIdResolver resolver = new VirtualMachineProcessIdResolver();
if (resolver.supports()) {
    Long pid = resolver.current();
    System.out.println("Current Process ID: " + pid);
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
import io.microsphere.process.VirtualMachineProcessIdResolver;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `supports` |  |
| `current` |  |
| `getPriority` |  |

## See Also

- `ProcessIdResolver`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
