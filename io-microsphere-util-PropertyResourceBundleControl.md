# PropertyResourceBundleControl

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/PropertyResourceBundleControl.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/PropertyResourceBundleControl.java)

## Overview

A `ResourceBundle.Control` implementation for loading property-based resource bundles with customizable
character encoding.



`PropertyResourceBundleControl` allows specifying the character encoding used when reading properties files,
ensuring correct interpretation of non-ASCII characters. By default, it uses the platform's default encoding unless
explicitly configured otherwise.

### Example Usage
<pre>
// Create a control with UTF-8 encoding
ResourceBundle.Control utf8Control = new PropertyResourceBundleControl("UTF-8");

// Load a resource bundle using the custom control
ResourceBundle bundle = ResourceBundle.getBundle("my.resources.Messages", Locale.US, utf8Control);
</pre>



This class is thread-safe and can be reused across multiple calls to `ResourceBundle#getBundle(String,
ResourceBundle.Control)`.

### Declaration

```java
public class PropertyResourceBundleControl extends ResourceBundle.Control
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

```java
// Create a control with UTF-8 encoding
ResourceBundle.Control utf8Control = new PropertyResourceBundleControl("UTF-8");

// Load a resource bundle using the custom control
ResourceBundle bundle = ResourceBundle.getBundle("my.resources.Messages", Locale.US, utf8Control);
```

### Method Examples

#### `getFormats`

```java
PropertyResourceBundleControl control = new PropertyResourceBundleControl();
  String encoding = control.getEncoding();
  System.out.println("Default encoding: " + encoding);
```

```java
PropertyResourceBundleControl control = PropertyResourceBundleControl.DEFAULT_CONTROL;
  List<String> formats = control.getFormats("my.resources.Messages");
  System.out.println("Supported formats: " + formats);
```

#### `newBundle`

```java
PropertyResourceBundleControl control = PropertyResourceBundleControl.DEFAULT_CONTROL;
  ResourceBundle bundle = control.newBundle(
      "my.resources.Messages", Locale.US, "java.properties",
      Thread.currentThread().getContextClassLoader(), false
  );
  System.out.println(bundle.getString("greeting"));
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
import io.microsphere.util.PropertyResourceBundleControl;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getFormats` | The suffix of the properties file |
| `newBundle` | Creates a new `ResourceBundle` instance for the given parameters, reading the properties |
| `getEncoding` | Sets the encoding of properties file. |
| `newControl` | Creates a new instance of `PropertyResourceBundleControl` if absent. |

### Method Details

#### `getFormats`

```java
public final List<String> getFormats(@Nonnull String baseName)
```

The suffix of the properties file
/
public static final String SUFFIX = "properties";

private static final ConcurrentMap encodingControlMap = new ConcurrentHashMap();

/**
The singleton instance of `PropertyResourceBundleControl` as default
/
public static final PropertyResourceBundleControl DEFAULT_CONTROL;

static {
DEFAULT_CONTROL = new PropertyResourceBundleControl();
// Add a Control as default
encodingControlMap.put(DEFAULT_CONTROL.getEncoding(), DEFAULT_CONTROL);
// Add "UTF-8" Control
newControl("UTF-8");
}

private final String encoding;

/**
Constructs a `PropertyResourceBundleControl` with the default encoding.

### Example Usage
<pre>`PropertyResourceBundleControl control = new PropertyResourceBundleControl();
  String encoding = control.getEncoding();
  System.out.println("Default encoding: " + encoding);
`</pre>

#### `newBundle`

```java
public ResourceBundle newBundle(@Nonnull String baseName, @Nonnull Locale locale, @Nonnull String format, @Nonnull final ClassLoader classLoader, final boolean reload)
```

Creates a new `ResourceBundle` instance for the given parameters, reading the properties
file with the configured character encoding.

### Example Usage
<pre>`PropertyResourceBundleControl control = PropertyResourceBundleControl.DEFAULT_CONTROL;
  ResourceBundle bundle = control.newBundle(
      "my.resources.Messages", Locale.US, "java.properties",
      Thread.currentThread().getContextClassLoader(), false
  );
  System.out.println(bundle.getString("greeting"));
`</pre>

#### `newControl`

```java
public static ResourceBundle.Control newControl(@Nonnull final String encoding)
```

Creates a new instance of `PropertyResourceBundleControl` if absent.

## See Also

- `PropertyResourceBundle`
- `ResourceBundle.Control`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
