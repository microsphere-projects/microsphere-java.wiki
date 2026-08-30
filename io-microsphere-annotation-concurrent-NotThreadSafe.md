# NotThreadSafe

**Type:** `Annotation` | **Module:** `microsphere-java-annotations` | **Package:** `io.microsphere.annotation.concurrent`

> **Source:** [`microsphere-java-annotations/src/main/java/io/microsphere/annotation/concurrent/NotThreadSafe.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-annotations/src/main/java/io/microsphere/annotation/concurrent/NotThreadSafe.java)

## Overview

The class to which this annotation is applied is not thread-safe. This
annotation primarily exists for clarifying the non-thread-safety of a class
that might otherwise be assumed to be thread-safe, despite the fact that it
is a bad idea to assume a class is thread-safe without good reason.

### Declaration

```java
public @interface NotThreadSafe
```

## Version Information

- **Introduced in:** `0.3.19-SNAPSHOT` (current)
- **Current Project Version:** `0.3.19-SNAPSHOT`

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
import io.microsphere.annotation.concurrent.NotThreadSafe;
```

## See Also

- `ThreadSafe`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
