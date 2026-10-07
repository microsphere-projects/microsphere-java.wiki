# BeanMetadata

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/beans/BeanMetadata.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/beans/BeanMetadata.java)

## Overview

The metadata class of Bean, which is used to represent a Java Bean.

### Declaration

```java
public class BeanMetadata
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.3.20-SNAPSHOT`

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

### Method Examples

#### `of`

```java
// Example 1: Create BeanMetadata for a simple Java Bean
BeanMetadata metadata = BeanMetadata.of(Person.class);

// Example 2: Create BeanMetadata for a complex Bean
BeanMetadata metadata = BeanMetadata.of(Company.class);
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
import io.microsphere.beans.BeanMetadata;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getBeanInfo` |  |
| `getPropertyDescriptors` |  |
| `getPropertyDescriptor` | Get the `PropertyDescriptor` by property name |
| `getBeanClass` |  |
| `of` | Create a `BeanMetadata` instance from the specified bean class. |

### Method Details

#### `getPropertyDescriptor`

```java
public PropertyDescriptor getPropertyDescriptor(@Nullable String propertyName)
```

Get the `PropertyDescriptor` by property name

#### `of`

```java
public static BeanMetadata of(@Nonnull Class<?> beanClass)
```

Create a `BeanMetadata` instance from the specified bean class.

### Example Usage
<pre>`// Example 1: Create BeanMetadata for a simple Java Bean
BeanMetadata metadata = BeanMetadata.of(Person.class);

// Example 2: Create BeanMetadata for a complex Bean
BeanMetadata metadata = BeanMetadata.of(Company.class);
`</pre>

## See Also

- `BeanInfo`
- `PropertyDescriptor`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
