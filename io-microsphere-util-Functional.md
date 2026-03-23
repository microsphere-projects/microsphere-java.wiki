# Functional

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/Functional.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/Functional.java)

## Overview

A fluent API utility class for performing chained operations on a value of type `V`.



This class allows for conditional processing (`#on(Predicate)`), value transformation (`#as(Function)`),
and side-effect execution (`#apply(Consumer)`) in a fluent and readable manner.




The state of the object is not thread-safe due to the mutable internal state tracking (e.g., matched).
It's designed for single-threaded use or must be externally synchronized when used concurrently.


### Example Usage
<pre>`// Example 1: Conditional mapping
String result = Functional.value("Hello")
    .on(s -> s.length() > 3)
    .as(String::toUpperCase)
    .value();

// Example 2: Conditional side effect
Functional.value(42)
    .on(n -> n > 40)
    .apply(n -> System.out.println("Value is: " + n));

// Example 3: Named functional operation
Functional.of("user", user)
    .on(u -> u.isActive())
    .as(User::getName)
    .apply(name -> System.out.println("Active user: " + name));
`</pre>

### Declaration

```java
public class Functional<V>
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

```java
// Example 1: Conditional mapping
String result = Functional.value("Hello")
    .on(s -> s.length() > 3)
    .as(String::toUpperCase)
    .value();

// Example 2: Conditional side effect
Functional.value(42)
    .on(n -> n > 40)
    .apply(n -> System.out.println("Value is: " + n));

// Example 3: Named functional operation
Functional.of("user", user)
    .on(u -> u.isActive())
    .as(User::getName)
    .apply(name -> System.out.println("Active user: " + name));
```

### Method Examples

#### `on`

```java
// Subclass creating a named Functional wrapper
  Functional<String> func = new Functional<>("greeting", "Hello, World!");
```

```java
Functional.value("microsphere")
      .on(s -> s.startsWith("micro"))
      .apply(s -> System.out.println("Matched: " + s));
```

#### `as`

```java
Functional<Integer> length = Functional.value("Hello")
      .on(s -> s.length() > 3)
      .as(String::length);
```

#### `apply`

```java
Functional.value(99)
      .on(n -> n > 50)
      .apply(n -> System.out.println("Large number: " + n));
```

#### `value`

```java
Functional<Long> timestamp = Functional.value(System::currentTimeMillis);
  timestamp.on(t -> t > 0L)
      .apply(t -> System.out.println("Current time: " + t));
```

#### `value`

```java
Functional.value("Hello, World!")
      .on(s -> !s.isEmpty())
      .as(String::toUpperCase)
      .apply(s -> System.out.println(s));
```

#### `of`

```java
Functional<List<String>> items = Functional.of("inventory", () -> fetchItems());
  items.on(list -> !list.isEmpty())
      .apply(list -> System.out.println("Items count: " + list.size()));
```

#### `of`

```java
Functional.of("user-email", user.getEmail())
      .on(email -> email.contains("@"))
      .as(String::toLowerCase)
      .apply(email -> sendNotification(email));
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
import io.microsphere.util.Functional;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `on` | Constructs a new `Functional` instance with the given name and value. |
| `as` | Transforms the current value using the given `Function` and returns a new `Functional` |
| `apply` | Applies the given `Consumer` to the current value as a terminal operation. |
| `value` | Creates an unnamed `Functional` instance whose value is obtained from the given |
| `value` | Creates an unnamed `Functional` instance wrapping the given value. |
| `of` | Creates a named `Functional` instance whose value is obtained from the given |
| `of` | Creates a named `Functional` instance wrapping the given value. The name is useful |

### Method Details

#### `on`

```java
public Functional<V> on(Predicate<? super V> predicate)
```

Constructs a new `Functional` instance with the given name and value.

### Example Usage
<pre>`// Subclass creating a named Functional wrapper
  Functional func = new Functional<>("greeting", "Hello, World!");
`</pre>

*Since: 1.0.0*

#### `as`

```java
public <R> Functional<R> as(Function<V, R> function)
```

Transforms the current value using the given `Function` and returns a new `Functional`
wrapping the result. If the previous `#on(Predicate)` did not match, the transformation
is skipped and this instance is returned as-is.

### Example Usage
<pre>`Functional length = Functional.value("Hello")
      .on(s -> s.length() > 3)
      .as(String::length);
`</pre>

*Since: 1.0.0*

#### `apply`

```java
public void apply(Consumer<V> valueConsumer)
```

Applies the given `Consumer` to the current value as a terminal operation.
If the previous `#on(Predicate)` did not match, the consumer is not invoked.

### Example Usage
<pre>`Functional.value(99)
      .on(n -> n > 50)
      .apply(n -> System.out.println("Large number: " + n));
`</pre>

*Since: 1.0.0*

#### `value`

```java
public static <V> Functional<V> value(Supplier<V> valueSupplier)
```

Creates an unnamed `Functional` instance whose value is obtained from the given
`Supplier`. The supplier is evaluated immediately.

### Example Usage
<pre>`Functional timestamp = Functional.value(System::currentTimeMillis);
  timestamp.on(t -> t > 0L)
      .apply(t -> System.out.println("Current time: " + t));
`</pre>

*Since: 1.0.0*

#### `value`

```java
public static <V> Functional<V> value(V value)
```

Creates an unnamed `Functional` instance wrapping the given value.

### Example Usage
<pre>`Functional.value("Hello, World!")
      .on(s -> !s.isEmpty())
      .as(String::toUpperCase)
      .apply(s -> System.out.println(s));
`</pre>

*Since: 1.0.0*

#### `of`

```java
public static <V> Functional<V> of(String name, Supplier<V> valueSupplier)
```

Creates a named `Functional` instance whose value is obtained from the given
`Supplier`. The supplier is evaluated immediately. The name is useful for
debugging and identification in `#toString()`.

### Example Usage
<pre>`Functional> items = Functional.of("inventory", () -> fetchItems());
  items.on(list -> !list.isEmpty())
      .apply(list -> System.out.println("Items count: " + list.size()));
`</pre>

*Since: 1.0.0*

#### `of`

```java
public static <V> Functional<V> of(String name, V value)
```

Creates a named `Functional` instance wrapping the given value. The name is useful
for debugging and identification in `#toString()`.

### Example Usage
<pre>`Functional.of("user-email", user.getEmail())
      .on(email -> email.contains("@"))
      .as(String::toLowerCase)
      .apply(email -> sendNotification(email));
`</pre>

*Since: 1.0.0*

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
