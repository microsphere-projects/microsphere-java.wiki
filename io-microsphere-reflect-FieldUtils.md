# FieldUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.reflect` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/reflect/FieldUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/reflect/FieldUtils.java)

## Overview

The Java Reflection `Field` Utility class

### Declaration

```java
public abstract class FieldUtils implements Utils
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

### Method Examples

#### `findField`

```java
class Example {
    private String testField;
}

Example instance = new Example();
Field field = FieldUtils.findField(instance, "testField");
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
```

#### `findField`

```java
class Example {
    private String testField;
}

Field field = FieldUtils.findField(Example.class, "testField");
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
```

#### `findField`

```java
class Example {
    private String testField;
}

Field field = FieldUtils.findField(Example.class, "testField", String.class);
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
```

#### `findField`

```java
class Example {
    private String testField;
}

// Find field and ensure it's private
Field field = FieldUtils.findField(Example.class, "testField", f -> Modifier.isPrivate(f.getModifiers()));
if (field != null) {
    System.out.println("Field found and passed all filters.");
} else {
    System.out.println("Field not found or did not pass filters.");
}
```

#### `getStaticFieldValue`

```java
class Example {
    private static String testField = "Hello, World!";
}

String value = FieldUtils.getStaticFieldValue(Example.class, "testField");
System.out.println("Field value: " + value);  // Output: Field value: Hello, World!
```

#### `getStaticFieldValue`

```java
class Example {
    private static String testField = "Static Value";
}

Field field = FieldUtils.findField(Example.class, "testField");
String value = FieldUtils.getStaticFieldValue(field);
System.out.println("Field value: " + value);  // Output: Field value: Static Value
```

#### `setStaticFieldValue`

```java
class Example {
    private static String testField = "Original Value";
}

// Set the static field's value
FieldUtils.setStaticFieldValue(Example.class, "testField", "New Value");

// Verify the change
String value = FieldUtils.getStaticFieldValue(Example.class, "testField");
System.out.println("Updated field value: " + value);  // Output: Updated field value: New Value
```

#### `findAllFields`

```java
class Example {
    public int publicField;
}

Set<Field> fields = FieldUtils.findAllFields(Example.class);
for (Field field : fields) {
    System.out.println("Found field: " + field.getName());
}
```

```java
Set<Field> stringFields = FieldUtils.findAllFields(Example.class,
    field -> field.getType().equals(String.class));
```

#### `findAllDeclaredFields`

```java
class Example {
    private String privateField;
    public int publicField;
}

Set<Field> fields = FieldUtils.findAllDeclaredFields(Example.class);
for (Field field : fields) {
    System.out.println("Found field: " + field.getName());
}
```

```java
Set<Field> privateFields = FieldUtils.findAllDeclaredFields(Example.class,
    field -> Modifier.isPrivate(field.getModifiers()));
```

#### `getDeclaredField`

```java
class Example {
    private String exampleField;
}

Field field = FieldUtils.getDeclaredField(Example.class, "exampleField");
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
```

#### `getFieldValue`

```java
class Example {
    private String exampleField = "Hello, Reflection!";
}

Example instance = new Example();
String value = FieldUtils.getFieldValue(instance, "exampleField");
System.out.println("Field value: " + value);  // Output: Field value: Hello, Reflection!
```

#### `getFieldValue`

```java
class Example {
    private String exampleField;
}

Example instance = new Example();
String value = FieldUtils.getFieldValue(instance, "exampleField", "default");
System.out.println("Field value: " + value);  // Output: Field value: default
```

#### `getFieldValue`

```java
class Example {
    private String exampleField = "Typed Value";
}

Example instance = new Example();
String value = FieldUtils.getFieldValue(instance, "exampleField", String.class);
System.out.println("Field value: " + value);  // Output: Field value: Typed Value
```

#### `getFieldValue`

```java
class Example {
    private String exampleField = "Reflection Value";
}

Example instance = new Example();
Field field = FieldUtils.findField(instance, "exampleField");
String value = FieldUtils.getFieldValue(instance, field);
System.out.println("Field value: " + value);  // Output: Field value: Reflection Value
```

```java
Field nullField = null;
String value = FieldUtils.getFieldValue(instance, nullField);
System.out.println("Field value: " + value);  // Output: Field value: null
```

#### `setFieldValue`

```java
class Example {
    private String exampleField = "Original Value";
}

Example instance = new Example();
// Get the original value
String originalValue = FieldUtils.getFieldValue(instance, "exampleField");
System.out.println("Original value: " + originalValue);  // Output: Original value: Original Value

// Set a new value using setFieldValue
String previousValue = FieldUtils.setFieldValue(instance, "exampleField", "New Value");
System.out.println("Previous value: " + previousValue);  // Output: Previous value: Original Value
System.out.println("Updated value: " + FieldUtils.getFieldValue(instance, "exampleField"));
// Output: Updated value: New Value
```

#### `setFieldValue`

```java
class Example {
    private String exampleField = "Initial Value";
}

Example instance = new Example();
Field field = FieldUtils.findField(instance, "exampleField");

// Get the original value
String originalValue = FieldUtils.getFieldValue(instance, field);
System.out.println("Original value: " + originalValue);  // Output: Original value: Initial Value

// Set a new value using setFieldValue
String previousValue = FieldUtils.setFieldValue(instance, field, "Updated Value");
System.out.println("Previous value: " + previousValue);  // Output: Previous value: Initial Value
System.out.println("New value: " + FieldUtils.getFieldValue(instance, field));  // Output: New value: Updated Value
```

```java
Field nullField = null;
String previousValue = FieldUtils.setFieldValue(instance, nullField, "New Value");
System.out.println("Previous value: " + previousValue);  // Output: Previous value: null
```

#### `assertFieldMatchType`

```java
class Example {
    private String testField;
}

Example instance = new Example();
FieldUtils.assertFieldMatchType(instance, "testField", CharSequence.class);
// This will pass because String is a subclass of CharSequence
```

```java
try {
    FieldUtils.assertFieldMatchType(instance, "testField", Integer.class);
} catch (IllegalArgumentException e) {
    System.out.println("Caught exception: " + e.getMessage());
    // Output: Caught exception: The type['java.lang.String'] of field['testField'] in Class['Example'] can't match expected type['java.lang.Integer']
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
import io.microsphere.reflect.FieldUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `findField` | Find the specified object's declared `Field` by its name. |
| `findField` | Finds a `Field` in the specified class by its name. |
| `findField` | Find the declared `Field` by its name and type. |
| `findField` | Find the declared `Field` by its name and apply additional filtering conditions. |
| `getStaticFieldValue` | Retrieves the value of a static field from the specified class. |
| `getStaticFieldValue` | Retrieves the value of a static field. |
| `setStaticFieldValue` | Sets the value of a static field in the specified class. |
| `findAllFields` | Find and return all accessible fields in the class hierarchy, optionally filtered by one or more predicates. |
| `findAllDeclaredFields` | Find and return all declared fields in the class hierarchy, optionally filtered by one or more predicates. |
| `getDeclaredField` | Retrieves the declared field with the specified name from the given class. |
| `getFieldValue` | Retrieves the value of a field with the specified name from the given object instance. |
| `getFieldValue` | Retrieves the value of a field with the specified name from the given object instance, |
| `getFieldValue` | Retrieves the value of a field with the specified name and type from the given object instance. |
| `getFieldValue` | Retrieves the value of the specified `Field` from the given object instance. |
| `setFieldValue` | Sets the value of a field with the specified name in the given object instance. |
| `setFieldValue` | Sets the value of the specified `Field` in the given object instance. |
| `assertFieldMatchType` | Asserts that the type of the specified field in the given object or class matches or is a subtype of the expected type. |

### Method Details

#### `findField`

```java
public static Field findField(Object object, String fieldName)
```

Find the specified object's declared `Field` by its name.

### Example Usage
<pre>`class Example {
    private String testField;
`

Example instance = new Example();
Field field = FieldUtils.findField(instance, "testField");
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
}</pre>

#### `findField`

```java
public static Field findField(Class<?> klass, String fieldName)
```

Finds a `Field` in the specified class by its name.



This method recursively searches for the field in the given class and its superclasses until it finds the field
or reaches the top of the class hierarchy (i.e., the `Object` class).

### Example Usage
<pre>`class Example {
    private String testField;
`

Field field = FieldUtils.findField(Example.class, "testField");
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
}</pre>

#### `findField`

```java
public static Field findField(Class<?> klass, String fieldName, Class<?> fieldType)
```

Find the declared `Field` by its name and type.



This method searches for a field with the specified name and type in the given class. If the field is not found,
it recursively checks the superclasses until it finds a matching field or reaches the top of the class hierarchy.

### Example Usage
<pre>`class Example {
    private String testField;
`

Field field = FieldUtils.findField(Example.class, "testField", String.class);
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
}</pre>

#### `findField`

```java
public static Field findField(Class<?> klass, String fieldName, Predicate<? super Field>... predicates)
```

Find the declared `Field` by its name and apply additional filtering conditions.



This method searches for a field with the specified name in the given class. If the field is found, it applies
the provided predicates to further filter the field. If any predicate evaluates to false, this method returns
`null`.

### Example Usage
<pre>`class Example {
    private String testField;
`

// Find field and ensure it's private
Field field = FieldUtils.findField(Example.class, "testField", f -> Modifier.isPrivate(f.getModifiers()));
if (field != null) {
    System.out.println("Field found and passed all filters.");
} else {
    System.out.println("Field not found or did not pass filters.");
}
}</pre>

#### `getStaticFieldValue`

```java
public static <T> T getStaticFieldValue(Class<?> klass, String fieldName)
```

Retrieves the value of a static field from the specified class.



This method attempts to find the declared field by name in the given class and then retrieves its value.
If the field is not found or is not accessible, an appropriate exception may be thrown.

### Example Usage
<pre>`class Example {
    private static String testField = "Hello, World!";
`

String value = FieldUtils.getStaticFieldValue(Example.class, "testField");
System.out.println("Field value: " + value);  // Output: Field value: Hello, World!
}</pre>

#### `getStaticFieldValue`

```java
public static <T> T getStaticFieldValue(Field field)
```

Retrieves the value of a static field.



This method gets the value of the specified static field. If the field is not accessible,
an attempt will be made to make it accessible.

### Example Usage
<pre>`class Example {
    private static String testField = "Static Value";
`

Field field = FieldUtils.findField(Example.class, "testField");
String value = FieldUtils.getStaticFieldValue(field);
System.out.println("Field value: " + value);  // Output: Field value: Static Value
}</pre>

#### `setStaticFieldValue`

```java
public static <V> V setStaticFieldValue(Class<?> klass, String fieldName, V fieldValue)
```

Sets the value of a static field in the specified class.



This method finds the declared field by name in the given class and sets its value to the provided value.
If the field is not found or cannot be accessed, an appropriate exception may be thrown.

### Example Usage
<pre>`class Example {
    private static String testField = "Original Value";
`

// Set the static field's value
FieldUtils.setStaticFieldValue(Example.class, "testField", "New Value");

// Verify the change
String value = FieldUtils.getStaticFieldValue(Example.class, "testField");
System.out.println("Updated field value: " + value);  // Output: Updated field value: New Value
}</pre>

#### `findAllFields`

```java
public static Set<Field> findAllFields(Class<?> declaredClass, Predicate<? super Field>... fieldFilters)
```

Find and return all accessible fields in the class hierarchy, optionally filtered by one or more predicates.



This method collects all public fields from the specified class and its superclasses (including interfaces),
and applies optional filtering conditions to select only the desired fields.

### Example Usage
<pre>`class Example {
    public int publicField;
`

Set fields = FieldUtils.findAllFields(Example.class);
for (Field field : fields) {
    System.out.println("Found field: " + field.getName());
}
}</pre>

#### Filtering Fields

<pre>`Set stringFields = FieldUtils.findAllFields(Example.class,
    field -> field.getType().equals(String.class));
`</pre>

#### `findAllDeclaredFields`

```java
public static Set<Field> findAllDeclaredFields(Class<?> declaredClass, Predicate<? super Field>... fieldFilters)
```

Find and return all declared fields in the class hierarchy, optionally filtered by one or more predicates.



This method collects all declared fields from the specified class and its superclasses (including interfaces),
and applies optional filtering conditions to select only the desired fields.

### Example Usage
<pre>`class Example {
    private String privateField;
    public int publicField;
`

Set fields = FieldUtils.findAllDeclaredFields(Example.class);
for (Field field : fields) {
    System.out.println("Found field: " + field.getName());
}
}</pre>

#### Filtering Fields

<pre>`Set privateFields = FieldUtils.findAllDeclaredFields(Example.class,
    field -> Modifier.isPrivate(field.getModifiers()));
`</pre>

#### `getDeclaredField`

```java
public static Field getDeclaredField(Class<?> declaredClass, String fieldName)
```

Retrieves the declared field with the specified name from the given class.



This method uses reflection to find the field and wraps any exceptions
thrown during execution in an unchecked exception.

### Example Usage
<pre>`class Example {
    private String exampleField;
`

Field field = FieldUtils.getDeclaredField(Example.class, "exampleField");
if (field != null) {
    System.out.println("Field found: " + field.getName());
} else {
    System.out.println("Field not found.");
}
}</pre>

#### `getFieldValue`

```java
public static <V> V getFieldValue(Object instance, String fieldName)
```

Retrieves the value of a field with the specified name from the given object instance.



This method finds the declared field by its name in the class of the provided instance and retrieves its value.
If the field is not found or cannot be accessed, an appropriate exception will be thrown.

### Example Usage
<pre>`class Example {
    private String exampleField = "Hello, Reflection!";
`

Example instance = new Example();
String value = FieldUtils.getFieldValue(instance, "exampleField");
System.out.println("Field value: " + value);  // Output: Field value: Hello, Reflection!
}</pre>

#### `getFieldValue`

```java
public static <V> V getFieldValue(Object instance, String fieldName, V defaultValue)
```

Retrieves the value of a field with the specified name from the given object instance,
returning the provided default value if the field is not found or its value is `null`.



This method finds the declared field by its name in the class of the provided instance and retrieves its value.
If the field is not found or cannot be accessed, an appropriate exception will be thrown.

### Example Usage
<pre>`class Example {
    private String exampleField;
`

Example instance = new Example();
String value = FieldUtils.getFieldValue(instance, "exampleField", "default");
System.out.println("Field value: " + value);  // Output: Field value: default
}</pre>

#### `getFieldValue`

```java
public static <V> V getFieldValue(Object instance, String fieldName, Class<V> fieldType)
```

Retrieves the value of a field with the specified name and type from the given object instance.



This method finds the declared field by its name and ensures it matches the provided field type.
If the field is not found or its type does not match, `null` is returned.

### Example Usage
<pre>`class Example {
    private String exampleField = "Typed Value";
`

Example instance = new Example();
String value = FieldUtils.getFieldValue(instance, "exampleField", String.class);
System.out.println("Field value: " + value);  // Output: Field value: Typed Value
}</pre>

#### `getFieldValue`

```java
public static <V> V getFieldValue(Object instance, Field field)
```

Retrieves the value of the specified `Field` from the given object instance.



This method accesses the field's value using reflection. If the field is not accessible,
an attempt will be made to make it accessible. If access fails, an exception will be thrown.

### Example Usage
<pre>`class Example {
    private String exampleField = "Reflection Value";
`

Example instance = new Example();
Field field = FieldUtils.findField(instance, "exampleField");
String value = FieldUtils.getFieldValue(instance, field);
System.out.println("Field value: " + value);  // Output: Field value: Reflection Value
}</pre>

#### Handling Null Fields

<pre>`Field nullField = null;
String value = FieldUtils.getFieldValue(instance, nullField);
System.out.println("Field value: " + value);  // Output: Field value: null
`</pre>

#### `setFieldValue`

```java
public static <V> V setFieldValue(Object instance, String fieldName, V value)
```

Sets the value of a field with the specified name in the given object instance.



This method finds the declared field by its name in the class of the provided instance and sets its value
to the provided value. If the field is not found or cannot be accessed, an appropriate exception will be thrown.

### Example Usage
<pre>`class Example {
    private String exampleField = "Original Value";
`

Example instance = new Example();
// Get the original value
String originalValue = FieldUtils.getFieldValue(instance, "exampleField");
System.out.println("Original value: " + originalValue);  // Output: Original value: Original Value

// Set a new value using setFieldValue
String previousValue = FieldUtils.setFieldValue(instance, "exampleField", "New Value");
System.out.println("Previous value: " + previousValue);  // Output: Previous value: Original Value
System.out.println("Updated value: " + FieldUtils.getFieldValue(instance, "exampleField"));
// Output: Updated value: New Value
}</pre>

#### `setFieldValue`

```java
public static <V> V setFieldValue(Object instance, Field field, V value)
```

Sets the value of the specified `Field` in the given object instance.



This method accesses and modifies the field's value using reflection. If the field is not accessible,
an attempt will be made to make it accessible. If access fails, an exception will be thrown.

### Example Usage
<pre>`class Example {
    private String exampleField = "Initial Value";
`

Example instance = new Example();
Field field = FieldUtils.findField(instance, "exampleField");

// Get the original value
String originalValue = FieldUtils.getFieldValue(instance, field);
System.out.println("Original value: " + originalValue);  // Output: Original value: Initial Value

// Set a new value using setFieldValue
String previousValue = FieldUtils.setFieldValue(instance, field, "Updated Value");
System.out.println("Previous value: " + previousValue);  // Output: Previous value: Initial Value
System.out.println("New value: " + FieldUtils.getFieldValue(instance, field));  // Output: New value: Updated Value
}</pre>

#### Handling Null Fields

<pre>`Field nullField = null;
String previousValue = FieldUtils.setFieldValue(instance, nullField, "New Value");
System.out.println("Previous value: " + previousValue);  // Output: Previous value: null
`</pre>

#### `assertFieldMatchType`

```java
public static void assertFieldMatchType(Object instance, String fieldName, Class<?> expectedType)
```

Asserts that the type of the specified field in the given object or class matches or is a subtype of the expected type.



This method is useful when validating field types at runtime, especially when working with reflection-based operations,
such as injection frameworks, dynamic proxies, or generic utilities.

### Example Usage
<pre>`class Example {
    private String testField;
`

Example instance = new Example();
FieldUtils.assertFieldMatchType(instance, "testField", CharSequence.class);
// This will pass because String is a subclass of CharSequence
}</pre>

#### Failure Case

<pre>`try {
    FieldUtils.assertFieldMatchType(instance, "testField", Integer.class);
` catch (IllegalArgumentException e) {
    System.out.println("Caught exception: " + e.getMessage());
    // Output: Caught exception: The type['java.lang.String'] of field['testField'] in Class['Example'] can't match expected type['java.lang.Integer']
}
}</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
