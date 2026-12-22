# UnsafeUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.misc` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/misc/UnsafeUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/misc/UnsafeUtils.java)

## Overview

`sun.misc.Unsafe` Utility class 

  Take case to use those utility methods in order to the stability fo
JVM

### Declaration

```java
public abstract class UnsafeUtils implements Utils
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
import io.microsphere.misc.UnsafeUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getLongVolatileFromArray` |  |
| `getIntVolatileFromArray` | Get the value of the target Index in the object Array field |
| `getShortVolatileFromArray` | Get the short value of the target Index in the Array field of the object |
| `getByteVolatileFromArray` | Get the byte value of the target Index in the object Array field |
| `getBooleanVolatileFromArray` | Get the boolean value of the target Index in the Array field of the object |
| `getDoubleVolatileFromArray` | Get the double value of the target Index in the Array field of the object |
| `getFloatVolatileFromArray` | Get the float value of the target Index in the object Array field |
| `getCharVolatileFromArray` | Get the char value of the target Index in the object Array field |
| `getObjectVolatileFromArray` | Get the java.lang.Object value of the target Index in the object Array field |
| `putDouble` | Sets the given double value to the field of the specified object |
| `putFloat` | Sets the given float value to the field of the specified object |
| `putShort` | Sets the given short value to the field of the specified object |
| `putByte` | Sets the given byte value to the field of the specified object |
| `putBoolean` | Sets the given boolean value to the field of the specified object |
| `putChar` | Sets the given char value to the field of the specified object |
| `putObject` | Sets the given Object value to the field of the specified object |
| `putLong` | Sets the given long value to the field of the specified object |
| `putInt` | Sets the given int value to the field of the specified object |
| `putOrderedInt` | Sets the given int value to the field of the specified object (ensures writing order) |
| `putOrderedLong` | Sets the given long value to the field of the specified object (ensures writing order) |

### Method Details

#### `getIntVolatileFromArray`

```java
public static int getIntVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the value of the target Index in the object Array field

#### `getShortVolatileFromArray`

```java
public static short getShortVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the short value of the target Index in the Array field of the object

#### `getByteVolatileFromArray`

```java
public static byte getByteVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the byte value of the target Index in the object Array field

#### `getBooleanVolatileFromArray`

```java
public static boolean getBooleanVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the boolean value of the target Index in the Array field of the object

#### `getDoubleVolatileFromArray`

```java
public static double getDoubleVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the double value of the target Index in the Array field of the object

#### `getFloatVolatileFromArray`

```java
public static float getFloatVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the float value of the target Index in the object Array field

#### `getCharVolatileFromArray`

```java
public static char getCharVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the char value of the target Index in the object Array field

#### `getObjectVolatileFromArray`

```java
public static Object getObjectVolatileFromArray(@Nonnull Object object, @Nonnull String fieldName, int index)
```

Get the java.lang.Object value of the target Index in the object Array field

#### `putDouble`

```java
public static void putDouble(@Nonnull Object object, @Nonnull String fieldName, double value)
```

Sets the given double value to the field of the specified object

#### `putFloat`

```java
public static void putFloat(@Nonnull Object object, @Nonnull String fieldName, float value)
```

Sets the given float value to the field of the specified object

#### `putShort`

```java
public static void putShort(@Nonnull Object object, @Nonnull String fieldName, short value)
```

Sets the given short value to the field of the specified object

#### `putByte`

```java
public static void putByte(@Nonnull Object object, @Nonnull String fieldName, byte value)
```

Sets the given byte value to the field of the specified object

#### `putBoolean`

```java
public static void putBoolean(@Nonnull Object object, @Nonnull String fieldName, boolean value)
```

Sets the given boolean value to the field of the specified object

#### `putChar`

```java
public static void putChar(@Nonnull Object object, @Nonnull String fieldName, char value)
```

Sets the given char value to the field of the specified object

#### `putObject`

```java
public static void putObject(@Nonnull Object object, @Nonnull String fieldName, @Nullable Object value)
```

Sets the given Object value to the field of the specified object

#### `putLong`

```java
public static void putLong(@Nonnull Object object, @Nonnull String fieldName, long value)
```

Sets the given long value to the field of the specified object

#### `putInt`

```java
public static void putInt(@Nonnull Object object, @Nonnull String fieldName, int value)
```

Sets the given int value to the field of the specified object

#### `putOrderedInt`

```java
public static void putOrderedInt(@Nonnull Object object, @Nonnull String fieldName, int value)
```

Sets the given int value to the field of the specified object (ensures writing order)

#### `putOrderedLong`

```java
public static void putOrderedLong(@Nonnull Object object, @Nonnull String fieldName, long value)
```

Sets the given long value to the field of the specified object (ensures writing order)

## See Also

- `sun.misc.Unsafe`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
