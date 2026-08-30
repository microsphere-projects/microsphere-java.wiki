# Compiler

**Type:** `Class` | **Module:** `microsphere-jdk-tools` | **Package:** `io.microsphere.jdk.tools.compiler` | **Since:** `1.0.0`

> **Source:** [`microsphere-jdk-tools/src/main/java/io/microsphere/jdk/tools/compiler/Compiler.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-jdk-tools/src/main/java/io/microsphere/jdk/tools/compiler/Compiler.java)

## Overview

The Java Compiler

### Declaration

```java
public class Compiler
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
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
    <artifactId>microsphere-jdk-tools</artifactId>
    <version>${microsphere-java.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-java-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-java#getting-started) guide.

### Import

```java
import io.microsphere.jdk.tools.compiler.Compiler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `options` |  |
| `sourcePaths` |  |
| `sourcePaths` |  |
| `sourcePath` |  |
| `processors` |  |
| `diagnosticListener` |  |
| `locale` |  |
| `charset` |  |
| `compile` |  |
| `getJavaCompiler` |  |
| `getJavaFileManager` |  |
| `getLocale` |  |
| `getCharset` |  |
| `getOptions` |  |
| `getProcessors` |  |
| `detectSourcePath` |  |
| `detectRootDirectory` |  |
| `detectClassPath` |  |
| `resolveJavaSourceFileRelativePath` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
