# LambdaUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.lang.invoke` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/lang/invoke/LambdaUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/lang/invoke/LambdaUtils.java)

## Overview

The utility class for Java Lambda

### Declaration

```java
public abstract class LambdaUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.16-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 8 | ✅ Compatible |
| Java 11 | ✅ Compatible |
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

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
import io.microsphere.lang.invoke.LambdaUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `consumer` | Creates a `Function` lambda instance for the specified target class, and method. |
| `lambda` | Creates a lambda instance for the specified functional interface, target class, and method. |

### Method Details

#### `consumer`

```java
public static <T> Consumer<T> consumer(Class<T> functionInputType, Class<T> targetClass, String methodName)
```

Creates a `Function` lambda instance for the specified target class, and method.

#### `lambda`

```java
public static <T, F> F lambda(Class<F> functionalInterface, Class<T> functionInputType,
                                  Class<T> targetClass, String methodName, Class<?>... parameterTypes)
```

Creates a lambda instance for the specified functional interface, target class, and method.

## See Also

- `LambdaMetafactory`
- `CallSite`
- `MethodHandles`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
