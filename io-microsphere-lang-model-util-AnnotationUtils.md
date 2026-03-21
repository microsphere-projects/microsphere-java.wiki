# AnnotationUtils

**Type:** `Interface` | **Module:** `microsphere-lang-model` | **Package:** `io.microsphere.lang.model.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/AnnotationUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/AnnotationUtils.java)

## Overview

A utility interface for working with annotations in the `javax.lang.model.*` package.



This interface provides methods to retrieve, filter, and check annotations and their attributes
from various constructs such as `Element`, `TypeMirror`, and others commonly used
in annotation processing.


### Example Usage
<pre>`// Retrieve a specific annotation from an element
AnnotationMirror annotation = AnnotationUtils.getAnnotation(element, MyAnnotation.class);

// Retrieve all annotations from a type
List annotations = AnnotationUtils.getAnnotations(typeMirror);

// Check if an annotation is present on an element
boolean present = AnnotationUtils.isAnnotationPresent(element, MyAnnotation.class);

// Find meta-annotations on an annotation
AnnotationMirror metaAnnotation = AnnotationUtils.findMetaAnnotation(annotation, MyMetaAnnotation.class);
`</pre>




This interface is intended to be implemented by classes that provide static utility methods
for handling annotations during annotation processing. It helps in organizing and reusing
common operations related to annotations.

### Declaration

```java
public interface AnnotationUtils extends Utils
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

## Examples

```java
// Retrieve a specific annotation from an element
AnnotationMirror annotation = AnnotationUtils.getAnnotation(element, MyAnnotation.class);

// Retrieve all annotations from a type
List<AnnotationMirror> annotations = AnnotationUtils.getAnnotations(typeMirror);

// Check if an annotation is present on an element
boolean present = AnnotationUtils.isAnnotationPresent(element, MyAnnotation.class);

// Find meta-annotations on an annotation
AnnotationMirror metaAnnotation = AnnotationUtils.findMetaAnnotation(annotation, MyMetaAnnotation.class);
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
import io.microsphere.lang.model.util.AnnotationUtils;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
