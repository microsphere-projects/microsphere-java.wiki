# Immutable

**Type:** `Annotation` | **Module:** `microsphere-java-annotations` | **Package:** `io.microsphere.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-annotations/src/main/java/io/microsphere/annotation/Immutable.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-annotations/src/main/java/io/microsphere/annotation/Immutable.java)

## Overview

Marker annotation to indicate that the annotated element is immutable, this means that its state cannot be seen to
change by callers.

### Declaration

```java
public @interface Immutable
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.18-SNAPSHOT`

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
    <artifactId>microsphere-java-annotations</artifactId>
    <version>${microsphere-java.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-java-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-java#getting-started) guide.

### Import

```java
import io.microsphere.annotation.Immutable;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
