# CharSequenceUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/CharSequenceUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/CharSequenceUtils.java)

## Overview

The utilities class for `CharSequence`

### Declaration

```java
public abstract class CharSequenceUtils implements Utils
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
import io.microsphere.util.CharSequenceUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `length` | Returns the length of the provided `CharSequence`. |
| `isEmpty` | Checks if the provided `CharSequence` is empty. |
| `isNotEmpty` | Checks if the provided `CharSequence` is not empty. |
| `containsWhitespace` | Checks whether the given `CharSequence` contains any whitespace characters. |
| `trimAllWhitespace` | Trims all whitespace characters from the given `CharSequence`. |

### Method Details

#### `length`

```java
public static int length(@Nullable CharSequence value)
```

Returns the length of the provided `CharSequence`.



If the provided value is `null`, this method returns `0`.
Otherwise, it returns the result of calling the `CharSequence#length()` method.


### Example Usage

    - `length(null)` returns `0`
    - `length("")` returns `0`
    - `length("hello")`} returns `5`

#### `isEmpty`

```java
public static boolean isEmpty(@Nullable CharSequence value)
```

Checks if the provided `CharSequence` is empty.



A `CharSequence` is considered empty if its length is `0`.
This method returns `true` if the provided value is `null`
or has a length of `0`.


### Example Usage

    - `isEmpty(null)` returns `true`
    - `isEmpty("")` returns `true`
    - `isEmpty("hello")`} returns `false`

#### `isNotEmpty`

```java
public static boolean isNotEmpty(@Nullable CharSequence value)
```

Checks if the provided `CharSequence` is not empty.



A `CharSequence` is considered not empty if its length is greater than `0`.
This method returns `true` if the provided value is not `null` and has a length greater than `0`.


### Example Usage

    - `isNotEmpty(null)` returns `false`
    - `isNotEmpty("")` returns `false`
    - `isNotEmpty("hello")`} returns `true`

#### `containsWhitespace`

```java
public static boolean containsWhitespace(@Nullable CharSequence str)
```

Checks whether the given `CharSequence` contains any whitespace characters.




A whitespace character is defined as any character that returns `true` when passed to
`Character#isWhitespace(char)`.


### Example Usage

    - `containsWhitespace(null)` returns `false`
    - `containsWhitespace("")` returns `false`
    - `containsWhitespace("hello world")` returns `true`
    - `containsWhitespace("hello\tworld")` returns `true`
    - `containsWhitespace("helloworld")` returns `false`

#### `trimAllWhitespace`

```java
public static CharSequence trimAllWhitespace(@Nullable CharSequence str)
```

Trims all whitespace characters from the given `CharSequence`.




This method removes all whitespace characters (as defined by `Character#isWhitespace(char)`)
from the beginning, end, and middle of the input sequence. If the input is `null` or empty,
it will be returned as-is.


### Example Usage

    - `trimAllWhitespace(null)` returns `null`
    - `trimAllWhitespace("")` returns `""`
    - `trimAllWhitespace("  hello  world  ")` returns `"helloworld"`
    - `trimAllWhitespace("  \t\n  h e l l o  \r\n\f")` returns `"hello"`

## See Also

- `CharSequence`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
