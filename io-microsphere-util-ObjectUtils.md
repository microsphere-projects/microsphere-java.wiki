# ObjectUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ObjectUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ObjectUtils.java)

## Overview

The utility class for `Object`.

### Declaration

```java
public abstract class ObjectUtils implements Utils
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

#### `nullSafe`

```java
String name = ObjectUtils.nullSafe(user, User::getName); // returns user.getName() if user is not null, otherwise null
Integer length = ObjectUtils.nullSafe(name, String::length); // returns name.length() if name is not null, otherwise null
```

#### `defaultIfNull`

```java
String result = ObjectUtils.defaultIfNull(null, () -> "default"); // returns "default"
String result2 = ObjectUtils.defaultIfNull("value", () -> "default"); // returns "value"
```

#### `defaultIfNull`

```java
String result = ObjectUtils.defaultIfNull(null, "default"); // returns "default"
String result2 = ObjectUtils.defaultIfNull("value", "default"); // returns "value"
```

#### `requireNonNull`

```java
String result = ObjectUtils.requireNonNull("value", () -> "Object cannot be null"); // returns "value"
String result2 = ObjectUtils.requireNonNull(null, () -> "{} cannot be null", "Something"); // throws NullPointerException with message "Something cannot be null"
```

#### `requireNonNull`

```java
String result = ObjectUtils.requireNonNull("value", () -> "Object cannot be null"); // returns "value"
String result2 = ObjectUtils.requireNonNull(null, () -> "Object cannot be null"); // throws NullPointerException with message "Object cannot be null"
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
import io.microsphere.util.ObjectUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `nullSafe` | Applies the given function to the source object if it is non-null, otherwise returns null. |
| `defaultIfNull` | Returns the given object if it is non-null, otherwise returns the default value supplied by the `Supplier`. |
| `defaultIfNull` | Returns the given object if it is non-null, otherwise returns the default value. |
| `requireNonNull` | Returns the given object if it is non-null, otherwise throws a `NullPointerException` with a formatted message |
| `requireNonNull` | Returns the given object if it is non-null, otherwise throws a `NullPointerException` with a message |

### Method Details

#### `nullSafe`

```java
public static <S, T> T nullSafe(@Nullable S source, @Nonnull Function<S, T> function)
```

Applies the given function to the source object if it is non-null, otherwise returns null.
This method helps to avoid NullPointerException when chaining operations on potentially null objects.

### Example Usage
<pre>`String name = ObjectUtils.nullSafe(user, User::getName); // returns user.getName() if user is not null, otherwise null
Integer length = ObjectUtils.nullSafe(name, String::length); // returns name.length() if name is not null, otherwise null
`</pre>

#### `defaultIfNull`

```java
public static <T> T defaultIfNull(@Nullable T object, @Nonnull Supplier<T> defaultValueSupplier)
```

Returns the given object if it is non-null, otherwise returns the default value supplied by the `Supplier`.

### Example Usage
<pre>`String result = ObjectUtils.defaultIfNull(null, () -> "default"); // returns "default"
String result2 = ObjectUtils.defaultIfNull("value", () -> "default"); // returns "value"
`</pre>

#### `defaultIfNull`

```java
public static <T> T defaultIfNull(@Nullable T object, @Nullable T defaultValue)
```

Returns the given object if it is non-null, otherwise returns the default value.

### Example Usage
<pre>`String result = ObjectUtils.defaultIfNull(null, "default"); // returns "default"
String result2 = ObjectUtils.defaultIfNull("value", "default"); // returns "value"
`</pre>



The source from org.apache.commons.lang3.ObjectUtils#defaultIfNull(Object, Object)

#### `requireNonNull`

```java
public static <T> T requireNonNull(@Nullable T object, @Nonnull Supplier<String> patternMessageSupplier, @Nonnull Object... args)
```

Returns the given object if it is non-null, otherwise throws a `NullPointerException` with a formatted message
provided by the `Supplier`.

### Example Usage
<pre>`String result = ObjectUtils.requireNonNull("value", () -> "Object cannot be null"); // returns "value"
String result2 = ObjectUtils.requireNonNull(null, () -> "{` cannot be null", "Something"); // throws NullPointerException with message "Something cannot be null"
}</pre>

#### `requireNonNull`

```java
public static <T> T requireNonNull(@Nullable T object, @Nonnull Supplier<String> errorMessageSupplier)
```

Returns the given object if it is non-null, otherwise throws a `NullPointerException` with a message
provided by the `Supplier`.

### Example Usage
<pre>`String result = ObjectUtils.requireNonNull("value", () -> "Object cannot be null"); // returns "value"
String result2 = ObjectUtils.requireNonNull(null, () -> "Object cannot be null"); // throws NullPointerException with message "Object cannot be null"
`</pre>

## See Also

- `Object`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
