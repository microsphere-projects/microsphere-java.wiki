# ThrowableUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ThrowableUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ThrowableUtils.java)

## Overview

The uitlities class for `Throwable`

### Declaration

```java
public abstract class ThrowableUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.1.10-SNAPSHOT`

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

#### `getRootCause`

```java
Exception root = new IllegalArgumentException("root");
  Exception wrapped = new RuntimeException("wrapped", root);
  Throwable result = ThrowableUtils.getRootCause(wrapped);
  System.out.println(result.getMessage()); // "root"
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
import io.microsphere.util.ThrowableUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRootCause` | Retrieves the root cause of the given `Throwable` by traversing the cause chain |

### Method Details

#### `getRootCause`

```java
public static Throwable getRootCause(Throwable throwable)
```

Retrieves the root cause of the given `Throwable` by traversing the cause chain
until a throwable with no cause is found.

### Example Usage
<pre>`Exception root = new IllegalArgumentException("root");
  Exception wrapped = new RuntimeException("wrapped", root);
  Throwable result = ThrowableUtils.getRootCause(wrapped);
  System.out.println(result.getMessage()); // "root"
`</pre>

*Since: 1.0.0*

## See Also

- `Throwable`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
