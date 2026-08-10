# SingletonEnumeration

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/SingletonEnumeration.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/SingletonEnumeration.java)

## Overview

A simple implementation of the `Enumeration` interface that contains a single element.



This enumeration can only return the singleton element once, after which it will
return false for subsequent calls to `#hasMoreElements()` and throw a
`NoSuchElementException` on subsequent calls to `#nextElement()`.


### Example Usage
<pre>`String item = "Hello";
SingletonEnumeration enumeration = new SingletonEnumeration<>(item);

while (enumeration.hasMoreElements()) {
    System.out.println(enumeration.nextElement());
`
}</pre>



The output of the example would be:
<pre>
Hello
</pre>

### Declaration

```java
public class SingletonEnumeration<E> implements Enumeration<E>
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

```java
String item = "Hello";
SingletonEnumeration<String> enumeration = new SingletonEnumeration<>(item);

while (enumeration.hasMoreElements()) {
    System.out.println(enumeration.nextElement());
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
import io.microsphere.collection.SingletonEnumeration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `hasMoreElements` |  |
| `nextElement` |  |

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
