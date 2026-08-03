# Artifact

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.classloading`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/classloading/Artifact.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/classloading/Artifact.java)

## Overview

Represents a software artifact with attributes such as artifact ID, version, and location.
This class is used to identify and match artifacts based on their properties.

### Example Usage
<pre>`// Create an artifact with ID and default version (UNKNOWN)
Artifact artifact1 = Artifact.create("my-artifact");

// Create an artifact with ID and specific version
Artifact artifact2 = Artifact.create("my-artifact", "1.0.0");

// Create an artifact with ID, version, and location
URL location = new URL("http://example.com/artifact.jar");
Artifact artifact3 = Artifact.create("my-artifact", "1.0.0", location);

// Matching artifacts based on ID and version
boolean isMatch = artifact1.matches(artifact2); // returns false
`</pre>

### Declaration

```java
public class Artifact
```

## Version Information

- **Introduced in:** `0.3.17-SNAPSHOT` (current)
- **Current Project Version:** `0.3.17-SNAPSHOT`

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
// Create an artifact with ID and default version (UNKNOWN)
Artifact artifact1 = Artifact.create("my-artifact");

// Create an artifact with ID and specific version
Artifact artifact2 = Artifact.create("my-artifact", "1.0.0");

// Create an artifact with ID, version, and location
URL location = new URL("http://example.com/artifact.jar");
Artifact artifact3 = Artifact.create("my-artifact", "1.0.0", location);

// Matching artifacts based on ID and version
boolean isMatch = artifact1.matches(artifact2); // returns false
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
import io.microsphere.classloading.Artifact;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `create` |  |
| `create` |  |
| `create` |  |
| `getArtifactId` | Get the artifact Id |
| `getVersion` | Get the version |
| `getLocation` | Get the location of artifact resource |
| `matches` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
