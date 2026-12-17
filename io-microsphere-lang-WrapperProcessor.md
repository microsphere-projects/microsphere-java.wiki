# WrapperProcessor

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.lang` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/lang/WrapperProcessor.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/lang/WrapperProcessor.java)

## Overview

A processor interface for handling `Wrapper` instances.



Implementations of this interface can perform operations on a `Wrapper`
object, potentially modifying or enhancing the wrapper instance during processing.

### Example Usage
<pre>`public class LoggingWrapperProcessor implements WrapperProcessor {
    public MyWrapper process(MyWrapper wrapper) {
        System.out.println("Processing wrapper: " + wrapper);
        return wrapper; // Return the same or modified instance
    `
}
}</pre>

### Declaration

```java
public interface WrapperProcessor<W extends Wrapper>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.23-SNAPSHOT`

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
public class LoggingWrapperProcessor implements WrapperProcessor<MyWrapper> {
    public MyWrapper process(MyWrapper wrapper) {
        System.out.println("Processing wrapper: " + wrapper);
        return wrapper; // Return the same or modified instance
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
import io.microsphere.lang.WrapperProcessor;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
