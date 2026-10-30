# ProxyUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/ProxyUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/ProxyUtils.java)

## Overview

The utilities class for `Proxy Proxy`

### Declaration

```java
public abstract class ProxyUtils implements Utils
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

### Method Examples

#### `isProxyable`

```java
public class ExampleClass {
    public void exampleMethod() {}
}

boolean result = ProxyUtils.isProxyable(ExampleClass.class);
// result will be true as ExampleClass meets all proxyable conditions.

public final class FinalClass {
    public void method() {}
}

result = ProxyUtils.isProxyable(FinalClass.class);
// result will be false as FinalClass is declared final.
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
import io.microsphere.reflect.ProxyUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isProxyable` | Determines whether the specified class is proxyable. |

### Method Details

#### `isProxyable`

```java
public static boolean isProxyable(@Nonnull Class<?> type)
```

Determines whether the specified class is proxyable.



A class is considered proxyable if:

    - It has a non-private constructor with no parameters
    - It is not declared final
    - It does not have non-static, final methods with public, protected, or default visibility
    - It is not a primitive type
    - It is not an array type


### Example Usage
<pre>`public class ExampleClass {
    public void exampleMethod() {`
}

boolean result = ProxyUtils.isProxyable(ExampleClass.class);
// result will be true as ExampleClass meets all proxyable conditions.

public final class FinalClass {
    public void method() {}
}

result = ProxyUtils.isProxyable(FinalClass.class);
// result will be false as FinalClass is declared final.
}</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
