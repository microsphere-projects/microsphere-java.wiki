# Deprecation

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.lang` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/lang/Deprecation.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/lang/Deprecation.java)

## Overview

A serializable class that provides detailed information about deprecation.



This class is used to indicate that a specific API or component is deprecated, and optionally provides details such as:

    - The version since when it became deprecated
    - A suggested replacement (if available)
    - The reason for deprecation
    - A link to further documentation or migration guide
    - The deprecation level, e.g., whether it's marked for removal



### Example Usage
<pre>`// Create a simple deprecation notice with the version string
Deprecation deprecation = Deprecation.of("1.2.0");

// Create a deprecation notice with replacement and reason
Deprecation deprecation = Deprecation.of("1.5.0", "NewClass", "Use NewClass instead for better performance");

// Create a full deprecation notice with all fields
Deprecation deprecation = Deprecation.of("2.0.0", "NewApi", "OldApi is inefficient", "https://example.com/docs/migration", Deprecation.Level.REMOVAL);

// Using the Builder API for more flexibility
Deprecation deprecation = Deprecation.builder()
    .since("2.1.0")
    .replacement("ImprovedUtil")
    .reason("LegacyUtil has known issues and will be removed in future versions.")
    .link("https://docs.example.com/legacyutil-removal")
    .level(Deprecation.Level.REMOVAL)
    .build();
`</pre>

### Declaration

```java
public final class Deprecation implements Serializable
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

```java
// Create a simple deprecation notice with the version string
Deprecation deprecation = Deprecation.of("1.2.0");

// Create a deprecation notice with replacement and reason
Deprecation deprecation = Deprecation.of("1.5.0", "NewClass", "Use NewClass instead for better performance");

// Create a full deprecation notice with all fields
Deprecation deprecation = Deprecation.of("2.0.0", "NewApi", "OldApi is inefficient", "https://example.com/docs/migration", Deprecation.Level.REMOVAL);

// Using the Builder API for more flexibility
Deprecation deprecation = Deprecation.builder()
    .since("2.1.0")
    .replacement("ImprovedUtil")
    .reason("LegacyUtil has known issues and will be removed in future versions.")
    .link("https://docs.example.com/legacyutil-removal")
    .level(Deprecation.Level.REMOVAL)
    .build();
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
import io.microsphere.lang.Deprecation;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getSince` |  |
| `getReplacement` |  |
| `getReason` |  |
| `getLink` |  |
| `getLevel` |  |
| `build` | Deprecation Level |
| `builder` | Create a new instance of `Deprecation.Builder` |
| `of` |  |
| `of` |  |
| `of` |  |
| `of` |  |
| `of` |  |

### Method Details

#### `build`

```java
public Deprecation build()
```

Deprecation Level
/
public enum Level {

/**
Default
/
DEFAULT,

/**
Removal
/
REMOVAL,
}

/**
The Builder class for `Deprecation`
/
public static class Builder {

#### `builder`

```java
public static Deprecation.Builder builder()
```

Create a new instance of `Deprecation.Builder`

## See Also

- `Serializable`
- `Version`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
