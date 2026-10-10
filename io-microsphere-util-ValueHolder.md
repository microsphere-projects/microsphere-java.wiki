# ValueHolder

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ValueHolder.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ValueHolder.java)

## Overview

A container class to hold a mutable value of any type. This class is not thread-safe.



It provides methods to set, get, and reset the value, as well as utility methods like
`#equals(Object)`, `#hashCode()`, and `#toString()` for general usage.

### Example Usage
<pre>`// Create an empty ValueHolder for String type
ValueHolder stringHolder = new ValueHolder<>();
stringHolder.setValue("Hello");
System.out.println(stringHolder.getValue());  // Output: Hello

// Create a ValueHolder with an initial value using factory method
ValueHolder intHolder = ValueHolder.of(123);
System.out.println(intHolder.getValue());     // Output: 123

// Reset the value back to null
intHolder.reset();
System.out.println(intHolder.getValue());     // Output: null
`</pre>

### Declaration

```java
public class ValueHolder<V>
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

```java
// Create an empty ValueHolder for String type
ValueHolder<String> stringHolder = new ValueHolder<>();
stringHolder.setValue("Hello");
System.out.println(stringHolder.getValue());  // Output: Hello

// Create a ValueHolder with an initial value using factory method
ValueHolder<Integer> intHolder = ValueHolder.of(123);
System.out.println(intHolder.getValue());     // Output: 123

// Reset the value back to null
intHolder.reset();
System.out.println(intHolder.getValue());     // Output: null
```

### Method Examples

#### `getValue`

```java
ValueHolder<String> holder = new ValueHolder<>();
  System.out.println(holder.getValue()); // Output: null
```

```java
ValueHolder<Integer> holder = new ValueHolder<>(42);
  System.out.println(holder.getValue()); // Output: 42
```

```java
ValueHolder<String> holder = ValueHolder.of("Hello");
  String value = holder.getValue(); // "Hello"
```

#### `setValue`

```java
ValueHolder<Double> holder = new ValueHolder<>();
  holder.setValue(3.14);
  System.out.println(holder.getValue()); // Output: 3.14
```

#### `reset`

```java
ValueHolder<String> holder = ValueHolder.of("data");
  holder.reset();
  System.out.println(holder.getValue()); // Output: null
```

#### `of`

```java
ValueHolder<String> holder = ValueHolder.of("Hello World");
  System.out.println(holder.getValue()); // Output: Hello World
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
import io.microsphere.util.ValueHolder;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getValue` | Constructs an empty `ValueHolder` with a `null` initial value. |
| `setValue` | Sets the held value to the specified value. |
| `reset` | Resets the held value to `null`. |
| `of` | Creates a new `ValueHolder` containing the specified value. |

### Method Details

#### `getValue`

```java
public V getValue()
```

Constructs an empty `ValueHolder` with a `null` initial value.

### Example Usage
<pre>`ValueHolder holder = new ValueHolder<>();
  System.out.println(holder.getValue()); // Output: null
`</pre>

/
public ValueHolder() {
}

/**
Constructs a `ValueHolder` with the specified initial value.

### Example Usage
<pre>`ValueHolder holder = new ValueHolder<>(42);
  System.out.println(holder.getValue()); // Output: 42
`</pre>

#### `setValue`

```java
public void setValue(@Nullable V value)
```

Sets the held value to the specified value.

### Example Usage
<pre>`ValueHolder holder = new ValueHolder<>();
  holder.setValue(3.14);
  System.out.println(holder.getValue()); // Output: 3.14
`</pre>

#### `reset`

```java
public void reset()
```

Resets the held value to `null`.

### Example Usage
<pre>`ValueHolder holder = ValueHolder.of("data");
  holder.reset();
  System.out.println(holder.getValue()); // Output: null
`</pre>

#### `of`

```java
public static <V> ValueHolder<V> of(@Nullable V value)
```

Creates a new `ValueHolder` containing the specified value.

### Example Usage
<pre>`ValueHolder holder = ValueHolder.of("Hello World");
  System.out.println(holder.getValue()); // Output: Hello World
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
