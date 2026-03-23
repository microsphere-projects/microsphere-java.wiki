# Configurer

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/Configurer.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/Configurer.java)

## Overview

A fluent configuration utility for applying conditional operations on a value of type `T`.



The `Configurer` class provides a builder-style API to configure and manipulate values,
with support for comparison, predicate checks, type conversion, and application of consumer actions.
It is designed to be non-thread-safe and intended for single-thread usage.


### Key Features

    - Value initialization with static factory methods.
    - Conditional comparison to detect changes in value.
    - Predicate-based filtering to control flow based on the current value.
    - Type conversion using functional interfaces.
    - Consumer application to perform side effects on the final value.
    - Detailed logging of each operation for traceability.


### Example Usage

#### Basic Configuration Flow
<pre>`Configurer.configure("timeout", 30)
          .compare(25)
          .on(value -> value > 0)
          .as(value -> value * 1000)
          .apply(value -> System.setProperty("timeout.ms", String.valueOf(value)));
`</pre>

#### Chaining Multiple Operations
<pre>`Configurer.configure(() -> System.getenv("DEBUG_MODE"))
          .on(mode -> "true".equalsIgnoreCase(mode))
          .as(Boolean::valueOf)
          .apply(enabled -> logger.info("Debug mode is enabled: {`", enabled));
}</pre>

#### Discarding or Filtering Values
<pre>`Configurer.configure("username", () -> System.getProperty("user.name"))
          .on(name -> name.length() > 3)
          .apply(name -> System.out.println("Welcome, " + name));
`</pre>




In the above example, if the username length is less than or equal to 3, the value will be discarded,
and no action will be taken.

### Declaration

```java
public class Configurer<T>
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
Configurer.configure("timeout", 30)
          .compare(25)
          .on(value -> value > 0)
          .as(value -> value * 1000)
          .apply(value -> System.setProperty("timeout.ms", String.valueOf(value)));
```

### Example 2

```java
Configurer.configure(() -> System.getenv("DEBUG_MODE"))
          .on(mode -> "true".equalsIgnoreCase(mode))
          .as(Boolean::valueOf)
          .apply(enabled -> logger.info("Debug mode is enabled: {}", enabled));
```

### Example 3

```java
Configurer.configure("username", () -> System.getProperty("user.name"))
          .on(name -> name.length() > 3)
          .apply(name -> System.out.println("Welcome, " + name));
```

### Method Examples

#### `value`

```java
Configurer<Integer> configurer = new Configurer<>("timeout");
  configurer.value(30).apply(val -> System.out.println("Timeout: " + val));
```

```java
Configurer<String> configurer = new Configurer<>(() -> System.getenv("SERVICE_URL"));
  configurer.on(Objects::nonNull).apply(url -> System.out.println("URL: " + url));
```

```java
Configurer<Integer> configurer = new Configurer<>(5000);
  configurer.on(val -> val > 0).apply(val -> System.out.println("Timeout ms: " + val));
```

```java
Configurer<String> configurer = new Configurer<>("db.host", () -> System.getProperty("db.host"));
  configurer.on(Objects::nonNull).apply(host -> connectTo(host));
```

```java
Configurer<Integer> configurer = new Configurer<>("retryCount", 3);
  configurer.on(val -> val >= 0)
            .apply(val -> System.out.println("Retries set to: " + val));
```

```java
Configurer.configure("timeout")
            .value(30)
            .apply(val -> System.out.println("Timeout: " + val));
```

#### `value`

```java
Configurer.configure("serviceUrl")
            .value(() -> System.getProperty("service.url", "http://localhost:8080"))
            .apply(url -> System.out.println("Service URL: " + url));
```

#### `compare`

```java
Configurer.configure("maxConnections", 100)
            .compare(() -> loadPreviousMaxConnections())
            .apply(val -> updateConnectionPool(val));
```

#### `compare`

```java
Configurer.configure("retryCount", 3)
            .compare(3)
            .apply(val -> System.out.println("Retry count changed to: " + val));
  // Nothing is printed because the value has not changed
```

#### `on`

```java
Configurer.configure("timeout", 30)
            .on(val -> val > 0 && val <= 300)
            .apply(val -> System.out.println("Valid timeout: " + val));
```

#### `as`

```java
Configurer.configure("timeout", "5000")
            .as(Integer::parseInt)
            .on(ms -> ms > 0)
            .apply(ms -> httpClient.setReadTimeout(ms));
```

#### `apply`

```java
Configurer.configure("maxPoolSize", 20)
            .compare(10)
            .on(val -> val > 0)
            .apply(val -> dataSource.setMaxPoolSize(val));
```

#### `configure`

```java
Configurer.<Integer>configure("connectionTimeout")
            .value(5000)
            .on(val -> val > 0)
            .apply(val -> client.setConnectionTimeout(val));
```

#### `configure`

```java
Configurer.configure("retryCount", 3)
            .compare(previousRetryCount)
            .on(val -> val >= 0 && val <= 10)
            .apply(val -> retryPolicy.setMaxRetries(val));
```

#### `configure`

```java
Configurer.configure("cacheSize", () -> Integer.getInteger("cache.size", 256))
            .on(size -> size > 0)
            .apply(size -> cacheManager.resize(size));
```

#### `configure`

```java
Configurer.configure(Duration.ofSeconds(30))
            .as(Duration::toMillis)
            .apply(ms -> httpClient.setReadTimeout(ms));
```

#### `configure`

```java
Configurer.configure(() -> System.getenv("LOG_LEVEL"))
            .on(level -> level != null && !level.isEmpty())
            .apply(level -> loggerConfig.setLevel(level));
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
import io.microsphere.util.Configurer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `value` | Constructs a `Configurer` with the specified name and no initial value. |
| `value` | Creates a new `Configurer` with the same name and a value eagerly resolved |
| `compare` | Compares the current value with a value resolved from the given `Supplier`. |
| `compare` | Compares the current value with the given value. If both values are equal, the current |
| `on` | Filters the current value using the given `Predicate`. If the predicate evaluates |
| `as` | Converts the current value to a new type using the given `Function`. |
| `apply` | Terminal operation that applies the given `Consumer` to the current value if it is |
| `configure` | Creates a new `Configurer` with the specified name and no initial value. |
| `configure` | Creates a new `Configurer` with the specified name and initial value. |
| `configure` | Creates a new `Configurer` with the specified name and a value eagerly resolved |
| `configure` | Creates a new unnamed `Configurer` with the specified value. |
| `configure` | Creates a new unnamed `Configurer` with a value eagerly resolved from the given |

### Method Details

#### `value`

```java
public <T> Configurer<T> value(T value)
```

Constructs a `Configurer` with the specified name and no initial value.
The value can be set later using `#value(Object)` or `#value(Supplier)`.

### Example Usage
<pre>`Configurer configurer = new Configurer<>("timeout");
  configurer.value(30).apply(val -> System.out.println("Timeout: " + val));
`</pre>

*Since: 1.0.0*

#### `value`

```java
public <T> Configurer<T> value(Supplier<T> valueSupplier)
```

Creates a new `Configurer` with the same name and a value eagerly resolved
from the given `Supplier`, replacing the current configuration value.

### Example Usage
<pre>`Configurer.configure("serviceUrl")
            .value(() -> System.getProperty("service.url", "http://localhost:8080"))
            .apply(url -> System.out.println("Service URL: " + url));
`</pre>

*Since: 1.0.0*

#### `compare`

```java
public Configurer<T> compare(Supplier<T> comparedValueSupplier)
```

Compares the current value with a value resolved from the given `Supplier`.
If the current value equals the compared value, the current value is discarded (set to `null`)
to indicate that no change has occurred.

### Example Usage
<pre>`Configurer.configure("maxConnections", 100)
            .compare(() -> loadPreviousMaxConnections())
            .apply(val -> updateConnectionPool(val));
`</pre>

*Since: 1.0.0*

#### `compare`

```java
public Configurer<T> compare(T comparedValue)
```

Compares the current value with the given value. If both values are equal, the current
value is discarded (set to `null`) to indicate that no configuration change occurred.
This is useful for avoiding unnecessary updates when the value has not changed.

### Example Usage
<pre>`Configurer.configure("retryCount", 3)
            .compare(3)
            .apply(val -> System.out.println("Retry count changed to: " + val));
  // Nothing is printed because the value has not changed
`</pre>

*Since: 1.0.0*

#### `on`

```java
public Configurer<T> on(Predicate<? super T> predicate)
```

Filters the current value using the given `Predicate`. If the predicate evaluates
to `false`, the current value is discarded (set to `null`) and subsequent
operations in the chain will be skipped.

### Example Usage
<pre>`Configurer.configure("timeout", 30)
            .on(val -> val > 0 && val  System.out.println("Valid timeout: " + val));
`</pre>

*Since: 1.0.0*

#### `as`

```java
public <R> Configurer<R> as(Function<T, R> function)
```

Converts the current value to a new type using the given `Function`.
If the current value is `null` or the function returns `null`,
the resulting configurer will hold a `null` value.

### Example Usage
<pre>`Configurer.configure("timeout", "5000")
            .as(Integer::parseInt)
            .on(ms -> ms > 0)
            .apply(ms -> httpClient.setReadTimeout(ms));
`</pre>

*Since: 1.0.0*

#### `apply`

```java
public void apply(Consumer<T> valueConsumer)
```

Terminal operation that applies the given `Consumer` to the current value if it is
non-`null`. If the value has been discarded by a prior `#compare` or `#on`
operation, the consumer is not invoked. This method always logs the outcome.

### Example Usage
<pre>`Configurer.configure("maxPoolSize", 20)
            .compare(10)
            .on(val -> val > 0)
            .apply(val -> dataSource.setMaxPoolSize(val));
`</pre>

*Since: 1.0.0*

#### `configure`

```java
public static <T> Configurer<T> configure(String name)
```

Creates a new `Configurer` with the specified name and no initial value.
The value can be set later using `#value(Object)` or `#value(Supplier)`.

### Example Usage
<pre>`Configurer.configure("connectionTimeout")
            .value(5000)
            .on(val -> val > 0)
            .apply(val -> client.setConnectionTimeout(val));
`</pre>

*Since: 1.0.0*

#### `configure`

```java
public static <T> Configurer<T> configure(String name, T value)
```

Creates a new `Configurer` with the specified name and initial value.

### Example Usage
<pre>`Configurer.configure("retryCount", 3)
            .compare(previousRetryCount)
            .on(val -> val >= 0 && val  retryPolicy.setMaxRetries(val));
`</pre>

*Since: 1.0.0*

#### `configure`

```java
public static <T> Configurer<T> configure(String name, Supplier<T> valueSupplier)
```

Creates a new `Configurer` with the specified name and a value eagerly resolved
from the given `Supplier`.

### Example Usage
<pre>`Configurer.configure("cacheSize", () -> Integer.getInteger("cache.size", 256))
            .on(size -> size > 0)
            .apply(size -> cacheManager.resize(size));
`</pre>

*Since: 1.0.0*

#### `configure`

```java
public static <T> Configurer<T> configure(T value)
```

Creates a new unnamed `Configurer` with the specified value.

### Example Usage
<pre>`Configurer.configure(Duration.ofSeconds(30))
            .as(Duration::toMillis)
            .apply(ms -> httpClient.setReadTimeout(ms));
`</pre>

*Since: 1.0.0*

#### `configure`

```java
public static <T> Configurer<T> configure(Supplier<T> valueSupplier)
```

Creates a new unnamed `Configurer` with a value eagerly resolved from the given
`Supplier`.

### Example Usage
<pre>`Configurer.configure(() -> System.getenv("LOG_LEVEL"))
            .on(level -> level != null && !level.isEmpty())
            .apply(level -> loggerConfig.setLevel(level));
`</pre>

*Since: 1.0.0*

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
