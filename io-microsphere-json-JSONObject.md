# JSONObject

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.json`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/json/JSONObject.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/json/JSONObject.java)

## Overview

A modifiable set of name/value mappings. Names are unique, non-null strings. Values may
be any mix of `JSONObject JSONObjects`, `JSONArray JSONArrays`, Strings,
Booleans, Integers, Longs, Doubles, or the special sentinel value `#NULL`.



This class provides methods to store and retrieve values by their associated names,
with support for type coercion when accessing values. It also includes functionality
for converting the object to and from JSON formatted strings.


### Example Usage
<pre>`// Creating a new JSONObject and adding key-value pairs
JSONObject obj = new JSONObject();
obj.put("name", "Alice");
obj.put("age", 30);

// Retrieving values
String name = obj.getString("name"); // returns "Alice"
int age = obj.getInt("age");         // returns 30

// Using opt methods to provide default values
boolean isMember = obj.optBoolean("isMember", false); // returns false if not present

// Converting to JSON string
String jsonStr = obj.toString(); // {"name":"Alice","age":30`

// Parsing from JSON string
String inputJson = "{\"city\":\"New York\",\"population\":8175133}";
JSONObject parsedObj = new JSONObject(inputJson);
String city = parsedObj.getString("city"); // "New York"
}</pre>

### Declaration

```java
public class JSONObject
```

## Version Information

- **Introduced in:** `0.3.34-SNAPSHOT` (current)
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
// Creating a new JSONObject and adding key-value pairs
JSONObject obj = new JSONObject();
obj.put("name", "Alice");
obj.put("age", 30);

// Retrieving values
String name = obj.getString("name"); // returns "Alice"
int age = obj.getInt("age");         // returns 30

// Using opt methods to provide default values
boolean isMember = obj.optBoolean("isMember", false); // returns false if not present

// Converting to JSON string
String jsonStr = obj.toString(); // {"name":"Alice","age":30}

// Parsing from JSON string
String inputJson = "{\"city\":\"New York\",\"population\":8175133}";
JSONObject parsedObj = new JSONObject(inputJson);
String city = parsedObj.getString("city"); // "New York"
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
import io.microsphere.json.JSONObject;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `length` | A sentinel value used to explicitly define a name with no value. Unlike |
| `put` | Maps `name` to `value`, clobbering any existing name/value mapping with |
| `put` | Maps `name` to `value`, clobbering any existing name/value mapping with |
| `put` | Maps `name` to `value`, clobbering any existing name/value mapping with |
| `put` | Maps `name` to `value`, clobbering any existing name/value mapping with |
| `put` | Maps `name` to `value`, clobbering any existing name/value mapping with |
| `putOpt` | Equivalent to `put(name, value)` when both parameters are non-null; does |
| `accumulate` | Appends `value` to the array already mapped to `name`. If this object |
| `remove` | Removes the named mapping if it exists; does nothing otherwise. |
| `isNull` | Returns true if this object has no mapping for `name` or if it has a mapping |
| `has` | Returns true if this object has a mapping for `name`. The mapping may be |
| `get` | Returns the value mapped by `name`. |
| `opt` | Returns the value mapped by `name`, or null if no such mapping exists. |
| `getBoolean` | Returns the value mapped by `name` if it exists and is a boolean or can be |
| `optBoolean` | Returns the value mapped by `name` if it exists and is a boolean or can be |
| `optBoolean` | Returns the value mapped by `name` if it exists and is a boolean or can be |
| `getDouble` | Returns the value mapped by `name` if it exists and is a double or can be |
| `optDouble` | Returns the value mapped by `name` if it exists and is a double or can be |
| `optDouble` | Returns the value mapped by `name` if it exists and is a double or can be |
| `getInt` | Returns the value mapped by `name` if it exists and is an int or can be |

### Method Details

#### `length`

```java
public int length()
```

A sentinel value used to explicitly define a name with no value. Unlike
`null`, names with this value:

- show up in the `#names` array
- show up in the `#keys` iterator
- return `true` for `#has(String)`
- do not throw on `#get(String)`
- are included in the encoded JSON string.




This value violates the general contract of `Object#equals` by returning true
when compared to `null`. Its `#toString` method returns "null".
/
public static final Object NULL = new Object() {

#### `put`

```java
public JSONObject put(String name, boolean value)
```

Maps `name` to `value`, clobbering any existing name/value mapping with
the same name.

#### `put`

```java
public JSONObject put(String name, double value)
```

Maps `name` to `value`, clobbering any existing name/value mapping with
the same name.

#### `put`

```java
public JSONObject put(String name, int value)
```

Maps `name` to `value`, clobbering any existing name/value mapping with
the same name.

#### `put`

```java
public JSONObject put(String name, long value)
```

Maps `name` to `value`, clobbering any existing name/value mapping with
the same name.

#### `put`

```java
public JSONObject put(String name, Object value)
```

Maps `name` to `value`, clobbering any existing name/value mapping with
the same name. If the value is `null`, any existing mapping for `name`
is removed.

#### `putOpt`

```java
public JSONObject putOpt(String name, Object value)
```

Equivalent to `put(name, value)` when both parameters are non-null; does
nothing otherwise.

#### `accumulate`

```java
public JSONObject accumulate(String name, Object value)
```

Appends `value` to the array already mapped to `name`. If this object
has no mapping for `name`, this inserts a new mapping. If the mapping exists
but its value is not an array, the existing and new values are inserted in order
into a new array which is itself mapped to `name`. In aggregate, this allows
values to be added to a mapping one at a time.

#### `remove`

```java
public Object remove(String name)
```

Removes the named mapping if it exists; does nothing otherwise.

#### `isNull`

```java
public boolean isNull(String name)
```

Returns true if this object has no mapping for `name` or if it has a mapping
whose value is `#NULL`.

#### `has`

```java
public boolean has(String name)
```

Returns true if this object has a mapping for `name`. The mapping may be
`#NULL`.

#### `opt`

```java
public Object opt(String name)
```

Returns the value mapped by `name`, or null if no such mapping exists.

#### `getBoolean`

```java
public boolean getBoolean(String name)
```

Returns the value mapped by `name` if it exists and is a boolean or can be
coerced to a boolean.

#### `optBoolean`

```java
public boolean optBoolean(String name)
```

Returns the value mapped by `name` if it exists and is a boolean or can be
coerced to a boolean. Returns false otherwise.

#### `optBoolean`

```java
public boolean optBoolean(String name, boolean fallback)
```

Returns the value mapped by `name` if it exists and is a boolean or can be
coerced to a boolean. Returns `fallback` otherwise.

#### `getDouble`

```java
public double getDouble(String name)
```

Returns the value mapped by `name` if it exists and is a double or can be
coerced to a double.

#### `optDouble`

```java
public double optDouble(String name)
```

Returns the value mapped by `name` if it exists and is a double or can be
coerced to a double. Returns `NaN` otherwise.

#### `optDouble`

```java
public double optDouble(String name, double fallback)
```

Returns the value mapped by `name` if it exists and is a double or can be
coerced to a double. Returns `fallback` otherwise.

#### `getInt`

```java
public int getInt(String name)
```

Returns the value mapped by `name` if it exists and is an int or can be
coerced to an int.

## See Also

- `JSONArray`
- `JSONTokener`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
