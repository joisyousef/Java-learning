# Generics in Java

Generics let classes, interfaces, and methods work with different reference types while preserving **compile-time type safety**. They reduce casting and help catch type mismatches before the program runs.

## Why Use Generics?

- **Type safety:** the compiler prevents adding an incompatible type to a typed collection.
- **Reusability:** one class or method can work with many types.
- **Readability:** the type of data being stored or returned is clear.
- **Fewer casts:** values can be retrieved using their declared type.

## 1. Generic Classes

A generic class declares a type parameter in angle brackets. `T` is a placeholder for a type supplied when the class is used.

```java
public class Box<T> {
    private T value;

    public Box(T value) {
        this.value = value;
    }

    public T getValue() {
        return value;
    }

    public void setValue(T value) {
        this.value = value;
    }
}
```

Usage:

```java
Box<String> message = new Box<>("Hello");
Box<Integer> number = new Box<>(100);

String text = message.getValue();
Integer value = number.getValue();
```

The compiler checks that each `Box` is used with its declared type.

## 2. Generic Methods

A generic method declares its own type parameter before the return type. It does not require the containing class to be generic.

```java
public static <T> void printArray(T[] array) {
    for (T element : array) {
        System.out.println(element);
    }
}
```

Usage:

```java
String[] names = {"Alice", "Bob"};
Integer[] numbers = {1, 2, 3};

printArray(names);
printArray(numbers);
```

The compiler infers `T` from the argument in these calls.

## 3. Collections With and Without Generics

Without generics, a collection can store unrelated object types. Retrieving an element may require casting, and an incorrect cast can fail at runtime.

```java
ArrayList rawList = new ArrayList(); // Raw type: avoid in new code
rawList.add("Hello");
rawList.add(123);

String greeting = (String) rawList.get(0);
```

With generics, the collection accepts only the specified type:

```java
List<String> names = new ArrayList<>();
names.add("Hello");
// names.add(123); // Compile-time error

String greeting = names.get(0); // No cast required
```

**Best practice:** use parameterized types such as `List<String>` instead of raw types such as `List`.

## 4. Covariant Return Types

In Java, an overriding method may return a more specific reference type than the method it overrides. This is called a **covariant return type**.

```java
class Animal {
    Animal makeCopy() {
        return new Animal();
    }
}

class Dog extends Animal {
    @Override
    Dog makeCopy() {
        return new Dog();
    }
}
```

`Dog.makeCopy()` returns `Dog`, which is a subtype of `Animal`. This is a feature of method overriding, not generic wildcards.

## 5. Wildcards

A wildcard (`?`) represents an unknown type in a parameterized type. Wildcards are useful when a method needs to accept collections with different type arguments.

### Unbounded Wildcard: `<?>`

Use `List<?>` when the method does not need to know the element type.

```java
public static void printList(List<?> items) {
    for (Object item : items) {
        System.out.println(item);
    }
}
```

It accepts `List<String>`, `List<Integer>`, and other lists. You can safely read elements as `Object`, but you cannot add an arbitrary value (other than `null`) because the actual element type is unknown.

### Upper-Bounded Wildcard: `<? extends T>`

Use an upper bound when you want to read values as `T` or one of its supertypes.

```java
public static double sum(List<? extends Number> numbers) {
    double total = 0;

    for (Number number : numbers) {
        total += number.doubleValue();
    }

    return total;
}
```

This method accepts `List<Integer>`, `List<Double>`, and other lists whose element type extends `Number`.

- You can read elements as `Number`.
- You cannot add an `Integer`, `Double`, or another non-null value because the exact list element type is unknown.

### Lower-Bounded Wildcard: `<? super T>`

Use a lower bound when you want to add values of type `T` (and its subtypes) to a collection.

```java
public static void addNumbers(List<? super Number> destination) {
    destination.add(10);
    destination.add(3.14);
}
```

This accepts `List<Number>` and `List<Object>`, because both can hold a `Number`.

When reading from `List<? super Number>`, the retrieved value is only guaranteed to be an `Object`.

### PECS: Producer Extends, Consumer Super

A useful rule for choosing wildcard bounds:

- **Producer Extends (`? extends T`):** the collection produces values for you to read as `T`.
- **Consumer Super (`? super T`):** the collection consumes values of type `T` that you add.

Example: copy values from a source into a destination.

```java
public static <T> void copy(
        List<? super T> destination,
        List<? extends T> source) {
    for (T item : source) {
        destination.add(item);
    }
}
```

The source produces `T` values; the destination consumes `T` values.

## Quick Comparison

| Syntax | Accepts | Read type | Add non-null values? |
|---|---|---|---|
| `List<?>` | A list of any type | `Object` | No |
| `List<? extends Number>` | A list of `Number` or a subtype | `Number` | No |
| `List<? super Integer>` | A list of `Integer` or a supertype | `Object` | Yes, `Integer` values and its subtypes |

## Interview Questions

### 1. Why do we use generics in Java?

Generics provide compile-time type safety, improve reusability, and reduce explicit casting when working with collections and other generic APIs.

### 2. What is the difference between a generic class and a generic method?

A generic class declares type parameters at class level and uses them across its members. A generic method declares its own type parameters before its return type and can be used inside either generic or non-generic classes.

### 3. What is the difference between `List<?>`, `List<? extends Number>`, and `List<? super Number>`?

`List<?>` accepts a list of any element type. `List<? extends Number>` accepts lists whose element type is `Number` or a subtype and is mainly useful for reading numbers. `List<? super Number>` accepts lists whose element type is `Number` or a supertype and is useful for adding numbers.

### 4. What does PECS mean?

PECS means **Producer Extends, Consumer Super**. Use `extends` when a structure produces values for reading, and `super` when it consumes values that you add.

### 5. What is a raw type, and why should it be avoided?

A raw type uses a generic class without specifying its type argument, such as `List` instead of `List<String>`. It bypasses generic type checks and can lead to runtime `ClassCastException`; prefer parameterized types.

## Key Takeaways

- Use generic types to make APIs reusable and type-safe.
- Prefer `List<String>` over raw `List`.
- Use `<?>` when the element type is irrelevant.
- Use `<? extends T>` for reading values as `T`.
- Use `<? super T>` for adding values of type `T`.
- Remember **PECS**: Producer Extends, Consumer Super.
