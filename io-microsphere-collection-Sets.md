# Sets

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/Sets.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/Sets.java)

## Overview

The utility class for `Set` for Modern JDK(9+), which supports the feedback if Java Runtime is below JDK 9.

### Declaration

```java
public abstract class Sets implements Utils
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

### Method Examples

#### `ofSet`

```java
Set<String> emptySet = Sets.ofSet();
```

#### `ofSet`

```java
Set<String> singleElementSet = Sets.ofSet("apple");
```

#### `ofSet`

```java
Set<String> pairSet = Sets.ofSet("apple", "banana");
```

#### `ofSet`

```java
Set<String> trioSet = Sets.ofSet("apple", "banana", "cherry");
```

#### `ofSet`

```java
Set<String> quadSet = Sets.ofSet("apple", "banana", "cherry", "date");
```

#### `ofSet`

```java
Set<String> hexSet = Sets.ofSet("apple", "banana", "cherry", "date", "elderberry", "fig");
```

#### `ofSet`

```java
Set<String> heptadSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g");
```

#### `ofSet`

```java
Set<String> octetSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g", "h");
```

#### `ofSet`

```java
Set<String> nonadSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g", "h", "i");
```

#### `ofSet`

```java
Set<String> decadSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g", "h", "i", "j");
```

#### `ofSet`

```java
Set<String> varArgsSet = Sets.ofSet("apple", "banana", "cherry");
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
import io.microsphere.collection.Sets;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `ofSet` | The `MethodHandle` of `Set#of()` since JDK 9 |
| `ofSet` | Returns an unmodifiable set containing one element. |
| `ofSet` | Returns an unmodifiable set containing two elements. |
| `ofSet` | Returns an unmodifiable set containing three elements. |
| `ofSet` | Returns an unmodifiable set containing four elements. |
| `ofSet` | Returns an unmodifiable set containing five elements. |
| `ofSet` | Returns an unmodifiable set containing six elements. |
| `ofSet` | Returns an unmodifiable set containing seven elements. |
| `ofSet` | Returns an unmodifiable set containing eight elements. |
| `ofSet` | Returns an unmodifiable set containing nine elements. |
| `ofSet` | Returns an unmodifiable set containing ten elements. |
| `ofSet` | Returns an unmodifiable set containing the provided elements. |

### Method Details

#### `ofSet`

```java
public static <E> Set<E> ofSet()
```

The `MethodHandle` of `Set#of()` since JDK 9
/
private static final MethodHandle of0MethodHandle = findPublicStatic(Set.class, "of");

/**
The `MethodHandle` of `Set#of(Object)` since JDK 9
/
private static final MethodHandle of1MethodHandle = findPublicStatic(Set.class, "of", Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object)` since JDK 9
/
private static final MethodHandle of2MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object)` since JDK 9
/
private static final MethodHandle of3MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of4MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of5MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of6MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of7MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of8MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of9MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object, Object, Object, Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of10MethodHandle = findPublicStatic(Set.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `Set#of(Object...)` since JDK 9
/
private static final MethodHandle ofMethodHandle = findPublicStatic(Set.class, "of", Object[].class);

/**
Returns an empty unmodifiable set.



Unlike the `java.util.Set#of()` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to returning an empty set via
`java.util.Collections#emptySet()`.

### Example Usage
<pre>`Set emptySet = Sets.ofSet();
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1)
```

Returns an unmodifiable set containing one element.



Unlike the `java.util.Set#of(Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using
`java.util.Collections#singleton(Object)`.

### Example Usage
<pre>`Set singleElementSet = Sets.ofSet("apple");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2)
```

Returns an unmodifiable set containing two elements.



Unlike the `java.util.Set#of(Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set pairSet = Sets.ofSet("apple", "banana");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3)
```

Returns an unmodifiable set containing three elements.



Unlike the `java.util.Set#of(Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set trioSet = Sets.ofSet("apple", "banana", "cherry");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4)
```

Returns an unmodifiable set containing four elements.



Unlike the `java.util.Set#of(Object, Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set quadSet = Sets.ofSet("apple", "banana", "cherry", "date");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4, E e5)
```

Returns an unmodifiable set containing five elements.

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4, E e5, E e6)
```

Returns an unmodifiable set containing six elements.



Unlike the `java.util.Set#of(Object, Object, Object, Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set hexSet = Sets.ofSet("apple", "banana", "cherry", "date", "elderberry", "fig");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4, E e5, E e6, E e7)
```

Returns an unmodifiable set containing seven elements.



Unlike the `java.util.Set#of(Object, Object, Object, Object, Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set heptadSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8)
```

Returns an unmodifiable set containing eight elements.



Unlike the `java.util.Set#of(Object, Object, Object, Object, Object, Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#ofSet(Object...)`

### Example Usage
<pre>`Set octetSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g", "h");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9)
```

Returns an unmodifiable set containing nine elements.



Unlike the `java.util.Set#of(Object, Object, Object, Object, Object, Object, Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set nonadSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g", "h", "i");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9, E e10)
```

Returns an unmodifiable set containing ten elements.



Unlike the `java.util.Set#of(Object, Object, Object, Object, Object, Object, Object, Object, Object, Object)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set decadSet = Sets.ofSet("a", "b", "c", "d", "e", "f", "g", "h", "i", "j");
`</pre>

#### `ofSet`

```java
public static <E> Set<E> ofSet(E... elements)
```

Returns an unmodifiable set containing the provided elements.



Unlike the `java.util.Set#of(Object...)` method introduced in JDK 9, this method
provides a fallback behavior when running on older Java versions. If MethodHandle lookup
for Set.of() fails, it gracefully degrades to using the internal utility method
`io.microsphere.collection.SetUtils#of(Object...)`.

### Example Usage
<pre>`Set varArgsSet = Sets.ofSet("apple", "banana", "cherry");
`</pre>

## See Also

- `SetUtils`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
