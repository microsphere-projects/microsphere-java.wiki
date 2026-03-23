# ClassLoaderUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ClassLoaderUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ClassLoaderUtils.java)

## Overview

`ClassLoader` Utility

### Declaration

```java
public abstract class ClassLoaderUtils implements Utils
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

#### `getLoadedClassCount`

```java
int loadedClassCount = ClassLoaderUtils.getLoadedClassCount();
System.out.println("Currently loaded classes: " + loadedClassCount);
```

#### `getUnloadedClassCount`

```java
long unloadedClassCount = ClassLoaderUtils.getUnloadedClassCount();
System.out.println("Total unloaded classes: " + unloadedClassCount);
```

#### `getTotalLoadedClassCount`

```java
long totalLoadedClassCount = ClassLoaderUtils.getTotalLoadedClassCount();
System.out.println("Total loaded classes: " + totalLoadedClassCount);
```

#### `isVerbose`

```java
boolean isVerbose = ClassLoaderUtils.isVerbose();
if (isVerbose) {
    System.out.println("JVM is running in verbose class loading mode.");
} else {
    System.out.println("Verbose class loading mode is disabled.");
}
```

#### `setVerbose`

```java
// Enable verbose class loading output
ClassLoaderUtils.setVerbose(true);

// Disable verbose class loading output
ClassLoaderUtils.setVerbose(false);
```

#### `getDefaultClassLoader`

```java
ClassLoader classLoader = ClassLoaderUtils.getDefaultClassLoader();
if (classLoader != null) {
    System.out.println("Using default ClassLoader: " + classLoader);
} else {
    System.out.println("No suitable ClassLoader found.");
}
```

#### `getClassLoader`

```java
ClassLoader cl = Thread.currentThread().getContextClassLoader();
  ClassLoader effective = ClassLoaderUtils.getDefaultClassLoader(cl);
  // If cl is null (bootstrap), effective will be the system ClassLoader
```

```java
// Case 1: Get ClassLoader from a known class
ClassLoader classLoader = ClassLoaderUtils.getClassLoader(MyClass.class);
System.out.println("ClassLoader for MyClass: " + classLoader);
```

```java
// Case 2: Get ClassLoader when no class is provided (uses caller's ClassLoader)
ClassLoader classLoader = ClassLoaderUtils.getClassLoader(null);
System.out.println("Default ClassLoader: " + classLoader);
```

#### `getCallerClassLoader`

```java
ClassLoader callerClassLoader = ClassLoaderUtils.getCallerClassLoader();
if (callerClassLoader != null) {
    System.out.println("Caller ClassLoader: " + callerClassLoader);
} else {
    System.out.println("Caller ClassLoader is not available.");
}
```

#### `findLoadedClasses`

```java
// Example 1: Find loaded classes with a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
Set<Class<?>> loadedClasses = ClassLoaderUtils.findLoadedClasses(classLoader, "com.example.ClassA", "com.example.ClassB");
System.out.println("Loaded Classes: " + loadedClasses);
```

```java
// Example 2: Use the default ClassLoader to find loaded classes
Set<Class<?>> loadedClasses = ClassLoaderUtils.findLoadedClasses(null, "com.example.ClassC", "com.example.ClassD");
System.out.println("Loaded Classes: " + loadedClasses);
```

#### `findLoadedClasses`

```java
// Example 1: Find loaded classes with a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
Iterable<String> classNames = Arrays.asList("com.example.ClassA", "com.example.ClassB");
Set<Class<?>> loadedClasses = ClassLoaderUtils.findLoadedClasses(classLoader, classNames);
System.out.println("Loaded Classes: " + loadedClasses);
```

```java
// Example 2: Use the default ClassLoader to find loaded classes
Iterable<String> classNames = Arrays.asList("com.example.ClassC", "com.example.ClassD");
Set<Class<?>> loadedClasses = ClassLoaderUtils.findLoadedClasses(null, classNames);
System.out.println("Loaded Classes: " + loadedClasses);
```

#### `isLoadedClass`

```java
// Example 1: Check if a class is loaded using a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
boolean isLoaded = ClassLoaderUtils.isLoadedClass(classLoader, MyClass.class);
System.out.println("Is MyClass loaded? " + isLoaded);
```

```java
// Example 2: Use the default ClassLoader to check if a class is loaded
boolean isLoaded = ClassLoaderUtils.isLoadedClass(null, SomeClass.class);
System.out.println("Is SomeClass loaded? " + isLoaded);
```

#### `isLoadedClass`

```java
// Example 1: Check if a class is loaded using a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
boolean isLoaded = ClassLoaderUtils.isLoadedClass(classLoader, "com.example.MyClass");
System.out.println("Is com.example.MyClass loaded? " + isLoaded);
```

```java
// Example 2: Use the default ClassLoader to check if a class is loaded
boolean isLoaded = ClassLoaderUtils.isLoadedClass(null, "com.example.SomeClass");
System.out.println("Is com.example.SomeClass loaded? " + isLoaded);
```

#### `findLoadedClass`

```java
// Example 1: Find a loaded class using a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
String className = "com.example.MyClass";
Class<?> loadedClass = ClassLoaderUtils.findLoadedClass(classLoader, className);
if (loadedClass != null) {
    System.out.println(className + " is already loaded.");
} else {
    System.out.println(className + " is not loaded yet.");
}
```

```java
// Example 2: Use the default ClassLoader to find a loaded class
String className = "com.example.SomeClass";
Class<?> loadedClass = ClassLoaderUtils.findLoadedClass(null, className);
if (loadedClass != null) {
    System.out.println(className + " is already loaded.");
} else {
    System.out.println(className + " is not loaded yet.");
}
```

#### `loadClass`

```java
// Example 1: Load a class using a specific ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
Class<?> loadedClass = ClassLoaderUtils.loadClass(customClassLoader, "com.example.MyClass");
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
} else {
    System.out.println("Failed to load class.");
}
```

```java
// Example 2: Use the default ClassLoader to load a class
Class<?> loadedClass = ClassLoaderUtils.loadClass(null, "com.example.AnotherClass");
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
} else {
    System.out.println("Failed to load class.");
}
```

#### `loadClass`

```java
// Example 1: Load a class using a specific ClassLoader without caching
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
Class<?> loadedClass = ClassLoaderUtils.loadClass(customClassLoader, "com.example.MyClass", false);
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
} else {
    System.out.println("Failed to load class.");
}
```

```java
// Example 2: Use the default ClassLoader to load a class with caching enabled
Class<?> loadedClass = ClassLoaderUtils.loadClass(null, "com.example.AnotherClass", true);
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
} else {
    System.out.println("Failed to load class.");
}
```

#### `getResources`

```java
ClassLoader cl = Thread.currentThread().getContextClassLoader();
  Class<?> klass = ClassLoaderUtils.doLoadClass(cl, "java.lang.String");
  System.out.println(klass); // class java.lang.String

  Class<?> primitive = ClassLoaderUtils.doLoadClass(cl, "int");
  System.out.println(primitive); // int

  Class<?> missing = ClassLoaderUtils.doLoadClass(cl, "  ");
  System.out.println(missing); // null
```

```java
// Example 1: Get all URLs for a specific resource using a custom ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
ResourceType resourceType = ResourceType.CLASS;
String resourceName = "com.example.MyClass.class";
Set<URL> resourceURLs = ClassLoaderUtils.getResources(customClassLoader, resourceType, resourceName);
System.out.println("Resource URLs: " + resourceURLs);
```

```java
// Example 2: Use the default ClassLoader to get URLs for a resource
ResourceType resourceType = ResourceType.PACKAGE;
String resourceName = "com.example";
Set<URL> resourceURLs = ClassLoaderUtils.getResources(null, resourceType, resourceName);
System.out.println("Resource URLs: " + resourceURLs);
```

#### `getResources`

```java
// Example 1: Get all URLs for a specific resource using a custom ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
String resourceName = "com.example.MyClass.class";
Set<URL> resourceURLs = ClassLoaderUtils.getResources(customClassLoader, resourceName);
System.out.println("Resource URLs: " + resourceURLs);
```

```java
// Example 2: Use the default ClassLoader to get URLs for a resource
String resourceName = "com.example";
Set<URL> resourceURLs = ClassLoaderUtils.getResources(null, resourceName);
System.out.println("Resource URLs: " + resourceURLs);
```

#### `getResource`

```java
// Example 1: Retrieve a resource URL using the default ClassLoader
URL resourceUrl = ClassLoaderUtils.getResource("com.example.MyClass.class");
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
} else {
    System.out.println("Resource not found.");
}
```

#### `getResource`

```java
// Example 1: Retrieve a resource URL using a specific ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
String resourceName = "com.example.MyClass.class";
URL resourceUrl = ClassLoaderUtils.getResource(customClassLoader, resourceName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
} else {
    System.out.println("Resource not found.");
}
```

```java
// Example 2: Use the default ClassLoader to retrieve a resource URL
String resourceName = "com.example.SomeResource.txt";
URL resourceUrl = ClassLoaderUtils.getResource(null, resourceName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
} else {
    System.out.println("Resource not found.");
}
```

#### `getResource`

```java
// Example 1: Retrieve a class resource using a specific ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
String className = "com.example.MyClass.class";
URL resourceUrl = ClassLoaderUtils.getResource(customClassLoader, ResourceType.CLASS, className);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
} else {
    System.out.println("Resource not found.");
}
```

```java
// Example 2: Use the default ClassLoader to retrieve a package resource
String packageName = "com.example";
URL resourceUrl = ClassLoaderUtils.getResource(null, ResourceType.PACKAGE, packageName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
} else {
    System.out.println("Resource not found.");
}
```

```java
// Example 3: Use the default ClassLoader to retrieve a general resource
String resourceName = "config.properties";
URL resourceUrl = ClassLoaderUtils.getResource(null, ResourceType.DEFAULT, resourceName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
} else {
    System.out.println("Resource not found.");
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
import io.microsphere.util.ClassLoaderUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getLoadedClassCount` | The `Method` name of `ClassLoader#findLoadedClass(String)` |
| `getUnloadedClassCount` | Returns the total number of classes that have been unloaded since the Java virtual machine has started execution. |
| `getTotalLoadedClassCount` | Returns the total number of classes that have been loaded since the Java virtual machine has started execution. |
| `isVerbose` | Checks if the Java virtual machine is currently running with verbose class loading output enabled. |
| `setVerbose` | Enables or disables the verbose output for the class loading system. |
| `getDefaultClassLoader` | Retrieves the default ClassLoader to use when none is explicitly provided. |
| `getClassLoader` | Returns the given `ClassLoader` if it is non-null, otherwise falls back to |
| `getCallerClassLoader` | Retrieves the `ClassLoader` of the caller class from the call stack. |
| `findLoadedClasses` | Finds and returns a set of loaded classes for the given class names using the specified ClassLoader. |
| `findLoadedClasses` | Finds and returns a set of loaded classes for the given class names using the specified ClassLoader. |
| `isLoadedClass` | Checks if the specified class is already loaded by the given ClassLoader or its parent hierarchy. |
| `isLoadedClass` | Checks if the specified class name is already loaded by the given ClassLoader or its parent hierarchy. |
| `findLoadedClass` | Finds a class that has already been loaded by the given `ClassLoader` or its parent hierarchy. |
| `loadClass` | Loads the class with the specified name using the provided ClassLoader or the default ClassLoader if none is specified. |
| `loadClass` | Loads the class with the specified name using the provided ClassLoader or the default ClassLoader if none is specified, |
| `getResources` | Loads a `Class` with the specified name using the given `ClassLoader`. |
| `getResources` | Retrieves a set of URLs representing resources with the specified name using the provided ClassLoader. |
| `getResource` | Get the resource URL under specified resource name using the default ClassLoader. |
| `getResource` | Retrieves a resource URL for the specified resource name using the provided ClassLoader. |
| `getResource` | Retrieves a resource URL for the specified resource name using the provided ClassLoader and resource type. |

### Method Details

#### `getLoadedClassCount`

```java
public static int getLoadedClassCount()
```

The `Method` name of `ClassLoader#findLoadedClass(String)`
/
private static final String findLoadedClassMethodName = "findLoadedClass";

private static final String classesFieldName = "classes";

protected static final ClassLoadingMXBean classLoadingMXBean = getClassLoadingMXBean();

private static final ConcurrentMap> loadedClassesCache = new ConcurrentHashMap<>(256);

private static final URLClassPathHandle urlClassPathHandle = new ServiceLoadingURLClassPathHandle();

/**
Returns the number of classes that are currently loaded in the Java virtual machine.

### Example Usage
<pre>`int loadedClassCount = ClassLoaderUtils.getLoadedClassCount();
System.out.println("Currently loaded classes: " + loadedClassCount);
`</pre>

#### `getUnloadedClassCount`

```java
public static long getUnloadedClassCount()
```

Returns the total number of classes that have been unloaded since the Java virtual machine has started execution.

### Example Usage
<pre>`long unloadedClassCount = ClassLoaderUtils.getUnloadedClassCount();
System.out.println("Total unloaded classes: " + unloadedClassCount);
`</pre>

#### `getTotalLoadedClassCount`

```java
public static long getTotalLoadedClassCount()
```

Returns the total number of classes that have been loaded since the Java virtual machine has started execution.

### Example Usage
<pre>`long totalLoadedClassCount = ClassLoaderUtils.getTotalLoadedClassCount();
System.out.println("Total loaded classes: " + totalLoadedClassCount);
`</pre>

#### `isVerbose`

```java
public static boolean isVerbose()
```

Checks if the Java virtual machine is currently running with verbose class loading output enabled.




This method delegates to the underlying JVM's `ClassLoadingMXBean#isVerbose()` to determine whether verbose mode is active.
When verbose mode is enabled, the JVM typically prints a message each time a class file is loaded.


### Example Usage
<pre>`boolean isVerbose = ClassLoaderUtils.isVerbose();
if (isVerbose) {
    System.out.println("JVM is running in verbose class loading mode.");
` else {
    System.out.println("Verbose class loading mode is disabled.");
}
}</pre>

#### `setVerbose`

```java
public static void setVerbose(boolean value)
```

Enables or disables the verbose output for the class loading system.




When verbose mode is enabled, the JVM typically prints a message each time a class file is loaded.
The verbose output information and the output stream to which it is emitted are implementation-dependent.
This method can be called by multiple threads concurrently. Each invocation enables or disables the verbose output globally.


### Example Usage
<pre>`// Enable verbose class loading output
ClassLoaderUtils.setVerbose(true);

// Disable verbose class loading output
ClassLoaderUtils.setVerbose(false);
`</pre>

#### `getDefaultClassLoader`

```java
public static ClassLoader getDefaultClassLoader()
```

Retrieves the default ClassLoader to use when none is explicitly provided.
This method attempts to find the most appropriate ClassLoader by checking:

  - The context ClassLoader of the current thread
  - If that's not available, the ClassLoader that loaded this class (`ClassLoaderUtils`)
  - Finally, if neither is available, it falls back to the system ClassLoader


### Example Usage
<pre>`ClassLoader classLoader = ClassLoaderUtils.getDefaultClassLoader();
if (classLoader != null) {
    System.out.println("Using default ClassLoader: " + classLoader);
` else {
    System.out.println("No suitable ClassLoader found.");
}
}</pre>

#### `getClassLoader`

```java
public static ClassLoader getClassLoader(@Nullable Class<?> loadedClass)
```

Returns the given `ClassLoader` if it is non-null, otherwise falls back to
the `ClassLoader#getSystemClassLoader() system ClassLoader`. A `null`
classLoader typically indicates the bootstrap ClassLoader.

### Example Usage
<pre>`ClassLoader cl = Thread.currentThread().getContextClassLoader();
  ClassLoader effective = ClassLoaderUtils.getDefaultClassLoader(cl);
  // If cl is null (bootstrap), effective will be the system ClassLoader
`</pre>

*Since: 1.0.0*

#### `getCallerClassLoader`

```java
public static ClassLoader getCallerClassLoader()
```

Retrieves the `ClassLoader` of the caller class from the call stack.



This method is a convenience wrapper that determines the caller's class by analyzing the call stack,
and then returns the associated ClassLoader for that class. It uses a fixed stack frame depth of 4
to identify the caller, which is suitable for most direct usage scenarios.

### Example Usage
<pre>`ClassLoader callerClassLoader = ClassLoaderUtils.getCallerClassLoader();
if (callerClassLoader != null) {
    System.out.println("Caller ClassLoader: " + callerClassLoader);
` else {
    System.out.println("Caller ClassLoader is not available.");
}
}</pre>

#### `findLoadedClasses`

```java
public static Set<Class<?>> findLoadedClasses(@Nullable ClassLoader classLoader, String... classNames)
```

Finds and returns a set of loaded classes for the given class names using the specified ClassLoader.



If the provided ClassLoader is null, it will use the default ClassLoader determined by
`#getDefaultClassLoader()`.

### Example Usage
<pre>`// Example 1: Find loaded classes with a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
Set> loadedClasses = ClassLoaderUtils.findLoadedClasses(classLoader, "com.example.ClassA", "com.example.ClassB");
System.out.println("Loaded Classes: " + loadedClasses);
`</pre>

<pre>`// Example 2: Use the default ClassLoader to find loaded classes
Set> loadedClasses = ClassLoaderUtils.findLoadedClasses(null, "com.example.ClassC", "com.example.ClassD");
System.out.println("Loaded Classes: " + loadedClasses);
`</pre>

#### `findLoadedClasses`

```java
public static Set<Class<?>> findLoadedClasses(@Nullable ClassLoader classLoader, Iterable<String> classNames)
```

Finds and returns a set of loaded classes for the given class names using the specified ClassLoader.



If the provided ClassLoader is null, it will use the default ClassLoader determined by
`#getDefaultClassLoader()`.

### Example Usage
<pre>`// Example 1: Find loaded classes with a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
Iterable classNames = Arrays.asList("com.example.ClassA", "com.example.ClassB");
Set> loadedClasses = ClassLoaderUtils.findLoadedClasses(classLoader, classNames);
System.out.println("Loaded Classes: " + loadedClasses);
`</pre>

<pre>`// Example 2: Use the default ClassLoader to find loaded classes
Iterable classNames = Arrays.asList("com.example.ClassC", "com.example.ClassD");
Set> loadedClasses = ClassLoaderUtils.findLoadedClasses(null, classNames);
System.out.println("Loaded Classes: " + loadedClasses);
`</pre>

#### `isLoadedClass`

```java
public static boolean isLoadedClass(@Nullable ClassLoader classLoader, Class<?> type)
```

Checks if the specified class is already loaded by the given ClassLoader or its parent hierarchy.



If the provided `ClassLoader` is null, it will use the default ClassLoader determined by
`#getDefaultClassLoader()`.

### Example Usage
<pre>`// Example 1: Check if a class is loaded using a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
boolean isLoaded = ClassLoaderUtils.isLoadedClass(classLoader, MyClass.class);
System.out.println("Is MyClass loaded? " + isLoaded);
`</pre>

<pre>`// Example 2: Use the default ClassLoader to check if a class is loaded
boolean isLoaded = ClassLoaderUtils.isLoadedClass(null, SomeClass.class);
System.out.println("Is SomeClass loaded? " + isLoaded);
`</pre>

#### `isLoadedClass`

```java
public static boolean isLoadedClass(@Nullable ClassLoader classLoader, String className)
```

Checks if the specified class name is already loaded by the given ClassLoader or its parent hierarchy.




If the provided `ClassLoader` is null, it will use the default ClassLoader determined by
`#getDefaultClassLoader()`.


### Example Usage
<pre>`// Example 1: Check if a class is loaded using a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
boolean isLoaded = ClassLoaderUtils.isLoadedClass(classLoader, "com.example.MyClass");
System.out.println("Is com.example.MyClass loaded? " + isLoaded);
`</pre>

<pre>`// Example 2: Use the default ClassLoader to check if a class is loaded
boolean isLoaded = ClassLoaderUtils.isLoadedClass(null, "com.example.SomeClass");
System.out.println("Is com.example.SomeClass loaded? " + isLoaded);
`</pre>

#### `findLoadedClass`

```java
public static Class<?> findLoadedClass(@Nullable ClassLoader classLoader, String className)
```

Finds a class that has already been loaded by the given `ClassLoader` or its parent hierarchy.



If the provided `ClassLoader` is null, it will use the default ClassLoader determined by
`#getDefaultClassLoader()`.

### Example Usage
<pre>`// Example 1: Find a loaded class using a specific ClassLoader
ClassLoader classLoader = MyClass.class.getClassLoader();
String className = "com.example.MyClass";
Class loadedClass = ClassLoaderUtils.findLoadedClass(classLoader, className);
if (loadedClass != null) {
    System.out.println(className + " is already loaded.");
` else {
    System.out.println(className + " is not loaded yet.");
}
}</pre>

<pre>`// Example 2: Use the default ClassLoader to find a loaded class
String className = "com.example.SomeClass";
Class loadedClass = ClassLoaderUtils.findLoadedClass(null, className);
if (loadedClass != null) {
    System.out.println(className + " is already loaded.");
` else {
    System.out.println(className + " is not loaded yet.");
}
}</pre>

#### `loadClass`

```java
public static Class<?> loadClass(@Nullable ClassLoader classLoader, @Nullable String className)
```

Loads the class with the specified name using the provided ClassLoader or the default ClassLoader if none is specified.




This method attempts to load the class using the given ClassLoader. If the ClassLoader is null, it uses the default one determined by
`#getDefaultClassLoader()`. The actual loading is delegated to the `ClassLoader#loadClass(String)` method.


### Example Usage
<pre>`// Example 1: Load a class using a specific ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
Class loadedClass = ClassLoaderUtils.loadClass(customClassLoader, "com.example.MyClass");
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
` else {
    System.out.println("Failed to load class.");
}
}</pre>

<pre>`// Example 2: Use the default ClassLoader to load a class
Class loadedClass = ClassLoaderUtils.loadClass(null, "com.example.AnotherClass");
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
` else {
    System.out.println("Failed to load class.");
}
}</pre>

#### `loadClass`

```java
public static Class<?> loadClass(@Nullable ClassLoader classLoader, @Nullable String className, boolean cached)
```

Loads the class with the specified name using the provided ClassLoader or the default ClassLoader if none is specified,
optionally caching the result for faster subsequent lookups.




This method attempts to load the class using the given ClassLoader. If the ClassLoader is null, it uses the default one determined by
`#getDefaultClassLoader()`. The actual loading is delegated to the `ClassLoader#loadClass(String)` method.


### Example Usage
<pre>`// Example 1: Load a class using a specific ClassLoader without caching
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
Class loadedClass = ClassLoaderUtils.loadClass(customClassLoader, "com.example.MyClass", false);
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
` else {
    System.out.println("Failed to load class.");
}
}</pre>

<pre>`// Example 2: Use the default ClassLoader to load a class with caching enabled
Class loadedClass = ClassLoaderUtils.loadClass(null, "com.example.AnotherClass", true);
if (loadedClass != null) {
    System.out.println("Class loaded successfully: " + loadedClass.getName());
` else {
    System.out.println("Failed to load class.");
}
}</pre>

#### `getResources`

```java
public static Set<URL> getResources(@Nullable ClassLoader classLoader, @Nonnull ResourceType resourceType, String resourceName)
```

Loads a `Class` with the specified name using the given `ClassLoader`.
Returns `null` for blank class names. If the class cannot be loaded, this method
attempts to resolve it as a primitive type before returning `null`.

### Example Usage
<pre>`ClassLoader cl = Thread.currentThread().getContextClassLoader();
  Class klass = ClassLoaderUtils.doLoadClass(cl, "java.lang.String");
  System.out.println(klass); // class java.lang.String

  Class primitive = ClassLoaderUtils.doLoadClass(cl, "int");
  System.out.println(primitive); // int

  Class missing = ClassLoaderUtils.doLoadClass(cl, "  ");
  System.out.println(missing); // null
`</pre>

*Since: 1.0.0*

#### `getResources`

```java
public static Set<URL> getResources(@Nullable ClassLoader classLoader, String resourceName)
```

Retrieves a set of URLs representing resources with the specified name using the provided ClassLoader.



This method attempts to locate resources across all known `ResourceType` categories (e.g., CLASS, PACKAGE).
It iterates through each resource type and returns the first non-empty set of URLs it finds. If no matching resources
are found for any type, an empty set is returned.

### Example Usage
<pre>`// Example 1: Get all URLs for a specific resource using a custom ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
String resourceName = "com.example.MyClass.class";
Set resourceURLs = ClassLoaderUtils.getResources(customClassLoader, resourceName);
System.out.println("Resource URLs: " + resourceURLs);
`</pre>

<pre>`// Example 2: Use the default ClassLoader to get URLs for a resource
String resourceName = "com.example";
Set resourceURLs = ClassLoaderUtils.getResources(null, resourceName);
System.out.println("Resource URLs: " + resourceURLs);
`</pre>

#### `getResource`

```java
public static URL getResource(String resourceName)
```

Get the resource URL under specified resource name using the default ClassLoader.




This method attempts to locate a resource with the given name by checking various resource types (e.g., CLASS, PACKAGE)
and returns the first matching URL it finds. If no matching resource is found, it returns `null`.


### Example Usage
<pre>`// Example 1: Retrieve a resource URL using the default ClassLoader
URL resourceUrl = ClassLoaderUtils.getResource("com.example.MyClass.class");
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
` else {
    System.out.println("Resource not found.");
}
}</pre>

#### `getResource`

```java
public static URL getResource(@Nullable ClassLoader classLoader, String resourceName)
```

Retrieves a resource URL for the specified resource name using the provided ClassLoader.



This method attempts to locate a resource by checking various resource types (e.g., CLASS, PACKAGE)
and returns the first matching URL it finds. If no matching resource is found, it returns `null`.


### Example Usage
<pre>`// Example 1: Retrieve a resource URL using a specific ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
String resourceName = "com.example.MyClass.class";
URL resourceUrl = ClassLoaderUtils.getResource(customClassLoader, resourceName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
` else {
    System.out.println("Resource not found.");
}
}</pre>

<pre>`// Example 2: Use the default ClassLoader to retrieve a resource URL
String resourceName = "com.example.SomeResource.txt";
URL resourceUrl = ClassLoaderUtils.getResource(null, resourceName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
` else {
    System.out.println("Resource not found.");
}
}</pre>

#### `getResource`

```java
public static URL getResource(@Nullable ClassLoader classLoader, ResourceType resourceType, String resourceName)
```

Retrieves a resource URL for the specified resource name using the provided ClassLoader and resource type.



This method attempts to locate a resource by resolving the resourceName according to the given `ResourceType`.
If the ClassLoader is null, it uses the default ClassLoader determined by `#getDefaultClassLoader()`.
The resolved resource name is normalized and searched through the provided ClassLoader's `ClassLoader#getResource(String)` method.

### Example Usage
<pre>`// Example 1: Retrieve a class resource using a specific ClassLoader
ClassLoader customClassLoader = MyCustomClassLoader.getInstance();
String className = "com.example.MyClass.class";
URL resourceUrl = ClassLoaderUtils.getResource(customClassLoader, ResourceType.CLASS, className);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
` else {
    System.out.println("Resource not found.");
}
}</pre>

<pre>`// Example 2: Use the default ClassLoader to retrieve a package resource
String packageName = "com.example";
URL resourceUrl = ClassLoaderUtils.getResource(null, ResourceType.PACKAGE, packageName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
` else {
    System.out.println("Resource not found.");
}
}</pre>

<pre>`// Example 3: Use the default ClassLoader to retrieve a general resource
String resourceName = "config.properties";
URL resourceUrl = ClassLoaderUtils.getResource(null, ResourceType.DEFAULT, resourceName);
if (resourceUrl != null) {
    System.out.println("Resource found at: " + resourceUrl);
` else {
    System.out.println("Resource not found.");
}
}</pre>

## See Also

- `ClassLoader`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
