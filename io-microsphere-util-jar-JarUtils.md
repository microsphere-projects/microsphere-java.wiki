# JarUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util.jar` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/jar/JarUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/jar/JarUtils.java)

## Overview

Jar Utility class

### Declaration

```java
public abstract class JarUtils implements Utils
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

#### `toJarFile`

```java
URL jarURL = new URL("jar:file:/path/to/file.jar!/entry");
JarFile jarFile = JarUtils.toJarFile(jarURL);
```

#### `resolveRelativePath`

```java
URL jarURL = new URL("jar:file:/path/to/file.jar!/com/example/resource.txt");
String relativePath = JarUtils.resolveRelativePath(jarURL);
System.out.println(relativePath);  // Output: com/example/resource.txt
```

#### `resolveJarAbsolutePath`

```java
URL jarURL = new URL("jar:file:/path/to/file.jar!/com/example/resource.txt");
String absolutePath = JarUtils.resolveJarAbsolutePath(jarURL);
System.out.println(absolutePath);  // Output: /path/to/file.jar
```

#### `filter`

```java
JarFile jarFile = new JarFile("example.jar");
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
List<JarEntry> filteredEntries = JarUtils.filter(jarFile, classFileFilter);
```

#### `findJarEntry`

```java
List<JarEntry> entries = // ... obtain jar entries
  JarEntryFilter filter = entry -> entry.getName().endsWith(".xml");
  List<JarEntry> filtered = JarUtils.doFilter(entries, filter);
```

```java
URL jarURL = new URL("jar:file:/path/to/file.jar!/com/example/resource.txt");
JarEntry jarEntry = JarUtils.findJarEntry(jarURL);
System.out.println(jarEntry.getName());  // Output: com/example/resource.txt
```

#### `extract`

```java
File jarFile = new File("example.jar");
File outputDir = new File("/path/to/output");
JarUtils.extract(jarFile, outputDir);
```

#### `extract`

```java
File jarFile = new File("example.jar");
File outputDir = new File("/path/to/output");

// Extract all entries
JarUtils.extract(jarFile, outputDir, null);

// Extract only .class files
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
JarUtils.extract(jarFile, outputDir, classFileFilter);
```

#### `extract`

```java
JarFile jarFile = new JarFile("example.jar");
File outputDir = new File("/path/to/output");

// Extract all entries
JarUtils.extract(jarFile, outputDir, null);

// Extract only .class files
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
JarUtils.extract(jarFile, outputDir, classFileFilter);
```

#### `extract`

```java
URL jarURL = new URL("jar:file:/path/to/file.jar!/com/example/");
File outputDir = new File("/path/to/output");

// Extract all entries under 'com/example/'
JarUtils.extract(jarURL, outputDir, null);

// Extract only .class files under 'com/example/'
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
JarUtils.extract(jarURL, outputDir, classFileFilter);
```

#### `isDirectoryEntry`

```java
URL jarURL = new URL("jar:file:/path/to/file.jar!/");
boolean isDirectory = JarUtils.isDirectoryEntry(jarURL);
System.out.println(isDirectory);  // Output: true

URL fileURL = new URL("jar:file:/path/to/file.jar!/com/example/");
isDirectory = JarUtils.isDirectoryEntry(fileURL);
System.out.println(isDirectory);  // Output: true

URL resourceURL = new URL("jar:file:/path/to/file.jar!/com/example/resource.txt");
isDirectory = JarUtils.isDirectoryEntry(resourceURL);
System.out.println(isDirectory);  // Output: false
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
import io.microsphere.util.jar.JarUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `toJarFile` | The resource path of Manifest file in JAR archive. |
| `resolveRelativePath` | Assert `jarURL` argument is valid , only supported protocols : `ProtocolConstants#JAR_PROTOCOL jar` and |
| `resolveJarAbsolutePath` | Resolves the absolute path of the JAR file from the provided URL. |
| `filter` | Filters the entries of a JAR file based on the provided `JarEntryFilter`. |
| `findJarEntry` | Filters the given iterable of `JarEntry` instances using the specified `JarEntryFilter`. |
| `extract` | Extracts the contents of the specified JAR file to the given target directory. |
| `extract` | Extracts the contents of the specified JAR file to the given target directory, optionally filtering entries. |
| `extract` | Extracts entries from a JAR file to the specified target directory, optionally filtering which entries to extract. |
| `extract` | Extracts entries from a JAR resource pointed by the given URL to the specified target directory, |
| `isDirectoryEntry` | Determines whether the specified URL points to a directory entry within a JAR file. |

### Method Details

#### `toJarFile`

```java
public static JarFile toJarFile(@Nonnull URL jarURL)
```

The resource path of Manifest file in JAR archive.
Typically located under `META-INF/MANIFEST.MF` in standard Java archives.
/
public static final String MANIFEST_RESOURCE_PATH = "META-INF/MANIFEST.MF";

/**
Creates a `JarFile` from the specified `URL`.




This method resolves the absolute path of the JAR file from the provided URL and constructs
a new `JarFile` instance. If the URL does not point to a valid JAR or file resource,
this method returns `null`.


### Example Usage
<pre>`URL jarURL = new URL("jar:file:/path/to/file.jar!/entry");
JarFile jarFile = JarUtils.toJarFile(jarURL);
`</pre>

#### `resolveRelativePath`

```java
public static String resolveRelativePath(@Nonnull URL jarURL)
```

Assert `jarURL` argument is valid , only supported protocols : `ProtocolConstants#JAR_PROTOCOL jar` and
`ProtocolConstants#FILE_PROTOCOL file`

#### `resolveJarAbsolutePath`

```java
public static String resolveJarAbsolutePath(@Nonnull URL jarURL)
```

Resolves the absolute path of the JAR file from the provided URL.




This method ensures that the URL protocol is either "jar" or "file", and then resolves
the absolute path to the corresponding JAR archive on the file system. If the URL does not
point to a valid JAR or file resource, this method returns `null`.


### Example Usage
<pre>`URL jarURL = new URL("jar:file:/path/to/file.jar!/com/example/resource.txt");
String absolutePath = JarUtils.resolveJarAbsolutePath(jarURL);
System.out.println(absolutePath);  // Output: /path/to/file.jar
`</pre>

#### `filter`

```java
public static List<JarEntry> filter(@Nullable JarFile jarFile, @Nullable JarEntryFilter jarEntryFilter)
```

Filters the entries of a JAR file based on the provided `JarEntryFilter`.



This method iterates through all entries in the given JAR file and applies the filter to selectively include
or exclude entries. If the provided `JarFile` is null or empty, an empty list is returned.

### Example Usage
<pre>`JarFile jarFile = new JarFile("example.jar");
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
List filteredEntries = JarUtils.filter(jarFile, classFileFilter);
`</pre>

#### `findJarEntry`

```java
public static JarEntry findJarEntry(@Nonnull URL jarURL)
```

Filters the given iterable of `JarEntry` instances using the specified `JarEntryFilter`.

### Example Usage
<pre>`List entries = // ... obtain jar entries
  JarEntryFilter filter = entry -> entry.getName().endsWith(".xml");
  List filtered = JarUtils.doFilter(entries, filter);
`</pre>

#### `extract`

```java
public static void extract(@Nonnull File jarSourceFile, @Nonnull File targetDirectory)
```

Extracts the contents of the specified JAR file to the given target directory.




This method extracts all entries from the provided JAR file into the target directory,
preserving the original directory structure. If the JAR file contains nested directories,
they will be recreated under the target directory.


### Example Usage
<pre>`File jarFile = new File("example.jar");
File outputDir = new File("/path/to/output");
JarUtils.extract(jarFile, outputDir);
`</pre>

#### `extract`

```java
public static void extract(@Nonnull File jarSourceFile, @Nonnull File targetDirectory, @Nullable JarEntryFilter jarEntryFilter)
```

Extracts the contents of the specified JAR file to the given target directory, optionally filtering entries.




This method extracts entries from the provided JAR file into the target directory. If a filter is provided,
only entries accepted by the filter will be extracted. The original directory structure of the JAR is preserved
under the target directory.


### Example Usage
<pre>`File jarFile = new File("example.jar");
File outputDir = new File("/path/to/output");

// Extract all entries
JarUtils.extract(jarFile, outputDir, null);

// Extract only .class files
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
JarUtils.extract(jarFile, outputDir, classFileFilter);
`</pre>

#### `extract`

```java
public static void extract(@Nullable JarFile jarFile, @Nonnull File targetDirectory, @Nullable JarEntryFilter jarEntryFilter)
```

Extracts entries from a JAR file to the specified target directory, optionally filtering which entries to extract.



This method filters the entries in the JAR file using the provided `JarEntryFilter`, and extracts only those
entries that are accepted by the filter. If no filter is provided (i.e., `null`), all entries will be extracted.
The directory structure within the JAR is preserved under the target directory.

### Example Usage
<pre>`JarFile jarFile = new JarFile("example.jar");
File outputDir = new File("/path/to/output");

// Extract all entries
JarUtils.extract(jarFile, outputDir, null);

// Extract only .class files
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
JarUtils.extract(jarFile, outputDir, classFileFilter);
`</pre>

#### `extract`

```java
public static void extract(@Nonnull URL jarResourceURL, @Nonnull File targetDirectory, @Nullable JarEntryFilter jarEntryFilter)
```

Extracts entries from a JAR resource pointed by the given URL to the specified target directory,
optionally filtering which entries to extract.




This method resolves the JAR file and relative path from the provided URL, filters the entries
using the given `JarEntryFilter`, and extracts them to the target directory while preserving
the original directory structure. If no filter is provided (i.e., `null`), all entries under
the resolved path will be extracted.


### Example Usage
<pre>`URL jarURL = new URL("jar:file:/path/to/file.jar!/com/example/");
File outputDir = new File("/path/to/output");

// Extract all entries under 'com/example/'
JarUtils.extract(jarURL, outputDir, null);

// Extract only .class files under 'com/example/'
JarEntryFilter classFileFilter = entry -> entry.getName().endsWith(".class");
JarUtils.extract(jarURL, outputDir, classFileFilter);
`</pre>

#### `isDirectoryEntry`

```java
public static boolean isDirectoryEntry(@Nonnull URL url)
```

Determines whether the specified URL points to a directory entry within a JAR file.




This method checks if the given URL represents a directory entry in a JAR archive.
It supports only the "jar" protocol. For URLs with the "jar" protocol, it resolves
the JAR file and verifies if the relative path corresponds to a directory entry.
If the relative path is empty, it is treated as the root directory of the JAR.


### Example Usage
<pre>`URL jarURL = new URL("jar:file:/path/to/file.jar!/");
boolean isDirectory = JarUtils.isDirectoryEntry(jarURL);
System.out.println(isDirectory);  // Output: true

URL fileURL = new URL("jar:file:/path/to/file.jar!/com/example/");
isDirectory = JarUtils.isDirectoryEntry(fileURL);
System.out.println(isDirectory);  // Output: true

URL resourceURL = new URL("jar:file:/path/to/file.jar!/com/example/resource.txt");
isDirectory = JarUtils.isDirectoryEntry(resourceURL);
System.out.println(isDirectory);  // Output: false
`</pre>

## See Also

- `JarEntry`
- `JarFile`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
