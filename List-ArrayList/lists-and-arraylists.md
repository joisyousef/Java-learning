# Lists and ArrayLists in Java

## 1. The `List` Interface

`List` is part of the Java Collections Framework. It represents an **ordered collection** whose elements can be accessed by index.

### Key characteristics

- Preserves element order.
- Allows duplicate elements.
- Supports index-based access and insertion.
- Its size can grow or shrink dynamically.
- Whether `null` is allowed depends on the implementation.

### Common implementations

| Implementation | Main characteristics | Typical use |
|---|---|---|
| `ArrayList` | Resizable array; fast index access | General-purpose lists and frequent reads |
| `LinkedList` | Doubly linked list; implements both `List` and `Deque` | Queue/deque operations and changes at the ends |
| `Vector` | Synchronized legacy resizable array | Mainly legacy code |
| `Stack` | Legacy LIFO class that extends `Vector` | Prefer `Deque` / `ArrayDeque` for new stack code |

> **Important:** `List` is an interface, not a concrete class. Declare variables using the interface and instantiate an implementation, for example `List<String> names = new ArrayList<>();`.

### Common operations

| Operation | Example | Purpose |
|---|---|---|
| Add | `list.add("Java")` | Add at the end |
| Insert | `list.add(0, "Java")` | Insert at an index |
| Read | `list.get(0)` | Get an element by index |
| Replace | `list.set(0, "Spring")` | Replace an element |
| Remove by index | `list.remove(0)` | Remove the element at an index |
| Remove by value | `list.remove("Java")` | Remove the first matching element |
| Search | `list.contains("Java")` | Check whether a value exists |
| Size / empty | `list.size()`, `list.isEmpty()` | Inspect the list |
| Clear | `list.clear()` | Remove all elements |

## 2. `ArrayList`

`ArrayList` is a resizable-array implementation of `List`, available in `java.util`.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> languages = new ArrayList<>();

        languages.add("Java");
        languages.add("Python");
        languages.add("C++");

        System.out.println(languages.get(0)); // Java

        for (String language : languages) {
            System.out.println(language);
        }

        languages.remove("Python");
        System.out.println(languages); // [Java, C++]
    }
}
```

### Performance

| Operation | Typical time complexity |
|---|---:|
| Access by index (`get`) | `O(1)` |
| Search by value (`contains`, `indexOf`) | `O(n)` |
| Add at the end | Amortized `O(1)` |
| Insert or remove at an arbitrary index | `O(n)` |

Adding at the end is usually constant time, but occasionally the backing array must grow and copy its elements. Inserting or removing near the beginning or middle requires shifting elements.

### Important details

- `ArrayList` is **not thread-safe**. Concurrent structural modification requires external synchronization or a suitable concurrent design.
- It stores objects, not primitive values. Primitive values are stored through wrapper classes using autoboxing, such as `List<Integer>`.
- Prefer `List` as the variable type when you do not need `ArrayList`-specific functionality.

## 3. The Diamond Operator (`<>`)

Introduced in Java 7, the diamond operator lets the compiler infer generic type arguments from the variable declaration or surrounding context.

```java
// Before Java 7
List<String> names = new ArrayList<String>();

// Java 7+
List<String> names = new ArrayList<>();
```

It reduces duplicated type information while preserving compile-time type safety.

## 4. Immutable and Unmodifiable Lists

An immutable list cannot have its structure changed after creation. Be aware that an unmodifiable list does not necessarily make the objects stored inside it immutable.

### `Collections.unmodifiableList()`

This creates an **unmodifiable view** of an existing list. Changes made through the view are rejected, but changes to the original list are still visible through the view.

```java
List<String> source = new ArrayList<>(List.of("Apple", "Banana"));
List<String> view = Collections.unmodifiableList(source);

// view.add("Orange"); // UnsupportedOperationException
source.add("Orange");  // Allowed; view now also shows Orange
```

### `List.of()` (Java 9+)

Creates an unmodifiable list containing the provided elements. It rejects `null` elements.

```java
List<String> fruits = List.of("Apple", "Banana", "Orange");
// fruits.add("Grapes"); // UnsupportedOperationException
```

### `List.copyOf()` (Java 10+)

Creates an unmodifiable copy of another collection. Later structural changes to the source collection are not reflected in the copy. It also rejects `null` elements.

```java
List<String> source = new ArrayList<>(List.of("Apple", "Banana"));
List<String> copy = List.copyOf(source);

source.add("Orange"); // copy remains [Apple, Banana]
```

> **Remember:** These operations provide shallow immutability. If a list contains mutable objects, those objects may still be changed.

## 5. Iterating Over an `ArrayList`

### Enhanced `for` loop

Use it when you simply need to read each element.

```java
for (String name : names) {
    System.out.println(name);
}
```

### `Iterator`

Use an iterator when you need to remove elements safely while traversing.

```java
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();
    if (name.isBlank()) {
        iterator.remove();
    }
}
```

Do not structurally modify an `ArrayList` directly while using a for-each loop or its iterator. This commonly causes `ConcurrentModificationException`. The iterator's own `remove()` method is the supported removal approach during iteration.

### `ListIterator`

`ListIterator` supports forward and backward traversal. It can also add, replace, and remove elements while iterating.

```java
ListIterator<String> iterator = names.listIterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}

while (iterator.hasPrevious()) {
    System.out.println(iterator.previous());
}
```

The reverse loop works after the forward loop has moved the iterator to the end. A newly created `ListIterator` starts at the beginning.

## 6. Sorting Lists

### Natural ordering

Use `Collections.sort()` or `List.sort(null)` when the elements implement `Comparable`.

```java
List<Integer> numbers = new ArrayList<>(List.of(5, 2, 8, 1, 10));
Collections.sort(numbers);

System.out.println(numbers); // [1, 2, 5, 8, 10]
```

### `Comparable` — define natural ordering

A class implements `Comparable<T>` when it has a natural/default ordering. Implement `compareTo()` in the class itself.

```java
class Person implements Comparable<Person> {
    private final int age;

    Person(int age) {
        this.age = age;
    }

    @Override
    public int compareTo(Person other) {
        return Integer.compare(this.age, other.age);
    }
}
```

Then sort with `Collections.sort(people)` or `people.sort(null)`.

### `Comparator` — define external/custom ordering

A `Comparator<T>` defines a comparison strategy outside the class. It is useful when you need different sorting rules for the same type.

```java
people.sort(Comparator.comparing(Person::getName));
```

For a simple type such as `String`, sort by length:

```java
List<String> words = new ArrayList<>(List.of("pear", "banana", "fig"));
words.sort(Comparator.comparingInt(String::length));
```

Useful comparator methods include `comparing()`, `comparingInt()`, `thenComparing()`, and `reversed()`.

### `Comparable` vs `Comparator`

| `Comparable` | `Comparator` |
|---|---|
| Implemented by the class being compared | Separate comparison strategy |
| Defines the class's natural ordering | Defines alternative/custom orderings |
| Method: `compareTo(other)` | Method: `compare(first, second)` |
| Sort with `Collections.sort(list)` | Sort with `list.sort(comparator)` or `Collections.sort(list, comparator)` |

Use `Integer.compare(a, b)` rather than `a - b` to avoid integer-overflow bugs in comparison logic.

## 7. Interview Questions

### 1. What is the difference between `List` and `ArrayList`?

`List` is an interface that defines ordered collection behavior. `ArrayList` is a concrete resizable-array implementation of that interface.

### 2. What is the difference between `ArrayList` and `LinkedList`?

`ArrayList` provides fast index-based access (`O(1)`) but may shift elements when inserting or removing in the middle (`O(n)`). `LinkedList` has slow index-based access (`O(n)`); adding or removing at either end is efficient. Choose based on the operations your application performs most often.

### 3. Is `ArrayList` thread-safe?

No. Concurrent structural modifications need synchronization or a thread-safe alternative. `Collections.synchronizedList()` can provide synchronized access, but iteration still requires synchronizing on the returned list.

### 4. What is the difference between `Comparable` and `Comparator`?

`Comparable` defines a type's natural ordering through `compareTo()`. `Comparator` defines an external ordering through `compare()`, allowing multiple sorting strategies without changing the class.

### 5. What is the difference between `Collections.unmodifiableList()` and `List.of()`?

`unmodifiableList()` creates a view backed by the original list, so changes to the original can appear in the view. `List.of()` creates an unmodifiable list from the supplied elements. Both reject modification through the returned list; `List.of()` also rejects `null` elements.

### 6. What can happen if you remove an item from an `ArrayList` inside a for-each loop?

It can throw `ConcurrentModificationException` because the list is structurally modified outside the loop's iterator. Use `Iterator.remove()` or another appropriate removal approach.

---

## Quick Revision

- `List` is ordered, index-based, and allows duplicates.
- `ArrayList` is backed by a resizable array: `get()` is `O(1)`, search is `O(n)`, and insertion/removal in the middle is `O(n)`.
- Use `Iterator.remove()` to remove elements during iterator traversal.
- `ListIterator` supports forward and backward traversal, plus modification operations.
- `Collections.unmodifiableList()` returns a view; `List.of()` creates an unmodifiable list; `List.copyOf()` creates an unmodifiable copy.
- `Comparable` defines natural ordering; `Comparator` defines external/custom ordering.
