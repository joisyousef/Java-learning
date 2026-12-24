# Functional Programming and Lambda Expressions in Java

## 1. Functional Programming

Functional programming is a programming style that focuses on describing **what should be done** by combining functions, rather than primarily describing every step through changing state.

Java is mainly an object-oriented language, but since Java 8 it has supported functional-style programming through lambda expressions, functional interfaces, method references, and the Stream API.

### Core Concepts

| Concept | Meaning |
|---|---|
| **Pure function** | Given the same input, it always returns the same output and produces no side effects. |
| **Immutability** | Data is not modified after creation; changes are represented by creating new values or objects. |
| **Higher-order function** | A function-like operation that accepts behavior as an argument or returns behavior. |
| **Recursion** | A method solves a problem by calling itself with a smaller or changed input until it reaches a base case. |
| **Referential transparency** | An expression can be replaced by its result without changing the program's behavior. |
| **Functional composition** | Small operations are combined to create a larger operation. |
| **Lazy evaluation** | Work is delayed until its result is actually required. |

These are functional-programming ideas, not requirements that every Java program must follow. Java allows mutable state and side effects; functional-style code simply tries to limit them where doing so improves clarity and reliability.

### Why Use a Functional Style?

- **Less accidental state change:** reducing mutation can make code easier to reason about.
- **Reusable behavior:** logic can be passed into methods instead of being hard-coded.
- **Easier testing:** small operations with predictable inputs and outputs are easier to test.
- **Declarative code:** collection operations can express the intended result without manually managing every loop step.

---

## 2. Lambda Expressions

A **lambda expression** is a concise way to provide an implementation of a functional interface's single abstract method. Lambdas were introduced in Java 8.

They are useful when an API needs behavior as an argument, for example when sorting, filtering, or processing collection elements.

### Syntax

```java
(parameters) -> expression
```

For multiple statements, use a block:

```java
(parameters) -> {
    // statements
    return result;
}
```

Examples:

```java
// No parameters
Runnable task = () -> System.out.println("Task running");

// One parameter
java.util.function.Consumer<String> printer =
        name -> System.out.println(name);

// Multiple parameters
java.util.function.BiFunction<Integer, Integer, Integer> add =
        (a, b) -> a + b;

// Block body
java.util.function.BiFunction<Integer, Integer, Integer> multiply =
        (a, b) -> {
            int result = a * b;
            return result;
        };
```

For one parameter, parentheses may be omitted. Parameter types can usually be inferred from the target functional interface.

### Lambda with a Collection

```java
import java.util.List;

public class LambdaExample {
    public static void main(String[] args) {
        List<String> names = List.of("Alice", "Bob", "Charlie");

        names.forEach(name -> System.out.println(name));
    }
}
```

`forEach` expects a `Consumer` for each element. The lambda supplies the behavior that should run for each name.

### Important Rules

- A lambda must have a **target functional-interface type**. Java does not treat a lambda as a standalone function type.
- The compiler uses the target interface to infer parameter and return types.
- A lambda with an expression body returns that expression's value when the target method requires a return value.
- A block lambda must use `return` when the target method returns a value.
- A lambda does not create a new class-level scope for `this`; see the `this` section below.

---

## 3. Functional Interfaces

A **functional interface** is an interface with exactly one abstract method (also called a *Single Abstract Method* or *SAM* interface).

It may also contain:
- Any number of `default` methods.
- Any number of `static` methods.
- Methods that match public methods of `Object` do not count as additional abstract methods for this purpose.

### Defining a Functional Interface

```java
@FunctionalInterface
interface MathOperation {
    int calculate(int a, int b);
}
```

`@FunctionalInterface` is optional, but recommended. It asks the compiler to verify that the interface satisfies the functional-interface rules.

### Implementing It with a Lambda

```java
public class Main {
    public static void main(String[] args) {
        MathOperation addition = (a, b) -> a + b;

        System.out.println(addition.calculate(10, 5)); // 15
    }
}
```

The lambda provides the implementation of `calculate`.

### Implementing It with an Anonymous Inner Class

Before Java 8, anonymous inner classes were commonly used for this purpose:

```java
MathOperation addition = new MathOperation() {
    @Override
    public int calculate(int a, int b) {
        return a + b;
    }
};
```

The equivalent lambda is shorter:

```java
MathOperation addition = (a, b) -> a + b;
```

**Main difference:** a lambda is a concise implementation of a functional interface. An anonymous inner class creates an anonymous class instance and can declare additional methods or fields. Their `this` behavior is also different.

### Method References

A **method reference** is a shorter way to refer to an existing method when its signature matches the functional interface's method.

```java
List<String> names = List.of("Alice", "Bob");

// Lambda
names.forEach(name -> System.out.println(name));

// Method reference
names.forEach(System.out::println);
```

Common method-reference forms:

| Form | Example | Meaning |
|---|---|---|
| Static method | `Integer::parseInt` | Calls a static method. |
| Instance method of a particular object | `System.out::println` | Calls a method on that object. |
| Instance method of an arbitrary object of a type | `String::toUpperCase` | Calls the method on the supplied instance. |
| Constructor | `ArrayList::new` | Creates an object using a constructor. |

Use a method reference when it makes the code clearer; otherwise, a lambda is perfectly fine.

---

## 4. Predefined Functional Interfaces

Java provides common functional interfaces in the `java.util.function` package. Their generic types describe the inputs and output.

| Interface | Main method | Purpose |
|---|---|---|
| `Predicate<T>` | `boolean test(T value)` | Checks a condition and returns `true` or `false`. |
| `Function<T, R>` | `R apply(T value)` | Converts a value of type `T` into a result of type `R`. |
| `Consumer<T>` | `void accept(T value)` | Accepts a value and performs an action without returning a result. |
| `Supplier<T>` | `T get()` | Supplies a value without accepting an input. |
| `UnaryOperator<T>` | `T apply(T value)` | Transforms one value and returns the same type. |
| `BinaryOperator<T>` | `T apply(T a, T b)` | Combines two values of the same type and returns that type. |

### 4.1 Predicate<T>

Use `Predicate<T>` when you need to test a condition.

```java
import java.util.function.Predicate;

Predicate<String> isLong = text -> text.length() > 5;

System.out.println(isLong.test("Hello"));       // false
System.out.println(isLong.test("Hello World")); // true
```

Useful methods:
- `and()`: both predicates must be true.
- `or()`: at least one predicate must be true.
- `negate()`: reverses the result.

```java
Predicate<Integer> isEven = number -> number % 2 == 0;
Predicate<Integer> isGreaterThanFive = number -> number > 5;

Predicate<Integer> condition = isEven.and(isGreaterThanFive);

System.out.println(condition.test(8)); // true
```

### 4.2 Function<T, R>

Use `Function<T, R>` to transform an input into a different result.

```java
import java.util.function.Function;

Function<String, Integer> getLength = text -> text.length();

int length = getLength.apply("Java"); // 4
```

Useful methods:
- `andThen()`: runs the current function, then the supplied function.
- `compose()`: runs the supplied function first, then the current function.
- `identity()`: returns a function that returns its input unchanged.

```java
Function<Integer, Integer> addOne = number -> number + 1;
Function<Integer, Integer> multiplyByTwo = number -> number * 2;

Function<Integer, Integer> result = addOne.andThen(multiplyByTwo);

System.out.println(result.apply(5)); // 12: (5 + 1) * 2
```

### 4.3 Consumer<T>

Use `Consumer<T>` when you need to perform an action with a value but do not need to return a result.

```java
import java.util.function.Consumer;

Consumer<String> printUpperCase =
        text -> System.out.println(text.toUpperCase());

printUpperCase.accept("hello"); // HELLO
```

The functional method is `accept()`.

### 4.4 Supplier<T>

Use `Supplier<T>` when a value should be provided without an input.

```java
import java.util.function.Supplier;

Supplier<String> message = () -> "Hello from Supplier";

System.out.println(message.get());
```

`Supplier` can support lazy creation because the code runs when `get()` is called. However, a supplier does **not** automatically cache the result. The lambda above provides a result on each call to `get()`.

### 4.5 UnaryOperator<T>

`UnaryOperator<T>` extends `Function<T, T>`. It accepts and returns the same type.

```java
import java.util.function.UnaryOperator;

UnaryOperator<String> addGreeting = name -> "Hello, " + name;

System.out.println(addGreeting.apply("Alice")); // Hello, Alice
```

Use it when one value is transformed into another value of the same type.

### 4.6 BinaryOperator<T>

`BinaryOperator<T>` extends `BiFunction<T, T, T>`. It takes two values of the same type and returns that same type.

```java
import java.util.function.BinaryOperator;

BinaryOperator<Integer> sum = (a, b) -> a + b;

System.out.println(sum.apply(10, 20)); // 30
```

Use it for operations such as adding two numbers or choosing the larger of two values.

### Quick Comparison

- `Predicate<T>`: input → boolean.
- `Function<T, R>`: input → possibly different result type.
- `Consumer<T>`: input → no result.
- `Supplier<T>`: no input → result.
- `UnaryOperator<T>`: one input → same type.
- `BinaryOperator<T>`: two same-type inputs → same type.

---

## 5. Bi-Functional Interfaces

The `java.util.function` package also provides interfaces that accept two input arguments.

| Interface | Main method | Purpose |
|---|---|---|
| `BiPredicate<T, U>` | `boolean test(T t, U u)` | Checks a condition using two inputs. |
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | Accepts two inputs and returns a result. |
| `BiConsumer<T, U>` | `void accept(T t, U u)` | Accepts two inputs and returns no result. |

Example with `BiFunction`:

```java
import java.util.function.BiFunction;

BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;

int result = add.apply(10, 20); // 30
```

Example with `BiPredicate`:

```java
import java.util.function.BiPredicate;

BiPredicate<String, Integer> hasLength = (text, length) ->
        text.length() == length;

System.out.println(hasLength.test("Java", 4)); // true
```

---

## 6. Primitive Functional Interfaces

Most generic functional interfaces work with object types. For example, `Predicate<Integer>` and `Function<Integer, String>` use the `Integer` wrapper type.

Java provides primitive-specialized interfaces in `java.util.function`, such as:

- `IntSupplier`, `LongSupplier`, `DoubleSupplier`
- `IntConsumer`, `LongConsumer`, `DoubleConsumer`
- `IntPredicate`, `LongPredicate`, `DoublePredicate`
- `IntFunction<R>`, `LongFunction<R>`, `DoubleFunction<R>`
- `IntUnaryOperator`, `LongUnaryOperator`, `DoubleUnaryOperator`
- `IntBinaryOperator`, `LongBinaryOperator`, `DoubleBinaryOperator`

These interfaces work directly with primitive values and can avoid boxing and unboxing overhead.

Example:

```java
import java.util.function.IntPredicate;

IntPredicate isPositive = number -> number > 0;

System.out.println(isPositive.test(10));  // true
System.out.println(isPositive.test(-2));  // false
```

**When to use them:** use primitive-specialized interfaces when the operation naturally works with primitive values, especially in performance-sensitive or large-data processing code. Do not use them automatically when the generic version is clearer and performance is not a concern.

---

## 7. Lexical Scoping and Variable Capture

A lambda expression can access variables from its enclosing scope. This is called **variable capture**.

A local variable captured by a lambda must be `final` or **effectively final**. Effectively final means it is assigned once and is not reassigned afterward.

```java
public class ScopeExample {
    public static void main(String[] args) {
        int number = 10; // Effectively final

        Runnable task = () -> System.out.println(number);

        task.run(); // 10
    }
}
```

This is not allowed:

```java
int number = 10;

Runnable task = () -> System.out.println(number);

number = 20; // Compile-time error: number is no longer effectively final
```

### Why Does Java Require This?

A lambda may execute after the method in which it was created has moved on. Requiring captured local variables to be final or effectively final avoids confusing behavior around changing local variables.

**Important:** this restriction applies to captured local variables. It does not mean that every object referenced by a lambda is immutable. A captured reference may refer to a mutable object, although changing shared state can introduce side effects and concurrency problems.

---

## 8. `this` and `super` Inside Lambda Expressions

A lambda does not introduce a new `this` context. Inside a lambda, `this` refers to the instance of the enclosing class.

```java
public class ThisExample {
    private String name = "Outer class";

    public void execute() {
        Runnable task = () -> System.out.println(this.name);

        task.run(); // Outer class
    }
}
```

A lambda can also use `super` to access a superclass method:

```java
class Parent {
    public void printMessage() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    public void execute() {
        Runnable task = () -> super.printMessage();

        task.run();
    }
}
```

### Lambda vs Anonymous Inner Class: `this`

This is an important difference:

- **Lambda:** `this` refers to the enclosing object.
- **Anonymous inner class:** `this` refers to the anonymous inner-class instance.

This is one reason a lambda is not simply a shorter anonymous inner class; their language semantics differ.

---

## 9. Practical Example: Filtering a Collection

This example combines a lambda with `Predicate` and the Stream API:

```java
import java.util.List;

public class FunctionalExample {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        List<Integer> evenNumbers = numbers.stream()
                .filter(number -> number % 2 == 0)
                .toList();

        System.out.println(evenNumbers); // [2, 4, 6, 8, 10]
    }
}
```

What happens:
1. `stream()` creates a stream from the list.
2. `filter()` receives a `Predicate` and keeps only values for which it returns `true`.
3. `toList()` collects the matching values into a list.

The original list is not modified by this pipeline. `Stream.toList()` is available from Java 16 and returns an unmodifiable list. For Java 8–15, use `collect(Collectors.toList())` instead.

---

## 10. When Should You Use Each Concept?

| Requirement | Suitable concept |
|---|---|
| Pass a small piece of behavior to a method | Lambda expression |
| Define an API that accepts behavior | Functional interface |
| Check whether an item matches a condition | `Predicate<T>` |
| Convert one type into another | `Function<T, R>` |
| Perform an action without returning a value | `Consumer<T>` |
| Provide a value on demand | `Supplier<T>` |
| Transform a value while keeping its type | `UnaryOperator<T>` |
| Combine two values of the same type | `BinaryOperator<T>` |
| Refer to an existing method concisely | Method reference |
| Avoid wrapper conversions for primitive operations | Primitive functional interface |

Do not use lambdas just to make code shorter. Prefer the form that makes the intent easiest to understand.

---

## 11. Interview Questions and Answers

### 1. What is a lambda expression in Java?

A lambda expression is a concise way to implement the single abstract method of a functional interface. It allows behavior to be passed as an argument without writing a separate implementation class.

### 2. What is a functional interface?

An interface with exactly one abstract method. It can contain multiple default and static methods. Functional interfaces are the target types for lambda expressions and method references.

### 3. What is the difference between a lambda expression and an anonymous inner class?

A lambda provides a concise implementation of a functional interface and does not introduce a new `this` context. An anonymous inner class creates an anonymous class instance, can declare additional fields and methods, and has its own `this`.

### 4. What is the difference between `Predicate`, `Function`, `Consumer`, and `Supplier`?

- `Predicate<T>` accepts a value and returns a boolean.
- `Function<T, R>` accepts a value and returns a result.
- `Consumer<T>` accepts a value and returns nothing.
- `Supplier<T>` accepts no input and supplies a result.

### 5. What does effectively final mean, and why does it matter for lambdas?

A local variable is effectively final when it is not reassigned after initialization. A lambda can capture local variables only when they are final or effectively final. This avoids confusing behavior when lambdas outlive the method execution in which they were created.

### 6. What is the difference between `Function<T, T>` and `UnaryOperator<T>`?

Both accept a value and return a value of the same type. `UnaryOperator<T>` extends `Function<T, T>` and communicates more clearly that the operation transforms a value without changing its type.

### 7. What is a method reference?

A method reference is shorthand for calling an existing method through a compatible functional interface. For example, `name -> System.out.println(name)` can be written as `System.out::println` when the method signatures match.

### 8. Why use primitive functional interfaces?

Interfaces such as `IntPredicate` and `IntUnaryOperator` work directly with primitive types. They can avoid autoboxing and unboxing, which may reduce overhead when processing many values.

---

## Quick Revision

- Lambdas were introduced in **Java 8**.
- A lambda provides an implementation of a functional interface's single abstract method.
- `@FunctionalInterface` is optional but helps the compiler verify the interface contract.
- A lambda needs a target functional-interface type.
- A method reference is shorthand for calling an existing method.
- `Predicate` checks, `Function` transforms, `Consumer` acts, and `Supplier` provides.
- `UnaryOperator` accepts and returns the same type; `BinaryOperator` combines two values of the same type.
- Local variables captured by lambdas must be final or effectively final.
- In a lambda, `this` refers to the enclosing object.
- Primitive functional interfaces can avoid boxing and unboxing.
- Lambdas support functional-style programming in Java; they do not make Java a purely functional language.
