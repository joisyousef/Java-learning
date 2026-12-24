# Maps, Sets, and Enums in Java

## 1. Map Interface

`Map<K, V>` stores **key-value pairs**. Each key is unique, but values can be duplicated. A `Map` is part of the Java Collections Framework, but it does **not** extend the `Collection` interface.

### Common Implementations

| Implementation | Ordering | Typical performance | When to use |
|---|---|---|---|
| `HashMap` | No guaranteed order | `O(1)` average for `put`, `get`, and `remove` | Fast lookups when order does not matter |
| `LinkedHashMap` | Insertion order by default; can use access order | `O(1)` average for basic operations | Preserve iteration order or build an LRU-style cache |
| `TreeMap` | Sorted by key | `O(log n)` for basic operations | Keep keys sorted or use range operations |

`HashMap` allows one `null` key and multiple `null` values. `TreeMap` normally requires keys to be comparable, either through natural ordering or a supplied `Comparator`.

### Basic HashMap Operations

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapDemo {
    public static void main(String[] args) {
        Map<String, Integer> scores = new HashMap<>();

        // Add or update a key-value pair
        scores.put("Alice", 90);
        scores.put("Bob", 85);
        scores.put("Alice", 95); // Replaces Alice's previous value

        // Retrieve a value
        System.out.println(scores.get("Alice")); // 95

        // Check whether a key exists
        System.out.println(scores.containsKey("Bob")); // true

        // Remove an entry
        scores.remove("Bob");

        // Iterate over key-value pairs
        for (Map.Entry<String, Integer> entry : scores.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
    }
}
```

**Useful methods:**

- `put(key, value)` — adds an entry or replaces the value for an existing key.
- `get(key)` — returns the value, or `null` if no mapping is found.
- `getOrDefault(key, defaultValue)` — returns a default when the key is absent.
- `containsKey(key)` / `containsValue(value)` — checks for a key or value.
- `remove(key)` — removes an entry.
- `keySet()` / `values()` / `entrySet()` — provides views of keys, values, or entries.
- `putIfAbsent(key, value)` — adds a mapping only when the key is not already mapped to a non-null value.

Prefer `entrySet()` when you need both the key and value; it avoids looking up each value again with `get()`.

### TreeMap Example

```java
import java.util.Map;
import java.util.TreeMap;

public class TreeMapDemo {
    public static void main(String[] args) {
        Map<Integer, String> products = new TreeMap<>();

        products.put(3, "Keyboard");
        products.put(1, "Mouse");
        products.put(2, "Monitor");

        System.out.println(products);
        // Keys are sorted: {1=Mouse, 2=Monitor, 3=Keyboard}
    }
}
```

### LinkedHashMap Example

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapDemo {
    public static void main(String[] args) {
        Map<Integer, String> items = new LinkedHashMap<>();

        items.put(3, "Apple");
        items.put(1, "Banana");
        items.put(2, "Orange");

        System.out.println(items);
        // Insertion order: {3=Apple, 1=Banana, 2=Orange}
    }
}
```

`LinkedHashMap` can also be configured for access order using its constructor. This is useful when implementing a least-recently-used (LRU) cache.

### Creating Immutable Maps

Java 9 introduced `Map.of()` and `Map.ofEntries()` for creating unmodifiable maps.

```java
import java.util.Map;

Map<String, Integer> smallMap = Map.of(
    "Java", 1,
    "Python", 2,
    "C++", 3
);

Map<String, Integer> largerMap = Map.ofEntries(
    Map.entry("Java", 1),
    Map.entry("Python", 2),
    Map.entry("C++", 3)
);
```

Important points:

- `Map.of()` supports up to 10 key-value pairs; use `Map.ofEntries()` for more.
- These factory methods reject `null` keys and values.
- Duplicate keys cause `IllegalArgumentException`.
- Attempts to modify the returned map throw `UnsupportedOperationException`.
- The map is unmodifiable, but this is not a deep guarantee that mutable objects stored as values cannot change.

---

## 2. Set Interface

`Set<E>` represents a collection of **unique elements**. It does not provide index-based access. The ordering and performance depend on the implementation.

### Common Implementations

| Implementation | Ordering | Typical performance | When to use |
|---|---|---|---|
| `HashSet` | No guaranteed order | `O(1)` average for `add`, `remove`, and `contains` | Store unique values with fast lookups |
| `LinkedHashSet` | Insertion order | `O(1)` average for basic operations | Store unique values while preserving insertion order |
| `TreeSet` | Sorted order | `O(log n)` for basic operations | Store unique values in sorted order |

### HashSet Example

```java
import java.util.HashSet;
import java.util.Set;

public class HashSetDemo {
    public static void main(String[] args) {
        Set<String> fruits = new HashSet<>();

        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Orange");
        fruits.add("Apple"); // Duplicate; the set remains unchanged

        System.out.println(fruits); // Order is not guaranteed
        System.out.println(fruits.contains("Banana")); // true

        fruits.remove("Banana");
        System.out.println(fruits.size()); // 2
    }
}
```

A `HashSet` allows one `null` element. For `HashSet` and `LinkedHashSet`, uniqueness is determined using `equals()` and `hashCode()`. When storing custom objects, implement these methods consistently.

### TreeSet Example

```java
import java.util.Set;
import java.util.TreeSet;

public class TreeSetDemo {
    public static void main(String[] args) {
        Set<String> names = new TreeSet<>();

        names.add("Charlie");
        names.add("Alice");
        names.add("Bob");

        System.out.println(names); // [Alice, Bob, Charlie]
    }
}
```

A `TreeSet` uses natural ordering or a supplied `Comparator`. It treats two elements as the same for set purposes when their comparison result is `0`; make the ordering consistent with `equals()` where possible. With natural ordering, `null` elements are not supported.

### LinkedHashSet Example

```java
import java.util.LinkedHashSet;
import java.util.Set;

public class LinkedHashSetDemo {
    public static void main(String[] args) {
        Set<String> languages = new LinkedHashSet<>();

        languages.add("Java");
        languages.add("Python");
        languages.add("Go");
        languages.add("Java"); // Ignored as a duplicate

        System.out.println(languages); // [Java, Python, Go]
    }
}
```

### Set Operations

The `Set` interface supports common set operations through collection methods. These methods modify the set on which they are called.

```java
Set<Integer> first = new HashSet<>(Set.of(1, 2, 3));
Set<Integer> second = Set.of(3, 4, 5);

// Union: elements from either set
Set<Integer> union = new HashSet<>(first);
union.addAll(second);              // [1, 2, 3, 4, 5] (order may vary)

// Intersection: elements shared by both sets
Set<Integer> intersection = new HashSet<>(first);
intersection.retainAll(second);    // [3]

// Difference: elements in first but not in second
Set<Integer> difference = new HashSet<>(first);
difference.removeAll(second);      // [1, 2]
```

### Creating Unmodifiable Sets

```java
import java.util.Collections;
import java.util.HashSet;
import java.util.Set;

Set<String> original = new HashSet<>();
original.add("Java");
original.add("Python");

Set<String> view = Collections.unmodifiableSet(original);
Set<String> snapshot = Set.copyOf(original); // Java 10+
Set<String> fixed = Set.of("Java", "Python"); // Java 9+
```

- `Collections.unmodifiableSet(original)` creates an unmodifiable **view**. Changes made through `original` are still visible through `view`.
- `Set.copyOf(original)` creates an unmodifiable snapshot of the elements and rejects `null` elements.
- `Set.of(...)` creates an unmodifiable set and rejects `null` elements and duplicates.
- Unmodifiable collections are shallow: mutable objects stored inside them may still be changed.

---

## 3. Enum

An `enum` is a special Java type that represents a fixed set of named constants. Enums improve type safety and readability compared with using arbitrary integers or strings.

### Why Use Enums?

- **Type safety:** a variable can contain only one of the constants defined by its enum type.
- **Readability:** meaningful names make code easier to understand.
- **Maintainability:** valid options are defined in one place.
- **Language support:** enums work with `switch`, loops, and collection utilities such as `EnumSet`.

### Basic Example

```java
public enum OrderStatus {
    PENDING,
    PAID,
    SHIPPED,
    CANCELLED
}
```

```java
public class Main {
    public static void main(String[] args) {
        OrderStatus status = OrderStatus.PAID;

        switch (status) {
            case PENDING -> System.out.println("Waiting for payment");
            case PAID -> System.out.println("Payment received");
            case SHIPPED -> System.out.println("Order shipped");
            case CANCELLED -> System.out.println("Order cancelled");
        }
    }
}
```

The arrow-style `switch` shown above is supported in modern Java versions (standardized in Java 14). Traditional `case` and `break` syntax is also available.

### Associating Data and Behavior with Enum Constants

Enums can have fields, constructors, and methods. Their constructors cannot be called directly; enum constructors are implicitly private.

```java
public enum Day {
    MONDAY("Mon"),
    TUESDAY("Tue"),
    WEDNESDAY("Wed"),
    THURSDAY("Thu"),
    FRIDAY("Fri"),
    SATURDAY("Sat"),
    SUNDAY("Sun");

    private final String abbreviation;

    Day(String abbreviation) {
        this.abbreviation = abbreviation;
    }

    public String getAbbreviation() {
        return abbreviation;
    }
}
```

```java
for (Day day : Day.values()) {
    System.out.println(day + " -> " + day.getAbbreviation());
}

Day selected = Day.valueOf("MONDAY");
System.out.println(selected.getAbbreviation()); // Mon
```

Useful enum methods include:

- `values()` — returns an array of all enum constants in declaration order.
- `valueOf(String)` — returns the constant with the exact specified name; otherwise throws `IllegalArgumentException`.
- `name()` — returns the declared constant name.
- `ordinal()` — returns its position in the declaration, starting at zero. Avoid using ordinals as persistent IDs because reordering constants changes them.

An enum can implement interfaces, but it cannot extend another class because every enum already extends `java.lang.Enum`.

### EnumSet

`EnumSet` is a specialized, efficient `Set` implementation designed specifically for enum constants.

```java
import java.util.EnumSet;

public class EnumSetDemo {
    enum Permission {
        READ, WRITE, DELETE, EXECUTE
    }

    public static void main(String[] args) {
        EnumSet<Permission> permissions = EnumSet.of(
            Permission.READ,
            Permission.WRITE
        );

        permissions.add(Permission.DELETE);
        permissions.remove(Permission.WRITE);

        System.out.println(permissions); // [READ, DELETE]
        System.out.println(permissions.contains(Permission.READ)); // true
    }
}
```

Key points:

- It can contain constants from only one enum type.
- It does not allow `null` elements.
- Iteration follows the enum constants' declaration order.
- It is mutable and not thread-safe by default.
- It is internally optimized for enum values, commonly using a bit-vector representation.

### Enums and the Singleton Pattern

An enum with one constant can implement a singleton safely and simply:

```java
public enum AppConfig {
    INSTANCE;

    public void printStatus() {
        System.out.println("Application is running");
    }
}
```

Usage: `AppConfig.INSTANCE.printStatus();`

---

## 4. Quick Comparison

| Need | Recommended type |
|---|---|
| Key-value lookup | `HashMap` |
| Key-value lookup with insertion order | `LinkedHashMap` |
| Key-value lookup with sorted keys | `TreeMap` |
| Unique elements, order not important | `HashSet` |
| Unique elements in insertion order | `LinkedHashSet` |
| Unique elements in sorted order | `TreeSet` |
| Fixed set of named values | `enum` |
| Set of constants from one enum type | `EnumSet` |

---

## 5. Interview Questions

### 1. What is the difference between `HashMap`, `LinkedHashMap`, and `TreeMap`?

`HashMap` does not guarantee iteration order. `LinkedHashMap` preserves insertion order by default. `TreeMap` sorts entries by key. Their typical basic-operation costs are `O(1)` average for the hash-based maps and `O(log n)` for `TreeMap`.

### 2. How does a `HashSet` prevent duplicates?

`HashSet` is backed by a hash table. It uses `hashCode()` to locate a bucket and `equals()` to distinguish equal elements. For custom objects, implement `equals()` and `hashCode()` consistently.

### 3. What is the difference between `HashSet` and `TreeSet`?

`HashSet` offers average `O(1)` basic operations and no ordering guarantee. `TreeSet` keeps elements sorted and provides `O(log n)` basic operations. A `TreeSet` uses natural ordering or a `Comparator`.

### 4. Why use an enum instead of integer or string constants?

Enums provide a dedicated type containing only the allowed constants. This improves readability and lets the compiler catch invalid assignments.

### 5. What is the difference between `Collections.unmodifiableSet()` and `Set.of()`?

`Collections.unmodifiableSet()` returns an unmodifiable view of an existing set, so changes to the backing set remain visible. `Set.of()` creates an unmodifiable set directly and rejects nulls and duplicates.

---

## Key Takeaways

- Choose a `Map` when data is stored as key-value pairs; choose a `Set` when only unique elements matter.
- Select the implementation based on whether you need fast lookup, insertion order, or sorted order.
- Use `entrySet()` to iterate over both keys and values in a map.
- Implement `equals()` and `hashCode()` correctly for custom objects stored in hash-based sets or used as hash-map keys.
- Use enums for a fixed set of domain values, and `EnumSet` when you need a set of enum constants.
