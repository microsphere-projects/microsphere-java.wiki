# Assert

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/Assert.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/Assert.java)

## Overview

The utility class for Assertion

### Declaration

```java
public abstract class Assert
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

#### `assertTrue`

```java
assertTrue(i > 0, "The value must be greater than zero");
```

#### `assertTrue`

```java
assertTrue(i > 0, () -> "The value '" + i + "' must be greater than zero");
```

#### `assertNull`

```java
assertNull(value, "The value must be null");
```

#### `assertNull`

```java
assertNull(value, () -> "The value '" + value + "' must be null");
```

#### `assertNotNull`

```java
assertNotNull(clazz, "The class must not be null");
```

#### `assertNotNull`

```java
assertNotNull(entity.getId(), () -> "ID for entity " + entity.getName() + " must not be null");
```

#### `assertNotEmpty`

```java
assertNotEmpty(entity.getName(), "Name for entity " + entity.getName() + " must not be empty");
```

#### `assertNotEmpty`

```java
assertNotEmpty(entity.getName(), () -> "Name for entity " + entity.getName() + " must not be empty");
```

#### `assertNotBlank`

```java
assertNotBlank(entity.getName(), "Name for entity " + entity.getName() + " must not be blank");
```

#### `assertNotBlank`

```java
assertNotBlank(entity.getName(), () -> "Name for entity " + entity.getName() + " must not be blank");
```

#### `assertNotEmpty`

```java
assertNotEmpty(array, "The array must contain elements");
```

#### `assertNotEmpty`

```java
assertNotEmpty(array, () -> "The " + arrayType + " array must contain elements");
```

#### `assertNotEmpty`

```java
assertNotEmpty(collection, "Collection must contain elements");
```

#### `assertNotEmpty`

```java
assertNotEmpty(collection, () -> "The " + collectionType + " collection must contain elements");
```

#### `assertNotEmpty`

```java
assertNotEmpty(map, "Map must contain entries");
```

#### `assertNotEmpty`

```java
assertNotEmpty(map, () -> "The " + mapType + " map must contain entries");
```

#### `assertNoNullElements`

```java
assertNoNullElements(array, "The array must contain non-null elements");
```

#### `assertNoNullElements`

```java
assertNoNullElements(array, () -> "The " + arrayType + " array must contain non-null elements");
```

#### `assertNoNullElements`

```java
assertNoNullElements(elements, "Elements must contain non-null elements");
```

#### `assertNoNullElements`

```java
assertNoNullElements(elements, () -> "Collection " + collectionName + " must contain non-null elements");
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
import io.microsphere.util.Assert;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `assertTrue` | Assert a boolean expression, throwing an `IllegalArgumentException` |
| `assertTrue` | Assert a boolean expression, throwing an `IllegalArgumentException` |
| `assertNull` | Assert that an object is `null`. |
| `assertNull` | Assert that an object is `null`. |
| `assertNotNull` | Assert that an object is not `null`. |
| `assertNotNull` | Assert that an object is not `null`. |
| `assertNotEmpty` | Assert that a string is not empty (""). |
| `assertNotEmpty` | Assert that a string is not empty (""). |
| `assertNotBlank` | Assert that a string is not blank. |
| `assertNotBlank` | Assert that a string is not blank. |
| `assertNotEmpty` | Assert that an array contains elements; that is, it must not be |
| `assertNotEmpty` | Assert that an array contains elements; that is, it must not be |
| `assertNotEmpty` | Assert that a collection contains elements; that is, it must not be |
| `assertNotEmpty` | Assert that a collection contains elements; that is, it must not be |
| `assertNotEmpty` | Assert that a Map contains entries; that is, it must not be `null` |
| `assertNotEmpty` | Assert that a Map contains entries; that is, it must not be `null` |
| `assertNoNullElements` | Assert that an array contains no `null` elements. |
| `assertNoNullElements` | Assert that an array contains no `null` elements. |
| `assertNoNullElements` | Assert that a elements contains no `null` elements. |
| `assertNoNullElements` | Assert that a elements contains no `null` elements. |

### Method Details

#### `assertTrue`

```java
public static void assertTrue(boolean expression, @Nullable String message)
```

Assert a boolean expression, throwing an `IllegalArgumentException`
if the expression evaluates to `false`.

### Example Usage
<pre>`assertTrue(i > 0, "The value must be greater than zero");
`</pre>

#### `assertTrue`

```java
public static void assertTrue(boolean expression, @Nullable Supplier<String> messageSupplier)
```

Assert a boolean expression, throwing an `IllegalArgumentException`
if the expression evaluates to `false`.
### Example Usage
<pre>`assertTrue(i > 0, () -> "The value '" + i + "' must be greater than zero");
`</pre>

#### `assertNull`

```java
public static void assertNull(@Nullable Object object, @Nullable String message)
```

Assert that an object is `null`.
### Example Usage
<pre>`assertNull(value, "The value must be null");
`</pre>

#### `assertNull`

```java
public static void assertNull(@Nullable Object object, @Nullable Supplier<String> messageSupplier)
```

Assert that an object is `null`.
### Example Usage
<pre>`assertNull(value, () -> "The value '" + value + "' must be null");
`</pre>

#### `assertNotNull`

```java
public static void assertNotNull(@Nullable Object object, @Nullable String message)
```

Assert that an object is not `null`.
### Example Usage
<pre>`assertNotNull(clazz, "The class must not be null");
`</pre>

#### `assertNotNull`

```java
public static void assertNotNull(@Nullable Object object, @Nullable Supplier<String> messageSupplier)
```

Assert that an object is not `null`.
### Example Usage
<pre>`assertNotNull(entity.getId(), () -> "ID for entity " + entity.getName() + " must not be null");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable String text, @Nullable String message)
```

Assert that a string is not empty ("").
### Example Usage
<pre>`assertNotEmpty(entity.getName(), "Name for entity " + entity.getName() + " must not be empty");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable String text, @Nullable Supplier<String> messageSupplier)
```

Assert that a string is not empty ("").
### Example Usage
<pre>`assertNotEmpty(entity.getName(), () -> "Name for entity " + entity.getName() + " must not be empty");
`</pre>

#### `assertNotBlank`

```java
public static void assertNotBlank(@Nullable String text, @Nullable String message)
```

Assert that a string is not blank.
### Example Usage
<pre>`assertNotBlank(entity.getName(), "Name for entity " + entity.getName() + " must not be blank");
`</pre>

#### `assertNotBlank`

```java
public static void assertNotBlank(@Nullable String text, @Nullable Supplier<String> messageSupplier)
```

Assert that a string is not blank.
### Example Usage
<pre>`assertNotBlank(entity.getName(), () -> "Name for entity " + entity.getName() + " must not be blank");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable Object[] array, @Nullable String message)
```

Assert that an array contains elements; that is, it must not be
`null` and must contain at least one element.
### Example Usage
<pre>`assertNotEmpty(array, "The array must contain elements");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable Object[] array, @Nullable Supplier<String> messageSupplier)
```

Assert that an array contains elements; that is, it must not be
`null` and must contain at least one element.
### Example Usage
<pre>`assertNotEmpty(array, () -> "The " + arrayType + " array must contain elements");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable Collection<?> collection, @Nullable String message)
```

Assert that a collection contains elements; that is, it must not be
`null` and must contain at least one element.
### Example Usage
<pre>`assertNotEmpty(collection, "Collection must contain elements");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable Collection<?> collection, @Nullable Supplier<String> messageSupplier)
```

Assert that a collection contains elements; that is, it must not be
`null` and must contain at least one element.
### Example Usage
<pre>`assertNotEmpty(collection, () -> "The " + collectionType + " collection must contain elements");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable Map<?, ?> map, @Nullable String message)
```

Assert that a Map contains entries; that is, it must not be `null`
and must contain at least one entry.
### Example Usage
<pre>`assertNotEmpty(map, "Map must contain entries");
`</pre>

#### `assertNotEmpty`

```java
public static void assertNotEmpty(@Nullable Map<?, ?> map, @Nullable Supplier<String> messageSupplier)
```

Assert that a Map contains entries; that is, it must not be `null`
and must contain at least one entry.
### Example Usage
<pre>`assertNotEmpty(map, () -> "The " + mapType + " map must contain entries");
`</pre>

#### `assertNoNullElements`

```java
public static void assertNoNullElements(@Nullable Object[] array, @Nullable String message)
```

Assert that an array contains no `null` elements.


Note: Does not complain if the array is empty!
### Example Usage
<pre>`assertNoNullElements(array, "The array must contain non-null elements");
`</pre>

#### `assertNoNullElements`

```java
public static void assertNoNullElements(@Nullable Object[] array, @Nullable Supplier<String> messageSupplier)
```

Assert that an array contains no `null` elements.


Note: Does not complain if the array is empty!
### Example Usage
<pre>`assertNoNullElements(array, () -> "The " + arrayType + " array must contain non-null elements");
`</pre>

#### `assertNoNullElements`

```java
public static void assertNoNullElements(@Nullable Iterable<?> elements, @Nullable String message)
```

Assert that a elements contains no `null` elements.


Note: Does not complain if the elements is empty!
### Example Usage
<pre>`assertNoNullElements(elements, "Elements must contain non-null elements");
`</pre>

#### `assertNoNullElements`

```java
public static void assertNoNullElements(@Nullable Iterable<?> elements, @Nullable Supplier<String> messageSupplier)
```

Assert that a elements contains no `null` elements.


Note: Does not complain if the elements is empty!
### Example Usage
<pre>`assertNoNullElements(elements, () -> "Collection " + collectionName + " must contain non-null elements");
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
