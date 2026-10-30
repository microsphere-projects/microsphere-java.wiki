# ConstructorUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/ConstructorUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/ConstructorUtils.java)

## Overview

The utilities class of `Constructor`

### Declaration

```java
public abstract class ConstructorUtils implements Utils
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

#### `isNonPrivateConstructorWithoutParameters`

```java
Constructor<?> constructor = MyClass.class.getConstructor();
boolean isValid = isNonPrivateConstructorWithoutParameters(constructor);
```

#### `hasNonPrivateConstructorWithoutParameters`

```java
boolean result = hasNonPrivateConstructorWithoutParameters(MyClass.class);
```

#### `findConstructors`

```java
List<Constructor<?>> constructors = findConstructors(MyClass.class);
```

```java
List<Constructor<?>> nonPrivateConstructors = findConstructors(MyClass.class,
    constructor -> !MemberUtils.isPrivate(constructor));
```

```java
List<Constructor<?>> noArgConstructors = findConstructors(MyClass.class,
    constructor -> constructor.getParameterCount() == 0);
```

#### `findDeclaredConstructors`

```java
List<Constructor<?>> constructors = findDeclaredConstructors(MyClass.class);
```

```java
List<Constructor<?>> nonPrivateConstructors = findDeclaredConstructors(MyClass.class,
    constructor -> !MemberUtils.isPrivate(constructor));
```

```java
List<Constructor<?>> noArgConstructors = findDeclaredConstructors(MyClass.class,
    constructor -> constructor.getParameterCount() == 0);
```

#### `getConstructor`

```java
Constructor<MyClass> constructor = getConstructor(MyClass.class, String.class, int.class);
```

#### `getDeclaredConstructor`

```java
Constructor<MyClass> constructor = getDeclaredConstructor(MyClass.class, String.class, int.class);
```

#### `findConstructor`

```java
Constructor<MyClass> constructor = findConstructor(MyClass.class, String.class, int.class);
if (constructor != null) {
    MyClass instance = newInstance(constructor, "example", 42);
}
```

```java
Constructor<MyClass> constructor = findConstructor(MyClass.class, double.class, boolean.class);
if (constructor == null) {
    System.out.println("No matching constructor found.");
}
```

#### `newInstance`

```java
Person person = newInstance(Person.class, "Mercy", 18);
```

#### `newInstance`

```java
User user = newInstance(false, User.class, "Alice");
```

```java
Singleton singleton = newInstance(true, Singleton.class);
```

#### `newInstance`

```java
Constructor<MyClass> constructor = MyClass.class.getConstructor(String.class, int.class);
MyClass instance = newInstance(constructor, "hello", 42);
```

#### `newInstance`

```java
Constructor<MyClass> constructor = MyClass.class.getConstructor(String.class);
MyClass instance = newInstance(false, constructor, "hello");
```

```java
Constructor<SingletonClass> constructor = SingletonClass.class.getDeclaredConstructor();
SingletonClass instance = newInstance(true, constructor);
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
import io.microsphere.reflect.ConstructorUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isNonPrivateConstructorWithoutParameters` | Checks whether the given constructor is a non-private constructor without parameters. |
| `hasNonPrivateConstructorWithoutParameters` | Checks whether the specified class has at least one non-private constructor without parameters. |
| `findConstructors` | Find public constructors from the specified class that match the given filter conditions. |
| `findDeclaredConstructors` | Find declared constructors from the specified class that match the given filter conditions. |
| `getConstructor` | Retrieves the public constructor of the specified class that matches the given parameter types. |
| `getDeclaredConstructor` | Retrieves the declared constructor (including private, protected, and package-private) |
| `findConstructor` | Finds a constructor in the specified class that matches the given parameter types. |
| `newInstance` | Creates a new instance of the specified class by inferring constructor parameter types |
| `newInstance` | Creates a new instance of the specified class by locating a declared constructor |
| `newInstance` | Creates a new instance by invoking the specified `Constructor` with the provided arguments. |
| `newInstance` | Creates a new instance by invoking the specified `Constructor` with optional forced access. |

### Method Details

#### `isNonPrivateConstructorWithoutParameters`

```java
public static boolean isNonPrivateConstructorWithoutParameters(@Nullable Constructor<?> constructor)
```

Checks whether the given constructor is a non-private constructor without parameters.




This method verifies that the constructor:

  - Is not null
  - Is not private (`MemberUtils#isPrivate(Member)`)
  - Has no parameters (i.e., parameter count is less than 1)



### Example Usage
<pre>`Constructor constructor = MyClass.class.getConstructor();
boolean isValid = isNonPrivateConstructorWithoutParameters(constructor);
`</pre>

#### `hasNonPrivateConstructorWithoutParameters`

```java
public static boolean hasNonPrivateConstructorWithoutParameters(@Nonnull Class<?> type)
```

Checks whether the specified class has at least one non-private constructor without parameters.




This method examines all declared constructors of the given class and returns `true`
if any of them is non-private and has no parameters.


### Example Usage
<pre>`boolean result = hasNonPrivateConstructorWithoutParameters(MyClass.class);
`</pre>

#### `findConstructors`

```java
public static List<Constructor<?>> findConstructors(@Nonnull Class<?> type,
                                                        Predicate<? super Constructor<?>>... constructorFilters)
```

Find public constructors from the specified class that match the given filter conditions.




This method retrieves all public constructors of the provided class and filters them based on the
specified predicates. It is useful for selecting constructors with specific characteristics,
such as visibility, parameter types, or other custom criteria.


### Example Usage
#### Basic Filtering
<pre>`List> constructors = findConstructors(MyClass.class);
`</pre>

#### Filter by Non-Private Constructors
<pre>`List> nonPrivateConstructors = findConstructors(MyClass.class,
    constructor -> !MemberUtils.isPrivate(constructor));
`</pre>

#### Filter by Constructor Parameter Count
<pre>`List> noArgConstructors = findConstructors(MyClass.class,
    constructor -> constructor.getParameterCount() == 0);
`</pre>

#### `findDeclaredConstructors`

```java
public static List<Constructor<?>> findDeclaredConstructors(@Nonnull Class<?> type,
                                                                Predicate<? super Constructor<?>>... constructorFilters)
```

Find declared constructors from the specified class that match the given filter conditions.




This method retrieves all declared constructors (including private, protected, and package-private)
of the provided class and filters them based on the specified predicates. It is useful for selecting
constructors with specific characteristics such as visibility, parameter types, or other custom criteria.


### Example Usage
#### Basic Filtering
<pre>`List> constructors = findDeclaredConstructors(MyClass.class);
`</pre>

#### Filter by Non-Private Constructors
<pre>`List> nonPrivateConstructors = findDeclaredConstructors(MyClass.class,
    constructor -> !MemberUtils.isPrivate(constructor));
`</pre>

#### Filter by Constructor Parameter Count
<pre>`List> noArgConstructors = findDeclaredConstructors(MyClass.class,
    constructor -> constructor.getParameterCount() == 0);
`</pre>

#### `getConstructor`

```java
public static <T> Constructor<T> getConstructor(@Nonnull Class<T> type, Class<?>... parameterTypes)
```

Retrieves the public constructor of the specified class that matches the given parameter types.




This method attempts to find a public constructor in the provided class that accepts the specified parameter types.
It wraps the underlying reflective operation and handles exceptions via the `ThrowableSupplier` execution.


### Example Usage
<pre>`Constructor constructor = getConstructor(MyClass.class, String.class, int.class);
`</pre>

#### `getDeclaredConstructor`

```java
public static <T> Constructor<T> getDeclaredConstructor(@Nonnull Class<T> type, Class<?>... parameterTypes)
```

Retrieves the declared constructor (including private, protected, and package-private)
of the specified class that matches the given parameter types.




This method attempts to find a constructor with the specified parameter types in the provided class.
It wraps the underlying reflective operation and handles exceptions via the `ThrowableSupplier` execution.


### Example Usage
<pre>`Constructor constructor = getDeclaredConstructor(MyClass.class, String.class, int.class);
`</pre>

#### `findConstructor`

```java
public static <T> Constructor<T> findConstructor(@Nonnull Class<T> type, Class<?>... parameterTypes)
```

Finds a constructor in the specified class that matches the given parameter types.




This method attempts to locate a constructor within the provided class that accepts the specified parameter types.
If no such constructor is found, it returns `null` and logs a trace message indicating the failure.


### Example Usage
#### Finding a Constructor
<pre>`Constructor constructor = findConstructor(MyClass.class, String.class, int.class);
if (constructor != null) {
    MyClass instance = newInstance(constructor, "example", 42);
`
}</pre>

#### Handling Missing Constructors
<pre>`Constructor constructor = findConstructor(MyClass.class, double.class, boolean.class);
if (constructor == null) {
    System.out.println("No matching constructor found.");
`
}</pre>

#### `newInstance`

```java
public static <T> T newInstance(@Nonnull Class<T> type, Object... args)
```

Creates a new instance of the specified class by inferring constructor parameter types
from the runtime types of `args`.




This method delegates to `#newInstance(boolean, Class, Object...)` with
`forceAccess = false`, so normal Java access checks apply.


### Example Usage
<pre>`Person person = newInstance(Person.class, "Mercy", 18);
`</pre>

#### `newInstance`

```java
public static <T> T newInstance(boolean forceAccess, @Nonnull Class<T> type, Object... args)
```

Creates a new instance of the specified class by locating a declared constructor
that matches the runtime argument types and invoking it.




When `forceAccess` is `true`, this method attempts to make the resolved
constructor accessible before invocation, which allows use of non-public constructors.


### Example Usage
#### Invoke Public Constructor
<pre>`User user = newInstance(false, User.class, "Alice");
`</pre>

#### Invoke Private Constructor
<pre>`Singleton singleton = newInstance(true, Singleton.class);
`</pre>

#### `newInstance`

```java
public static <T> T newInstance(@Nonnull Constructor<T> constructor, Object... args)
```

Creates a new instance by invoking the specified `Constructor` with the provided arguments.




This method uses normal Java access checks and delegates to
`#newInstance(boolean, Constructor, Object...)` with `forceAccess = false`.


### Example Usage
<pre>`Constructor constructor = MyClass.class.getConstructor(String.class, int.class);
MyClass instance = newInstance(constructor, "hello", 42);
`</pre>

#### `newInstance`

```java
public static <T> T newInstance(boolean forceAccess, @Nonnull Constructor<T> constructor, Object... args)
```

Creates a new instance by invoking the specified `Constructor` with optional forced access.




When `forceAccess` is `true`, this method attempts to make the constructor accessible first,
allowing invocation of non-public constructors. When `forceAccess` is `false`, normal Java
access checks apply.


### Example Usage
#### Invoke a Public Constructor Without Forcing Access
<pre>`Constructor constructor = MyClass.class.getConstructor(String.class);
MyClass instance = newInstance(false, constructor, "hello");
`</pre>

#### Invoke a Private Constructor by Forcing Access
<pre>`Constructor constructor = SingletonClass.class.getDeclaredConstructor();
SingletonClass instance = newInstance(true, constructor);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
