# IOUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/IOUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/IOUtils.java)

## Overview

The utilities class for I/O

### Declaration

```java
public abstract class IOUtils implements Utils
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

#### `readLines`

```java
// Set the custom buffer size property
System.setProperty(IOUtils.BUFFER_SIZE_PROPERTY_NAME, "4096");
```

```java
InputStream inputStream = getClass().getResourceAsStream("/example.txt");
try {
    String[] lines = IOUtils.readLines(inputStream);
    for (String line : lines) {
        System.out.println(line);
    }
} finally {
    IOUtils.closeQuietly(inputStream);
}
```

#### `readLines`

```java
InputStream inputStream = getClass().getResourceAsStream("/example.txt");
try {
    String[] lines = IOUtils.readLines(inputStream, "UTF-8");
    for (String line : lines) {
        System.out.println(line);
    }
} finally {
    IOUtils.closeQuietly(inputStream);
}
```

#### `readLines`

```java
InputStream inputStream = getClass().getResourceAsStream("/example.txt");
try {
    Charset charset = StandardCharsets.UTF_8;
    String[] lines = IOUtils.readLines(inputStream, charset);
    for (String line : lines) {
        System.out.println(line);
    }
} finally {
    IOUtils.closeQuietly(inputStream);
}
```

#### `toByteArray`

```java
InputStream inputStream = new FileInputStream("example.txt");
try {
    byte[] byteArray = IOUtils.toByteArray(inputStream);
} finally {
    IOUtils.closeQuietly(inputStream);
}
```

#### `copyToString`

```java
try (InputStream inputStream = getClass().getResourceAsStream("/example.txt")) {
    String content = IOUtils.copyToString(inputStream, "UTF-8");
    System.out.println(content);
}
```

#### `copyToString`

```java
try (InputStream inputStream = getClass().getResourceAsStream("/example.txt")) {
    String result = IOUtils.copyToString(inputStream);
    System.out.println(result);
}
```

#### `copyToString`

```java
try (InputStream inputStream = getClass().getResourceAsStream("/example.txt")) {
    Charset charset = StandardCharsets.UTF_8;
    String result = IOUtils.copyToString(inputStream, charset);
    System.out.println(result);
}
```

#### `copyToString`

```java
try (Reader reader = new FileReader("example.txt")) {
    String result = IOUtils.copyToString(reader);
    System.out.println(result);
}
```

#### `copy`

```java
try (InputStream inputStream = new FileInputStream("source.txt");
     OutputStream outputStream = new FileOutputStream("destination.txt")) {
    int byteCount = IOUtils.copy(inputStream, outputStream);
    System.out.println("Copied " + byteCount + " bytes.");
}
```

#### `copy`

```java
try (Reader reader = new FileReader("input.txt");
     Writer writer = new FileWriter("output.txt")) {
    int charCount = IOUtils.copy(reader, writer);
    System.out.println("Copied " + charCount + " characters.");
}
```

#### `close`

```java
InputStream inputStream = null;
try {
    inputStream = new FileInputStream("example.txt");
    // perform operations with inputStream
} catch (IOException e) {
    // handle exception
} finally {
    IOUtils.close(inputStream);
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
import io.microsphere.io.IOUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `readLines` | The default buffer size for I/O |
| `readLines` | Reads all lines from the given `InputStream` and returns them as an array of strings, |
| `readLines` | Reads all lines from the given `InputStream` and returns them as an array of strings, |
| `toByteArray` | Copies the content of the given `InputStream` into a new byte array. |
| `copyToString` | Copies the contents of the given `InputStream` into a new `String` using the specified character encoding. |
| `copyToString` | Converts the content of the provided `InputStream` into a new `String` |
| `copyToString` | Converts the content of the provided `InputStream` into a new `String` |
| `copyToString` | Converts the content of the provided `Reader` into a new `String`. |
| `copy` | Copies all data from the given `InputStream` to the specified `OutputStream`. |
| `copy` | Copies all characters from the given `Reader` to the specified `Writer`. |
| `close` | Closes the specified `Closeable` object quietly, suppressing any `IOException`. |

### Method Details

#### `readLines`

```java
public static String[] readLines(InputStream in)
```

The default buffer size for I/O
/
public static final int DEFAULT_BUFFER_SIZE = parseInt(DEFAULT_BUFFER_SIZE_PROPERTY_VALUE);

/**
The property name used to configure the I/O buffer size(`"microsphere.io.buffer.size"`).



This property can be set in system properties or configuration files to customize
the default buffer size used by I/O operations within the MicroSphere framework.

### Example Usage
<pre>`// Set the custom buffer size property
System.setProperty(IOUtils.BUFFER_SIZE_PROPERTY_NAME, "4096");
`</pre>
/
public static final String BUFFER_SIZE_PROPERTY_NAME = MICROSPHERE_PROPERTY_NAME_PREFIX + "io.buffer.size";

/**
The size in bytes of an unbounded type.
/
public static final int UNBOUND_BYTES_SIZE = -1;

/**
The size in bytes of `boolean` type.
/
public static final int BOOLEAN_BYTES_SIZE = 1;

/**
The size in bytes of `byte` type.
/
public static final int BYTE_BYTES_SIZE = 1;

/**
The size in bytes of `short` type.
/
public static final int SHORT_BYTES_SIZE = 2;

/**
The size in bytes of `char` type.
/
public static final int CHAR_BYTES_SIZE = 2;

/**
The size in bytes of `int` type.
/
public static final int INTEGER_BYTES_SIZE = 4;

/**
The size in bytes of `float` type.
/
public static final int FLOAT_BYTES_SIZE = 4;

/**
The size in bytes of `long` type.
/
public static final int LONG_BYTES_SIZE = 8;

/**
The size in bytes of `double` type.
/
public static final int DOUBLE_BYTES_SIZE = 8;

/**
The buffer size for I/O
/

#### `readLines`

```java
public static String[] readLines(InputStream in, String encoding)
```

Reads all lines from the given `InputStream` and returns them as an array of strings,
using the specified character encoding for decoding.



This method reads the entire content of the input stream, converts it to a string using
the provided encoding, and then splits the string into lines based on the system line separator.
The input stream is left open after this operation.

### Example Usage
<pre>`InputStream inputStream = getClass().getResourceAsStream("/example.txt");
try {
    String[] lines = IOUtils.readLines(inputStream, "UTF-8");
    for (String line : lines) {
        System.out.println(line);
    `
} finally {
    IOUtils.closeQuietly(inputStream);
}
}</pre>

#### `readLines`

```java
public static String[] readLines(InputStream in, Charset charset)
```

Reads all lines from the given `InputStream` and returns them as an array of strings,
using the specified character set for decoding.



This method reads the entire content of the input stream, converts it to a string using
the provided charset, and then splits the string into lines based on the system line separator.
The input stream is left open after this operation.

### Example Usage
<pre>`InputStream inputStream = getClass().getResourceAsStream("/example.txt");
try {
    Charset charset = StandardCharsets.UTF_8;
    String[] lines = IOUtils.readLines(inputStream, charset);
    for (String line : lines) {
        System.out.println(line);
    `
} finally {
    IOUtils.closeQuietly(inputStream);
}
}</pre>

#### `toByteArray`

```java
public static byte[] toByteArray(InputStream in)
```

Copies the content of the given `InputStream` into a new byte array.



This method leaves the input stream open after copying is done.


### Example Usage
<pre>`InputStream inputStream = new FileInputStream("example.txt");
try {
    byte[] byteArray = IOUtils.toByteArray(inputStream);
` finally {
    IOUtils.closeQuietly(inputStream);
}
}</pre>

#### `copyToString`

```java
public static String copyToString(InputStream in, String encoding)
```

Copies the contents of the given `InputStream` into a new `String` using the specified character encoding.



If the provided encoding is blank (null, empty, or whitespace-only), the system's default file encoding
(`io.microsphere.util.SystemUtils#FILE_ENCODING`) is used.

### Example Usage
<pre>`try (InputStream inputStream = getClass().getResourceAsStream("/example.txt")) {
    String content = IOUtils.copyToString(inputStream, "UTF-8");
    System.out.println(content);
`
}</pre>

#### `copyToString`

```java
public static String copyToString(InputStream in)
```

Converts the content of the provided `InputStream` into a new `String`
using the default charset (`CharsetUtils#DEFAULT_CHARSET`).



This method internally uses `#copyToString(InputStream, Charset)` to perform the conversion.
It leaves the input stream open after the operation is complete.

### Example Usage
<pre>`try (InputStream inputStream = getClass().getResourceAsStream("/example.txt")) {
    String result = IOUtils.copyToString(inputStream);
    System.out.println(result);
`
}</pre>

#### `copyToString`

```java
public static String copyToString(InputStream in, Charset charset)
```

Converts the content of the provided `InputStream` into a new `String`
using the specified character set.



This method reads all available bytes from the input stream and decodes them into a string
using the given charset. If the input stream is empty or null, this method returns null.

### Example Usage
<pre>`try (InputStream inputStream = getClass().getResourceAsStream("/example.txt")) {
    Charset charset = StandardCharsets.UTF_8;
    String result = IOUtils.copyToString(inputStream, charset);
    System.out.println(result);
`
}</pre>

#### `copyToString`

```java
public static String copyToString(Reader reader)
```

Converts the content of the provided `Reader` into a new `String`.



This method reads all available characters from the reader and appends them to a
`StringBuilderWriter`, which is then converted to a String. If the reader is empty or null,
this method returns `null`.

### Example Usage
<pre>`try (Reader reader = new FileReader("example.txt")) {
    String result = IOUtils.copyToString(reader);
    System.out.println(result);
`
}</pre>

#### `copy`

```java
public static int copy(InputStream in, OutputStream out)
```

Copies all data from the given `InputStream` to the specified `OutputStream`.



This method uses a buffer of size `#BUFFER_SIZE` for efficient copying.
Both streams remain open after this operation. The total number of bytes copied is returned.




If either stream is `null`, an `IllegalArgumentException` will be thrown.

### Example Usage
<pre>`try (InputStream inputStream = new FileInputStream("source.txt");
     OutputStream outputStream = new FileOutputStream("destination.txt")) {
    int byteCount = IOUtils.copy(inputStream, outputStream);
    System.out.println("Copied " + byteCount + " bytes.");
`
}</pre>

#### `copy`

```java
public static int copy(Reader reader, Writer writer)
```

Copies all characters from the given `Reader` to the specified `Writer`.



This method uses a buffer of size `#BUFFER_SIZE` for efficient copying.
Both the reader and writer remain open after this operation. The total number of characters copied is returned.




If either the reader or writer is `null`, an `IllegalArgumentException` will be thrown.

### Example Usage
<pre>`try (Reader reader = new FileReader("input.txt");
     Writer writer = new FileWriter("output.txt")) {
    int charCount = IOUtils.copy(reader, writer);
    System.out.println("Copied " + charCount + " characters.");
`
}</pre>

#### `close`

```java
public static void close(Closeable closeable)
```

Closes the specified `Closeable` object quietly, suppressing any `IOException`.



If the provided `closeable` is `null`, this method does nothing.
Any I/O errors that occur during closing are logged at the TRACE level.

### Example Usage
<pre>`InputStream inputStream = null;
try {
    inputStream = new FileInputStream("example.txt");
    // perform operations with inputStream
` catch (IOException e) {
    // handle exception
} finally {
    IOUtils.close(inputStream);
}
}</pre>

## See Also

- `Files`
- `Paths`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
