# ReflectiveConfigurationPropertyGenerator

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.metadata` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/metadata/ReflectiveConfigurationPropertyGenerator.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/metadata/ReflectiveConfigurationPropertyGenerator.java)

## Overview

`ConfigurationPropertyGenerator` class based on Java Reflection API

### Example Usage
<pre>`ConfigurationProperty property = new ConfigurationProperty("server.port", Integer.class);
property.setValue(8080);
property.setDefaultValue(8080);
property.setRequired(true);
property.setDescription("The port number for the server");

ConfigurationProperty.Metadata metadata = property.getMetadata();
metadata.getSources().add("application.properties");
metadata.getTargets().add("server");
metadata.setDeclaredClass("com.example.ServerConfig");
metadata.setDeclaredField("port");
`</pre>



The JSON representation of the above ConfigurationProperty object would be:
<pre>`{
  "name": "server.port",
  "type": "java.lang.Integer",
  "value": 8080,
  "defaultValue": 8080,
  "required": true,
  "description": "The port number for the server",
  "metadata": {
    "sources": [
      "application.properties"
    ],
    "targets": [
      "server"
    ],
    "declaredClass": "com.example.ServerConfig",
    "declaredField": "port"
  `
}
}</pre>

### Declaration

```java
public class ReflectiveConfigurationPropertyGenerator implements ConfigurationPropertyGenerator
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

### Example 1

```java
ConfigurationProperty property = new ConfigurationProperty("server.port", Integer.class);
property.setValue(8080);
property.setDefaultValue(8080);
property.setRequired(true);
property.setDescription("The port number for the server");

ConfigurationProperty.Metadata metadata = property.getMetadata();
metadata.getSources().add("application.properties");
metadata.getTargets().add("server");
metadata.setDeclaredClass("com.example.ServerConfig");
metadata.setDeclaredField("port");
```

### Example 2

```java
{
  "name": "server.port",
  "type": "java.lang.Integer",
  "value": 8080,
  "defaultValue": 8080,
  "required": true,
  "description": "The port number for the server",
  "metadata": {
    "sources": [
      "application.properties"
    ],
    "targets": [
      "server"
    ],
    "declaredClass": "com.example.ServerConfig",
    "declaredField": "port"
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
import io.microsphere.metadata.ReflectiveConfigurationPropertyGenerator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `generate` |  |

## See Also

- `ConfigurationPropertyGenerator`
- `JSONObject`
- `BeanUtils#resolvePropertiesAsMap(Object)`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
