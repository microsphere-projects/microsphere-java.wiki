# ThrowableBiFunction

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.lang.function`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/lang/function/ThrowableBiFunction.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/lang/function/ThrowableBiFunction.java)

## Overview

Represents a function that accepts two arguments and produces a result, which may throw a `Throwable`.



This is a functional interface whose functional method is `#apply(Object, Object)`.

### Example Usage
<pre>`ThrowableBiFunction divide = (a, b) -> {
    if (b == 0) throw new ArithmeticException("Division by zero");
    return a / b;
`;

// Using execute with default exception handling
Integer result = ThrowableBiFunction.execute(10, 0, divide);
// This will internally handle the exception using DEFAULT_EXCEPTION_HANDLER and throw a RuntimeException

// Custom Exception Handling Example:
Integer resultWithCustomHandler = ThrowableBiFunction.execute(10, 0, divide, (first, second, error) -> {
    System.out.println("Error occurred: " + error.getMessage());
    return 0; // Default value on failure
});
}</pre>

### Declaration

```java
public interface ThrowableBiFunction<T, U, R>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `0.3.19-SNAPSHOT` (current)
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
ThrowableBiFunction<Integer, Integer, Integer> divide = (a, b) -> {
    if (b == 0) throw new ArithmeticException("Division by zero");
    return a / b;
};

// Using execute with default exception handling
Integer result = ThrowableBiFunction.execute(10, 0, divide);
// This will internally handle the exception using DEFAULT_EXCEPTION_HANDLER and throw a RuntimeException

// Custom Exception Handling Example:
Integer resultWithCustomHandler = ThrowableBiFunction.execute(10, 0, divide, (first, second, error) -> {
    System.out.println("Error occurred: " + error.getMessage());
    return 0; // Default value on failure
});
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
import io.microsphere.lang.function.ThrowableBiFunction;
```

## See Also

- `BiFunction`
- `Throwable`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
