# FormatUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.text` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/text/FormatUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/text/FormatUtils.java)

## Overview

The utility class of text format

### Declaration

```java
public abstract class FormatUtils implements Utils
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

#### `format`

```java
format("Hello, {}", "World") => "Hello, World"
format("{} + {} = 4", 2, 2) => "2 + 2 = 4"
format("No replacement here", "extra") => "No replacement here"
```

#### `formatWithPlaceholder`

```java
formatWithPlaceholder("Hello, [placeholder]", "[placeholder]", "World") => "Hello, World"
formatWithPlaceholder("[placeholder] + [placeholder] = 4", "[placeholder]", 2, 2) => "2 + 2 = 4"
formatWithPlaceholder("No replacement here", "[placeholder]", "extra") => "No replacement here"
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
import io.microsphere.text.FormatUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `format` | Formats the given `pattern` by replacing all occurrences of the default placeholder |
| `formatWithPlaceholder` | Formats the given `pattern` by replacing all occurrences of the specified placeholder |

### Method Details

#### `format`

```java
public static String format(@Nullable String pattern, Object... args)
```

Formats the given `pattern` by replacing all occurrences of the default placeholder
(`#DEFAULT_PLACEHOLDER`) with corresponding values from the provided arguments.




If there are more placeholders in the pattern than arguments provided, extra placeholders will remain unchanged.


### Example Usage
<pre>`format("Hello, {`", "World") => "Hello, World"
format("{} + {} = 4", 2, 2) => "2 + 2 = 4"
format("No replacement here", "extra") => "No replacement here"
}</pre>

#### `formatWithPlaceholder`

```java
public static String formatWithPlaceholder(@Nullable String pattern, @Nonnull String placeholder, Object... args)
```

Formats the given `pattern` by replacing all occurrences of the specified placeholder
with corresponding values from the provided arguments.




If there are more placeholders in the pattern than arguments provided, extra placeholders will remain unchanged.


### Example Usage
<pre>`formatWithPlaceholder("Hello, [placeholder]", "[placeholder]", "World") => "Hello, World"
formatWithPlaceholder("[placeholder] + [placeholder] = 4", "[placeholder]", 2, 2) => "2 + 2 = 4"
formatWithPlaceholder("No replacement here", "[placeholder]", "extra") => "No replacement here"
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
