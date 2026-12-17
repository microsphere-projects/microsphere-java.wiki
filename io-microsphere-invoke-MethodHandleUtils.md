# MethodHandleUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.invoke` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/invoke/MethodHandleUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/invoke/MethodHandleUtils.java)

## Overview

Utility class for working with `MethodHandle`.



This class provides helper methods to simplify the usage of the `MethodHandles` API,
including creating lookups, finding methods, and handling invocation failures.




**Security Note**: `#lookup(Class)` and `#lookup(Class, LookupMode...)` create
privileged `Lookup Lookup instances` that bypass the Java language access control (as if
the calling code were inside the target class). They are powerful primitives intended for
framework-internal deep reflection, and they must not be exposed to untrusted code. On JDK 16+,
creating such a `Lookup` for a class in a non-open module requires the JVM option
`--add-opens java.base/java.lang.invoke=ALL-UNNAMED`.


### Example Usage
<pre>`// Example 1: Find a virtual method handle
MethodHandle mh = MethodHandleUtils.findVirtual(String.class, "length", int.class);
int length = (int) mh.invokeExact("Hello");
System.out.println(length); // Output: 5

// Example 2: Find a static method handle
MethodHandle mh = MethodHandleUtils.findStatic(Math.class, "abs", double.class);
double abs = (double) mh.invokeExact(-42.0);
System.out.println(abs); // Output: 42.0

// Example 3: Handle invokeExact failure
try {
    MethodHandle mh = MethodHandleUtils.findVirtual(Object.class, "nonExistentMethod", void.class);
    mh.invokeExact();
` catch (Throwable e) {
    MethodHandleUtils.handleInvokeExactFailure(e, mh);
}
}</pre>

### Declaration

```java
public abstract class MethodHandleUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.23-SNAPSHOT`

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
// Example 1: Find a virtual method handle
MethodHandle mh = MethodHandleUtils.findVirtual(String.class, "length", int.class);
int length = (int) mh.invokeExact("Hello");
System.out.println(length); // Output: 5

// Example 2: Find a static method handle
MethodHandle mh = MethodHandleUtils.findStatic(Math.class, "abs", double.class);
double abs = (double) mh.invokeExact(-42.0);
System.out.println(abs); // Output: 42.0

// Example 3: Handle invokeExact failure
try {
    MethodHandle mh = MethodHandleUtils.findVirtual(Object.class, "nonExistentMethod", void.class);
    mh.invokeExact();
} catch (Throwable e) {
    MethodHandleUtils.handleInvokeExactFailure(e, mh);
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
import io.microsphere.invoke.MethodHandleUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `lookup` | A single-bit mask representing `module` access, |
| `lookup` | Create an instance of `Lookup` by the specified lookup class |
| `findVirtual` | The convenient method to find `Lookup#findVirtual(Class, String, MethodType)` |
| `findStatic` | The convenient method to find `Lookup#findStatic(Class, String, MethodType)` |
| `handleInvokeExactFailure` | handle the failure of `MethodHandle#invokeExact(Object...)` |

### Method Details

#### `lookup`

```java
public static Lookup lookup(@Nonnull Class<?> requestedClass)
```

A single-bit mask representing `module` access,
which may contribute to the result of `Lookup#lookupModes lookupModes`.
The value is `0x10`, which does not correspond meaningfully to
any particular `Modifier modifier bit`.
In conjunction with the `PUBLIC` modifier bit, a `Lookup`
with this lookup mode can access all public types in the module of the
lookup class and public types in packages exported by other modules
to the module of the class to be looked up.



If this lookup mode is set, the `Lookup#previousrequestedClass()
previous lookup class` is always `null`.

*Since: 9*

#### `lookup`

```java
public static Lookup lookup(@Nonnull Class<?> requestedClass, LookupMode... lookupModes)
```

Create an instance of `Lookup` by the specified lookup class
with the specified `LookupMode lookup modes`



**Security Note**: if the `LookupMode#PRIVATE private` mode is involved,
the returned `Lookup` grants access to the private members of the specified class,
bypassing the Java language access control — a powerful primitive intended for
framework-internal deep reflection, and it must not be exposed to untrusted code.



When the full privilege access is requested, `MethodHandles#privateLookupIn(Class, Lookup)`
is used first for the classes in open modules (e.g. the unnamed module of the classpath),
which requires no JVM options. Otherwise, the `Lookup` instance will be created
reflectively, which requires the JVM option
`--add-opens java.base/java.lang.invoke=ALL-UNNAMED` on JDK 16+ (JEP 396).

#### `findVirtual`

```java
public static MethodHandle findVirtual(@Nullable Class<?> requestedClass, @Nullable String methodName, Class... parameterTypes)
```

The convenient method to find `Lookup#findVirtual(Class, String, MethodType)`

#### `findStatic`

```java
public static MethodHandle findStatic(@Nullable Class<?> requestedClass, @Nullable String methodName, Class... parameterTypes)
```

The convenient method to find `Lookup#findStatic(Class, String, MethodType)`

#### `handleInvokeExactFailure`

```java
public static void handleInvokeExactFailure(@Nullable Throwable e, @Nullable MethodHandle methodHandle, Object... args)
```

handle the failure of `MethodHandle#invokeExact(Object...)`

## See Also

- `MethodHandles`
- `MethodHandle`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
