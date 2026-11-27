# SecurityUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.security` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/security/SecurityUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/security/SecurityUtils.java)

## Overview

The utilities class for Java Security

### Declaration

```java
public abstract class SecurityUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.22-SNAPSHOT`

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
import io.microsphere.security.SecurityUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setJavaSecurityPolicyFile` | The System Property name of Java Security Policy File. |
| `setJavaSecurityPolicyFile` | Set the Java Security Policy File |
| `getJavaSecurityPolicyFile` | Get the Java Security Policy File |

### Method Details

#### `setJavaSecurityPolicyFile`

```java
public static void setJavaSecurityPolicyFile(@Nonnull String javaSecurityPolicyFilePath)
```

The System Property name of Java Security Policy File.
/

## See Also

- `SecurityManager`
- `SecurityException`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
