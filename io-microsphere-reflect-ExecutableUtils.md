# ExecutableUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/ExecutableUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/ExecutableUtils.java)

## Overview

The utility class for Java Reflection `Executable`

### Declaration

```java
public abstract class ExecutableUtils implements Utils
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

### Method Examples

#### `execute`

```java
Method method = MyClass.class.getMethod("myMethod");
ExecutableUtils.execute(method, executable -> {
    // Perform some operation with the executable
    executable.invoke(instance);
});
```

```java
try {
    ExecutableUtils.execute(method, executable -> {
        executable.invoke(instance);
    });
} catch (RuntimeException e) {
    System.err.println("Execution failed: " + e.getMessage());
}
```

#### `execute`

```java
Method method = MyClass.class.getMethod("myMethod");
String result = ExecutableUtils.execute(method, () -> {
    return (String) method.invoke(instance);
});
```

```java
try {
    String result = ExecutableUtils.execute(method, () -> {
        return (String) method.invoke(instance);
    });
} catch (RuntimeException e) {
    System.err.println("Execution failed: " + e.getMessage());
}
```

#### `execute`

```java
Method method = MyClass.class.getMethod("myMethod", String.class);
String result = ExecutableUtils.execute(method, m -> {
    return (String) m.invoke(instance, "Hello");
});
```

```java
try {
    Method method = MyClass.class.getMethod("myMethod", String.class);
    String result = ExecutableUtils.execute(method, m -> {
        return (String) m.invoke(instance, "Hello");
    });
} catch (IllegalStateException e) {
    System.err.println("Member is inaccessible: " + e.getMessage());
} catch (IllegalArgumentException e) {
    System.err.println("Argument mismatch: " + e.getMessage());
} catch (RuntimeException e) {
    System.err.println("Execution failed: " + e.getMessage());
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
import io.microsphere.reflect.ExecutableUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `execute` | Executes the given `Executable` object using the provided callback. |
| `execute` | Executes the given `Executable` object using a `ThrowableSupplier`. |
| `execute` | Executes the provided `Executable` using the given callback function. |
| `matchParameterTypes` | Matches the parameter types of the given `Executable` with the provided arguments. |

### Method Details

#### `execute`

```java
public static <E extends Executable & Member> void execute(@Nonnull E object, @Nonnull ThrowableConsumer<E> callback)
```

Executes the given `Executable` object using the provided callback.



This method is typically used when no return value is expected from the execution,
and any exception thrown during execution will be wrapped and rethrown as a
`RuntimeException`, `IllegalStateException`, or
`IllegalArgumentException` depending on the cause.

### Example Usage
<pre>`Method method = MyClass.class.getMethod("myMethod");
ExecutableUtils.execute(method, executable -> {
    // Perform some operation with the executable
    executable.invoke(instance);
`);
}</pre>



If an exception occurs during execution:

<pre>`try {
    ExecutableUtils.execute(method, executable -> {
        executable.invoke(instance);
    `);
} catch (RuntimeException e) {
    System.err.println("Execution failed: " + e.getMessage());
}
}</pre>

#### `execute`

```java
public static <E extends Executable & Member, R> R execute(@Nonnull E executable, @Nonnull ThrowableSupplier<R> supplier)
```

Executes the given `Executable` object using a `ThrowableSupplier`.



This method is useful when you want to execute an operation that may throw a checked exception,
and you need to handle it in a clean and concise way. The supplier's execution result will be returned
if successful, or an appropriate runtime exception will be thrown if an error occurs.

### Example Usage
<pre>`Method method = MyClass.class.getMethod("myMethod");
String result = ExecutableUtils.execute(method, () -> {
    return (String) method.invoke(instance);
`);
}</pre>



If an exception occurs during execution:

<pre>`try {
    String result = ExecutableUtils.execute(method, () -> {
        return (String) method.invoke(instance);
    `);
} catch (RuntimeException e) {
    System.err.println("Execution failed: " + e.getMessage());
}
}</pre>

#### `execute`

```java
public static <E extends Executable & Member, R> R execute(@Nonnull E executableMember, @Nonnull ThrowableFunction<E, R> callback)
```

Executes the provided `Executable` using the given callback function.



This method handles common reflection-related exceptions and wraps them into appropriate runtime exceptions.
It is suitable for executing operations that return a result, allowing custom handling of the executable member.

### Example Usage
<pre>`Method method = MyClass.class.getMethod("myMethod", String.class);
String result = ExecutableUtils.execute(method, m -> {
    return (String) m.invoke(instance, "Hello");
`);
}</pre>



If an exception occurs during execution:

<pre>`try {
    Method method = MyClass.class.getMethod("myMethod", String.class);
    String result = ExecutableUtils.execute(method, m -> {
        return (String) m.invoke(instance, "Hello");
    `);
} catch (IllegalStateException e) {
    System.err.println("Member is inaccessible: " + e.getMessage());
} catch (IllegalArgumentException e) {
    System.err.println("Argument mismatch: " + e.getMessage());
} catch (RuntimeException e) {
    System.err.println("Execution failed: " + e.getMessage());
}
}</pre>

#### `matchParameterTypes`

```java
public static boolean matchParameterTypes(@Nonnull Executable executable, @Nonnull Object... args)
```

Matches the parameter types of the given `Executable` with the provided arguments.

## See Also

- `Executable`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
