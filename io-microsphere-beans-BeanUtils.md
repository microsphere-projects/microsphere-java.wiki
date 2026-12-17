# BeanUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/beans/BeanUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/beans/BeanUtils.java)

## Overview

The utilities class for Java Beans

### Declaration

```java
public abstract class BeanUtils implements Utils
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

### Method Examples

#### `getBeanMetadata`

```java
// Setting the system property to limit the resolution depth
System.setProperty(BEAN_PROPERTIES_MAX_RESOLVED_DEPTH_PROPERTY_NAME, "50");
```

```java
public class Person {
    private String name;
    private Address address;

    // Getters and setters...
}

public class Address {
    private String city;

    // Getters and setters...
}

Person person = new Person();
person.setName("John Doe");
Address address = new Address();
address.setCity("New York");
person.setAddress(address);

Map<String, Object> properties = BeanUtils.resolvePropertiesAsMap(person);
// Resulting map:
// {
//   "name": "John Doe",
//   "address": {
//     "city": "New York"
//   }
// }
```

```java
public class Person {
    private String name;
    private Address address;

    // Getters and setters...
}

public class Address {
    private String city;
    private Country country;

    // Getters and setters...
}

public class Country {
    private String name;

    // Getters and setters...
}

Person person = new Person();
person.setName("John Doe");
Address address = new Address();
address.setCity("New York");
Country country = new Country();
country.setName("USA");
address.setCountry(country);
person.setAddress(address);

Map<String, Object> properties = BeanUtils.resolvePropertiesAsMap(person, 2);
// Resulting map (depth limited to 2):
// {
//   "name": "John Doe",
//   "address": {
//     "city": "New York",
//     "country": {}  // country's properties not resolved due to depth limit
//   }
// }
```

```java
public class Person {
    private String name;
    private int age;

    // Getters and setters...
}

BeanMetadata metadata = BeanUtils.getBeanMetadata(Person.class);
System.out.println(metadata.getProperties().size()); // Outputs: 2 (name and age)
System.out.println(metadata.getProperty("name"));   // Returns PropertyDescriptor for name
```

#### `findWriteMethod`

```java
// Example 1: Finding a write method for a simple property
BeanMetadata metadata = BeanMetadata.of(Person.class);
Method setNameMethod = BeanUtils.findWriteMethod(metadata, "name");
if (setNameMethod != null) {
    System.out.println("Found setter method: " + setNameMethod.getName());
}

// Example 2: Handling a property with no setter
Method readOnlyPropertyMethod = BeanUtils.findWriteMethod(metadata, "readOnlyProperty");
if (readOnlyPropertyMethod == null) {
    System.out.println("No setter method found for 'readOnlyProperty'");
}
```

#### `findPropertyDescriptor`

```java
// Example 1: Finding a property descriptor for a simple property
BeanMetadata metadata = BeanMetadata.of(Person.class);
PropertyDescriptor nameDescriptor = BeanUtils.findPropertyDescriptor(metadata, "name");
if (nameDescriptor != null) {
    System.out.println("Found property descriptor: " + nameDescriptor.getName());
}

// Example 2: Handling a non-existent property
PropertyDescriptor nonExistentDescriptor = BeanUtils.findPropertyDescriptor(metadata, "nonExistentProperty");
if (nonExistentDescriptor == null) {
    System.out.println("Property descriptor not found for 'nonExistentProperty'");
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
import io.microsphere.beans.BeanUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getBeanMetadata` | The property name for the maximum depth of resolving properties of a bean. |
| `findWriteMethod` | Finds the write method (setter) for a specified property of a given bean. |
| `findPropertyDescriptor` | Finds the `PropertyDescriptor` for a specified property of a given bean. |

### Method Details

#### `getBeanMetadata`

```java
public static BeanMetadata getBeanMetadata(@Nonnull Class<?> beanClass)
```

The property name for the maximum depth of resolving properties of a bean.



This property is used to configure the maximum depth to which nested properties
of a Java Bean will be resolved. This helps in preventing stack overflow errors
when dealing with deeply nested objects. The default value is defined by
`#DEFAULT_BEAN_PROPERTIES_MAX_RESOLVED_DEPTH_PROPERTY_VALUE`.


### Example Usage
<pre>`// Setting the system property to limit the resolution depth
System.setProperty(BEAN_PROPERTIES_MAX_RESOLVED_DEPTH_PROPERTY_NAME, "50");
`</pre>
/
public static final String BEAN_PROPERTIES_MAX_RESOLVED_DEPTH_PROPERTY_NAME = MICROSPHERE_PROPERTY_NAME_PREFIX + "bean.properties.max-resolved-depth";

/**
The default maximum levels of resolving properties of a bean, default is 100
/
public static final int DEFAULT_BEAN_PROPERTIES_MAX_RESOLVED_DEPTH = parseInt(DEFAULT_BEAN_PROPERTIES_MAX_RESOLVED_DEPTH_PROPERTY_VALUE);

/**
The maximum levels of resolving properties of a bean, default is 100
/

#### `findWriteMethod`

```java
public static Method findWriteMethod(@Nonnull BeanMetadata beanMetadata, @Nullable String propertyName)
```

Finds the write method (setter) for a specified property of a given bean.



This method retrieves the `PropertyDescriptor` for the specified property
from the provided `BeanMetadata`. If the property descriptor exists and
has a write method, that method is returned. Otherwise, `null` is returned.


### Example Usage
<pre>`// Example 1: Finding a write method for a simple property
BeanMetadata metadata = BeanMetadata.of(Person.class);
Method setNameMethod = BeanUtils.findWriteMethod(metadata, "name");
if (setNameMethod != null) {
    System.out.println("Found setter method: " + setNameMethod.getName());
`

// Example 2: Handling a property with no setter
Method readOnlyPropertyMethod = BeanUtils.findWriteMethod(metadata, "readOnlyProperty");
if (readOnlyPropertyMethod == null) {
    System.out.println("No setter method found for 'readOnlyProperty'");
}
}</pre>

#### `findPropertyDescriptor`

```java
public static PropertyDescriptor findPropertyDescriptor(@Nonnull BeanMetadata beanMetadata, @Nullable String propertyName)
```

Finds the `PropertyDescriptor` for a specified property of a given bean.



This method retrieves the `PropertyDescriptor` for the specified property
from the provided `BeanMetadata`. If the property descriptor exists, it is returned.
Otherwise, `null` is returned. If the property descriptor is not found,
a trace log message will be recorded.


### Example Usage
<pre>`// Example 1: Finding a property descriptor for a simple property
BeanMetadata metadata = BeanMetadata.of(Person.class);
PropertyDescriptor nameDescriptor = BeanUtils.findPropertyDescriptor(metadata, "name");
if (nameDescriptor != null) {
    System.out.println("Found property descriptor: " + nameDescriptor.getName());
`

// Example 2: Handling a non-existent property
PropertyDescriptor nonExistentDescriptor = BeanUtils.findPropertyDescriptor(metadata, "nonExistentProperty");
if (nonExistentDescriptor == null) {
    System.out.println("Property descriptor not found for 'nonExistentProperty'");
}
}</pre>

## See Also

- `Utils`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
