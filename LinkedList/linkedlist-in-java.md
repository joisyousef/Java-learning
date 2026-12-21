# LinkedList in Java

## Overview

`LinkedList` is a class in `java.util` that implements both the `List` and `Deque` interfaces. It is implemented as a **doubly linked list**: each node stores an element and references to the previous and next nodes.

Unlike an array-based list, its elements are not stored in one contiguous block of memory. The list can grow or shrink dynamically.

## Key Characteristics

- **Maintains order:** Elements retain their sequence and can be accessed by index.
- **Allows duplicates and nulls:** Unlike a `Set`, a `LinkedList` permits duplicate elements and `null` values.
- **Doubly linked:** Nodes link to both the previous and next nodes.
- **Dynamic size:** Elements can be added or removed without manually resizing an array.
- **No fast random access:** Accessing an element by index requires traversing the list.
- **Implements `Deque`:** It supports insertion and removal at both ends, so it can be used as a queue or stack.

## Creating and Using a LinkedList

```java
import java.util.LinkedList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> fruits = new LinkedList<>();

        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Orange");

        System.out.println(fruits);       // [Apple, Banana, Orange]
        System.out.println(fruits.get(1)); // Banana

        fruits.remove("Banana");
        System.out.println(fruits);       // [Apple, Orange]
    }
}
```

Prefer declaring the variable using the interface (`List` or `Deque`) when the code does not need `LinkedList`-specific methods.

## Common Operations

| Operation | Method |
|---|---|
| Add to the end | `add(element)` / `addLast(element)` |
| Add to the beginning | `addFirst(element)` |
| Read the first or last element | `getFirst()` / `getLast()` |
| Remove the first or last element | `removeFirst()` / `removeLast()` |
| Access by index | `get(index)` |
| Remove by value | `remove(object)` |
| Get the number of elements | `size()` |

`getFirst()` and `removeFirst()` throw `NoSuchElementException` when the list is empty. Use methods such as `peekFirst()` or `pollFirst()` when you want `null` instead.

## Iterating over a LinkedList

### Enhanced for loop

Use this for simple, read-only traversal:

```java
for (String fruit : fruits) {
    System.out.println(fruit);
}
```

### Iterator

Use an `Iterator` when you need to remove the current element safely while iterating:

```java
var iterator = fruits.iterator();
while (iterator.hasNext()) {
    String fruit = iterator.next();
    if (fruit.equals("Banana")) {
        iterator.remove();
    }
}
```

### ListIterator

`ListIterator` supports forward and backward traversal, and can also add, replace, or remove elements during iteration:

```java
var iterator = fruits.listIterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}

while (iterator.hasPrevious()) {
    System.out.println(iterator.previous());
}
```

## Sorting a LinkedList

`Collections.sort()` sorts a list in natural order. The elements must implement `Comparable`, or you must provide a `Comparator`.

```java
import java.util.Collections;
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> numbers = new LinkedList<>();
        numbers.add(5);
        numbers.add(3);
        numbers.add(8);
        numbers.add(1);

        Collections.sort(numbers);
        System.out.println(numbers); // [1, 3, 5, 8]
    }
}
```

For custom ordering, pass a comparator:

```java
numbers.sort(Collections.reverseOrder());
```

## Time Complexity

| Operation | Typical time complexity |
|---|---:|
| Add/remove at the beginning or end | `O(1)` |
| Get/set by index | `O(n)` |
| Search by value (`contains`, `indexOf`) | `O(n)` |
| Insert/remove at a known node using an iterator | `O(1)` |
| Insert/remove at an index | `O(n)` to reach the position |

**Important:** Inserting or deleting in the middle is not automatically `O(1)`. Finding the position by index takes `O(n)`; the actual link adjustments are `O(1)` once the node or position is reached.

## LinkedList vs ArrayList

| Feature | `ArrayList` | `LinkedList` |
|---|---|---|
| Internal structure | Resizable array | Doubly linked nodes |
| Access by index | `O(1)` | `O(n)` |
| Add/remove at end | Amortized `O(1)` for add | `O(1)` |
| Add/remove at front | `O(n)` | `O(1)` |
| Memory overhead | Usually lower | Higher because each node stores links |
| Iteration | Usually cache-friendly | Usually less cache-friendly |

**Practical rule:** Use `ArrayList` as the default for most list use cases, especially when you access elements by index or mainly iterate. Choose `LinkedList` when you specifically need frequent operations at both ends or deque behavior. For a queue or stack, also consider `ArrayDeque`.

## Interview Questions

### 1. What is the difference between `ArrayList` and `LinkedList`?

`ArrayList` uses a resizable array and provides `O(1)` index access. `LinkedList` uses doubly linked nodes, so index access is `O(n)`, but adding or removing at either end is `O(1)`. `ArrayList` is usually the better general-purpose list; `LinkedList` is useful when deque operations are needed.

### 2. Is inserting an element in the middle of a `LinkedList` always `O(1)`?

No. Finding the middle position takes `O(n)` when traversing by index. The insertion itself only requires changing a few node references and is `O(1)` once the position is reached, such as through an existing iterator.

### 3. Why does `LinkedList` provide slow random access?

Its nodes are not stored in contiguous memory and do not have direct index-based access. Java must follow node references from an end of the list until it reaches the requested index.

### 4. Can `LinkedList` be used as a queue or a stack?

Yes. It implements `Deque`, so it supports operations at both ends. For many queue and stack use cases, `ArrayDeque` is often a better choice because it avoids per-node link overhead.

### 5. Is `LinkedList` thread-safe?

No. It is not synchronized. When multiple threads access it and at least one modifies it, external synchronization or a suitable concurrent collection is needed.
