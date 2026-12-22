# ExceptionUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ExceptionUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ExceptionUtils.java)

## Overview

`Exception` Utilities class

### Declaration

```java
public abstract class ExceptionUtils implements Utils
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

### Method Examples

#### `getStackTrace`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    String stackTrace = ExceptionUtils.getStackTrace(e);
    System.out.println(stackTrace);
}
```

#### `wrap`

```java
try {
    // some code that throws an IOException
} catch (IOException e) {
    RuntimeException re = ExceptionUtils.wrap(e, RuntimeException.class);
    throw re;
}
```

```java
try {
    // some code that throws an IllegalArgumentException
} catch (IllegalArgumentException e) {
    MyCustomException myEx = ExceptionUtils.wrap(e, MyCustomException.class);
    throw myEx;
}
```

#### `create`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class);
    throw re;
}
```

#### `create`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, "An error occurred");
    throw re;
}
```

#### `create`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, e);
    throw re;
}
```

#### `create`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, "An error occurred", e);
    throw re;
}
```

#### `create`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(
        RuntimeException.class,
        e,
        "An error occurred with code: %d",
        500
    );
    throw re;
}
```

#### `create`

```java
try {
    // some code that may throw an exception
} catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, "Error", e);
    throw re;
}
```

```java
try {
    // some code that may throw an exception
} catch (Throwable t) {
    IOException ioEx = ExceptionUtils.create(IOException.class, "File not found");
    throw ioEx;
}
```

#### `throwTarget`

```java
try {
    // some code that throws an IOException
} catch (IOException e) {
    throw ExceptionUtils.throwTarget(e, RuntimeException.class); // Rethrows as RuntimeException
}
```

```java
try {
    // some code that throws an IllegalArgumentException
} catch (IllegalArgumentException e) {
    throw ExceptionUtils.throwTarget(e, MyCustomException.class); // Wraps and throws as MyCustomException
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
import io.microsphere.util.ExceptionUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getStackTrace` | Gets the stack trace from a Throwable as a String. |
| `wrap` | Wraps the given source exception into a new instance of the specified type. |
| `create` | Creates a new instance of the specified Throwable class using its default constructor. |
| `create` | Creates a new instance of the specified Throwable class with the provided detail message. |
| `create` | Creates a new instance of the specified Throwable class with the provided cause. |
| `create` | Creates a new instance of the specified Throwable class with the provided detail message and cause. |
| `create` | Creates a new instance of the specified Throwable class with a formatted detail message and cause. |
| `create` | Creates a new instance of the specified Throwable class using constructor arguments. |
| `throwTarget` | Throws the given source exception wrapped into the specified target exception type. |

### Method Details

#### `getStackTrace`

```java
public static String getStackTrace(@Nonnull Throwable throwable)
```

Gets the stack trace from a Throwable as a String.



The result of this method may vary by JDK version as this method
uses `Throwable#printStackTrace(java.io.PrintWriter)`.
On JDK1.3 and earlier, the cause exception will not be shown
unless the specified throwable alters printStackTrace.

### Example Usage
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    String stackTrace = ExceptionUtils.getStackTrace(e);
    System.out.println(stackTrace);
}
}</pre>

#### `wrap`

```java
public static <T extends Throwable, TT extends Throwable> TT wrap(@Nonnull T source, @Nonnull Class<TT> thrownType)
```

Wraps the given source exception into a new instance of the specified type.



If the source exception is already assignable to the target type, it is returned directly.
Otherwise, a new instance of the target type is created using suitable constructor arguments
derived from the source exception.

### Example Usages
<pre>`try {
    // some code that throws an IOException
` catch (IOException e) {
    RuntimeException re = ExceptionUtils.wrap(e, RuntimeException.class);
    throw re;
}
}</pre>

<pre>`try {
    // some code that throws an IllegalArgumentException
` catch (IllegalArgumentException e) {
    MyCustomException myEx = ExceptionUtils.wrap(e, MyCustomException.class);
    throw myEx;
}
}</pre>

#### `create`

```java
public static <T extends Throwable> T create(@Nonnull Class<T> throwableClass)
```

Creates a new instance of the specified Throwable class using its default constructor.

### Example Usage
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class);
    throw re;
}
}</pre>

#### `create`

```java
public static <T extends Throwable> T create(@Nonnull Class<T> throwableClass, @Nonnull String message)
```

Creates a new instance of the specified Throwable class with the provided detail message.

### Example Usage
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, "An error occurred");
    throw re;
}
}</pre>

#### `create`

```java
public static <T extends Throwable> T create(@Nonnull Class<T> throwableClass, @Nonnull Throwable cause)
```

Creates a new instance of the specified Throwable class with the provided cause.

### Example Usage
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, e);
    throw re;
}
}</pre>

#### `create`

```java
public static <T extends Throwable> T create(@Nonnull Class<T> throwableClass, @Nonnull String message, @Nonnull Throwable cause)
```

Creates a new instance of the specified Throwable class with the provided detail message and cause.

### Example Usage
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, "An error occurred", e);
    throw re;
}
}</pre>

#### `create`

```java
public static <T extends Throwable> T create(@Nonnull Class<T> throwableClass, @Nonnull Throwable cause, @Nonnull String messagePattern, Object... args)
```

Creates a new instance of the specified Throwable class with a formatted detail message and cause.



This method formats the message using the provided pattern and arguments, then creates a new instance
of the target Throwable type with both the formatted message and the cause.

### Example Usage
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(
        RuntimeException.class,
        e,
        "An error occurred with code: %d",
        500
    );
    throw re;
}
}</pre>

#### `create`

```java
public static <T extends Throwable> T create(@Nonnull Class<T> throwableClass, Object... args)
```

Creates a new instance of the specified Throwable class using constructor arguments.



This method attempts to instantiate the target Throwable class by matching and using
the provided constructor arguments. It is particularly useful when the exact combination
of constructor parameters is known and needs to be dynamically applied.

### Example Usages
<pre>`try {
    // some code that may throw an exception
` catch (Exception e) {
    RuntimeException re = ExceptionUtils.create(RuntimeException.class, "Error", e);
    throw re;
}
}</pre>

<pre>`try {
    // some code that may throw an exception
` catch (Throwable t) {
    IOException ioEx = ExceptionUtils.create(IOException.class, "File not found");
    throw ioEx;
}
}</pre>

#### `throwTarget`

```java
public static <T extends Throwable, TT extends Throwable> TT throwTarget(@Nonnull T source, @Nonnull Class<TT> thrownType)
```

Throws the given source exception wrapped into the specified target exception type.



If the source exception is already assignable to the target type, it will be rethrown directly.
Otherwise, a new instance of the target type is created using suitable constructor arguments
derived from the source exception.

### Example Usages
<pre>`try {
    // some code that throws an IOException
` catch (IOException e) {
    throw ExceptionUtils.throwTarget(e, RuntimeException.class); // Rethrows as RuntimeException
}
}</pre>

<pre>`try {
    // some code that throws an IllegalArgumentException
` catch (IllegalArgumentException e) {
    throw ExceptionUtils.throwTarget(e, MyCustomException.class); // Wraps and throws as MyCustomException
}
}</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
