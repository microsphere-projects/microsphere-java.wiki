# TypeFinder

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/TypeFinder.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/TypeFinder.java)

## Overview

A utility class for finding related types based on a given type.



This class allows searching for various related types such as:

    - Self (the type itself)
    - Direct superclass
    - Interfaces directly implemented by the type
    - Hierarchical types (recursive search through superclasses and interfaces)


### Example Usage
<pre>`// Find all hierarchical types of String.class including itself
TypeFinder> finder = TypeFinder.classFinder(String.class, TypeFinder.Include.HIERARCHICAL);
List> types = finder.getTypes();

// Find only interfaces implemented by ArrayList.class
TypeFinder> finder = TypeFinder.classFinder(ArrayList.class, TypeFinder.Include.INTERFACES);
List> interfaceTypes = finder.getTypes();

// Custom combination: include self and interfaces but not superclass
TypeFinder> finder = new TypeFinder<>(MyClass.class,
    TypeFinder.classGetSuperClassFunction,
    TypeFinder.classGetInterfacesFunction,
    true,  // includeSelf
    false, // includeHierarchicalTypes
    false, // includeSuperclass
    true); // includeInterfaces
`</pre>

### Declaration

```java
public class TypeFinder<T>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.10-SNAPSHOT`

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
// Find all hierarchical types of String.class including itself
TypeFinder<Class<?>> finder = TypeFinder.classFinder(String.class, TypeFinder.Include.HIERARCHICAL);
List<Class<?>> types = finder.getTypes();

// Find only interfaces implemented by ArrayList.class
TypeFinder<Class<?>> finder = TypeFinder.classFinder(ArrayList.class, TypeFinder.Include.INTERFACES);
List<Class<?>> interfaceTypes = finder.getTypes();

// Custom combination: include self and interfaces but not superclass
TypeFinder<Class<?>> finder = new TypeFinder<>(MyClass.class,
    TypeFinder.classGetSuperClassFunction,
    TypeFinder.classGetInterfacesFunction,
    true,  // includeSelf
    false, // includeHierarchicalTypes
    false, // includeSuperclass
    true); // includeInterfaces
```

### Method Examples

#### `getTypes`

```java
TypeFinder<Class<?>> finder = new TypeFinder<>(
      ArrayList.class,
      (Function) Class::getSuperclass,
      (Function) Class::getInterfaces,
      true,  // includeSelf
      true,  // includeHierarchicalTypes
      true,  // includeSuperclass
      true   // includeInterfaces
  );
```

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(ArrayList.class, TypeFinder.Include.HIERARCHICAL);
  List<Class<?>> types = finder.getTypes();
  // types contains AbstractList, AbstractCollection, Object, List, Collection, Iterable, ...
```

#### `findTypes`

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(HashMap.class, TypeFinder.Include.HIERARCHICAL);
  List<Class<?>> interfaces = finder.findTypes(Class::isInterface);
  // interfaces contains Map, Cloneable, Serializable, ...
```

#### `classFinder`

```java
// Typically invoked internally by findTypes:
  TypeFinder<Class<?>> finder = TypeFinder.classFinder(LinkedList.class, TypeFinder.Include.HIERARCHICAL);
  List<Class<?>> types = finder.findTypes(t -> t != Object.class);
```

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(ArrayList.class, TypeFinder.Include.HIERARCHICAL);
  // Internally called as:
  // getSuperTypes(ArrayList.class, true, true)
  // returns [AbstractList, List, RandomAccess, Cloneable, Serializable]
```

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(HashMap.class, TypeFinder.Include.SUPER_CLASS);
  // Internally: getSuperClass(HashMap.class) returns AbstractMap.class
```

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(ArrayList.class, TypeFinder.Include.INTERFACES);
  // Internally: getInterfaces(ArrayList.class) returns [List, RandomAccess, Cloneable, Serializable]
```

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(LinkedList.class, TypeFinder.Include.HIERARCHICAL);
  // Internally, addSuperTypes is called recursively to collect:
  // AbstractSequentialList, AbstractList, AbstractCollection, Object, List, Deque, Queue, ...
```

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(ArrayList.class,
      TypeFinder.Include.SELF, TypeFinder.Include.INTERFACES);
  List<Class<?>> types = finder.getTypes();
  // types contains ArrayList plus its directly implemented interfaces
```

#### `classFinder`

```java
TypeFinder<Class<?>> finder = TypeFinder.classFinder(HashMap.class,
      true,  // includeSelf
      true,  // includeHierarchicalTypes
      true,  // includeSuperclass
      false  // includeInterfaces
  );
  List<Class<?>> types = finder.getTypes();
  // types contains HashMap, AbstractMap, Object
```

#### `genericTypeFinder`

```java
TypeFinder<Type> finder = TypeFinder.genericTypeFinder(ArrayList.class,
      TypeFinder.Include.SELF, TypeFinder.Include.HIERARCHICAL);
  List<Type> types = finder.getTypes();
  // types contains generic types such as AbstractList<E>, List<E>, Collection<E>, Iterable<E>, ...
```

#### `genericTypeFinder`

```java
TypeFinder<Type> finder = TypeFinder.genericTypeFinder(HashMap.class,
      true,  // includeSelf
      false, // includeHierarchicalTypes
      true,  // includeSuperclass
      true   // includeInterfaces
  );
  List<Type> types = finder.getTypes();
  // types contains HashMap, AbstractMap<K,V>, Map<K,V>, Cloneable, Serializable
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
import io.microsphere.util.TypeFinder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getTypes` | The enumeration for the type finder includes |
| `findTypes` | Finds related types that match all the specified filters. |
| `classFinder` | Performs the actual type finding logic by collecting related types and applying filters. |
| `classFinder` | Creates a `TypeFinder` for `Class` types with explicit boolean configuration. |
| `genericTypeFinder` | Creates a `TypeFinder` for generic `Type` instances using the specified include options. |
| `genericTypeFinder` | Creates a `TypeFinder` for generic `Type` instances with explicit boolean configuration. |

### Method Details

#### `getTypes`

```java
public List<T> getTypes()
```

The enumeration for the type finder includes
/
public static enum Include {

SELF,

HIERARCHICAL,

SUPER_CLASS,

INTERFACES
}

private final T type;

private final boolean includeSelf;

private final boolean includeHierarchicalTypes;

private final boolean includeSuperclass;

private final boolean includeInterfaces;

private final Function getSuperClassFunction;

private final Function getInterfacesFunction;

/**
Constructs a new `TypeFinder` with the specified type and configuration options.

### Example Usage
<pre>`TypeFinder> finder = new TypeFinder<>(
      ArrayList.class,
      (Function) Class::getSuperclass,
      (Function) Class::getInterfaces,
      true,  // includeSelf
      true,  // includeHierarchicalTypes
      true,  // includeSuperclass
      true   // includeInterfaces
  );
`</pre>

*Since: 1.0.0*

#### `findTypes`

```java
public List<T> findTypes(Predicate<? super T>... typeFilters)
```

Finds related types that match all the specified filters.

### Example Usage
<pre>`TypeFinder> finder = TypeFinder.classFinder(HashMap.class, TypeFinder.Include.HIERARCHICAL);
  List> interfaces = finder.findTypes(Class::isInterface);
  // interfaces contains Map, Cloneable, Serializable, ...
`</pre>

*Since: 1.0.0*

#### `classFinder`

```java
public static TypeFinder<Class<?>> classFinder(Class type, TypeFinder.Include... includes)
```

Performs the actual type finding logic by collecting related types and applying filters.

### Example Usage
<pre>`// Typically invoked internally by findTypes:
  TypeFinder> finder = TypeFinder.classFinder(LinkedList.class, TypeFinder.Include.HIERARCHICAL);
  List> types = finder.findTypes(t -> t != Object.class);
`</pre>

*Since: 1.0.0*

#### `classFinder`

```java
public static TypeFinder<Class<?>> classFinder(Class type, boolean includeSelf, boolean includeHierarchicalTypes,
                                                   boolean includeSuperclass, boolean includeInterfaces)
```

Creates a `TypeFinder` for `Class` types with explicit boolean configuration.

### Example Usage
<pre>`TypeFinder> finder = TypeFinder.classFinder(HashMap.class,
      true,  // includeSelf
      true,  // includeHierarchicalTypes
      true,  // includeSuperclass
      false  // includeInterfaces
  );
  List> types = finder.getTypes();
  // types contains HashMap, AbstractMap, Object
`</pre>

*Since: 1.0.0*

#### `genericTypeFinder`

```java
public static TypeFinder<Type> genericTypeFinder(Type type, TypeFinder.Include... includes)
```

Creates a `TypeFinder` for generic `Type` instances using the specified include options.
Unlike `#classFinder(Class, Include...)`, this method resolves generic superclass and
generic interface types.

### Example Usage
<pre>`TypeFinder finder = TypeFinder.genericTypeFinder(ArrayList.class,
      TypeFinder.Include.SELF, TypeFinder.Include.HIERARCHICAL);
  List types = finder.getTypes();
  // types contains generic types such as AbstractList, List, Collection, Iterable, ...
`</pre>

*Since: 1.0.0*

#### `genericTypeFinder`

```java
public static TypeFinder<Type> genericTypeFinder(Type type, boolean includeSelf, boolean includeHierarchicalTypes,
                                                     boolean includeSuperclass, boolean includeInterfaces)
```

Creates a `TypeFinder` for generic `Type` instances with explicit boolean configuration.
Unlike `#classFinder(Class, boolean, boolean, boolean, boolean)`, this method resolves
generic superclass and generic interface types.

### Example Usage
<pre>`TypeFinder finder = TypeFinder.genericTypeFinder(HashMap.class,
      true,  // includeSelf
      false, // includeHierarchicalTypes
      true,  // includeSuperclass
      true   // includeInterfaces
  );
  List types = finder.getTypes();
  // types contains HashMap, AbstractMap, Map, Cloneable, Serializable
`</pre>

*Since: 1.0.0*

## See Also

- `Type`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
