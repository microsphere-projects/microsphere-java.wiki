# ConfigurationProperty

**Type:** `Annotation` | **Module:** `microsphere-java-annotations` | **Package:** `io.microsphere.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-annotations/src/main/java/io/microsphere/annotation/ConfigurationProperty.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-annotations/src/main/java/io/microsphere/annotation/ConfigurationProperty.java)

## Overview

The metadata annotation used to declare on the Java field whose modifiers usually are static and final
for the configuration property.



The module that named "microsphere-annotation-processor" generates the metadata resource in the classpath.

### Declaration

```java
public @interface ConfigurationProperty
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.16-SNAPSHOT`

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
import io.microsphere.annotation.ConfigurationProperty;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
