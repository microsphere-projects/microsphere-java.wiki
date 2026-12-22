# Deserializers

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.io.serializer` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/io/serializer/Deserializers.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/io/serializer/Deserializers.java)

## Overview

A utility class for managing and retrieving `Deserializer` instances based on the deserialized type.



This class allows registration and lookup of deserializers via SPI (Service Provider Interface),
supporting priority-based resolution to determine the most or least specific deserializer available.


### Example Usage
<pre>`// Create an instance with the default class loader
Deserializers deserializers = new Deserializers();

// Load deserializers via SPI
deserializers.loadSPI();

// Retrieve the highest priority deserializer for a specific type
Deserializer deserializer = deserializers.getHighestPriority(MyType.class);

// Deserialize an object using the retrieved deserializer
MyType obj = deserializer.deserialize(data);
`</pre>

### Declaration

```java
public class Deserializers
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

```java
// Create an instance with the default class loader
Deserializers deserializers = new Deserializers();

// Load deserializers via SPI
deserializers.loadSPI();

// Retrieve the highest priority deserializer for a specific type
Deserializer<MyType> deserializer = deserializers.getHighestPriority(MyType.class);

// Deserialize an object using the retrieved deserializer
MyType obj = deserializer.deserialize(data);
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
import io.microsphere.io.serializer.Deserializers;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `loadSPI` |  |
| `getMostCompatible` | Get the most compatible instance of `Deserializer` by the specified deserialized type |
| `getHighestPriority` | Get the highest priority instance of `Deserializer` by the specified deserialized type |
| `getLowestPriority` | Get the lowest priority instance of `Deserializer` by the specified deserialized type |
| `get` | Get all instances of `Deserializer` by the specified deserialized type |

### Method Details

#### `getMostCompatible`

```java
public Deserializer<?> getMostCompatible(@Nullable Class<?> deserializedType)
```

Get the most compatible instance of `Deserializer` by the specified deserialized type

#### `getHighestPriority`

```java
public <T> Deserializer<T> getHighestPriority(@Nullable Class<?> deserializedType)
```

Get the highest priority instance of `Deserializer` by the specified deserialized type

#### `getLowestPriority`

```java
public <T> Deserializer<T> getLowestPriority(@Nullable Class<?> deserializedType)
```

Get the lowest priority instance of `Deserializer` by the specified deserialized type

#### `get`

```java
public <T> List<Deserializer<T>> get(@Nullable Class<?> deserializedType)
```

Get all instances of `Deserializer` by the specified deserialized type

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
