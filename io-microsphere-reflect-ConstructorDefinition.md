# ConstructorDefinition

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/ConstructorDefinition.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/ConstructorDefinition.java)

## Overview

The definition class for `Constructor`

### Example Usage
<pre>
// Create a ConstructorDefinition for String(int) constructor
ConstructorDefinition def = new ConstructorDefinition("1.0.0", "java.lang.String", "java.lang.Integer");

// Get the actual Constructor object
Constructor constructor = def.getConstructor();

// Create a new instance using the constructor
String instance = def.newInstance(123);
</pre>

### Declaration

```java
public final class ConstructorDefinition extends ExecutableDefinition<Constructor>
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
// Create a ConstructorDefinition for String(int) constructor
ConstructorDefinition def = new ConstructorDefinition("1.0.0", "java.lang.String", "java.lang.Integer");

// Get the actual Constructor object
Constructor<?> constructor = def.getConstructor();

// Create a new instance using the constructor
String instance = def.newInstance(123);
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
import io.microsphere.reflect.ConstructorDefinition;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getConstructor` |  |
| `newInstance` | Create an instance by the specified `Constructor` and arguments |

### Method Details

#### `newInstance`

```java
public <T> T newInstance(Object... args)
```

Create an instance by the specified `Constructor` and arguments

## See Also

- `Constructor`
- `ExecutableDefinition`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
