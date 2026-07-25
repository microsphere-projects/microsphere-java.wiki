# AccessibleObjectUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/AccessibleObjectUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/AccessibleObjectUtils.java)

## Overview

The utilities class of `AccessibleObject`

### Declaration

```java
public abstract class AccessibleObjectUtils implements Utils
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

#### `trySetAccessible`

```java
Field field = MyClass.class.getDeclaredField("myField");
boolean success = AccessibleObjectUtils.trySetAccessible(field);
if (success) {
    // Access the field reflectively
}
```

#### `canAccess`

```java
MyClass instance = new MyClass();
Field field = MyClass.class.getDeclaredField("myField");
boolean accessible = AccessibleObjectUtils.canAccess(instance, field);
if (accessible) {
    System.out.println("Field is accessible.");
}
```

```java
Method method = MyClass.class.getDeclaredMethod("myStaticMethod");
boolean accessible = AccessibleObjectUtils.canAccess(null, method);
if (accessible) {
    System.out.println("Static method is accessible.");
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
import io.microsphere.reflect.AccessibleObjectUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `trySetAccessible` | The method name of `AccessibleObject#canAccess(Object)` since JDK 9 |
| `canAccess` | Tests whether the caller can access the specified `AccessibleObject` with the given instance. |

### Method Details

#### `trySetAccessible`

```java
public static boolean trySetAccessible(AccessibleObject accessibleObject)
```

The method name of `AccessibleObject#canAccess(Object)` since JDK 9
/
private static final String canAccessMethodName = "canAccess";

/**
The method name of `AccessibleObject#trySetAccessible()` since JDK 9
/
private static final String trySetAccessibleMethodName = "trySetAccessible";

/**
The `Method` of `AccessibleObject#canAccess(Object)` since JDK 9
if `canAccessMethod == null`, it indicates the version of JDK is less than 9
/
private static final Method canAccessMethod = findMethod(AccessibleObject.class, canAccessMethodName, Object.class);

/**
The `Method` of `AccessibleObject#trySetAccessible()` since JDK 9
if `trySetAccessibleMethod == null`, it indicates the version of JDK is less than 9
/
private static final Method trySetAccessibleMethod = findMethod(AccessibleObject.class, trySetAccessibleMethodName);

static {
if (canAccessMethod != null) {
setAccessible(canAccessMethod);
}
if (trySetAccessibleMethod != null) {
setAccessible(trySetAccessibleMethod);
}
}

/**
Attempts to set the accessibility of the given `AccessibleObject`.




This method intelligently selects the appropriate approach based on the JDK version:


  - If running on JDK 9 or later, it uses the `AccessibleObject#trySetAccessible()` method via a `MethodHandle`.
  - If running on JDK 8 or earlier, it falls back to calling the traditional `AccessibleObject#setAccessible(boolean)` method,
      but only if it is not already accessible.


### Example Usage
<pre>`Field field = MyClass.class.getDeclaredField("myField");
boolean success = AccessibleObjectUtils.trySetAccessible(field);
if (success) {
    // Access the field reflectively
`
}</pre>

#### `canAccess`

```java
public static boolean canAccess(Object object, AccessibleObject accessibleObject)
```

Tests whether the caller can access the specified `AccessibleObject` with the given instance.




If the reflected object corresponds to an instance method or field, the provided
`object` must be an instance of the declaring class. For static members and constructors,
the `object` must be `null`.


### Example Usage
#### Testing Access to an Instance Field
<pre>`MyClass instance = new MyClass();
Field field = MyClass.class.getDeclaredField("myField");
boolean accessible = AccessibleObjectUtils.canAccess(instance, field);
if (accessible) {
    System.out.println("Field is accessible.");
`
}</pre>

#### Testing Access to a Static Method
<pre>`Method method = MyClass.class.getDeclaredMethod("myStaticMethod");
boolean accessible = AccessibleObjectUtils.canAccess(null, method);
if (accessible) {
    System.out.println("Static method is accessible.");
`
}</pre>

## See Also

- `AccessibleObject`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
