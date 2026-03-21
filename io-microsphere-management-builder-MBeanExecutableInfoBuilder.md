# MBeanExecutableInfoBuilder

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.management.builder` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/management/builder/MBeanExecutableInfoBuilder.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/management/builder/MBeanExecutableInfoBuilder.java)

## Overview

MBean `Executable` Info Builder

### Declaration

```java
public abstract class MBeanExecutableInfoBuilder<B extends MBeanExecutableInfoBuilder> extends MBeanFeatureInfoBuilder<B>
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
import io.microsphere.management.builder.MBeanExecutableInfoBuilder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `signature` |  |
| `param` |  |
| `from` |  |

## See Also

- `MBeanConstructorInfo`
- `MBeanOperationInfo`
- `MBeanFeatureInfo`
- `Executable`
- `MBeanFeatureInfoBuilder`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
