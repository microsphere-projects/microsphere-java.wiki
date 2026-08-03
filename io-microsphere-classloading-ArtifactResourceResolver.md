# ArtifactResourceResolver

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.classloading`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/classloading/ArtifactResourceResolver.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/classloading/ArtifactResourceResolver.java)

## Overview

`ArtifactResourceResolver` interface is responsible for resolving resources related to an
`Artifact`. Implementations of this interface are expected to handle the resolution of
artifact resources from a given URL, such as archive files or directories.



Implementations should define how the specific resource (e.g., JAR file, exploded directory)
should be interpreted and converted into an appropriate `Artifact` instance.

### Example Usage
<pre>`public class MyArtifactResourceResolver implements ArtifactResourceResolver {
    public Artifact resolve(URL resourceURL) {
        // Implementation logic to convert the URL to an Artifact
        return new DefaultArtifact(resourceURL);
    `
}
}</pre>

### Declaration

```java
public interface ArtifactResourceResolver extends Prioritized
```

**Author:** Mercy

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
public class MyArtifactResourceResolver implements ArtifactResourceResolver {
    public Artifact resolve(URL resourceURL) {
        // Implementation logic to convert the URL to an Artifact
        return new DefaultArtifact(resourceURL);
    }
}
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
import io.microsphere.classloading.ArtifactResourceResolver;
```

## See Also

- `Artifact`
- `Prioritized`
- `StreamArtifactResourceResolver`
- `ManifestArtifactResourceResolver`
- `MavenArtifactResourceResolver`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
