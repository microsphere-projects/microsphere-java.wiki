# JSONException

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.json`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/json/JSONException.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/json/JSONException.java)

## Overview

Thrown to indicate a problem with the JSON API. Such problems include:

- Attempts to parse or construct malformed documents
- Use of null as a name
- Use of numeric types not available to JSON, such as `Double#isNaN() NaNs` or
`Double#isInfinite() infinities`.
- Lookups using an out of range index or nonexistent name
- Type mismatches on lookups




Although this is a checked exception, it is rarely recoverable. Most callers should
simply wrap this exception in an unchecked exception and rethrow: <pre class="code">
    public JSONArray toJSONObject() {
    try {
        JSONObject result = new JSONObject();
        ...
    } catch (JSONException e) {
        throw new RuntimeException(e);
    }
}</pre>

### Declaration

```java
public class JSONException extends Exception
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
import io.microsphere.json.JSONException;
```

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
