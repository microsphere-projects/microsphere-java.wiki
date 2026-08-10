# Lists

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/Lists.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/Lists.java)

## Overview

The utility class for `List` for Modern JDK(9+), which supports the feedback if Java Runtime is below JDK 9.

### Declaration

```java
public abstract class Lists implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.18-SNAPSHOT`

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

#### `ofList`

```java
List<String> emptyList = Lists.ofList();
```

#### `ofList`

```java
List<String> singleElementList = Lists.ofList("Hello");
```

#### `ofList`

```java
List<String> twoElementList = Lists.ofList("Hello", "World");
```

#### `ofList`

```java
List<String> threeElementList = Lists.ofList("Hello", "World", "Java");
```

#### `ofList`

```java
List<String> fourElementList = Lists.ofList("Hello", "World", "Java", "Lists");
```

#### `ofList`

```java
List<String> fiveElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example");
```

#### `ofList`

```java
List<String> sevenElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example", "Seven", "Elements");
```

#### `ofList`

```java
List<String> eightElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example", "Eight", "Elements", "Demo");
```

#### `ofList`

```java
List<String> nineElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example", "Nine", "Elements", "Demo", "Test");
```

#### `ofList`

```java
List<String> emptyList = Lists.ofList(); // returns an empty list
    List<String> singleElementList = Lists.ofList("Hello"); // returns a list with one element
    List<String> multiElementList = Lists.ofList("Hello", "World", "Java"); // returns a list with multiple elements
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
import io.microsphere.collection.Lists;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `ofList` | The `MethodHandle` of `List#of()` since JDK 9 |
| `ofList` | Returns an unmodifiable list containing one element. |
| `ofList` | Returns an unmodifiable list containing two elements. |
| `ofList` | Returns an unmodifiable list containing three elements. |
| `ofList` | Returns an unmodifiable list containing four elements. |
| `ofList` | Returns an unmodifiable list containing five elements. |
| `ofList` | Returns an unmodifiable list containing six elements. |
| `ofList` | Returns an unmodifiable list containing eight elements. |
| `ofList` | Returns an unmodifiable list containing nine elements. |
| `ofList` | Returns an unmodifiable list containing ten elements. |

### Method Details

#### `ofList`

```java
public static <E> List<E> ofList()
```

The `MethodHandle` of `List#of()` since JDK 9
/
private static final MethodHandle of0MethodHandle = findPublicStatic(List.class, "of");

/**
The `MethodHandle` of `List#of(Object)` since JDK 9
/
private static final MethodHandle of1MethodHandle = findPublicStatic(List.class, "of", Object.class);

/**
The `MethodHandle` of `List#of(Object, Object)` since JDK 9
/
private static final MethodHandle of2MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object)` since JDK 9
/
private static final MethodHandle of3MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of4MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of5MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of6MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of7MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of8MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of9MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object, Object, Object, Object, Object, Object, Object, Object, Object, Object)` since JDK 9
/
private static final MethodHandle of10MethodHandle = findPublicStatic(List.class, "of", Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class, Object.class);

/**
The `MethodHandle` of `List#of(Object...)` since JDK 9
/
private static final MethodHandle ofMethodHandle = findPublicStatic(List.class, "of", Object[].class);

/**
Returns an empty unmodifiable list.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List emptyList = Lists.ofList();
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1)
```

Returns an unmodifiable list containing one element.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List singleElementList = Lists.ofList("Hello");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2)
```

Returns an unmodifiable list containing two elements.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List twoElementList = Lists.ofList("Hello", "World");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2, E e3)
```

Returns an unmodifiable list containing three elements.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List threeElementList = Lists.ofList("Hello", "World", "Java");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2, E e3, E e4)
```

Returns an unmodifiable list containing four elements.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List fourElementList = Lists.ofList("Hello", "World", "Java", "Lists");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2, E e3, E e4, E e5)
```

Returns an unmodifiable list containing five elements.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List fiveElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2, E e3, E e4, E e5, E e6, E e7)
```

Returns an unmodifiable list containing six elements.

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8)
```

Returns an unmodifiable list containing eight elements.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List eightElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example", "Eight", "Elements", "Demo");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E e1, E e2, E e3, E e4, E e5, E e6, E e7, E e8, E e9)
```

Returns an unmodifiable list containing nine elements.



The returned list is serializable and implements the `RandomAccess`
interface if the implementation class allows.

### Example Usage
<pre>`List nineElementList = Lists.ofList("Hello", "World", "Java", "Lists", "Example", "Nine", "Elements", "Demo", "Test");
`</pre>

#### `ofList`

```java
public static <E> List<E> ofList(E... elements)
```

Returns an unmodifiable list containing ten elements.

## See Also

- `ListUtils`
- `List`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
