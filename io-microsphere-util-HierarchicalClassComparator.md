# HierarchicalClassComparator

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/HierarchicalClassComparator.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/HierarchicalClassComparator.java)

## Overview

`Comparator` for hierarchical class.

### Declaration

```java
public class HierarchicalClassComparator implements Comparator<Class<?>>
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

#### `compare`

```java
// Typically use the provided singletons:
  Comparator<Class<?>> comparator = HierarchicalClassComparator.ASCENT;
  // Or create a subclass:
  HierarchicalClassComparator custom = new HierarchicalClassComparator() {};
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
import io.microsphere.util.HierarchicalClassComparator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `compare` | The singleton for ascending order, from the top of the hierarchy to the bottom |

### Method Details

#### `compare`

```java
public int compare(@Nonnull Class<?> o1, @Nonnull Class<?> o2)
```

The singleton for ascending order, from the top of the hierarchy to the bottom
/
public static final Comparator> ASCENT = new HierarchicalClassComparator();

/**
The singleton for descending order, from the bottom of the hierarchy to the top
/
public static final Comparator> DESCENT = ASCENT.reversed();

/**
Constructs a new `HierarchicalClassComparator` instance.
Use the `#ASCENT` or `#DESCENT` singletons for standard usage.

### Example Usage
<pre>`// Typically use the provided singletons:
  Comparator> comparator = HierarchicalClassComparator.ASCENT;
  // Or create a subclass:
  HierarchicalClassComparator custom = new HierarchicalClassComparator() {`;
}</pre>

/
protected HierarchicalClassComparator() {
}

/**
Compares two classes based on their hierarchical relationship.



The comparison follows these rules:

  - If both classes are the same, returns 0.
  - If `o1` is a superclass or interface of `o2`, returns -1 (in ascending order).
  - If `o2` is a superclass or interface of `o1`, returns 1 (in ascending order).





Examples (using ASCENT comparator):
<pre>
compare(Object.class, String.class)  => -1  // Object is superclass of String
compare(String.class, Object.class)  =>  1  // String is subclass of Object
compare(String.class, Integer.class) =>  1  // No direct relation, but returns positive
compare(String.class, String.class)  =>  0  // Same class
</pre>

## See Also

- `Comparator`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
