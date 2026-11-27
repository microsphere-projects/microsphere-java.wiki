# SimpleJarEntryScanner

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.scanner` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/scanner/SimpleJarEntryScanner.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/scanner/SimpleJarEntryScanner.java)

## Overview

A simple scanner for `JarEntry` that provides methods to scan and filter entries within a JAR file.



This class allows recursive or non-recursive scanning of JAR entries, optionally applying a filter to match specific
entries. It returns an immutable set of matching jar entries.


### Example Usage
<pre>`// Example 1: Scan all entries recursively from a JAR URL
SimpleJarEntryScanner scanner = new SimpleJarEntryScanner();
URL jarUrl = new URL("jar:file:/path/to/your.jar!/");
Set entries = scanner.scan(jarUrl, true);
`</pre>

<pre>`// Example 2: Scan with a filter to find only .class files
JarEntryFilter filter = entry -> entry.getName().endsWith(".class");
Set classEntries = scanner.scan(jarUrl, true, filter);
`</pre>

<pre>`// Example 3: Scan a specific directory inside a JarFile non-recursively
JarFile jarFile = new JarFile("/path/to/your.jar");
Set entries = scanner.scan(jarFile, false);
`</pre>

### Declaration

```java
public class SimpleJarEntryScanner
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.22-SNAPSHOT`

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

### Example 1

```java
// Example 1: Scan all entries recursively from a JAR URL
SimpleJarEntryScanner scanner = new SimpleJarEntryScanner();
URL jarUrl = new URL("jar:file:/path/to/your.jar!/");
Set<JarEntry> entries = scanner.scan(jarUrl, true);
```

### Example 2

```java
// Example 2: Scan with a filter to find only .class files
JarEntryFilter filter = entry -> entry.getName().endsWith(".class");
Set<JarEntry> classEntries = scanner.scan(jarUrl, true, filter);
```

### Example 3

```java
// Example 3: Scan a specific directory inside a JarFile non-recursively
JarFile jarFile = new JarFile("/path/to/your.jar");
Set<JarEntry> entries = scanner.scan(jarFile, false);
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
import io.microsphere.io.scanner.SimpleJarEntryScanner;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `scan` | Singleton |
| `scan` |  |
| `scan` |  |
| `scan` |  |

### Method Details

#### `scan`

```java
public Set<JarEntry> scan(@Nonnull URL jarURL, final boolean recursive)
```

Singleton
/
public static final SimpleJarEntryScanner INSTANCE = new SimpleJarEntryScanner();

public SimpleJarEntryScanner() {
}

/**

## See Also

- `JarEntry`
- `JarFile`
- `JarEntryFilter`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
