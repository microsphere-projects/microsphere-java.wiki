# ClassDefinition

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/ClassDefinition.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/ClassDefinition.java)

## Overview

A concrete implementation of `ReflectiveDefinition` representing the definition of a Java class.



This class provides reflection-based access to information about a class, including its name,
version since introduction, deprecation status, and whether it is currently present in the runtime
environment.

### Example Usage
<pre>`// Create a ClassDefinition for a class introduced in version "1.0.0"
ClassDefinition definition = new ClassDefinition("1.0.0", "java.util.ArrayList");

// Check if the class is available in the current runtime
boolean isPresent = definition.isPresent(); // returns true if 'ArrayList' is found

// Get the version since the class was introduced
Version sinceVersion = definition.getSince(); // e.g., version "1.0.0"

// Get the resolved Class object (may be null if not found)
Class resolvedClass = definition.getResolvedClass();
`</pre>



If the class is marked as deprecated, you can retrieve the deprecation details using
`#getDeprecation()`.

### Declaration

```java
public final class ClassDefinition extends ReflectiveDefinition
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.21-SNAPSHOT`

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
// Create a ClassDefinition for a class introduced in version "1.0.0"
ClassDefinition definition = new ClassDefinition("1.0.0", "java.util.ArrayList");

// Check if the class is available in the current runtime
boolean isPresent = definition.isPresent(); // returns true if 'ArrayList' is found

// Get the version since the class was introduced
Version sinceVersion = definition.getSince(); // e.g., version "1.0.0"

// Get the resolved Class object (may be null if not found)
Class<?> resolvedClass = definition.getResolvedClass();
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
import io.microsphere.reflect.ClassDefinition;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isPresent` |  |

## See Also

- `ReflectiveDefinition`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
