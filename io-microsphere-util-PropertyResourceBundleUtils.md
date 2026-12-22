# PropertyResourceBundleUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/PropertyResourceBundleUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/PropertyResourceBundleUtils.java)

## Overview

`PropertyResourceBundle` Utility class

### Declaration

```java
public abstract class PropertyResourceBundleUtils implements Utils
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

#### `getBundle`

```java
// Setting the default encoding to UTF-8 programmatically
System.setProperty(PropertyResourceBundleUtils.DEFAULT_ENCODING_PROPERTY_NAME, "UTF-8");

// Then using it when loading a bundle
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages");
```

```java
// Programmatically setting the default encoding to UTF-8
System.setProperty(PropertyResourceBundleUtils.DEFAULT_ENCODING_PROPERTY_NAME, "UTF-8");

// Getting the default encoding
String encoding = PropertyResourceBundleUtils.DEFAULT_ENCODING;
```

```java
getBundle(baseName, PropertyResourceBundleUtils.DEFAULT_ENCODING);
```

```java
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages");
```

#### `getBundle`

```java
// Load a ResourceBundle with a specific encoding (e.g., UTF-8)
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages", "UTF-8");
```

#### `getBundle`

```java
// Load a ResourceBundle for a specific locale and encoding
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages", Locale.FRENCH, "UTF-8");
```

#### `getBundle`

```java
// Load a ResourceBundle with a specific locale, class loader, and encoding
ClassLoader loader = MyClass.class.getClassLoader();
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages", Locale.GERMAN, loader, "UTF-8");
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
import io.microsphere.util.PropertyResourceBundleUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getBundle` | The system property name for specifying the default encoding used by `PropertyResourceBundle`. |
| `getBundle` | Retrieves a resource bundle using the specified base name and character encoding. |
| `getBundle` | Retrieves a resource bundle using the specified base name, locale, and character encoding. |
| `getBundle` | Retrieves a resource bundle using the specified base name, locale, class loader, and character encoding. |

### Method Details

#### `getBundle`

```java
public static ResourceBundle getBundle(@Nonnull String baseName)
```

The system property name for specifying the default encoding used by `PropertyResourceBundle`.



This property is typically used to set the character encoding for reading properties files.
If not explicitly set, the value of this property defaults to the platform's file encoding (`SystemUtils#FILE_ENCODING`).


### Example Usage
<pre>`// Setting the default encoding to UTF-8 programmatically
System.setProperty(PropertyResourceBundleUtils.DEFAULT_ENCODING_PROPERTY_NAME, "UTF-8");

// Then using it when loading a bundle
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages");
`</pre>

#### `getBundle`

```java
public static ResourceBundle getBundle(@Nonnull String baseName, @Nonnull String encoding)
```

Retrieves a resource bundle using the specified base name and character encoding.



This method loads the resource bundle with the given base name and uses the specified
encoding for reading the properties file. It uses the default locale (`Locale#getDefault()`)
and the thread context class loader to locate and load the bundle.

### Example Usage
<pre>`// Load a ResourceBundle with a specific encoding (e.g., UTF-8)
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages", "UTF-8");
`</pre>

#### `getBundle`

```java
public static ResourceBundle getBundle(@Nonnull String baseName, @Nonnull Locale locale, @Nonnull String encoding)
```

Retrieves a resource bundle using the specified base name, locale, and character encoding.



This method loads the resource bundle with the given base name and locale,
using the specified encoding for reading the properties file. It uses the thread context class loader
to locate and load the bundle.

### Example Usage
<pre>`// Load a ResourceBundle for a specific locale and encoding
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages", Locale.FRENCH, "UTF-8");
`</pre>

#### `getBundle`

```java
public static ResourceBundle getBundle(@Nonnull String baseName, @Nonnull Locale locale, @Nonnull ClassLoader classLoader, @Nonnull String encoding)
```

Retrieves a resource bundle using the specified base name, locale, class loader, and character encoding.



This method loads the resource bundle with the given base name and locale,
using the specified class loader and character encoding for reading the properties file.

### Example Usage
<pre>`// Load a ResourceBundle with a specific locale, class loader, and encoding
ClassLoader loader = MyClass.class.getClassLoader();
ResourceBundle bundle = PropertyResourceBundleUtils.getBundle("my.resources.Messages", Locale.GERMAN, loader, "UTF-8");
`</pre>

## See Also

- `PropertyResourceBundle`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
