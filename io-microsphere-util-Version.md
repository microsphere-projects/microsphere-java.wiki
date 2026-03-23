# Version

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/Version.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/Version.java)

## Overview

Represents a version number composed of major, minor, and patch components.



This class provides methods to compare versions using standard comparison operators such as greater than,
less than, and equal to. It also supports parsing version strings in the format "major.minor.patch".
The supported version patterns :

    - major
    - major.minor
    - major.minor.patch
    - major.minor.patch-preRelease


See Semantic Versioning for more details.

### Example Usage
<pre>`Version v1 = new Version(1, 2, 3);
Version v2 = Version.of("1.2.3");

// Comparison
boolean isEqual = v1.equals(v2); // true
boolean isGreaterThan = v1.isGreaterThan(Version.of("1.2.2")); // true
boolean isLessThan = v1.lt(Version.of("1.3.0")); // true

// Parsing from string
Version v3 = Version.of("2.0.0");

// Getting version from a class's manifest
Version versionFromManifest = Version.getVersion(MyClass.class);
`</pre>

### Declaration

```java
public class Version implements Comparable<Version>, Serializable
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

```java
Version v1 = new Version(1, 2, 3);
Version v2 = Version.of("1.2.3");

// Comparison
boolean isEqual = v1.equals(v2); // true
boolean isGreaterThan = v1.isGreaterThan(Version.of("1.2.2")); // true
boolean isLessThan = v1.lt(Version.of("1.3.0")); // true

// Parsing from string
Version v3 = Version.of("2.0.0");

// Getting version from a class's manifest
Version versionFromManifest = Version.getVersion(MyClass.class);
```

### Method Examples

#### `getMajor`

```java
Version v = new Version(1); // 1.0.0
```

```java
Version v = new Version(1, 2); // 1.2.0
```

```java
Version v = new Version(1, 2, 3); // 1.2.3
```

```java
Version v = new Version(1, 2, 3, "SNAPSHOT"); // 1.2.3-SNAPSHOT
```

#### `compareTo`

```java
Version v1 = Version.of("1.2.3");
  Version v2 = Version.of("1.3.0");
  int result = v1.compareTo(v2); // negative (v1 < v2)
```

#### `of`

```java
Version v = Version.of(2); // 2.0.0
```

#### `of`

```java
Version v = Version.of(1, 2); // 1.2.0
```

#### `of`

```java
Version v = Version.of(1, 2, 3); // 1.2.3
```

#### `of`

```java
Version v = Version.of(1, 0, 0, "beta"); // 1.0.0-beta
```

#### `of`

```java
Version v1 = Version.of("1.2.3");          // 1.2.3
  Version v2 = Version.of("2.0.0-SNAPSHOT"); // 2.0.0-SNAPSHOT
```

#### `ofVersion`

```java
Version v = Version.ofVersion(2); // 2.0.0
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
import io.microsphere.util.Version;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMajor` | Creates a new `Version` with the specified major version number. |
| `getMinor` | The minor version |
| `getPatch` | The patch |
| `getPreRelease` | The pre-release |
| `gt` | Current `Version` is greater than that |
| `isGreaterThan` | Current `Version` is greater than that |
| `ge` | Current `Version` is greater than or equal to that |
| `isGreaterOrEqual` | Current `Version` is greater than or equal to that |
| `lt` | Current `Version` is less than that |
| `isLessThan` | Current `Version` is less than that |
| `le` | Current `Version` is less than or equal to that |
| `isLessOrEqual` | Current `Version` is less than or equal to that |
| `eq` | Current `Version` is equal to that |
| `compareTo` | Compares this version with another version for ordering. |
| `of` | Creates a `Version` with only a major version number. |
| `of` | Creates a `Version` with major and minor version numbers. |
| `of` | Creates a `Version` with major, minor, and patch version numbers. |
| `of` | Creates a `Version` with major, minor, patch, and pre-release components. |
| `of` | Parses a version string and creates a `Version` instance. |
| `ofVersion` | Creates a `Version` with only a major version number. |

### Method Details

#### `getMajor`

```java
public int getMajor()
```

Creates a new `Version` with the specified major version number.
Minor and patch are defaulted to 0.

### Example Usage
<pre>`Version v = new Version(1); // 1.0.0
`</pre>

*Since: 1.0.0*

#### `ge`

```java
public boolean ge(Version that)
```

Current `Version` is greater than or equal to that

#### `isGreaterOrEqual`

```java
public boolean isGreaterOrEqual(Version that)
```

Current `Version` is greater than or equal to that

#### `le`

```java
public boolean le(Version that)
```

Current `Version` is less than or equal to that

#### `isLessOrEqual`

```java
public boolean isLessOrEqual(Version that)
```

Current `Version` is less than or equal to that

#### `compareTo`

```java
public int compareTo(Version that)
```

Compares this version with another version for ordering.
Versions are compared by major, then minor, then patch, then pre-release.

### Example Usage
<pre>`Version v1 = Version.of("1.2.3");
  Version v2 = Version.of("1.3.0");
  int result = v1.compareTo(v2); // negative (v1

*Since: 1.0.0*

#### `of`

```java
public static Version of(int major)
```

Creates a `Version` with only a major version number.

### Example Usage
<pre>`Version v = Version.of(2); // 2.0.0
`</pre>

*Since: 1.0.0*

#### `of`

```java
public static Version of(int major, int minor)
```

Creates a `Version` with major and minor version numbers.

### Example Usage
<pre>`Version v = Version.of(1, 2); // 1.2.0
`</pre>

*Since: 1.0.0*

#### `of`

```java
public static Version of(int major, int minor, int patch)
```

Creates a `Version` with major, minor, and patch version numbers.

### Example Usage
<pre>`Version v = Version.of(1, 2, 3); // 1.2.3
`</pre>

*Since: 1.0.0*

#### `of`

```java
public static Version of(int major, int minor, int patch, String preRelease)
```

Creates a `Version` with major, minor, patch, and pre-release components.

### Example Usage
<pre>`Version v = Version.of(1, 0, 0, "beta"); // 1.0.0-beta
`</pre>

*Since: 1.0.0*

#### `of`

```java
public static Version of(String version)
```

Parses a version string and creates a `Version` instance.
Supports formats: "major", "major.minor", "major.minor.patch", "major.minor.patch-preRelease".

### Example Usage
<pre>`Version v1 = Version.of("1.2.3");          // 1.2.3
  Version v2 = Version.of("2.0.0-SNAPSHOT"); // 2.0.0-SNAPSHOT
`</pre>

*Since: 1.0.0*

#### `ofVersion`

```java
public static Version ofVersion(int major)
```

Creates a `Version` with only a major version number.

### Example Usage
<pre>`Version v = Version.ofVersion(2); // 2.0.0
`</pre>

*Since: 1.0.0*

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
