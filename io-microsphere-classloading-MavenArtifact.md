# MavenArtifact

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.classloading` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/classloading/MavenArtifact.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/classloading/MavenArtifact.java)

## Overview

Represents a Maven software artifact with attributes such as group ID, artifact ID, version, and location.
This class extends the basic `Artifact` by adding Maven-specific identification through group ID.
It supports matching artifacts based on group ID, in addition to the properties defined in the parent class.

### Example Usage
<pre>`// Create a Maven artifact with group ID, artifact ID, and default version (UNKNOWN)
MavenArtifact mavenArtifact1 = MavenArtifact.create("com.example", "my-artifact");

// Create a Maven artifact with group ID, artifact ID, and specific version
MavenArtifact mavenArtifact2 = MavenArtifact.create("com.example", "my-artifact", "1.0.0");

// Create a Maven artifact with group ID, artifact ID, version, and location
URL location = new URL("http://example.com/artifact.jar");
MavenArtifact mavenArtifact3 = MavenArtifact.create("com.example", "my-artifact", "1.0.0", location);

// Matching Maven artifacts based on group ID, artifact ID, and version
boolean isMatch = mavenArtifact1.matches(mavenArtifact2); // returns false
 `</pre>

### Declaration

```java
public class MavenArtifact extends Artifact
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

```java
// Create a Maven artifact with group ID, artifact ID, and default version (UNKNOWN)
MavenArtifact mavenArtifact1 = MavenArtifact.create("com.example", "my-artifact");

// Create a Maven artifact with group ID, artifact ID, and specific version
MavenArtifact mavenArtifact2 = MavenArtifact.create("com.example", "my-artifact", "1.0.0");

// Create a Maven artifact with group ID, artifact ID, version, and location
URL location = new URL("http://example.com/artifact.jar");
MavenArtifact mavenArtifact3 = MavenArtifact.create("com.example", "my-artifact", "1.0.0", location);

// Matching Maven artifacts based on group ID, artifact ID, and version
boolean isMatch = mavenArtifact1.matches(mavenArtifact2); // returns false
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
import io.microsphere.classloading.MavenArtifact;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `create` |  |
| `create` |  |
| `create` |  |
| `getGroupId` | Get the group id of Maven Artifact |
| `matches` |  |

## See Also

- `Artifact`
- `ArtifactResourceResolver`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
