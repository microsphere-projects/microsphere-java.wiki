# ArrayUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ArrayUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ArrayUtils.java)

## Overview

The utilities class for `Array`

### Declaration

```java
public abstract class ArrayUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.20-SNAPSHOT`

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

#### `of`

```java
String[] strings = ArrayUtils.of("one", "two", "three");
Integer[] integers = ArrayUtils.of(1, 2, 3);
```

#### `ofBooleans`

```java
boolean[] booleans = ArrayUtils.ofBooleans(true, false, true);
```

#### `ofBytes`

```java
byte[] bytes = ArrayUtils.ofBytes((byte) 1, (byte) 2, (byte) 3);
```

#### `ofChars`

```java
char[] chars = ArrayUtils.ofChars('a', 'b', 'c');
```

#### `ofShorts`

```java
short[] shorts = ArrayUtils.ofShorts((short) 1, (short) 2, (short) 3);
```

#### `ofInts`

```java
int[] ints = ArrayUtils.ofInts(1, 2, 3);
```

#### `ofLongs`

```java
long[] longs = ArrayUtils.ofLongs(1L, 2L, 3L);
```

#### `ofFloats`

```java
float[] floats = ArrayUtils.ofFloats(1.0f, 2.0f, 3.0f);
```

#### `ofDoubles`

```java
double[] doubles = ArrayUtils.ofDoubles(1.0, 2.0, 3.0);
```

#### `ofArray`

```java
String[] strings = ArrayUtils.ofArray("one", "two", "three");
Integer[] integers = ArrayUtils.ofArray(1, 2, 3);
```

#### `nullSafeArray`

```java
String[] nonNullArray = ArrayUtils.nullSafeArray(null); // returns an empty String array
String[] anotherNonNullArray = ArrayUtils.nullSafeArray(new String[] {"one", "two"}); // returns the original array
```

#### `length`

```java
int length = ArrayUtils.length(new boolean[] { true, false }); // returns 2
int nullArrayLength = ArrayUtils.length((boolean[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new byte[] { 1, 2 }); // returns 2
int nullArrayLength = ArrayUtils.length((byte[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new char[] { 'a', 'b' }); // returns 2
int nullArrayLength = ArrayUtils.length((char[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new short[] { 1, 2 }); // returns 2
int nullArrayLength = ArrayUtils.length((short[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new int[] { 1, 2, 3 }); // returns 3
int nullArrayLength = ArrayUtils.length((int[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new long[] { 1L, 2L }); // returns 2
int nullArrayLength = ArrayUtils.length((long[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new float[] { 1.0f, 2.0f }); // returns 2
int nullArrayLength = ArrayUtils.length((float[]) null); // returns 0
```

#### `length`

```java
int length = ArrayUtils.length(new double[] { 1.0, 2.0 }); // returns 2
int nullArrayLength = ArrayUtils.length((double[]) null); // returns 0
```

#### `length`

```java
Integer[] integers = {1, 2, 3};
int length = ArrayUtils.length(integers); // returns 3

String[] strings = null;
int nullArrayLength = ArrayUtils.length(strings); // returns 0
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
import io.microsphere.util.ArrayUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `of` | An empty immutable `boolean` array. |
| `ofBooleans` | Creates a new `boolean` array from the provided elements. |
| `ofBytes` | Creates a new `byte` array from the provided elements. |
| `ofChars` | Creates a new `char` array from the provided elements. |
| `ofShorts` | Creates a new `short` array from the provided elements. |
| `ofInts` | Creates a new `int` array from the provided elements. |
| `ofLongs` | Creates a new `long` array from the provided elements. |
| `ofFloats` | Creates a new `float` array from the provided elements. |
| `ofDoubles` | Creates a new `double` array from the provided elements. |
| `ofArray` | Creates an array from the provided elements. |
| `nullSafeArray` | Returns a non-null array. If the provided array is `null`, an empty array is returned instead. |
| `length` | Returns the length of the provided array. |
| `length` | Returns the length of the provided byte array. |
| `length` | Returns the length of the provided char array. |
| `length` | Returns the length of the provided short array. |
| `length` | Returns the length of the provided int array. |
| `length` | Returns the length of the provided long array. |
| `length` | Returns the length of the provided float array. |
| `length` | Returns the length of the provided double array. |
| `length` | Returns the length of the provided array. |

### Method Details

#### `ofBooleans`

```java
public static boolean[] ofBooleans(boolean... values)
```

Creates a new `boolean` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`boolean[] booleans = ArrayUtils.ofBooleans(true, false, true);
`</pre>

#### `ofBytes`

```java
public static byte[] ofBytes(byte... values)
```

Creates a new `byte` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`byte[] bytes = ArrayUtils.ofBytes((byte) 1, (byte) 2, (byte) 3);
`</pre>

#### `ofChars`

```java
public static char[] ofChars(char... values)
```

Creates a new `char` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`char[] chars = ArrayUtils.ofChars('a', 'b', 'c');
`</pre>

#### `ofShorts`

```java
public static short[] ofShorts(short... values)
```

Creates a new `short` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`short[] shorts = ArrayUtils.ofShorts((short) 1, (short) 2, (short) 3);
`</pre>

#### `ofInts`

```java
public static int[] ofInts(int... values)
```

Creates a new `int` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`int[] ints = ArrayUtils.ofInts(1, 2, 3);
`</pre>

#### `ofLongs`

```java
public static long[] ofLongs(long... values)
```

Creates a new `long` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`long[] longs = ArrayUtils.ofLongs(1L, 2L, 3L);
`</pre>

#### `ofFloats`

```java
public static float[] ofFloats(float... values)
```

Creates a new `float` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`float[] floats = ArrayUtils.ofFloats(1.0f, 2.0f, 3.0f);
`</pre>

#### `ofDoubles`

```java
public static double[] ofDoubles(double... values)
```

Creates a new `double` array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is explicitly
defined by the method's return type.

### Example Usage
<pre>`double[] doubles = ArrayUtils.ofDoubles(1.0, 2.0, 3.0);
`</pre>

#### `ofArray`

```java
public static <T> T[] ofArray(T... values)
```

Creates an array from the provided elements.



This method returns an array containing the specified elements. The type of the returned array is inferred
from the type of the first element passed, or from the context if the method is used in a typed assignment.

### Example Usage
<pre>`String[] strings = ArrayUtils.ofArray("one", "two", "three");
Integer[] integers = ArrayUtils.ofArray(1, 2, 3);
`</pre>

#### `nullSafeArray`

```java
public static <T> T[] nullSafeArray(T... values)
```

Returns a non-null array. If the provided array is `null`, an empty array is returned instead.



This method is useful for avoiding `NullPointerException` when working with arrays that may be
`null`. It ensures that you always have a valid array to work with, even if the original array was
`null`.

### Example Usage
<pre>`String[] nonNullArray = ArrayUtils.nullSafeArray(null); // returns an empty String array
String[] anotherNonNullArray = ArrayUtils.nullSafeArray(new String[] {"one", "two"`); // returns the original array
}</pre>

#### `length`

```java
public static int length(@Nullable boolean[] values)
```

Returns the length of the provided array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new boolean[] { true, false `); // returns 2
int nullArrayLength = ArrayUtils.length((boolean[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable byte[] values)
```

Returns the length of the provided byte array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new byte[] { 1, 2 `); // returns 2
int nullArrayLength = ArrayUtils.length((byte[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable char[] values)
```

Returns the length of the provided char array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new char[] { 'a', 'b' `); // returns 2
int nullArrayLength = ArrayUtils.length((char[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable short[] values)
```

Returns the length of the provided short array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new short[] { 1, 2 `); // returns 2
int nullArrayLength = ArrayUtils.length((short[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable int[] values)
```

Returns the length of the provided int array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new int[] { 1, 2, 3 `); // returns 3
int nullArrayLength = ArrayUtils.length((int[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable long[] values)
```

Returns the length of the provided long array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new long[] { 1L, 2L `); // returns 2
int nullArrayLength = ArrayUtils.length((long[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable float[] values)
```

Returns the length of the provided float array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new float[] { 1.0f, 2.0f `); // returns 2
int nullArrayLength = ArrayUtils.length((float[]) null); // returns 0
}</pre>

#### `length`

```java
public static int length(@Nullable double[] values)
```

Returns the length of the provided double array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`int length = ArrayUtils.length(new double[] { 1.0, 2.0 `); // returns 2
int nullArrayLength = ArrayUtils.length((double[]) null); // returns 0
}</pre>

#### `length`

```java
public static <T> int length(@Nullable T[] values)
```

Returns the length of the provided array.



If the array is `null`, this method returns `0`.

### Example Usage
<pre>`Integer[] integers = {1, 2, 3`;
int length = ArrayUtils.length(integers); // returns 3

String[] strings = null;
int nullArrayLength = ArrayUtils.length(strings); // returns 0
}</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
