# Compatible

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/Compatible.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/Compatible.java)

## Overview

A utility class to conditionally execute logic based on version comparison.



`Compatible` allows defining conditional logic that is executed only if the current version meets a specified
condition relative to another version. It supports common version comparison operations such as equal to, greater than,
less than, and their inclusive counterparts.

### Example Usage

#### Example 1: Basic Usage
<pre>`Version currentVersion = Version.of("1.2.3");
Compatible compatible = new Compatible<>(currentVersion, v -> "Matched Condition");

// Execute logic only if current version is greater than "1.2.0"
Optional result = compatible.on(">", "1.2.0", v -> "Executed").call();
System.out.println(result.orElse("Not Matched")); // Output: Executed
`</pre>

#### Example 2: Chaining Conditions
<pre>`Version currentVersion = Version.of("2.0.0");
Compatible base = new Compatible<>(currentVersion, null);

// Apply multiple conditions in sequence
Optional result = base
    .on(" "Older")
    .on("==", "2.0.0", v -> "Exact Match")
    .on(">=", "2.0.0", v -> "At least 2.0.0")
    .call();

System.out.println(result.orElse("No condition matched")); // Output: Exact Match
`</pre>

#### Example 3: Using with Class-based Version
<pre>`// Automatically fetches version from the manifest of the JAR containing MyComponent.class
Compatible compatibilityCheck = Compatible.of(MyComponent.class);

boolean isSupported = compatibilityCheck
    .on(">=", "1.5.0", v -> true)
    .on(" false)
    .get() != null;

System.out.println("Feature supported: " + isSupported);
`</pre>

### Declaration

```java
public class Compatible<T, R>
```

## Version Information

- **Introduced in:** `0.3.23-SNAPSHOT` (current)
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

### Example 1

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Matched Condition");

// Execute logic only if current version is greater than "1.2.0"
Optional<String> result = compatible.on(">", "1.2.0", v -> "Executed").call();
System.out.println(result.orElse("Not Matched")); // Output: Executed
```

### Example 2

```java
Version currentVersion = Version.of("2.0.0");
Compatible<Void, String> base = new Compatible<>(currentVersion, null);

// Apply multiple conditions in sequence
Optional<String> result = base
    .on("<", "1.9.0", v -> "Older")
    .on("==", "2.0.0", v -> "Exact Match")
    .on(">=", "2.0.0", v -> "At least 2.0.0")
    .call();

System.out.println(result.orElse("No condition matched")); // Output: Exact Match
```

### Example 3

```java
// Automatically fetches version from the manifest of the JAR containing MyComponent.class
Compatible<MyComponent, Boolean> compatibilityCheck = Compatible.of(MyComponent.class);

boolean isSupported = compatibilityCheck
    .on(">=", "1.5.0", v -> true)
    .on("<", "1.5.0", v -> false)
    .get() != null;

System.out.println("Feature supported: " + isSupported);
```

### Method Examples

#### `call`

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Execute logic only if current version is greater than "1.2.0"
Optional<String> result = compatible.on(">", "1.2.0", v -> "Condition Matched").call();
System.out.println(result.orElse("No Match")); // Output: Condition Matched
```

```java
// Automatically fetches version from the manifest of the JAR containing MyComponent.class
Compatible<MyComponent, Boolean> compatibilityCheck = Compatible.of(MyComponent.class);

boolean isSupported = compatibilityCheck
    .on(">=", "1.5.0", v -> true)
    .on("<", "1.5.0", v -> false)
    .get() != null;

System.out.println("Feature supported: " + isSupported); // Output: Feature supported: true (if version >= 1.5.0)
```

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Execute logic only if current version is greater than "1.2.0"
Optional<String> result = compatible.on(">", "1.2.0", v -> "Condition Matched").call();
System.out.println(result.orElse("No Match")); // Output: Condition Matched
```

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Execute logic only if current version is greater than "1.2.0"
Optional<String> result = compatible.on(Operator.GT, Version.of("1.2.0"), v -> "Condition Matched").call();
System.out.println(result.orElse("No Match")); // Output: Condition Matched
```

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Execute logic only if current version is greater than "1.2.0"
Optional<String> result = compatible.on(">", "1.2.0", v -> "Condition Matched").call();
System.out.println(result.orElse("No Match")); // Output: Condition Matched
```

#### `accept`

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Process the result if the condition matches
compatible.on(">", "1.2.0", v -> "Condition Matched")
          .accept(result -> System.out.println("Result: " + result)); // Output: Result: Condition Matched
```

#### `get`

```java
Version currentVersion = Version.of("1.2.3");
Compatible<Void, String> compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Get the result directly if the condition matches
String result = compatible.on(">", "1.2.0", v -> "Condition Matched").get();
System.out.println(result); // Output: Condition Matched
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
import io.microsphere.util.Compatible;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `call` | Constructs a `Compatible` instance with the specified version and conditional function. |
| `accept` | Accepts a consumer to process the result of the conditional function if a matching condition was found. |
| `get` | Retrieves the result of the conditional function if a matching condition was found. |

### Method Details

#### `call`

```java
public Optional<R> call()
```

Constructs a `Compatible` instance with the specified version and conditional function.



This constructor initializes a `Compatible` object with a given version and a function
that defines the logic to execute when a version condition is satisfied. The conditional function
is applied only if the version meets the criteria defined in subsequent `#on(String, String, Function)`
or `#on(Operator, Version, Function)` calls.

### Example Usage
<pre>`Version currentVersion = Version.of("1.2.3");
Compatible compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Execute logic only if current version is greater than "1.2.0"
Optional result = compatible.on(">", "1.2.0", v -> "Condition Matched").call();
System.out.println(result.orElse("No Match")); // Output: Condition Matched
`</pre>

#### `accept`

```java
public void accept(@Nonnull Consumer<R> resultConsumer)
```

Accepts a consumer to process the result of the conditional function if a matching condition was found.
This method is useful for side-effect operations such as logging or updating state based on the result.



If a condition matches and the conditional function produces a result, the provided `Consumer`
will be invoked with that result. If no condition matches or no function is defined, the consumer is not called.

### Example Usage
<pre>`Version currentVersion = Version.of("1.2.3");
Compatible compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Process the result if the condition matches
compatible.on(">", "1.2.0", v -> "Condition Matched")
          .accept(result -> System.out.println("Result: " + result)); // Output: Result: Condition Matched
`</pre>

#### `get`

```java
public R get()
```

Retrieves the result of the conditional function if a matching condition was found.
If no condition matches or no function is defined, returns `null`.



This method is a convenience wrapper around `#call()` that directly returns
the result instead of wrapping it in an `Optional`. It is useful when you are
certain that a condition will match and want to avoid handling `Optional`.

### Example Usage
<pre>`Version currentVersion = Version.of("1.2.3");
Compatible compatible = new Compatible<>(currentVersion, v -> "Default Result");

// Get the result directly if the condition matches
String result = compatible.on(">", "1.2.0", v -> "Condition Matched").get();
System.out.println(result); // Output: Condition Matched
`</pre>

## See Also

- `Version`
- `Operator`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
