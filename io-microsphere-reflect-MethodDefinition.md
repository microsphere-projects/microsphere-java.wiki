# MethodDefinition

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/MethodDefinition.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/MethodDefinition.java)

## Overview

The definition class of Java `Method`, providing a structured way to define and resolve methods
by their name, parameter types, and declaring class. This class serves as a convenient wrapper for
method metadata and resolution logic.

### Example Usage
<pre>`// Define a method without deprecation information
MethodDefinition methodDef = new MethodDefinition("1.0.0", "com.example.MyClass", "myMethod", "java.lang.String", "int");

// Define a deprecated method
Deprecation deprecation = new Deprecation("2.0.0", "Use newMethod instead.");
MethodDefinition deprecatedMethodDef = new MethodDefinition("1.0.0", deprecation, "com.example.MyClass", "oldMethod", "java.util.List");

// Resolve and invoke the method
Method method = methodDef.getMethod(); // May return null if not found
String result = methodDef.invoke(instance, "example", 42); // Invokes myMethod with String and int parameters
`</pre>

### Declaration

```java
public final class MethodDefinition extends ExecutableDefinition<Method>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.22-SNAPSHOT`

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
// Define a method without deprecation information
MethodDefinition methodDef = new MethodDefinition("1.0.0", "com.example.MyClass", "myMethod", "java.lang.String", "int");

// Define a deprecated method
Deprecation deprecation = new Deprecation("2.0.0", "Use newMethod instead.");
MethodDefinition deprecatedMethodDef = new MethodDefinition("1.0.0", deprecation, "com.example.MyClass", "oldMethod", "java.util.List");

// Resolve and invoke the method
Method method = methodDef.getMethod(); // May return null if not found
String result = methodDef.invoke(instance, "example", 42); // Invokes myMethod with String and int parameters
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
import io.microsphere.reflect.MethodDefinition;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMethodName` |  |
| `getMethod` | The resolved method |
| `invoke` | Invokes the underlying method represented by this `Method` |

### Method Details

#### `invoke`

```java
public <R> R invoke(@Nullable Object instance, Object... args)
```

Invokes the underlying method represented by this `Method`
object, on the specified object with the specified parameters.
Individual parameters are automatically unwrapped to match
primitive formal parameters, and both primitive and reference
parameters are subject to method invocation conversions as
necessary.

## See Also

- `Method`
- `Version`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
