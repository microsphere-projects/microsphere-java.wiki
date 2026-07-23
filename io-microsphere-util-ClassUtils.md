# ClassUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ClassUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ClassUtils.java)

## Overview

`Class` utility class

### Declaration

```java
public abstract class ClassUtils implements Utils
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

## Examples

### Method Examples

#### `isArray`

```java
boolean isPrimitive = ClassUtils.PRIMITIVE_TYPES.contains(int.class);   // true
  boolean isNotPrimitive = ClassUtils.PRIMITIVE_TYPES.contains(Integer.class); // false
  int count = ClassUtils.PRIMITIVE_TYPES.size(); // 9 (includes void)
```

```java
boolean isWrapper = ClassUtils.WRAPPER_TYPES.contains(Integer.class); // true
  boolean isNotWrapper = ClassUtils.WRAPPER_TYPES.contains(int.class);  // false
  for (Class<?> wrapperType : ClassUtils.WRAPPER_TYPES) {
      System.out.println(wrapperType.getSimpleName());
  }
```

```java
boolean isPrimArray = ClassUtils.PRIMITIVE_ARRAY_TYPES.contains(int[].class);      // true
  boolean isNotPrimArray = ClassUtils.PRIMITIVE_ARRAY_TYPES.contains(Integer[].class); // false
  int count = ClassUtils.PRIMITIVE_ARRAY_TYPES.size(); // 8
```

```java
// Internal cache used by isConcreteClass(Class):
  boolean concrete = ClassUtils.isConcreteClass(String.class); // true, result cached
  boolean abstractType = ClassUtils.isConcreteClass(Number.class); // false, result cached
```

```java
boolean result1 = ClassUtils.isArray(new int[]{1, 2, 3});  // returns true
boolean result2 = ClassUtils.isArray("Hello");             // returns false
boolean result3 = ClassUtils.isArray(null);                // returns false
```

#### `isArray`

```java
boolean result1 = ClassUtils.isArray(int[].class);     // returns true
boolean result2 = ClassUtils.isArray(String.class);    // returns false
boolean result3 = ClassUtils.isArray(null);           // returns false
```

#### `isConcreteClass`

```java
boolean result1 = ClassUtils.isConcreteClass(String.class);  // returns true
boolean result2 = ClassUtils.isConcreteClass(List.class);    // returns false (interface)
boolean result3 = ClassUtils.isConcreteClass(null);         // returns false
```

#### `isAbstractClass`

```java
abstract class AbstractExample { }
class ConcreteExample { }

boolean result1 = ClassUtils.isAbstractClass(AbstractExample.class); // returns true
boolean result2 = ClassUtils.isAbstractClass(ConcreteExample.class); // returns false
boolean result3 = ClassUtils.isAbstractClass(null);                  // returns false
```

#### `isGeneralClass`

```java
class ExampleClass {}
abstract class AbstractExample {}
interface ExampleInterface {}

boolean result1 = ClassUtils.isGeneralClass(ExampleClass.class);      // returns true
boolean result2 = ClassUtils.isGeneralClass(AbstractExample.class);   // returns false (abstract)
boolean result3 = ClassUtils.isGeneralClass(ExampleInterface.class);  // returns false (interface)
boolean result4 = ClassUtils.isGeneralClass(null);                   // returns false
```

#### `isTopLevelClass`

```java
class TopLevelClass {}

class OuterClass {
    static class StaticNestedClass {}
    class InnerClass {}

    void method() {
        class LocalClass {}
    }
}

boolean result1 = ClassUtils.isTopLevelClass(TopLevelClass.class);     // returns true
boolean result2 = ClassUtils.isTopLevelClass(OuterClass.InnerClass.class); // returns false
boolean result3 = ClassUtils.isTopLevelClass(OuterClass.StaticNestedClass.class); // returns true
boolean result4 = ClassUtils.isTopLevelClass(null);                    // returns false
```

#### `isPrimitive`

```java
boolean result1 = ClassUtils.isPrimitive(int.class);        // returns true
boolean result2 = ClassUtils.isPrimitive(Integer.class);    // returns false (wrapper class)
boolean result3 = ClassUtils.isPrimitive(int[].class);      // returns true (primitive array)
boolean result4 = ClassUtils.isPrimitive(String.class);     // returns false
boolean result5 = ClassUtils.isPrimitive(null);            // returns false
```

#### `isFinal`

```java
final class FinalExample {}
class NonFinalExample {}

boolean result1 = ClassUtils.isFinal(FinalExample.class);   // returns true
boolean result2 = ClassUtils.isFinal(NonFinalExample.class); // returns false
boolean result3 = ClassUtils.isFinal(null);                 // returns false
```

#### `isSimpleType`

```java
boolean result1 = ClassUtils.isSimpleType("Hello");  // returns true
boolean result2 = ClassUtils.isSimpleType(123);      // returns true
boolean result3 = ClassUtils.isSimpleType(new ArrayList<>()); // returns false
boolean result4 = ClassUtils.isSimpleType(null);     // returns false
```

#### `isSimpleType`

```java
boolean result1 = ClassUtils.isSimpleType(String.class);  // returns true
boolean result2 = ClassUtils.isSimpleType(List.class);    // returns false
boolean result3 = ClassUtils.isSimpleType(null);         // returns false
```

#### `isCharSequence`

```java
boolean result1 = ClassUtils.isCharSequence("Hello");     // returns true
boolean result2 = ClassUtils.isCharSequence(new StringBuilder("World")); // returns true
boolean result3 = ClassUtils.isCharSequence(123);         // returns false
boolean result4 = ClassUtils.isCharSequence(null);        // returns false
```

#### `isCharSequence`

```java
boolean result = ClassUtils.isCharSequence(String.class); // returns true
    boolean result2 = ClassUtils.isCharSequence(Integer.class); // returns false
```

#### `isNumber`

```java
boolean result1 = ClassUtils.isNumber(Integer.valueOf(10));  // returns true
boolean result2 = ClassUtils.isNumber(10.5);                 // returns true
boolean result3 = ClassUtils.isNumber("123");                // returns false
boolean result4 = ClassUtils.isNumber(null);                 // returns false
```

#### `isNumber`

```java
boolean result = ClassUtils.isNumber(Integer.class); // returns true
    boolean result2 = ClassUtils.isNumber(String.class); // returns false
```

#### `isClass`

```java
boolean result1 = ClassUtils.isClass(String.class); // returns true
boolean result2 = ClassUtils.isClass("Hello");      // returns false
boolean result3 = ClassUtils.isClass(null);         // returns false
```

#### `isEnum`

```java
enum Color { RED, GREEN, BLUE }

boolean result1 = ClassUtils.isEnum(Color.RED);  // returns true
boolean result2 = ClassUtils.isEnum("RED");      // returns false
boolean result3 = ClassUtils.isEnum(null);       // returns false
```

#### `isEnum`

```java
enum Color { RED, GREEN, BLUE }

boolean result1 = ClassUtils.isEnum(Color.class);  // returns true
boolean result2 = ClassUtils.isEnum(String.class); // returns false
boolean result3 = ClassUtils.isEnum(null);         // returns false
```

#### `resolvePrimitiveType`

```java
Class<?> result1 = ClassUtils.resolvePrimitiveType(int.class);      // returns int.class
Class<?> result2 = ClassUtils.resolvePrimitiveType(Integer.class);  // returns int.class
Class<?> result3 = ClassUtils.resolvePrimitiveType(String.class);   // returns null
Class<?> result4 = ClassUtils.resolvePrimitiveType(null);          // returns null
```

#### `resolveWrapperType`

```java
Class<?> result1 = ClassUtils.resolveWrapperType(int.class);      // returns Integer.class
Class<?> result2 = ClassUtils.resolveWrapperType(Integer.class);  // returns Integer.class
Class<?> result3 = ClassUtils.resolveWrapperType(String.class);   // returns null
Class<?> result4 = ClassUtils.resolveWrapperType(null);          // returns null
```

#### `tryResolveWrapperType`

```java
Class<?> result1 = ClassUtils.tryResolveWrapperType(int.class);      // returns Integer.class
Class<?> result2 = ClassUtils.tryResolveWrapperType(Integer.class);  // returns Integer.class
Class<?> result3 = ClassUtils.tryResolveWrapperType(String.class);   // returns String.class
Class<?> result4 = ClassUtils.tryResolveWrapperType(null);          // returns null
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
import io.microsphere.util.ClassUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isArray` | Suffix for array class names: "[]" |
| `isArray` | Checks if the specified type is an array. |
| `isConcreteClass` | Checks if the specified type is a concrete class. |
| `isAbstractClass` | Checks if the specified type is an abstract class. |
| `isGeneralClass` | Checks if the specified type is a general class. |
| `isTopLevelClass` | Is the specified type a general class or not? |
| `isPrimitive` | Checks if the specified class is a primitive type. |
| `isFinal` | Checks if the specified class is a final class. |
| `isSimpleType` | Checks if the specified object is a simple type. |
| `isSimpleType` | Checks if the specified type is a simple type. |
| `isCharSequence` | Checks if the given object is an instance of `CharSequence`. |
| `isCharSequence` | Checks if the given type is a subtype of `CharSequence`. |
| `isNumber` | Checks if the given object is an instance of `Number`. |
| `isNumber` | Checks if the given type is a subtype of `Number`. |
| `isClass` | Checks if the given object is an instance of `Class`. |
| `isEnum` | Checks if the given object is an instance of `Enum`. |
| `isEnum` | Checks if the specified class is an enum. |
| `resolvePrimitiveType` | Resolves the primitive type corresponding to the given type. |
| `resolveWrapperType` | Resolve the wrapper class from the primitive type. |
| `tryResolveWrapperType` | Attempts to resolve the wrapper type for the given primitive type. |

### Method Details

#### `isArray`

```java
public static boolean isArray(@Nullable Class<?> type)
```

Checks if the specified type is an array.

### Example Usage
<pre>`boolean result1 = ClassUtils.isArray(int[].class);     // returns true
boolean result2 = ClassUtils.isArray(String.class);    // returns false
boolean result3 = ClassUtils.isArray(null);           // returns false
`</pre>

#### `isConcreteClass`

```java
public static boolean isConcreteClass(@Nullable Class<?> type)
```

Checks if the specified type is a concrete class.



A concrete class is a class that:

  - Is not an interface
  - Is not an annotation
  - Is not an enum
  - Is not a synthetic class
  - Is not a primitive type
  - Is not an array
  - Is not abstract



### Example Usage
<pre>`boolean result1 = ClassUtils.isConcreteClass(String.class);  // returns true
boolean result2 = ClassUtils.isConcreteClass(List.class);    // returns false (interface)
boolean result3 = ClassUtils.isConcreteClass(null);         // returns false
`</pre>

#### `isAbstractClass`

```java
public static boolean isAbstractClass(@Nullable Class<?> type)
```

Checks if the specified type is an abstract class.



An abstract class is a class that:

  - Is not an interface
  - Is not an annotation
  - Is not an enum
  - Is not a synthetic class
  - Is not a primitive type
  - Is not an array
  - Is abstract



### Example Usage
<pre>`abstract class AbstractExample { `
class ConcreteExample { }

boolean result1 = ClassUtils.isAbstractClass(AbstractExample.class); // returns true
boolean result2 = ClassUtils.isAbstractClass(ConcreteExample.class); // returns false
boolean result3 = ClassUtils.isAbstractClass(null);                  // returns false
}</pre>

#### `isGeneralClass`

```java
public static boolean isGeneralClass(@Nullable Class<?> type)
```

Checks if the specified type is a general class.



A general class is a class that:

  - Is not an interface
  - Is not an annotation
  - Is not an enum
  - Is not a synthetic class
  - Is not a primitive type
  - Is not an array
  - Is not abstract (by default)



### Example Usage
<pre>`class ExampleClass {`
abstract class AbstractExample {}
interface ExampleInterface {}

boolean result1 = ClassUtils.isGeneralClass(ExampleClass.class);      // returns true
boolean result2 = ClassUtils.isGeneralClass(AbstractExample.class);   // returns false (abstract)
boolean result3 = ClassUtils.isGeneralClass(ExampleInterface.class);  // returns false (interface)
boolean result4 = ClassUtils.isGeneralClass(null);                   // returns false
}</pre>

#### `isTopLevelClass`

```java
public static boolean isTopLevelClass(@Nullable Class<?> type)
```

Is the specified type a general class or not?



If `isAbstract` == `null`,  it will not check `type` is abstract or not.

#### `isPrimitive`

```java
public static boolean isPrimitive(@Nullable Class<?> type)
```

Checks if the specified class is a primitive type.



This method returns `true` if the given class is one of the eight primitive types
(`boolean`, `byte`, `char`, `short`, `int`, `long`, `float`, `double`)
or their corresponding array types. It returns `false` otherwise, including for wrapper classes.


### Example Usage
<pre>`boolean result1 = ClassUtils.isPrimitive(int.class);        // returns true
boolean result2 = ClassUtils.isPrimitive(Integer.class);    // returns false (wrapper class)
boolean result3 = ClassUtils.isPrimitive(int[].class);      // returns true (primitive array)
boolean result4 = ClassUtils.isPrimitive(String.class);     // returns false
boolean result5 = ClassUtils.isPrimitive(null);            // returns false
`</pre>

#### `isFinal`

```java
public static boolean isFinal(@Nullable Class<?> type)
```

Checks if the specified class is a final class.



A final class is a class that cannot be extended by other classes.
This method returns `true` if the given class is marked with the `final` modifier,
and `false` otherwise. It also returns `false` if the class is `null`.


### Example Usage
<pre>`final class FinalExample {`
class NonFinalExample {}

boolean result1 = ClassUtils.isFinal(FinalExample.class);   // returns true
boolean result2 = ClassUtils.isFinal(NonFinalExample.class); // returns false
boolean result3 = ClassUtils.isFinal(null);                 // returns false
}</pre>

#### `isSimpleType`

```java
public static boolean isSimpleType(@Nullable Object object)
```

Checks if the specified object is a simple type.



A simple type is defined as one of the following:

  - `Void`
  - `Boolean`
  - `Character`
  - `Byte`
  - `Short`
  - `Integer`
  - `Long`
  - `Float`
  - `Double`
  - `String`
  - `BigDecimal`
  - `BigInteger`
  - `Date`
  - `Object`



### Example Usage
<pre>`boolean result1 = ClassUtils.isSimpleType("Hello");  // returns true
boolean result2 = ClassUtils.isSimpleType(123);      // returns true
boolean result3 = ClassUtils.isSimpleType(new ArrayList<>()); // returns false
boolean result4 = ClassUtils.isSimpleType(null);     // returns false
`</pre>

#### `isSimpleType`

```java
public static boolean isSimpleType(@Nullable Class<?> type)
```

Checks if the specified type is a simple type.



A simple type is defined as one of the following:

  - `Void`
  - `Boolean`
  - `Character`
  - `Byte`
  - `Short`
  - `Integer`
  - `Long`
  - `Float`
  - `Double`
  - `String`
  - `BigDecimal`
  - `BigInteger`
  - `Date`
  - `Object`



### Example Usage
<pre>`boolean result1 = ClassUtils.isSimpleType(String.class);  // returns true
boolean result2 = ClassUtils.isSimpleType(List.class);    // returns false
boolean result3 = ClassUtils.isSimpleType(null);         // returns false
`</pre>

#### `isCharSequence`

```java
public static boolean isCharSequence(@Nullable Object value)
```

Checks if the given object is an instance of `CharSequence`.

### Example Usage
<pre>`boolean result1 = ClassUtils.isCharSequence("Hello");     // returns true
boolean result2 = ClassUtils.isCharSequence(new StringBuilder("World")); // returns true
boolean result3 = ClassUtils.isCharSequence(123);         // returns false
boolean result4 = ClassUtils.isCharSequence(null);        // returns false
`</pre>

#### `isCharSequence`

```java
public static boolean isCharSequence(@Nullable Class<?> type)
```

Checks if the given type is a subtype of `CharSequence`.

### Example Usage
<pre>`boolean result = ClassUtils.isCharSequence(String.class); // returns true
    boolean result2 = ClassUtils.isCharSequence(Integer.class); // returns false
`</pre>

#### `isNumber`

```java
public static boolean isNumber(@Nullable Object value)
```

Checks if the given object is an instance of `Number`.

### Example Usage
<pre>`boolean result1 = ClassUtils.isNumber(Integer.valueOf(10));  // returns true
boolean result2 = ClassUtils.isNumber(10.5);                 // returns true
boolean result3 = ClassUtils.isNumber("123");                // returns false
boolean result4 = ClassUtils.isNumber(null);                 // returns false
`</pre>

#### `isNumber`

```java
public static boolean isNumber(@Nullable Class<?> type)
```

Checks if the given type is a subtype of `Number`.

### Example Usage
<pre>`boolean result = ClassUtils.isNumber(Integer.class); // returns true
    boolean result2 = ClassUtils.isNumber(String.class); // returns false
`</pre>

#### `isClass`

```java
public static boolean isClass(@Nullable Object object)
```

Checks if the given object is an instance of `Class`.

### Example Usage
<pre>`boolean result1 = ClassUtils.isClass(String.class); // returns true
boolean result2 = ClassUtils.isClass("Hello");      // returns false
boolean result3 = ClassUtils.isClass(null);         // returns false
`</pre>

#### `isEnum`

```java
public static boolean isEnum(@Nullable Object object)
```

Checks if the given object is an instance of `Enum`.

### Example Usage
<pre>`enum Color { RED, GREEN, BLUE `

boolean result1 = ClassUtils.isEnum(Color.RED);  // returns true
boolean result2 = ClassUtils.isEnum("RED");      // returns false
boolean result3 = ClassUtils.isEnum(null);       // returns false
}</pre>

#### `isEnum`

```java
public static boolean isEnum(@Nullable Class<?> type)
```

Checks if the specified class is an enum.



This method returns `true` if the given class is an enum type,
and `false` otherwise. It also returns `false` if the class is `null`.


### Example Usage
<pre>`enum Color { RED, GREEN, BLUE `

boolean result1 = ClassUtils.isEnum(Color.class);  // returns true
boolean result2 = ClassUtils.isEnum(String.class); // returns false
boolean result3 = ClassUtils.isEnum(null);         // returns false
}</pre>

#### `resolvePrimitiveType`

```java
public static Class<?> resolvePrimitiveType(@Nullable Class<?> type)
```

Resolves the primitive type corresponding to the given type.



If the provided type is already a primitive type, it is returned as-is.
If the provided type is a wrapper type (e.g., `Integer`, `Boolean`),
the corresponding primitive type (e.g., `int`, `boolean`) is returned.
If the provided type is neither a primitive nor a wrapper type, `null` is returned.


### Example Usage
<pre>`Class result1 = ClassUtils.resolvePrimitiveType(int.class);      // returns int.class
Class result2 = ClassUtils.resolvePrimitiveType(Integer.class);  // returns int.class
Class result3 = ClassUtils.resolvePrimitiveType(String.class);   // returns null
Class result4 = ClassUtils.resolvePrimitiveType(null);          // returns null
`</pre>

#### `resolveWrapperType`

```java
public static Class<?> resolveWrapperType(@Nullable Class<?> primitiveType)
```

Resolve the wrapper class from the primitive type.



If the provided type is already a wrapper type, it is returned as-is.
If the provided type is a primitive type (e.g., `int`, `boolean`),
the corresponding wrapper type (e.g., `Integer`, `Boolean`) is returned.
If the provided type is neither a primitive nor a wrapper type, `null` is returned.


### Example Usage
<pre>`Class result1 = ClassUtils.resolveWrapperType(int.class);      // returns Integer.class
Class result2 = ClassUtils.resolveWrapperType(Integer.class);  // returns Integer.class
Class result3 = ClassUtils.resolveWrapperType(String.class);   // returns null
Class result4 = ClassUtils.resolveWrapperType(null);          // returns null
`</pre>

#### `tryResolveWrapperType`

```java
public static Class<?> tryResolveWrapperType(@Nullable Class<?> primitiveType)
```

Attempts to resolve the wrapper type for the given primitive type.



If the provided type is already a wrapper type, it is returned as-is.
If the provided type is a primitive type (e.g., `int`, `boolean`),
the corresponding wrapper type (e.g., `Integer`, `Boolean`) is returned.
If the provided type is neither a primitive nor a wrapper type, the primitive type itself is returned.


### Example Usage
<pre>`Class result1 = ClassUtils.tryResolveWrapperType(int.class);      // returns Integer.class
Class result2 = ClassUtils.tryResolveWrapperType(Integer.class);  // returns Integer.class
Class result3 = ClassUtils.tryResolveWrapperType(String.class);   // returns String.class
Class result4 = ClassUtils.tryResolveWrapperType(null);          // returns null
`</pre>

## See Also

- `Class`
- `ClassLoaderUtils`
- `ConstructorUtils`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
