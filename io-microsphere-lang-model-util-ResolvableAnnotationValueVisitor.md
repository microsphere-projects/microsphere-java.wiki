# ResolvableAnnotationValueVisitor

**Type:** `Class` | **Module:** `microsphere-lang-model` | **Package:** `io.microsphere.lang.model.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/ResolvableAnnotationValueVisitor.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/ResolvableAnnotationValueVisitor.java)

## Overview

A visitor for resolving annotation values into their corresponding runtime representations.



This class extends `SimpleAnnotationValueVisitor6` to process annotation values and convert
them into appropriate Java objects such as primitives, strings, enums, classes, annotations, and arrays.

### Example Usage
<pre>`// Create an instance with default settings
ResolvableAnnotationValueVisitor visitor = new ResolvableAnnotationValueVisitor();

// Visit an annotation value
AnnotationValue annotationValue = ...; // Obtain from an annotation mirror
Object resolvedValue = annotationValue.accept(visitor, executableElement);
`</pre>

#### Custom behavior examples
<pre>`// Create an instance that represents Class values as strings
ResolvableAnnotationValueVisitor visitor = new ResolvableAnnotationValueVisitor(true);

// Create an instance that handles nested annotations as maps
ResolvableAnnotationValueVisitor visitor = new ResolvableAnnotationValueVisitor(false, true);
`</pre>

### Declaration

```java
public class ResolvableAnnotationValueVisitor extends SimpleAnnotationValueVisitor6<Object, ExecutableElement>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.34-SNAPSHOT`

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

### Example 1

```java
// Create an instance with default settings
ResolvableAnnotationValueVisitor visitor = new ResolvableAnnotationValueVisitor();

// Visit an annotation value
AnnotationValue annotationValue = ...; // Obtain from an annotation mirror
Object resolvedValue = annotationValue.accept(visitor, executableElement);
```

### Example 2

```java
// Create an instance that represents Class values as strings
ResolvableAnnotationValueVisitor visitor = new ResolvableAnnotationValueVisitor(true);

// Create an instance that handles nested annotations as maps
ResolvableAnnotationValueVisitor visitor = new ResolvableAnnotationValueVisitor(false, true);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-lang-model</artifactId>
    <version>${microsphere-java.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-java-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-java#getting-started) guide.

### Import

```java
import io.microsphere.lang.model.util.ResolvableAnnotationValueVisitor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `visitBoolean` |  |
| `visitByte` |  |
| `visitChar` |  |
| `visitDouble` |  |
| `visitFloat` |  |
| `visitInt` |  |
| `visitLong` |  |
| `visitShort` |  |
| `visitString` |  |
| `visitType` |  |
| `visitEnumConstant` |  |
| `visitAnnotation` |  |
| `visitArray` |  |
| `visitUnknown` |  |

## See Also

- `AnnotationValueVisitor`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
