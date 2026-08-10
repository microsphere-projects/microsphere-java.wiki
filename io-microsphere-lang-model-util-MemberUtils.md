# MemberUtils

**Type:** `Interface` | **Module:** `microsphere-lang-model` | **Package:** `io.microsphere.lang.model.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/MemberUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-lang-model/src/main/java/io/microsphere/lang/model/util/MemberUtils.java)

## Overview

A utility interface for handling members (such as fields, methods, constructors) from types
in the `javax.lang.model` package.

### Overview



This interface provides a set of static methods to retrieve and filter members of a type,
including direct members and those inherited from superclasses and interfaces.
It is designed to simplify the process of working with type elements and their enclosed elements
during annotation processing.


### Key Features

    - `#getDeclaredMembers(TypeMirror) getDeclaredMembers(TypeMirror)` - Retrieves directly declared members of a type.
    - `#getAllDeclaredMembers(TypeMirror) getAllDeclaredMembers(TypeMirror)` - Retrieves all declared members, including those from superclasses and interfaces.
    - `#findDeclaredMembers(TypeMirror, Predicate...) findDeclaredMembers(TypeMirror, Predicate...)` - Retrieves and filters declared members based on provided predicates.
    - `#findAllDeclaredMembers(TypeMirror, Predicate...) findAllDeclaredMembers(TypeMirror, Predicate...)` - Retrieves all declared members and applies filtering via predicates.


### Example Usage
<pre>`// Retrieve all declared methods from a TypeMirror
List methods = findDeclaredMembers(typeMirror,
    element -> element.getKind() == ElementKind.METHOD
);
`</pre>

<pre>`// Retrieve all fields that start with "m_"
List filteredFields = findDeclaredMembers(typeElement,
    element -> element.getKind() == ElementKind.FIELD,
    element -> element.getSimpleName().toString().startsWith("m_")
);
`</pre>

### Declaration

```java
public interface MemberUtils extends Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.18-SNAPSHOT`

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
// Retrieve all declared methods from a TypeMirror
List<ExecutableElement> methods = findDeclaredMembers(typeMirror,
    element -> element.getKind() == ElementKind.METHOD
);
```

### Example 2

```java
// Retrieve all fields that start with "m_"
List<VariableElement> filteredFields = findDeclaredMembers(typeElement,
    element -> element.getKind() == ElementKind.FIELD,
    element -> element.getSimpleName().toString().startsWith("m_")
);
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
import io.microsphere.lang.model.util.MemberUtils;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
