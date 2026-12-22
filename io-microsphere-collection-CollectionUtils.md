# CollectionUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/CollectionUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/CollectionUtils.java)

## Overview

The utilities class for Java Collection

### Declaration

```java
public abstract class CollectionUtils implements Utils
```

**Author:** Mercy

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

### Method Examples

#### `isEmpty`

```java
CollectionUtils.isEmpty(null)             // returns true
CollectionUtils.isEmpty(Collections.emptyList())  // returns true
CollectionUtils.isEmpty(Arrays.asList(1, 2, 3))     // returns false
```

#### `isNotEmpty`

```java
CollectionUtils.isNotEmpty(null)             // returns false
CollectionUtils.isNotEmpty(Collections.emptyList())  // returns false
CollectionUtils.isNotEmpty(Arrays.asList(1, 2, 3))     // returns true
```

#### `toIterable`

```java
// Convert a non-null collection to iterable
Collection<String> list = Arrays.asList("a", "b", "c");
Iterable<String> iterable = CollectionUtils.toIterable(list);

// Convert a null collection to iterable
Iterable<String> emptyIterable = CollectionUtils.toIterable(null); // returns empty iterable
```

#### `toIterable`

```java
// Convert a non-null iterator to iterable
Iterator<String> iterator = Arrays.asList("a", "b", "c").iterator();
Iterable<String> iterable = CollectionUtils.toIterable(iterator);

// Convert a null iterator to iterable
Iterable<String> emptyIterable = CollectionUtils.toIterable(null); // returns empty iterable
```

#### `toIterator`

```java
// Convert a non-null enumeration to iterator
Enumeration<String> enumeration = Collections.enumeration(Arrays.asList("a", "b", "c"));
Iterator<String> iterator = CollectionUtils.toIterator(enumeration);

// Convert a null enumeration to iterator
Iterator<String> emptyIterator = CollectionUtils.toIterator(null); // returns empty iterator
```

#### `toIterable`

```java
// Convert a non-null enumeration to iterable
Enumeration<String> enumeration = Collections.enumeration(Arrays.asList("a", "b", "c"));
Iterable<String> iterable = CollectionUtils.toIterable(enumeration);

// Convert a null enumeration to iterable
Iterable<String> emptyIterable = CollectionUtils.toIterable(null); // returns empty iterable
```

#### `singletonIterable`

```java
// Create an iterable with a non-null element
Iterable<String> iterable1 = CollectionUtils.singletonIterable("hello");

// Create an empty iterable from a null element
Iterable<String> iterable2 = CollectionUtils.singletonIterable(null);
```

#### `singletonIterator`

```java
// Create an iterator with a non-null element
Iterator<String> iterator1 = CollectionUtils.singletonIterator("hello");

// Create an empty iterator from a null element
Iterator<String> iterator2 = CollectionUtils.singletonIterator(null);
```

#### `singletonEnumeration`

```java
// Create an enumeration with a non-null element
Enumeration<String> enumeration1 = CollectionUtils.singletonEnumeration("hello");

// Create an empty enumeration from a null element
Enumeration<String> enumeration2 = CollectionUtils.singletonEnumeration(null);
```

#### `unmodifiableIterator`

```java
// Wrap a valid iterator into an unmodifiable one
Iterator<String> modifiable = Arrays.asList("a", "b", "c").iterator();
Iterator<String> unmodifiable = CollectionUtils.unmodifiableIterator(modifiable);

// Attempting to remove will throw an exception
if (unmodifiable.hasNext()) {
    unmodifiable.next();
    unmodifiable.remove();  // throws UnsupportedOperationException
}

// Passing null returns an empty unmodifiable iterator
Iterator<String> empty = CollectionUtils.unmodifiableIterator(null);
assert !empty.hasNext();
```

#### `emptyIterator`

```java
Iterator<String> emptyIterator = CollectionUtils.emptyIterator();
System.out.println(emptyIterator.hasNext()); // prints: false
```

#### `emptyIterable`

```java
Iterable<String> empty = CollectionUtils.emptyIterable();
System.out.println(empty.iterator().hasNext()); // prints: false
```

#### `size`

```java
CollectionUtils.size(null)             // returns 0
CollectionUtils.size(Collections.emptyList())  // returns 0
CollectionUtils.size(Arrays.asList(1, 2, 3))     // returns 3
```

#### `size`

```java
CollectionUtils.size((Iterable<?>) null)        // returns 0

Iterable<String> emptyList = Collections.emptyList();
CollectionUtils.size(emptyList)                // returns 0

List<Integer> numbers = Arrays.asList(1, 2, 3);
CollectionUtils.size(numbers)                  // returns 3

Iterable<String> singleton = CollectionUtils.singletonIterable("hello");
CollectionUtils.size(singleton)                // returns 1
```

#### `addAll`

```java
Collection<String> collection = new ArrayList<>();
int count1 = CollectionUtils.addAll(collection, "a", "b", "c"); // returns 3

int count2 = CollectionUtils.addAll(null, "a", "b"); // returns 0

int count3 = CollectionUtils.addAll(collection, (String[]) null); // returns 0

Collection<String> emptyCollection = Collections.emptyList();
int count4 = CollectionUtils.addAll(emptyCollection, "x"); // returns 0
```

#### `addAll`

```java
Collection<String> collection = new ArrayList<>();
Iterable<String> values = Arrays.asList("a", "b", "c");
int count1 = CollectionUtils.addAll(collection, values); // returns 3

int count2 = CollectionUtils.addAll(null, values); // returns 0

int count3 = CollectionUtils.addAll(collection, (Iterable<String>) null); // returns 0

Collection<String> emptyCollection = Collections.emptyList();
int count4 = CollectionUtils.addAll(emptyCollection, values); // returns 0
```

#### `first`

```java
Collection<String> list = Arrays.asList("a", "b", "c");
String result1 = CollectionUtils.first(list); // returns "a"

Collection<String> empty = Collections.emptyList();
String result2 = CollectionUtils.first(empty); // returns null

Collection<String> nullCollection = null;
String result3 = CollectionUtils.first(nullCollection); // returns null
```

#### `first`

```java
// Get the first element from a non-empty iterable
Iterable<String> iterable1 = Arrays.asList("apple", "banana");
String result1 = CollectionUtils.first(iterable1); // returns "apple"

// Get the first element from an empty iterable
Iterable<String> iterable2 = Collections.emptyList();
String result2 = CollectionUtils.first(iterable2); // returns null

// Get the first element from a null iterable
String result3 = CollectionUtils.first(null); // returns null
```

#### `first`

```java
// Get the first element from a non-empty iterator
Iterator<String> iterator1 = Arrays.asList("apple", "banana").iterator();
String result1 = CollectionUtils.first(iterator1); // returns "apple"

// Get the first element from an empty iterator
Iterator<String> iterator2 = Collections.emptyIterator();
String result2 = CollectionUtils.first(iterator2); // returns null

// Get the first element from a null iterator
String result3 = CollectionUtils.first(null); // returns null
```

#### `emptyQueue`

```java
Queue<String> emptyQueue = CollectionUtils.emptyQueue();

System.out.println(emptyQueue.isEmpty()); // true
System.out.println(emptyQueue.size());    // 0

try {
    emptyQueue.add("test");
} catch (UnsupportedOperationException e) {
    System.out.println("Modification not allowed"); // This block will execute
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
import io.microsphere.collection.CollectionUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isEmpty` | Checks if the provided collection is null or empty. |
| `isNotEmpty` | Checks if the provided collection is not null and not empty. |
| `toIterable` | Converts a nullable `Collection` into an `Iterable`. |
| `toIterable` | Converts a nullable `Iterator` into an `Iterable`. |
| `toIterator` | Converts a nullable `Enumeration` into an `Iterator`. |
| `toIterable` | Converts a nullable `Enumeration` into an `Iterable`. |
| `singletonIterable` | Creates a singleton `Iterable` that contains only the specified element. |
| `singletonIterator` | Creates a singleton read-only `Iterator` that contains only the specified element. |
| `singletonEnumeration` | Creates a singleton read-only `Enumeration` that contains only the specified element. |
| `unmodifiableIterator` | Returns an unmodifiable (read-only) view of the given iterator. |
| `emptyIterator` | Returns an empty iterator that contains no elements. |
| `emptyIterable` | Returns an empty, immutable `Iterable` that contains no elements. |
| `size` | Returns the size of the specified `Collection`. |
| `size` | Returns the size of the specified `Iterable`. |
| `addAll` | Adds all the elements in the specified array to the given collection. |
| `addAll` | Adds all the elements in the specified `Iterable` to the given collection. |
| `first` | Retrieves the first element from the given collection. |
| `first` | Retrieves the first element from the given `Iterable`. |
| `first` | Retrieves the first element from the given `Iterator`. |
| `emptyQueue` | Returns an empty, immutable `Queue` that throws `UnsupportedOperationException` |

### Method Details

#### `isEmpty`

```java
public static boolean isEmpty(@Nullable Collection<?> collection)
```

Checks if the provided collection is null or empty.

#### `isNotEmpty`

```java
public static boolean isNotEmpty(@Nullable Collection<?> collection)
```

Checks if the provided collection is not null and not empty.

#### `toIterable`

```java
public static <E> Iterable<E> toIterable(@Nullable Collection<E> collection)
```

Converts a nullable `Collection` into an `Iterable`.
If the provided collection is null, it returns an empty iterable.

#### `toIterable`

```java
public static <E> Iterable<E> toIterable(@Nullable Iterator<E> iterator)
```

Converts a nullable `Iterator` into an `Iterable`.
If the provided iterator is null, it returns an empty iterable.

#### `toIterator`

```java
public static <E> Iterator<E> toIterator(@Nullable Enumeration<E> enumeration)
```

Converts a nullable `Enumeration` into an `Iterator`.
If the provided enumeration is null, it returns an empty iterator.

#### `toIterable`

```java
public static <E> Iterable<E> toIterable(@Nullable Enumeration<E> enumeration)
```

Converts a nullable `Enumeration` into an `Iterable`.
If the provided enumeration is null, it returns an empty iterable.

#### `singletonIterable`

```java
public static <E> Iterable<E> singletonIterable(@Nullable E element)
```

Creates a singleton `Iterable` that contains only the specified element.
If the provided element is null, returns an empty iterable.

#### `singletonIterator`

```java
public static <E> Iterator<E> singletonIterator(@Nullable E element)
```

Creates a singleton read-only `Iterator` that contains only the specified element.
If the provided element is null, returns an iterator with no elements.




The returned iterator is read-only and cannot be used to remove elements.

#### `singletonEnumeration`

```java
public static <E> Enumeration<E> singletonEnumeration(@Nullable E element)
```

Creates a singleton read-only `Enumeration` that contains only the specified element.
If the provided element is null, returns an enumeration with no elements.




The returned enumeration is read-only and cannot be used to remove elements.

#### `unmodifiableIterator`

```java
public static <E> Iterator<E> unmodifiableIterator(@Nullable Iterator<E> iterator)
```

Returns an unmodifiable (read-only) view of the given iterator.
Attempts to modify the underlying data structure via the returned iterator will result in
an `UnsupportedOperationException`.




If the provided iterator is null, this method returns an empty unmodifiable iterator.

#### `emptyIterator`

```java
public static <E> Iterator<E> emptyIterator()
```

Returns an empty iterator that contains no elements.




Any call to `Iterator#hasNext()` will return false, and any call to
`Iterator#next()` will throw a `java.util.NoSuchElementException`.

#### `emptyIterable`

```java
public static <E> Iterable<E> emptyIterable()
```

Returns an empty, immutable `Iterable` that contains no elements.




Any attempt to iterate over the returned iterable will result in:


  - `Iterator#hasNext()` always returns `false`
  - `Iterator#next()` throws a `java.util.NoSuchElementException`

#### `size`

```java
public static int size(@Nullable Collection<?> collection)
```

Returns the size of the specified `Collection`.



If the provided collection is null, this method returns 0.

#### `size`

```java
public static int size(@Nullable Iterable<?> iterable)
```

Returns the size of the specified `Iterable`.



If the provided iterable is null, this method returns 0.

#### `addAll`

```java
public static <T> int addAll(@Nullable Collection<T> collection, T... newValues)
```

Adds all the elements in the specified array to the given collection.




If the provided collection is null or empty, no elements are added, and 0 is returned.
If the array is null or has no elements, 0 is also returned.

#### `addAll`

```java
public static <T> int addAll(@Nullable Collection<T> collection, @Nullable Iterable<T> newValues)
```

Adds all the elements in the specified `Iterable` to the given collection.




If the provided collection is null or empty, no elements are added, and 0 is returned.
If the iterable is null or has no elements, 0 is also returned.

#### `first`

```java
public static <T> T first(@Nullable Collection<T> values)
```

Retrieves the first element from the given collection.




If the collection is null or empty, this method returns `null`.
If the collection is an instance of a list, it delegates to `ListUtils#first(List)`.
Otherwise, it retrieves the first element using the iterator obtained from the collection.


### Example Usage
<pre>`Collection list = Arrays.asList("a", "b", "c");
String result1 = CollectionUtils.first(list); // returns "a"

Collection empty = Collections.emptyList();
String result2 = CollectionUtils.first(empty); // returns null

Collection nullCollection = null;
String result3 = CollectionUtils.first(nullCollection); // returns null
`</pre>

#### `first`

```java
public static <T> T first(@Nullable Iterable<T> values)
```

Retrieves the first element from the given `Iterable`.




If the iterable is null or has no elements, this method returns `null`.

#### `first`

```java
public static <T> T first(@Nullable Iterator<T> values)
```

Retrieves the first element from the given `Iterator`.




If the iterator is null or has no elements, this method returns `null`.

#### `emptyQueue`

```java
public static <T> Queue<T> emptyQueue()
```

Returns an empty, immutable `Queue` that throws `UnsupportedOperationException`
for all modification operations.




This method returns a singleton instance of an empty queue. Any attempt to modify the returned queue
will result in an `UnsupportedOperationException`. It is useful as a placeholder or default value
where an empty queue is needed without creating a new instance every time.


### Example Usage
<pre>`Queue emptyQueue = CollectionUtils.emptyQueue();

System.out.println(emptyQueue.isEmpty()); // true
System.out.println(emptyQueue.size());    // 0

try {
    emptyQueue.add("test");
` catch (UnsupportedOperationException e) {
    System.out.println("Modification not allowed"); // This block will execute
}
}</pre>

## See Also

- `Collections`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
