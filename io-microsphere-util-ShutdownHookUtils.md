# ShutdownHookUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/util/ShutdownHookUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/util/ShutdownHookUtils.java)

## Overview

Utilities for managing shutdown hooks in a JVM application.



This class provides methods to register and manage shutdown hook callbacks, which are executed when the JVM begins its shutdown sequence.
These callbacks can be used to perform cleanup operations, such as closing resources or saving state before the application exits.

### Example Usage

#### Registering a Shutdown Hook
<pre>`ShutdownHookUtils.addShutdownHookCallback(() -> {
    System.out.println("Performing cleanup before shutdown...");
`);
}</pre>

#### Filtering Existing Shutdown Hooks
<pre>`Set shutdownHooks = ShutdownHookUtils.getShutdownHookThreads();
shutdownHooks.forEach(System.out::println);
`</pre>

#### Clearing All Registered Callbacks
<pre>`ShutdownHookUtils.clearShutdownHookCallbacks();
`</pre>

### Declaration

```java
public abstract class ShutdownHookUtils implements Utils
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

### Example 1

```java
ShutdownHookUtils.addShutdownHookCallback(() -> {
    System.out.println("Performing cleanup before shutdown...");
});
```

### Example 2

```java
Set<Thread> shutdownHooks = ShutdownHookUtils.getShutdownHookThreads();
shutdownHooks.forEach(System.out::println);
```

### Example 3

```java
ShutdownHookUtils.clearShutdownHookCallbacks();
```

### Method Examples

#### `registerShutdownHook`

```java
// Ensure the shutdown hook is registered
ShutdownHookUtils.registerShutdownHook();
```

#### `getShutdownHookThreads`

```java
Set<Thread> shutdownHooks = ShutdownHookUtils.getShutdownHookThreads();
System.out.println("Registered shutdown hook threads:");
shutdownHooks.forEach(System.out::println);
```

```java
Set<Thread> shutdownHooks = ShutdownHookUtils.getShutdownHookThreads();
boolean hasMyHook = shutdownHooks.contains(myCustomShutdownHookThread);
if (hasMyHook) {
    System.out.println("My custom shutdown hook is already registered.");
}
```

#### `filterShutdownHookThreads`

```java
Set<Thread> microsphereShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(SHUTDOWN_HOOK_CALLBACKS_THREAD_FILTER);
System.out.println("MicroSphere shutdown hooks:");
microsphereShutdownHooks.forEach(System.out::println);
```

```java
Predicate<Thread> myCustomHookPredicate = t -> t.getName().contains("MyCustomHook");
Set<Thread> customShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(myCustomHookPredicate);
System.out.println("Custom shutdown hooks:");
customShutdownHooks.forEach(System.out::println);
```

#### `filterShutdownHookThreads`

```java
Set<Thread> microsphereShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(
    ShutdownHookCallbacksThread.class::isInstance, false);
System.out.println("MicroSphere shutdown hooks:");
microsphereShutdownHooks.forEach(System.out::println);
```

```java
Predicate<Thread> myCustomHookPredicate = t -> t.getName().contains("MyCustomHook");
Set<Thread> customShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(myCustomHookPredicate, true);
System.out.println("Removed custom shutdown hooks:");
customShutdownHooks.forEach(System.out::println);
```

#### `addShutdownHookCallback`

```java
boolean registered = ShutdownHookUtils.addShutdownHookCallback(() -> {
    System.out.println("Performing cleanup before application exit...");
});
if (registered) {
    System.out.println("Shutdown hook successfully registered.");
}
```

```java
boolean registered = ShutdownHookUtils.addShutdownHookCallback(new PrioritizedRunnable(() -> {
    System.out.println("High-priority cleanup task.");
}, 100));
```

#### `removeShutdownHookCallback`

```java
Runnable cleanupTask = () -> System.out.println("Cleaning up resources...");
ShutdownHookUtils.addShutdownHookCallback(cleanupTask);

boolean removed = ShutdownHookUtils.removeShutdownHookCallback(cleanupTask);
if (removed) {
    System.out.println("Cleanup task removed successfully.");
} else {
    System.out.println("Cleanup task was not found.");
}
```

```java
PrioritizedRunnable highPriorityTask = new PrioritizedRunnable(() -> {
    System.out.println("High-priority cleanup task.");
}, 100);

ShutdownHookUtils.addShutdownHookCallback(highPriorityTask);
boolean removed = ShutdownHookUtils.removeShutdownHookCallback(highPriorityTask);

if (removed) {
    System.out.println("High-priority task removed.");
}
```

#### `getShutdownHookCallbacks`

```java
Queue<Runnable> callbacks = ShutdownHookUtils.getShutdownHookCallbacks();
System.out.println("Registered shutdown hook callbacks:");
callbacks.forEach(callback -> System.out.println(callback));
```

```java
Queue<Runnable> callbacks = ShutdownHookUtils.getShutdownHookCallbacks();
boolean hasMyCallback = callbacks.contains(myCustomRunnable);
if (hasMyCallback) {
    System.out.println("My custom callback is registered.");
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
import io.microsphere.util.ShutdownHookUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerShutdownHook` | The System property name of the capacity of ShutdownHook callbacks : `"microsphere.shutdown-hook.callbacks-capacity"` |
| `getShutdownHookThreads` | Retrieves an unmodifiable set of all registered JVM shutdown hook threads. |
| `filterShutdownHookThreads` | Filters and returns a set of registered JVM shutdown hook threads based on the provided predicate. |
| `filterShutdownHookThreads` | Filters and returns a set of registered JVM shutdown hook threads based on the provided predicate. |
| `addShutdownHookCallback` | Adds a shutdown hook callback to be executed during JVM shutdown. |
| `removeShutdownHookCallback` | Removes a previously registered shutdown hook callback from the queue. |
| `getShutdownHookCallbacks` | Retrieves an unmodifiable `Queue` containing all registered shutdown hook callbacks. |

### Method Details

#### `registerShutdownHook`

```java
public static void registerShutdownHook()
```

The System property name of the capacity of ShutdownHook callbacks : `"microsphere.shutdown-hook.callbacks-capacity"`
/
public static final String SHUTDOWN_HOOK_CALLBACKS_CAPACITY_PROPERTY_NAME = MICROSPHERE_PROPERTY_NAME_PREFIX + "shutdown-hook.callbacks-capacity";

/**
The default property value of the capacity of ShutdownHook callbacks: `"512"`
/
public static final String DEFAULT_SHUTDOWN_HOOK_CALLBACKS_CAPACITY_PROPERTY_VALUE = "512";

/**
The default value of the capacity of ShutdownHook callbacks: `512`
/
public static final int DEFAULT_SHUTDOWN_HOOK_CALLBACKS_CAPACITY = parseInt(DEFAULT_SHUTDOWN_HOOK_CALLBACKS_CAPACITY_PROPERTY_VALUE);

/**
The capacity of ShutdownHook callbacks, the default value is 512
/

#### `getShutdownHookThreads`

```java
public static Set<Thread> getShutdownHookThreads()
```

Retrieves an unmodifiable set of all registered JVM shutdown hook threads.



This method provides access to the current collection of threads that have been registered
as JVM shutdown hooks. These hooks are typically added using `Runtime#addShutdownHook(Thread)`.
The returned set reflects the current state and includes all known shutdown hook threads.

### Example Usage

#### Listing All Shutdown Hook Threads
<pre>`Set shutdownHooks = ShutdownHookUtils.getShutdownHookThreads();
System.out.println("Registered shutdown hook threads:");
shutdownHooks.forEach(System.out::println);
`</pre>

#### Checking for Specific Shutdown Hooks
<pre>`Set shutdownHooks = ShutdownHookUtils.getShutdownHookThreads();
boolean hasMyHook = shutdownHooks.contains(myCustomShutdownHookThread);
if (hasMyHook) {
    System.out.println("My custom shutdown hook is already registered.");
`
}</pre>

#### `filterShutdownHookThreads`

```java
public static Set<Thread> filterShutdownHookThreads(@Nonnull Predicate<? super Thread> hookThreadFilter)
```

Filters and returns a set of registered JVM shutdown hook threads based on the provided predicate.



This method allows filtering of shutdown hook threads by applying a given condition (predicate).
The returned set contains only those threads that match the filter criteria. It provides a way to
selectively retrieve specific shutdown hooks, such as identifying custom shutdown hook threads.

### Example Usage

#### Filtering MicroSphere Shutdown Hook Threads
<pre>`Set microsphereShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(SHUTDOWN_HOOK_CALLBACKS_THREAD_FILTER);
System.out.println("MicroSphere shutdown hooks:");
microsphereShutdownHooks.forEach(System.out::println);
`</pre>

#### Filtering Custom Shutdown Hooks
<pre>`Predicate myCustomHookPredicate = t -> t.getName().contains("MyCustomHook");
Set customShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(myCustomHookPredicate);
System.out.println("Custom shutdown hooks:");
customShutdownHooks.forEach(System.out::println);
`</pre>

#### `filterShutdownHookThreads`

```java
public static Set<Thread> filterShutdownHookThreads(@Nonnull Predicate<? super Thread> hookThreadFilter, boolean removed)
```

Filters and returns a set of registered JVM shutdown hook threads based on the provided predicate.



This method allows filtering of shutdown hook threads by applying a given condition (predicate).
The returned set contains only those threads that match the filter criteria. If the `removed`
flag is set to `true`, matching threads will be removed from the internal registry after being collected.

### Example Usage

#### Filtering and Retaining MicroSphere Shutdown Hook Threads
<pre>`Set microsphereShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(
    ShutdownHookCallbacksThread.class::isInstance, false);
System.out.println("MicroSphere shutdown hooks:");
microsphereShutdownHooks.forEach(System.out::println);
`</pre>

#### Filtering and Removing Custom Shutdown Hooks
<pre>`Predicate myCustomHookPredicate = t -> t.getName().contains("MyCustomHook");
Set customShutdownHooks = ShutdownHookUtils.filterShutdownHookThreads(myCustomHookPredicate, true);
System.out.println("Removed custom shutdown hooks:");
customShutdownHooks.forEach(System.out::println);
`</pre>

#### `addShutdownHookCallback`

```java
public static boolean addShutdownHookCallback(@Nullable Runnable callback)
```

Adds a shutdown hook callback to be executed during JVM shutdown.



This method registers a `Runnable` callback that will be invoked when the JVM begins its shutdown sequence.
The callback is added to an internal queue and will be executed in the order determined by its priority.
If the callback is already registered, it will not be added again.

### Example Usage

#### Registering a Simple Shutdown Hook
<pre>`boolean registered = ShutdownHookUtils.addShutdownHookCallback(() -> {
    System.out.println("Performing cleanup before application exit...");
`);
if (registered) {
    System.out.println("Shutdown hook successfully registered.");
}
}</pre>

#### Registering a Prioritized Shutdown Hook
<pre>`boolean registered = ShutdownHookUtils.addShutdownHookCallback(new PrioritizedRunnable(() -> {
    System.out.println("High-priority cleanup task.");
`, 100));
}</pre>

#### `removeShutdownHookCallback`

```java
public static boolean removeShutdownHookCallback(@Nullable Runnable callback)
```

Removes a previously registered shutdown hook callback from the queue.



This method attempts to remove the specified `Runnable` callback from the internal queue
of shutdown hook callbacks. If the callback is not present in the queue, this method returns
`false` and no action is taken.

### Example Usage

#### Removing a Simple Shutdown Hook Callback
<pre>`Runnable cleanupTask = () -> System.out.println("Cleaning up resources...");
ShutdownHookUtils.addShutdownHookCallback(cleanupTask);

boolean removed = ShutdownHookUtils.removeShutdownHookCallback(cleanupTask);
if (removed) {
    System.out.println("Cleanup task removed successfully.");
` else {
    System.out.println("Cleanup task was not found.");
}
}</pre>

#### Removing a Prioritized Shutdown Hook Callback
<pre>`PrioritizedRunnable highPriorityTask = new PrioritizedRunnable(() -> {
    System.out.println("High-priority cleanup task.");
`, 100);

ShutdownHookUtils.addShutdownHookCallback(highPriorityTask);
boolean removed = ShutdownHookUtils.removeShutdownHookCallback(highPriorityTask);

if (removed) {
    System.out.println("High-priority task removed.");
}
}</pre>

#### `getShutdownHookCallbacks`

```java
public static Queue<Runnable> getShutdownHookCallbacks()
```

Retrieves an unmodifiable `Queue` containing all registered shutdown hook callbacks.



These callbacks are executed in the order determined by their priority when the JVM begins its shutdown sequence.
The returned queue reflects the current state and includes all known shutdown hook callbacks.

### Example Usage

#### Accessing All Registered Shutdown Hook Callbacks
<pre>`Queue callbacks = ShutdownHookUtils.getShutdownHookCallbacks();
System.out.println("Registered shutdown hook callbacks:");
callbacks.forEach(callback -> System.out.println(callback));
`</pre>

#### Checking for Specific Callbacks
<pre>`Queue callbacks = ShutdownHookUtils.getShutdownHookCallbacks();
boolean hasMyCallback = callbacks.contains(myCustomRunnable);
if (hasMyCallback) {
    System.out.println("My custom callback is registered.");
`
}</pre>

## See Also

- `java.lang.Runtime#addShutdownHook(Thread)`
- `java.lang.ApplicationShutdownHooks`
- `io.microsphere.util.ShutdownHookCallbacksThread`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
