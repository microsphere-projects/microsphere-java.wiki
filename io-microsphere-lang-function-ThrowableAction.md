# ThrowableAction

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.lang.function` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/lang/function/ThrowableAction.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/lang/function/ThrowableAction.java)

## Overview

A functional interface for actions that may throw a `Throwable`.



This interface is similar to `Runnable`, but allows the action to throw any exception.
It can be used as a base for more specific interfaces that require exception handling.


### Example Usage
<pre>`// Simple usage with a lambda expression
ThrowableAction action = () -> {
    // some code that may throw an exception
`;

// Execute the action with default exception handling
action.execute();

// Execute the action with custom exception handling
action.execute(ex -> System.err.println("An error occurred: " + ex.getMessage()));
}</pre>

### Declaration

```java
public interface ThrowableAction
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

```java
// Simple usage with a lambda expression
ThrowableAction action = () -> {
    // some code that may throw an exception
};

// Execute the action with default exception handling
action.execute();

// Execute the action with custom exception handling
action.execute(ex -> System.err.println("An error occurred: " + ex.getMessage()));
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
import io.microsphere.lang.function.ThrowableAction;
```

## See Also

- `Runnable`
- `Throwable`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
