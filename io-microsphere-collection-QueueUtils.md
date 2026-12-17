# QueueUtils

**Type:** `Class` | **Module:** `microsphere-java-core` | **Package:** `io.microsphere.collection` | **Since:** `1.0.0`

> **Source:** [`microsphere-java-core/src/main/java/io/microsphere/collection/QueueUtils.java`](https://github.com/microsphere-projects/microsphere-java/blob/main/microsphere-java-core/src/main/java/io/microsphere/collection/QueueUtils.java)

## Overview

The utilities class for Java `Queue`

### Declaration

```java
public abstract class QueueUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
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

### Method Examples

#### `isQueue`

```java
Queue<String> queue = new LinkedList<>();
boolean result = isQueue(queue); // returns true

List<String> list = new ArrayList<>();
result = isQueue(list); // returns false
```

#### `isQueue`

```java
boolean result = isQueue(LinkedList.class); // returns true

result = isQueue(ArrayList.class); // returns false
```

#### `isDeque`

```java
Deque<String> deque = new LinkedList<>();
boolean result = isDeque(deque); // returns true

List<String> list = new ArrayList<>();
result = isDeque(list); // returns false
```

#### `emptyQueue`

```java
Queue<String> empty = emptyQueue();
boolean isEmpty = empty.isEmpty(); // returns true
int size = empty.size(); // returns 0
```

#### `emptyDeque`

```java
Deque<String> empty = emptyDeque();
boolean isEmpty = empty.isEmpty(); // returns true
int size = empty.size(); // returns 0
```

#### `unmodifiableQueue`

```java
Queue<String> mutableQueue = new LinkedList<>();
mutableQueue.add("Hello");
Queue<String> unmodifiable = unmodifiableQueue(mutableQueue);

unmodifiable.add("World"); // throws UnsupportedOperationException
```

#### `unmodifiableDeque`

```java
Deque<String> mutableDeque = new LinkedList<>();
mutableDeque.add("Hello");
Deque<String> unmodifiable = unmodifiableDeque(mutableDeque);

unmodifiable.addFirst("World"); // throws UnsupportedOperationException
```

#### `singletonQueue`

```java
Queue<String> singleton = singletonQueue("Hello");
boolean isEmpty = singleton.isEmpty(); // returns false
int size = singleton.size(); // returns 1
String value = singleton.poll(); // returns "Hello"
```

#### `singletonDeque`

```java
Deque<String> singleton = singletonDeque("Hello");
boolean isEmpty = singleton.isEmpty(); // returns false
int size = singleton.size(); // returns 1
String value = singleton.pollFirst(); // returns "Hello"
```

#### `reversedDeque`

```java
Deque<String> deque = new LinkedList<>();
deque.addLast("A");
deque.addLast("B");
deque.addLast("C");

Deque<String> reversed = reversedDeque(deque);
String first = reversed.peekFirst(); // returns "C"
String last = reversed.peekLast();   // returns "A"

// Iterating through the reversed view
for (String value : reversed) {
    System.out.println(value); // prints "C", "B", "A"
}
```

#### `ofQueue`

```java
Queue<String> queue = ofQueue("Hello", "World");
System.out.println(queue); // prints [Hello, World]

Queue<Integer> emptyQueue = ofQueue();
System.out.println(emptyQueue); // prints []

queue.add("Java"); // throws UnsupportedOperationException
```

#### `newArrayDeque`

```java
ArrayDeque<String> deque = newArrayDeque();
deque.add("Hello");
deque.add("World");
System.out.println(deque); // prints [Hello, World]
```

#### `newArrayDeque`

```java
ArrayDeque<String> deque = newArrayDeque(16);
deque.add("Hello");
deque.add("World");
System.out.println(deque); // prints [Hello, World]
```

#### `newArrayDeque`

```java
ArrayDeque<String> deque = newArrayDeque("Hello", "World");
System.out.println(deque); // prints [Hello, World]

ArrayDeque<Integer> emptyDeque = newArrayDeque();
System.out.println(emptyDeque); // prints []
```

#### `newArrayDeque`

```java
List<String> list = Arrays.asList("Hello", "World");
    ArrayDeque<String> deque = QueueUtils.newArrayDeque(list);
    System.out.println(deque); // prints [Hello, World]

    Set<Integer> set = new HashSet<>(Arrays.asList(1, 2, 3));
    ArrayDeque<Integer> intDeque = QueueUtils.newArrayDeque(set);
    System.out.println(intDeque.size()); // prints 3

    ArrayDeque<String> emptyDeque = QueueUtils.newArrayDeque(Collections.emptyList());
    System.out.println(emptyDeque.isEmpty()); // prints true
```

#### `newPriorityQueue`

```java
Queue<Integer> queue = QueueUtils.newPriorityQueue();
    System.out.println(queue.isEmpty()); // Output: true

    queue.add(3);
    queue.add(1);
    queue.add(2);
    System.out.println(queue.poll()); // Output: 1
```

#### `newPriorityQueue`

```java
Queue<Integer> queue = QueueUtils.newPriorityQueue(10);
    System.out.println(queue.isEmpty()); // Output: true
```

#### `newPriorityQueue`

```java
Queue<Integer> queue = QueueUtils.newPriorityQueue(Comparator.reverseOrder());
    queue.add(1);
    queue.add(3);
    queue.add(2);
    System.out.println(queue.poll()); // Output: 3
```

#### `newPriorityQueue`

```java
Collection<Integer> original = Arrays.asList(3, 1, 2);
    Queue<Integer> queue = QueueUtils.newPriorityQueue(original);
    System.out.println(queue.poll()); // Output: 1
```

#### `newConcurrentLinkedQueue`

```java
Queue<String> queue = QueueUtils.newConcurrentLinkedQueue();
    System.out.println(queue.isEmpty()); // Output: true

    queue.add("Hello");
    System.out.println(queue.poll()); // Output: Hello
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
import io.microsphere.collection.QueueUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isQueue` | Checks whether the specified `Iterable` is an instance of `Queue`. |
| `isQueue` | Checks whether the specified `Class type` is an instance of `Queue`. |
| `isDeque` | Checks whether the specified `Iterable` is an instance of `Deque`. |
| `emptyQueue` | Returns an empty immutable queue instance. |
| `emptyDeque` | Returns an empty immutable deque instance. |
| `unmodifiableQueue` | Returns an unmodifiable view of the given queue. |
| `unmodifiableDeque` | Returns an unmodifiable view of the given deque. |
| `singletonQueue` | Returns an immutable queue containing only the specified element. |
| `singletonDeque` | Returns an immutable deque containing only the specified element. |
| `reversedDeque` | Returns a reversed view of the specified deque. |
| `ofQueue` | Creates an immutable queue containing the specified elements. |
| `newArrayDeque` | Creates a new empty `ArrayDeque` instance. |
| `newArrayDeque` | Creates a new `ArrayDeque` instance with the specified initial capacity. |
| `newArrayDeque` | Creates a new `ArrayDeque` instance containing the specified elements. |
| `newArrayDeque` | Creates a new `ArrayDeque` instance containing all elements from the specified `Collection`. |
| `newPriorityQueue` | Creates a new empty `PriorityQueue` instance. |
| `newPriorityQueue` | Creates a new `PriorityQueue` instance with the specified initial capacity. |
| `newPriorityQueue` | Creates a new `PriorityQueue` instance with the specified comparator. |
| `newPriorityQueue` | Creates a new `PriorityQueue` instance from the specified `Collection`. |
| `newConcurrentLinkedQueue` | Creates a new empty `ConcurrentLinkedQueue` instance. |

### Method Details

#### `isQueue`

```java
public static boolean isQueue(@Nullable Object values)
```

Checks whether the specified `Iterable` is an instance of `Queue`.

### Example Usage
<pre>`Queue queue = new LinkedList<>();
boolean result = isQueue(queue); // returns true

List list = new ArrayList<>();
result = isQueue(list); // returns false
`</pre>

#### `isQueue`

```java
public static boolean isQueue(@Nullable Class<?> type)
```

Checks whether the specified `Class type` is an instance of `Queue`.

### Example Usage
<pre>`boolean result = isQueue(LinkedList.class); // returns true

result = isQueue(ArrayList.class); // returns false
`</pre>

#### `isDeque`

```java
public static boolean isDeque(Iterable<?> values)
```

Checks whether the specified `Iterable` is an instance of `Deque`.

### Example Usage
<pre>`Deque deque = new LinkedList<>();
boolean result = isDeque(deque); // returns true

List list = new ArrayList<>();
result = isDeque(list); // returns false
`</pre>

#### `emptyQueue`

```java
public static <E> Queue<E> emptyQueue()
```

Returns an empty immutable queue instance.

### Example Usage
<pre>`Queue empty = emptyQueue();
boolean isEmpty = empty.isEmpty(); // returns true
int size = empty.size(); // returns 0
`</pre>

#### `emptyDeque`

```java
public static <E> Deque<E> emptyDeque()
```

Returns an empty immutable deque instance.

### Example Usage
<pre>`Deque empty = emptyDeque();
boolean isEmpty = empty.isEmpty(); // returns true
int size = empty.size(); // returns 0
`</pre>

#### `unmodifiableQueue`

```java
public static <E> Queue<E> unmodifiableQueue(Queue<E> queue)
```

Returns an unmodifiable view of the given queue.




This method wraps the provided queue in an `UnmodifiableQueue`, which prevents any modifications to the queue.
Any attempt to modify the returned queue will result in an `UnsupportedOperationException`.


### Example Usage
<pre>`Queue mutableQueue = new LinkedList<>();
mutableQueue.add("Hello");
Queue unmodifiable = unmodifiableQueue(mutableQueue);

unmodifiable.add("World"); // throws UnsupportedOperationException
`</pre>

#### `unmodifiableDeque`

```java
public static <E> Deque<E> unmodifiableDeque(Deque<E> deque)
```

Returns an unmodifiable view of the given deque.




This method wraps the provided deque in an `UnmodifiableDeque`, which prevents any modifications to the deque.
Any attempt to modify the returned deque will result in an `UnsupportedOperationException`.


### Example Usage
<pre>`Deque mutableDeque = new LinkedList<>();
mutableDeque.add("Hello");
Deque unmodifiable = unmodifiableDeque(mutableDeque);

unmodifiable.addFirst("World"); // throws UnsupportedOperationException
`</pre>

#### `singletonQueue`

```java
public static <E> Queue<E> singletonQueue(E element)
```

Returns an immutable queue containing only the specified element.




The returned queue is a singleton instance that holds exactly one element. It is immutable,
so any attempt to modify the queue will result in an `UnsupportedOperationException`.


### Example Usage
<pre>`Queue singleton = singletonQueue("Hello");
boolean isEmpty = singleton.isEmpty(); // returns false
int size = singleton.size(); // returns 1
String value = singleton.poll(); // returns "Hello"
`</pre>

#### `singletonDeque`

```java
public static <E> Deque<E> singletonDeque(E element)
```

Returns an immutable deque containing only the specified element.




The returned deque is a singleton instance that holds exactly one element. It is immutable,
so any attempt to modify the deque will result in an `UnsupportedOperationException`.


### Example Usage
<pre>`Deque singleton = singletonDeque("Hello");
boolean isEmpty = singleton.isEmpty(); // returns false
int size = singleton.size(); // returns 1
String value = singleton.pollFirst(); // returns "Hello"
`</pre>

#### `reversedDeque`

```java
public static <E> Deque<E> reversedDeque(Deque<E> deque)
```

Returns a reversed view of the specified deque.




This method wraps the provided deque in a `ReversedDeque`, which presents the elements in reverse order.
Modifications to the original deque are reflected in the reversed view, and vice versa.
However, attempts to modify the reversed view may result in an `UnsupportedOperationException`
depending on the underlying implementation.


### Example Usage
<pre>`Deque deque = new LinkedList<>();
deque.addLast("A");
deque.addLast("B");
deque.addLast("C");

Deque reversed = reversedDeque(deque);
String first = reversed.peekFirst(); // returns "C"
String last = reversed.peekLast();   // returns "A"

// Iterating through the reversed view
for (String value : reversed) {
    System.out.println(value); // prints "C", "B", "A"
`
}</pre>

#### `ofQueue`

```java
public static <E> Queue<E> ofQueue(E... elements)
```

Creates an immutable queue containing the specified elements.




This method first creates a new `ArrayDeque` with the given elements and then wraps it
in an unmodifiable view using `#unmodifiableQueue(Queue)`. The resulting queue is immutable,
so any attempt to modify it will result in an `UnsupportedOperationException`.


### Example Usage
<pre>`Queue queue = ofQueue("Hello", "World");
System.out.println(queue); // prints [Hello, World]

Queue emptyQueue = ofQueue();
System.out.println(emptyQueue); // prints []

queue.add("Java"); // throws UnsupportedOperationException
`</pre>

#### `newArrayDeque`

```java
public static <E> ArrayDeque<E> newArrayDeque()
```

Creates a new empty `ArrayDeque` instance.

### Example Usage
<pre>`ArrayDeque deque = newArrayDeque();
deque.add("Hello");
deque.add("World");
System.out.println(deque); // prints [Hello, World]
`</pre>

#### `newArrayDeque`

```java
public static <E> ArrayDeque<E> newArrayDeque(int initialCapacity)
```

Creates a new `ArrayDeque` instance with the specified initial capacity.

### Example Usage
<pre>`ArrayDeque deque = newArrayDeque(16);
deque.add("Hello");
deque.add("World");
System.out.println(deque); // prints [Hello, World]
`</pre>

#### `newArrayDeque`

```java
public static <E> ArrayDeque<E> newArrayDeque(E... elements)
```

Creates a new `ArrayDeque` instance containing the specified elements.

### Example Usage
<pre>`ArrayDeque deque = newArrayDeque("Hello", "World");
System.out.println(deque); // prints [Hello, World]

ArrayDeque emptyDeque = newArrayDeque();
System.out.println(emptyDeque); // prints []
`</pre>

#### `newArrayDeque`

```java
public static <E> ArrayDeque<E> newArrayDeque(Collection<? extends E> elements)
```

Creates a new `ArrayDeque` instance containing all elements from the specified `Collection`.



This method delegates to the `ArrayDeque` constructor that accepts a collection,
ensuring all elements from the input collection are included in the resulting deque.
The returned deque is modifiable and allows null elements.

### Example Usage
<pre>`List list = Arrays.asList("Hello", "World");
    ArrayDeque deque = QueueUtils.newArrayDeque(list);
    System.out.println(deque); // prints [Hello, World]

    Set set = new HashSet<>(Arrays.asList(1, 2, 3));
    ArrayDeque intDeque = QueueUtils.newArrayDeque(set);
    System.out.println(intDeque.size()); // prints 3

    ArrayDeque emptyDeque = QueueUtils.newArrayDeque(Collections.emptyList());
    System.out.println(emptyDeque.isEmpty()); // prints true
`</pre>

#### `newPriorityQueue`

```java
public static <E> PriorityQueue<E> newPriorityQueue()
```

Creates a new empty `PriorityQueue` instance.



This method provides a convenient way to create an empty priority queue.
The returned queue orders elements according to their natural ordering.

### Example Usage
<pre>`Queue queue = QueueUtils.newPriorityQueue();
    System.out.println(queue.isEmpty()); // Output: true

    queue.add(3);
    queue.add(1);
    queue.add(2);
    System.out.println(queue.poll()); // Output: 1
`</pre>

#### `newPriorityQueue`

```java
public static <E> PriorityQueue<E> newPriorityQueue(int initialCapacity)
```

Creates a new `PriorityQueue` instance with the specified initial capacity.



This method provides a convenient way to create a priority queue with a predefined initial size.

### Example Usage
<pre>`Queue queue = QueueUtils.newPriorityQueue(10);
    System.out.println(queue.isEmpty()); // Output: true
`</pre>

#### `newPriorityQueue`

```java
public static <E> PriorityQueue<E> newPriorityQueue(Comparator<? super E> comparator)
```

Creates a new `PriorityQueue` instance with the specified comparator.



This method provides a convenient way to create a priority queue with a custom comparator.

### Example Usage
<pre>`Queue queue = QueueUtils.newPriorityQueue(Comparator.reverseOrder());
    queue.add(1);
    queue.add(3);
    queue.add(2);
    System.out.println(queue.poll()); // Output: 3
`</pre>

#### `newPriorityQueue`

```java
public static <E> PriorityQueue<E> newPriorityQueue(Collection<? extends E> elements)
```

Creates a new `PriorityQueue` instance from the specified `Collection`.



This method converts the given `Collection` into a `PriorityQueue`.

### Example Usage
<pre>`Collection original = Arrays.asList(3, 1, 2);
    Queue queue = QueueUtils.newPriorityQueue(original);
    System.out.println(queue.poll()); // Output: 1
`</pre>

#### `newConcurrentLinkedQueue`

```java
public static <E> ConcurrentLinkedQueue<E> newConcurrentLinkedQueue()
```

Creates a new empty `ConcurrentLinkedQueue` instance.



This method provides a convenient way to create an empty concurrent linked queue.
The returned queue is thread-safe and allows for safe concurrent operations.

### Example Usage
<pre>`Queue queue = QueueUtils.newConcurrentLinkedQueue();
    System.out.println(queue.isEmpty()); // Output: true

    queue.add("Hello");
    System.out.println(queue.poll()); // Output: Hello
`</pre>

## See Also

- `Queue`

---

*This documentation was auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java).*
