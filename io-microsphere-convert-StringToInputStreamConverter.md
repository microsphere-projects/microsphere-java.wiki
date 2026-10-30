# StringToInputStreamConverter

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.convert` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/convert/StringToInputStreamConverter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/convert/StringToInputStreamConverter.java)

## Overview

The class to convert `String` to `InputStream`

### Declaration

```java
public class StringToInputStreamConverter extends AbstractConverter<String, InputStream> implements StringConverter<InputStream>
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
import io.microsphere.convert.StringToInputStreamConverter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getCharset` | Singleton instance of `StringToInputStreamConverter`. |

### Method Details

#### `getCharset`

```java
public Charset getCharset()
```

Singleton instance of `StringToInputStreamConverter`.
/
public static final StringToInputStreamConverter INSTANCE = new StringToInputStreamConverter();

private final Charset charset;

public StringToInputStreamConverter() {
this(DEFAULT_CHARSET);
}

public StringToInputStreamConverter(@Nonnull String encoding) {
this(forName(encoding));
}

public StringToInputStreamConverter(@Nonnull Charset charset) {
this.charset = charset;
}

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
