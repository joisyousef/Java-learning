# Java Streams

## 1. What Is a Stream?

A **Stream** is a sequence of elements that lets you process data from a source (such as a `List`, `Set`, array, or map entries) using a functional, declarative style.

Streams were introduced in **Java 8**. They are useful when you need to filter, transform, sort, group, search, or aggregate data without writing repetitive loops.

```java
List<String> names = List.of("John", "Alice", "Bob", "David");

List<String> namesStartingWithA = names.stream()
        .filter(name -> name.startsWith("A"))
        .toList();

System.out.println(namesStartingWithA); // [Alice]
```

### Why use Streams?

- **Less boilerplate:** Express what should happen instead of managing every loop step.
- **Readable pipelines:** Chain filtering, transformation, and aggregation operations.
- **Functional style:** Pass behavior using lambdas and method references.
- **Parallel processing:** A pipeline can be executed in parallel when the workload is suitable.

> A stream does not store data. It processes elements from a source and does not normally modify that source.

## 2. Creating Streams

```java
List<String> names = List.of("Alice", "Bob");
Stream<String> fromList = names.stream();

Set<Integer> numbers = Set.of(1, 2, 3);
Stream<Integer> fromSet = numbers.stream();

Map<Integer, String> users = Map.of(1, "Alice", 2, "Bob");
Stream<Integer> keys = users.keySet().stream();
Stream<String> values = users.values().stream();
Stream<Map.Entry<Integer, String>> entries = users.entrySet().stream();

Stream<String> fromValues = Stream.of("Java", "Python", "C++");
```

**Why `entrySet()`?** Use it when you need each map key and its matching value together.

## 3. Stream Pipeline

A stream pipeline usually has three parts:

1. **Source:** Where the data comes from, such as `list.stream()`.
2. **Intermediate operations:** Transform the stream and return another stream.
3. **Terminal operation:** Produces a result or side effect and triggers processing.

```java
List<Integer> result = List.of(1, 2, 3, 4, 5, 6).stream() // Source
        .filter(n -> n % 2 == 0)                           // Intermediate
        .map(n -> n * n)                                   // Intermediate
        .toList();                                         // Terminal

System.out.println(result); // [4, 16, 36]
```

### Intermediate vs. Terminal Operations

| Intermediate operations | Terminal operations |
|---|---|
| Return another stream | Produce a result or side effect |
| Usually lazy | Trigger pipeline execution |
| Examples: `filter`, `map`, `flatMap`, `sorted`, `limit`, `skip` | Examples: `toList`, `collect`, `reduce`, `forEach`, `count`, `findFirst` |

**Lazy evaluation:** Intermediate operations are not executed when the pipeline is defined. They run when a terminal operation is invoked. This allows the Stream implementation to avoid unnecessary work and combine processing steps.

## 4. Important Intermediate Operations

### `filter()` — Select elements

**Problem it solves:** Keep only elements that satisfy a condition.

It accepts a `Predicate<T>`: a function that receives an element and returns `true` or `false`.

```java
List<Integer> evenNumbers = List.of(1, 2, 3, 4, 5, 6).stream()
        .filter(n -> n % 2 == 0)
        .toList();

System.out.println(evenNumbers); // [2, 4, 6]
```

### `map()` — Transform each element

**Problem it solves:** Convert each element into another value or type. It produces one output element for each input element.

It accepts a `Function<T, R>`.

```java
List<String> upperNames = List.of("alice", "bob").stream()
        .map(String::toUpperCase)
        .toList();

System.out.println(upperNames); // [ALICE, BOB]
```

### `flatMap()` — Transform and flatten

**Problem it solves:** Convert each element into a stream and combine all resulting streams into one stream. This is useful for nested collections.

```java
List<List<Integer>> nested = List.of(
        List.of(1, 2),
        List.of(3, 4)
);

List<Integer> flattened = nested.stream()
        .flatMap(List::stream)
        .toList();

System.out.println(flattened); // [1, 2, 3, 4]
```

**Remember:** `map()` can produce a nested structure such as `Stream<List<Integer>>`; `flatMap()` flattens it into `Stream<Integer>`.

### `sorted()` — Sort elements

```java
List<Integer> ascending = List.of(5, 2, 8, 1).stream()
        .sorted()
        .toList();

List<String> byLength = List.of("Java", "C", "Python").stream()
        .sorted(Comparator.comparingInt(String::length))
        .toList();
```

Use a `Comparator` when natural ordering is not the ordering you need.

### `limit()` and `skip()` — Control how many elements are processed

- `limit(n)`: Keep at most the first `n` elements.
- `skip(n)`: Ignore the first `n` elements.

```java
List<Integer> page = List.of(10, 20, 30, 40, 50).stream()
        .skip(2)
        .limit(2)
        .toList();

System.out.println(page); // [30, 40]
```

This combination is commonly used for simple pagination. For large database datasets, prefer database-level pagination when possible.

## 5. Important Terminal Operations

### `forEach()` — Perform an action for each element

```java
List.of("Java", "Spring").stream()
        .forEach(System.out::println);
```

Use it when you need an action such as printing. Avoid using it to modify shared mutable state, especially in parallel streams.

### `reduce()` — Combine elements into one result

**Problem it solves:** Aggregate stream elements into a single value, such as a sum, product, or combined string.

```java
int sum = List.of(1, 2, 3, 4).stream()
        .reduce(0, Integer::sum);

System.out.println(sum); // 10
```

- `0` is the **identity**: the starting value and neutral value for addition.
- `Integer::sum` is the **accumulator**: combines the current result with the next element.

Without an identity value, `reduce()` returns an `Optional<T>` because the stream might be empty:

```java
Optional<Integer> sum = List.<Integer>of().stream()
        .reduce(Integer::sum);
```

Use `reduce()` for combining values into one result. Use `collect()` when building a collection or performing a mutable reduction.

### `collect()` and `toList()` — Gather results

```java
List<String> result = List.of("alice", "bob").stream()
        .map(String::toUpperCase)
        .collect(Collectors.toList());
```

On Java 16+, you can use `.toList()` for an unmodifiable result list:

```java
List<String> result = List.of("alice", "bob").stream()
        .map(String::toUpperCase)
        .toList();
```

**Important difference:** `Collectors.toList()` does not guarantee a particular mutability or implementation. `Stream.toList()` returns an unmodifiable list. Neither operation changes the original source collection.

### `collectingAndThen()` — Collect, then post-process

**Problem it solves:** Apply a final transformation to a collector's result.

```java
int count = List.of("Java", "Spring", "SQL").stream()
        .collect(Collectors.collectingAndThen(
                Collectors.toList(),
                List::size
        ));

System.out.println(count); // 3
```

Use it when a normal collector creates an intermediate result and you need to transform that result before returning it.

## 6. Grouping and Partitioning

### `groupingBy()` — Group by a key

**Problem it solves:** Organize elements into groups based on a property.

```java
Map<Integer, List<String>> namesByLength =
        List.of("Ali", "Mona", "Omar", "Sara").stream()
                .collect(Collectors.groupingBy(String::length));

System.out.println(namesByLength);
// Example: {3=[Ali], 4=[Mona, Omar, Sara]}
```

The result is a `Map` where each key represents a group and each value contains the elements in that group.

### `partitioningBy()` — Split into true and false groups

**Problem it solves:** Divide elements into exactly two groups based on a condition.

```java
Map<Boolean, List<Integer>> evenAndOdd =
        List.of(1, 2, 3, 4, 5, 6).stream()
                .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println(evenAndOdd);
// {false=[1, 3, 5], true=[2, 4, 6]}
```

**Difference:** `groupingBy()` can create many groups based on keys; `partitioningBy()` always creates two groups, represented by `true` and `false`.

## 7. Finding and Matching Elements

There is no general Stream method named `finding()` or `matching()`. These are categories of operations; use the actual methods below.

### Finding

- `findFirst()`: Returns the first element in encounter order, if present.
- `findAny()`: Returns some element, which can be useful with parallel streams.
- `min()` / `max()`: Find the smallest or largest element according to a comparator.

These methods return an `Optional<T>` because the stream may contain no matching element.

```java
Optional<Integer> first = List.of(5, 2, 8).stream().findFirst();
Optional<Integer> largest = List.of(5, 2, 8).stream().max(Integer::compareTo);

System.out.println(first.orElse(-1));   // 5
System.out.println(largest.orElse(-1)); // 8
```

### Matching

- `anyMatch(predicate)`: Is at least one element a match?
- `allMatch(predicate)`: Do all elements match?
- `noneMatch(predicate)`: Does no element match?

```java
List<Integer> numbers = List.of(2, 4, 6);

boolean hasOdd = numbers.stream().anyMatch(n -> n % 2 != 0); // false
boolean allEven = numbers.stream().allMatch(n -> n % 2 == 0); // true
boolean noNegative = numbers.stream().noneMatch(n -> n < 0); // true
```

These operations can stop early once the answer is known. For an empty stream, `allMatch()` and `noneMatch()` return `true`, while `anyMatch()` returns `false`.

## 8. Streams Can Be Used Only Once

A stream is not reusable after a terminal operation consumes it. Trying to use it again can throw `IllegalStateException`.

```java
Stream<String> stream = Stream.of("A", "B", "C");

stream.forEach(System.out::println); // Consumes the stream
// stream.count();                   // IllegalStateException
```

**What to do instead:** Create a new stream from the original source whenever another traversal is needed.

```java
List<String> names = List.of("A", "B", "C");

long count = names.stream().count();
List<String> lower = names.stream().map(String::toLowerCase).toList();
```

## 9. Parallel Streams

A parallel stream divides work into tasks that can be processed concurrently, potentially using multiple CPU cores.

```java
int sumOfSquares = List.of(1, 2, 3, 4, 5).parallelStream()
        .mapToInt(n -> n * n)
        .sum();

System.out.println(sumOfSquares); // 55
```

### When can parallel streams help?

They may help with large amounts of data and CPU-intensive operations that can be split into independent tasks.

### When should you avoid them?

- Small collections or cheap operations, where parallelization overhead can exceed the benefit.
- Tasks involving blocking I/O.
- Pipelines that modify shared mutable state.
- Situations where predictable ordering is important and has not been handled explicitly.

Parallel execution is not automatically faster. Measure performance with realistic workloads before choosing it. Prefer stateless operations and avoid shared mutable state. Use `forEachOrdered()` when encounter order must be preserved during a parallel traversal.

## 10. Primitive Streams

Normal streams use object types, so working with primitives may involve boxing and unboxing. Java provides specialized streams to avoid much of that overhead:

- `IntStream` for `int`
- `LongStream` for `long`
- `DoubleStream` for `double`

```java
int sum = IntStream.rangeClosed(1, 5)
        .map(n -> n * n)
        .sum();

System.out.println(sum); // 55
```

Primitive streams provide operations such as `sum()`, `average()`, `min()`, and `max()`.

## 11. Quick Revisit: Which Operation Should I Use?

| Requirement | Operation |
|---|---|
| Keep elements that satisfy a condition | `filter()` |
| Transform each element | `map()` |
| Flatten nested collections | `flatMap()` |
| Sort elements | `sorted()` |
| Keep only the first N elements | `limit()` |
| Ignore the first N elements | `skip()` |
| Combine elements into one value | `reduce()` |
| Gather elements into a collection | `collect()` / `toList()` |
| Group elements by a property | `groupingBy()` |
| Split elements into two groups | `partitioningBy()` |
| Find an element | `findFirst()` / `findAny()` |
| Check conditions | `anyMatch()` / `allMatch()` / `noneMatch()` |
| Count elements | `count()` |

## 12. Common Mistakes and Best Practices

- **Forgetting the terminal operation:** Intermediate operations are lazy; without a terminal operation, the pipeline is not processed.
- **Reusing a stream:** A stream can be consumed only once. Create a new stream for another traversal.
- **Confusing `map()` and `flatMap()`:** `map()` transforms one element at a time; `flatMap()` also flattens the resulting streams.
- **Using `reduce()` to build a list:** Prefer `collect()` for mutable result containers and collection building.
- **Assuming `toList()` is mutable:** `Stream.toList()` returns an unmodifiable list.
- **Changing shared state inside a pipeline:** This can cause bugs, especially with parallel streams. Prefer stateless transformations and collectors.
- **Assuming parallel is always faster:** Benchmark before using parallel streams.
- **Using streams for every loop:** A normal loop may be clearer when logic is highly stateful, involves complex control flow, or needs frequent early exits.

## 13. Interview Questions

### 1. What is a Stream, and how is it different from a Collection?

A Collection stores elements in memory. A Stream does not store elements; it processes data from a source through a pipeline of operations. A stream is designed for one traversal and supports functional operations such as filtering and mapping.

### 2. What is the difference between intermediate and terminal operations?

Intermediate operations return another stream and are generally lazy, such as `filter()` and `map()`. Terminal operations produce a result or side effect and trigger pipeline execution, such as `collect()`, `count()`, and `forEach()`.

### 3. What is the difference between `map()` and `flatMap()`?

`map()` transforms each input element into one output element. `flatMap()` transforms each element into a stream and flattens those streams into one resulting stream. Use `flatMap()` for nested data such as a list of lists.

### 4. What is lazy evaluation in Streams?

Intermediate operations are not executed when they are declared. They execute when a terminal operation is called, allowing the Stream API to optimize the pipeline and avoid unnecessary processing.

### 5. Can you reuse a Stream?

No. Once a terminal operation consumes a stream, it cannot be used again. Create a new stream from the original collection or source.

### 6. What is the difference between `reduce()` and `collect()`?

`reduce()` combines elements into one result, such as a sum. `collect()` performs a mutable reduction, commonly gathering elements into a collection or grouping them with a collector.

### 7. Are parallel streams always faster than sequential streams?

No. Parallel streams have splitting and coordination overhead. They are more likely to help with large, CPU-intensive, independent tasks. Measure performance and avoid unsafe shared mutable state.

---

**Key takeaway:** A Stream pipeline describes how to process data: choose the right intermediate operations to transform it, then use a terminal operation to execute the pipeline and produce the result.
