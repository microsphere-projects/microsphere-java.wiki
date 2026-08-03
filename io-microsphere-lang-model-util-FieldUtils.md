# FieldUtils

**Type:** `Interface` | **Module:** `microsphere-lang-model` | **Package:** `io.microsphere.lang.model.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/FieldUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/FieldUtils.java)

## Overview

A utility interface for working with fields in the context of Java annotation processing.



This interface provides a collection of static methods to retrieve, filter, and inspect
`VariableElement fields` within a class or interface. It supports operations such as:



    - Retrieving fields by name
    - Finding fields with specific modifiers (e.g., static, public)
    - Filtering fields based on custom predicates
    - Checking if a field is an enum constant or a non-static field
    - Getting all declared or non-static fields from a type or element


### Example Usage
<pre>`// Get a specific field by name
VariableElement field = FieldUtils.getDeclaredField(element, "myField");

// Get all non-static fields
List nonStaticFields = FieldUtils.getNonStaticFields(type);

// Find a field by name in the current class and its superclasses
VariableElement fieldInHierarchy = FieldUtils.findField(type, "myField");

// Check if a field is non-static
boolean isNonStatic = FieldUtils.isNonStaticField(field);

// Get all fields, including those from superclasses
List allFields = FieldUtils.getAllDeclaredFields(element);
`</pre>

### Declaration

```java
public interface FieldUtils extends Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.17-SNAPSHOT`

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
// Get a specific field by name
VariableElement field = FieldUtils.getDeclaredField(element, "myField");

// Get all non-static fields
List<VariableElement> nonStaticFields = FieldUtils.getNonStaticFields(type);

// Find a field by name in the current class and its superclasses
VariableElement fieldInHierarchy = FieldUtils.findField(type, "myField");

// Check if a field is non-static
boolean isNonStatic = FieldUtils.isNonStaticField(field);

// Get all fields, including those from superclasses
List<VariableElement> allFields = FieldUtils.getAllDeclaredFields(element);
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
import io.microsphere.lang.model.util.FieldUtils;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
