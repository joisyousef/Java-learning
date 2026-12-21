# Java Collections and Wrapper Classes

## 1. Java Collections Framework (JCF)

The Java Collections Framework provides interfaces and classes for storing and manipulating groups of objects.

### Main Collection Types

| Type | Purpose | Common Implementations |
|---|---|---|
| `List` | Ordered collection; allows duplicates and index-based access. | `ArrayList`, `LinkedList`, `Vector` |
| `Set` | Stores unique elements. | `HashSet`, `LinkedHashSet`, `TreeSet` |
| `Queue` | Holds elements for processing; ordering depends on the implementation. | `LinkedList`, `PriorityQueue`, `ArrayDeque` |
| `Deque` | Double-ended queue; insertion and removal are supported at both ends. | `ArrayDeque`, `LinkedList` |
| `Map` | Stores key-value pairs; keys must be unique, but values can repeat. | `HashMap`, `LinkedHashMap`, `TreeMap` |

> **Important:** `Map` is part of the Collections Framework, but it does **not** extend the `Collection` interface.

### Simplified Interface Hierarchy

```text
Iterable
   └── Collection
       ├── List
       ├── Set
       └── Queue
           └── Deque

Map  (separate from Collection)
```

`ArrayList`, `HashSet`, and `PriorityQueue` are classes that implement these interfaces; they are not subinterfaces.

### Common Implementations

| Implementation | Key characteristics |
|---|---|
| `ArrayList` | Resizable array. Fast index-based access; inserting or removing near the beginning or middle can require shifting elements. |
| `LinkedList` | Doubly linked list. Supports operations at both ends efficiently; accessing an element by index requires traversal. |
| `HashSet` | Stores unique elements; does not guarantee iteration order. |
| `LinkedHashSet` | Stores unique elements and preserves insertion order. |
| `TreeSet` | Stores unique elements in sorted order. |
| `HashMap` | Stores key-value pairs; does not guarantee iteration order. Basic `get` and `put` operations are typically O(1). |
| `LinkedHashMap` | Preserves insertion order (or access order when configured). |
| `TreeMap` | Keeps entries sorted by key; basic operations are O(log n). |
| `PriorityQueue` | Retrieves elements according to priority/natural ordering, not necessarily FIFO. |
| `ArrayDeque` | Resizable array implementation of `Deque`; useful for queues and stacks. |

**Choosing a collection:**
- Need ordered elements with duplicates and index access? Use `ArrayList` in most cases.
- Need uniqueness? Use `HashSet`.
- Need key-value lookup? Use `HashMap`.
- Need sorted elements or keys? Consider `TreeSet` or `TreeMap`.
- Need FIFO processing? Use a queue implementation with FIFO behavior, such as `ArrayDeque`.
- Need priority-based processing? Use `PriorityQueue`.

### Example

```java
List<String> names = new ArrayList<>();
names.add("Ali");
names.add("Mona");
names.add("Ali"); // List allows duplicates

Set<String> uniqueNames = new HashSet<>(names); // Removes duplicates

Map<Integer, String> users = new HashMap<>();
users.put(1, "Ali");
users.put(2, "Mona");

Queue<String> tasks = new ArrayDeque<>();
tasks.offer("Build");
tasks.offer("Test");
String nextTask = tasks.poll(); // Retrieves and removes the head
```

Use the interface as the variable type (`List`, `Set`, `Map`, or `Queue`) and choose the implementation based on the required behavior.

---

## 2. Wrapper Classes

Wrapper classes represent primitive values as objects. They are useful when an API requires objects, especially with generics and collections.

| Primitive | Wrapper class |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

Wrapper classes are in `java.lang`, so they do not need to be imported explicitly. They are immutable: once created, their values cannot be changed.

### Why Are They Needed?

Java generics work with reference types, not primitive types. Therefore, collections use wrapper classes:

```java
List<Integer> scores = new ArrayList<>();
scores.add(95); // int is autoboxed to Integer
```

You cannot declare `List<int>`.

---

## 3. Boxing and Unboxing

### Boxing

**Boxing** converts a primitive value into its corresponding wrapper object.

```java
int number = 10;
Integer boxed = Integer.valueOf(number); // Explicit boxing
```

### Unboxing

**Unboxing** converts a wrapper object into its corresponding primitive value.

```java
Integer boxed = Integer.valueOf(20);
int number = boxed.intValue(); // Explicit unboxing
```

### Autoboxing and Auto-unboxing

Java can perform these conversions automatically:

```java
int number = 10;
Integer wrapper = number; // Autoboxing

Integer anotherWrapper = Integer.valueOf(20);
int anotherNumber = anotherWrapper; // Auto-unboxing
```

Autoboxing and auto-unboxing make code shorter, but they can create objects and add overhead in performance-sensitive code.

**Important:** Auto-unboxing a `null` wrapper throws a `NullPointerException`.

```java
Integer value = null;
int number = value; // NullPointerException
```

Check for `null` before unboxing when a wrapper may not contain a value.

---

## 4. Converting Strings and Primitives

`valueOf()` and parsing methods are related, but they do different things:

- `Integer.valueOf("123")` returns an `Integer` object.
- `Integer.parseInt("123")` returns a primitive `int`.

```java
String text = "123";

Integer wrapper = Integer.valueOf(text);
int primitive = Integer.parseInt(text);

double decimal = Double.parseDouble("3.14");
Double decimalWrapper = Double.valueOf("3.14");
```

Invalid numeric text causes a `NumberFormatException`:

```java
int value = Integer.parseInt("hello"); // NumberFormatException
```

`valueOf(String)` is **string conversion**, not the definition of boxing. Boxing specifically means converting a primitive value into its wrapper type.

---

## 5. Wrapper Object Caching

Some wrapper classes reuse objects for certain values when `valueOf()` is called. This can reduce object creation.

```java
Integer first = Integer.valueOf(10);
Integer second = Integer.valueOf(10);

System.out.println(first == second); // true for this cached value
```

For `Integer`, Java guarantees caching for values from `-128` through `127`. Other wrapper classes have their own specified caching behavior; do not assume that every wrapper value is cached.

**Never use `==` to compare wrapper values.** It compares object references, not the numeric values. Use `equals()` or unbox safely:

```java
Integer first = Integer.valueOf(1000);
Integer second = Integer.valueOf(1000);

System.out.println(first.equals(second)); // true
```

Use `==` when you intentionally want to compare object identity, not value equality.

---

## 6. Key Takeaways

- Choose a collection based on ordering, duplicates, lookup needs, and performance.
- `Map` belongs to the Collections Framework but is separate from the `Collection` hierarchy.
- `PriorityQueue` is priority-based; it is not a normal FIFO queue.
- Wrapper classes allow primitive values to be used where objects are required, including collections.
- Boxing converts primitive to wrapper; unboxing converts wrapper to primitive.
- Autoboxing and auto-unboxing perform those conversions automatically.
- `valueOf(String)` returns a wrapper object, while parsing methods such as `parseInt()` return primitives.
- Avoid unboxing `null`, and use `equals()` rather than `==` to compare wrapper values.
