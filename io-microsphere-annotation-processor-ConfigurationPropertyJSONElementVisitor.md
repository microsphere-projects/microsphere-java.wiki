# ConfigurationPropertyJSONElementVisitor

**Type:** `Class` | **Module:** `microsphere-annotation-processor` | **Package:** `io.microsphere.annotation.processor` | **Since:** `1.0.0`

> **Source:** [`microsphere-annotation-processor/src/main/java/io/microsphere/annotation/processor/ConfigurationPropertyJSONElementVisitor.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-annotation-processor/src/main/java/io/microsphere/annotation/processor/ConfigurationPropertyJSONElementVisitor.java)

## Overview

`ConfigurationProperty @ConfigurationProperty`'s `AnnotatedElementJSONElementVisitor` based on
`ConfigurationPropertyGenerator` generating the JSON representation of the configuration property metadata.

### Declaration

```java
class ConfigurationPropertyJSONElementVisitor extends AnnotatedElementJSONElementVisitor
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.15-SNAPSHOT`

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
    <artifactId>microsphere-annotation-processor</artifactId>
    <version>${microsphere-java.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-java-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-java#getting-started) guide.

### Import

```java
import io.microsphere.annotation.processor.ConfigurationPropertyJSONElementVisitor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `visitVariableAsField` |  |
| `getGenerator` |  |

## See Also

- `AnnotatedElementJSONElementVisitor`
- `ConfigurationProperty`
- `io.microsphere.beans.ConfigurationProperty`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
