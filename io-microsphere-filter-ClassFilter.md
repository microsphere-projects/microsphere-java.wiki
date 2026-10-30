# ClassFilter

**Type:** `Interface` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/filter/ClassFilter.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/filter/ClassFilter.java)

## Overview

A `Filter` for `Class` objects.



Implementations of this interface can be used to filter classes based on specific criteria,
such as whether they are interfaces, annotations, or belong to a particular package.

### Example Usage
<pre>`public class MyTestClassFilter implements ClassFilter {
    public boolean accept(Class clazz) {
        return clazz.isAnnotation();
    `
}
}</pre>



This example filters only annotation types.

### Declaration

```java
public interface ClassFilter extends Filter<Class<?>>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.21-SNAPSHOT`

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
public class MyTestClassFilter implements ClassFilter {
    public boolean accept(Class<?> clazz) {
        return clazz.isAnnotation();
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
import io.microsphere.filter.ClassFilter;
```

## See Also

- `Class`
- `Filter`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
