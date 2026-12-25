# Multithreading in Java

## 1. What Is a Thread?

A **thread** is an independent path of execution inside a Java program. A program can run multiple threads concurrently, allowing different tasks to make progress during the same period.

- **Concurrency:** multiple tasks make progress over overlapping periods. They do not necessarily execute at the exact same instant.
- **Parallelism:** multiple tasks execute at the same instant, usually on different CPU cores.

### Why use multithreading?

- Keep applications responsive while slow work runs in the background.
- Handle many independent tasks, such as multiple client requests.
- Overlap waiting time for I/O operations, such as network or file access.
- Use multiple CPU cores for suitable CPU-intensive work.

**Important:** More threads do not automatically mean better performance. Thread creation, scheduling, synchronization, and context switching all have costs.

## 2. Creating Threads

### A. Extend `Thread`

Override `run()` with the work the thread should perform, then call `start()`.

```java
class DownloadThread extends Thread {
    @Override
    public void run() {
        System.out.println("Downloading on: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        DownloadThread thread = new DownloadThread();
        thread.start();
    }
}
```

**Why does this work?** `Thread` represents the execution unit. Calling `start()` asks the JVM to schedule a new thread, which then executes `run()`.

**Limitation:** Your class cannot extend another class because Java supports single class inheritance.

### B. Implement `Runnable` (usually preferred for basic tasks)

`Runnable` represents a task. A `Thread` can execute that task.

```java
public class Main {
    public static void main(String[] args) {
        Runnable task = () ->
            System.out.println("Working on: " + Thread.currentThread().getName());

        Thread thread = new Thread(task);
        thread.start();
    }
}
```

**Why use `Runnable`?** It separates *what should be done* from *which thread executes it*. Your task class can also extend another class.

### `start()` vs `run()`

- `start()` creates a new execution path and causes `run()` to execute on that thread. A thread can be started only once.
- Calling `run()` directly is an ordinary method call. It runs on the current thread and does not start a new thread.

### C. Use an executor for managing tasks

In real applications, creating a new platform thread manually for every task is often not ideal. An `ExecutorService` separates task submission from thread management.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        try (ExecutorService executor = Executors.newFixedThreadPool(2)) {
            executor.submit(() -> System.out.println("Task 1"));
            executor.submit(() -> System.out.println("Task 2"));
        }
    }
}
```

A fixed thread pool reuses a limited number of worker threads to execute submitted tasks. This helps control thread usage.

## 3. Thread Lifecycle

Java exposes these states through `Thread.State`:

| State | Meaning |
|---|---|
| `NEW` | The thread has been created but not started. |
| `RUNNABLE` | The thread is eligible to run or is running. Java does not expose a separate `RUNNING` state. |
| `BLOCKED` | The thread is waiting to acquire a monitor lock to enter a `synchronized` section. |
| `WAITING` | The thread is waiting indefinitely for another thread or action, such as an untimed `join()` or `wait()`. |
| `TIMED_WAITING` | The thread is waiting for a limited time, such as during `sleep()` or timed `join()`. |
| `TERMINATED` | The thread has finished execution. |

You can inspect a thread's state with `thread.getState()`. The state can change immediately, so this method is mainly useful for monitoring and debugging.

## 4. Useful Thread Methods

| Method | Purpose |
|---|---|
| `start()` | Starts a new thread. |
| `run()` | Contains the task executed by the thread; calling it directly does not start a new thread. |
| `Thread.currentThread()` | Returns the currently executing thread. |
| `getName()` / `setName()` | Gets or changes a thread's name. Useful for debugging. |
| `sleep(milliseconds)` | Pauses the current thread for approximately the specified time. Throws `InterruptedException`. |
| `join()` | Makes the calling thread wait for another thread to finish. |
| `interrupt()` | Sends an interruption request to a thread. It does not forcibly kill the thread. |
| `isInterrupted()` | Checks a thread's interruption status without clearing it. |

### Example: `join()`

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            System.out.println("Worker is running");
        });

        worker.start();
        worker.join(); // Main waits until worker finishes.

        System.out.println("Worker has finished; main continues");
    }
}
```

**Problem solved:** Without `join()`, the main thread does not have to wait for the worker to finish before continuing.

### `sleep()` vs `join()`

- `sleep()` pauses the **current** thread for a time period.
- `join()` makes the **current** thread wait for a specific thread to terminate.
- `sleep()` does not release a monitor lock that the thread already owns.

## 5. Shared Data and Race Conditions

A **race condition** occurs when multiple threads access shared mutable data and the result depends on the timing or order of their operations.

For example, `counter++` is not one indivisible operation. It involves reading the current value, adding one, and writing the result. Two threads can interfere with each other's updates.

```java
public class Main {
    private static int counter = 0;

    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> {
            for (int i = 0; i < 1_000; i++) {
                counter++;
            }
        };

        Thread first = new Thread(task);
        Thread second = new Thread(task);

        first.start();
        second.start();
        first.join();
        second.join();

        // Expected logically: 2000. Without protection, the result may be lower.
        System.out.println(counter);
    }
}
```

**Why is this a problem?** Both threads modify the same variable without coordinating access. Some increments can be lost.

## 6. `synchronized`

The `synchronized` keyword protects a critical section by allowing only one thread at a time to hold the same monitor lock.

```java
public class Counter {
    private int value = 0;

    public synchronized void increment() {
        value++;
    }

    public synchronized int getValue() {
        return value;
    }
}
```

Use it when multiple threads need safe access to shared mutable state.

### Synchronized method vs block

```java
public synchronized void update() {
    // Locks this object for the method's execution.
}

public void updatePartially() {
    // Work that does not need the lock can happen here.
    synchronized (this) {
        // Only this critical section is protected by this object's monitor.
    }
}
```

- An instance `synchronized` method locks the current object (`this`).
- A `static synchronized` method locks the class's `Class` object.
- A synchronized block lets you choose the lock object and keep the protected section smaller.
- All threads that need the same protection must synchronize on the **same lock**.

## 7. `volatile`

`volatile` guarantees visibility of a variable's latest written value across threads. It is useful for simple shared status flags.

```java
public class Worker {
    private volatile boolean running = true;

    public void runTask() {
        while (running) {
            // Do a small unit of work.
        }
    }

    public void stopTask() {
        running = false;
    }
}
```

### `volatile` vs `synchronized`

| `volatile` | `synchronized` |
|---|---|
| Ensures visibility and ordering for reads/writes of that variable. | Provides mutual exclusion and visibility when the same monitor is used. |
| Does not make compound operations such as `counter++` atomic. | Can protect compound operations such as incrementing a counter. |
| Useful for simple state flags. | Useful for critical sections involving shared mutable state. |

**Remember:** `volatile` is not a replacement for `synchronized` when an operation needs to be atomic.

### Alternative: `AtomicInteger`

For a simple thread-safe counter, an atomic class is often simpler than writing your own locking logic.

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();
System.out.println(counter.get());
```

## 8. `wait()`, `notify()`, and `notifyAll()`

These methods support communication between threads using an object's monitor.

- `wait()` makes the current thread wait and **releases that object's monitor**.
- `notify()` wakes one thread waiting on that object's monitor.
- `notifyAll()` wakes all threads waiting on that object's monitor; they must compete to reacquire the lock.

They must be called while the current thread owns the same object's monitor, normally inside a `synchronized` block or method.

```java
synchronized (lock) {
    while (!conditionIsTrue) {
        lock.wait();
    }

    // Continue when the condition is true.
}

synchronized (lock) {
    conditionIsTrue = true;
    lock.notifyAll();
}
```

**Why use `while`, not `if`?** A waiting thread can wake up even when the condition is still false (a spurious wakeup), or another thread may consume the condition first. Always re-check the condition after waking.

### `wait()` vs `sleep()`

| `wait()` | `sleep()` |
|---|---|
| Declared in `Object`. | Static method in `Thread`. |
| Must be called while owning that object's monitor. | Can be called without owning a monitor. |
| Releases the object's monitor while waiting. | Does not release locks held by the current thread. |
| Waiting ends after notification, interruption, or a timeout (when timed). | Waiting ends after the time expires or the thread is interrupted. |

## 9. Deadlock

A **deadlock** occurs when threads are permanently blocked because each is waiting for a resource held by another thread.

Example scenario:

- Thread A locks resource 1 and waits for resource 2.
- Thread B locks resource 2 and waits for resource 1.
- Neither can continue, so neither releases its lock.

The four classic conditions associated with deadlock are:

1. **Mutual exclusion:** a resource can be held by only one thread at a time.
2. **Hold and wait:** a thread holds one resource while waiting for another.
3. **No preemption:** a resource cannot simply be taken away from its owner.
4. **Circular wait:** threads form a cycle, each waiting for a resource held by the next.

### Prevention

- Acquire multiple locks in one consistent global order.
- Avoid holding locks while doing slow I/O or calling unknown code.
- Keep critical sections small.
- For explicit locks, consider `tryLock()` with a timeout and release any lock already acquired if the next lock cannot be obtained.

## 10. Platform Threads vs Virtual Threads

Java has two kinds of threads:

- **Platform threads:** typically map one-to-one to operating-system threads and are suitable for many kinds of work, but are relatively more expensive to create and maintain.
- **Virtual threads:** lightweight threads scheduled by the Java runtime. They allow applications to handle many concurrent tasks that spend much of their time waiting, especially for I/O.

### Creating a virtual thread (Java 21+)

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread virtualThread = Thread.startVirtualThread(() -> {
            System.out.println("Running on a virtual thread");
        });

        virtualThread.join();
    }
}
```

Or use an executor that creates one virtual thread per task:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            executor.submit(() -> System.out.println("Task on a virtual thread"));
        }
    }
}
```

### When should you use virtual threads?

- Use them for applications with many concurrent tasks that spend much of their time waiting for network, database, or other I/O operations.
- They improve scalability and throughput in suitable workloads; they do **not** make CPU-intensive code execute faster.
- For CPU-bound work, the number of useful parallel tasks is usually constrained by the available CPU cores.
- Do not pool virtual threads just to limit their number. Use a separate mechanism, such as a semaphore, to limit access to a scarce resource when necessary.

**Version correction:** Virtual threads were previewed in earlier JDK releases and became a permanent feature in **Java 21**. They were not introduced as a final feature in Java 17.

## Quick Revisit: What to Use and When

| Requirement | Suitable choice |
|---|---|
| Define a task independently of a thread | `Runnable` |
| Manage a group of platform-thread tasks | `ExecutorService` |
| Wait for another thread to finish | `join()` |
| Protect a shared critical section | `synchronized` or a lock |
| Share a simple visibility flag | `volatile` |
| Safely increment a counter | `AtomicInteger` or synchronization |
| Coordinate threads around a condition | `wait()` / `notifyAll()` or higher-level concurrency utilities |
| Handle many I/O-heavy concurrent tasks | Virtual threads (Java 21+) |

## Interview Questions

### 1. What is the difference between `start()` and `run()`?

`start()` schedules a new thread and that thread executes `run()`. Calling `run()` directly is just a normal method call on the current thread; it does not create concurrent execution.

### 2. What is the difference between `Runnable` and extending `Thread`?

`Runnable` represents the task separately from the thread that executes it, so it is generally more flexible and allows the class to extend another class. Extending `Thread` combines the task with the thread object and is less flexible.

### 3. What is a race condition, and how can you prevent it?

A race condition occurs when the result depends on the timing of threads accessing shared mutable data. Protect compound operations with `synchronized` or a lock, or use suitable atomic classes such as `AtomicInteger`.

### 4. What is the difference between `volatile` and `synchronized`?

`volatile` guarantees visibility of reads and writes to a variable, but it does not make compound operations atomic. `synchronized` provides mutual exclusion and visibility for code protected by the same monitor.

### 5. What is the difference between platform threads and virtual threads?

Platform threads are tied closely to operating-system threads. Virtual threads are lightweight and scheduled by the JVM, making them useful for high-concurrency workloads that spend much of their time waiting for I/O. Virtual threads became permanent in Java 21 and are not designed to speed up CPU-intensive work.

## Key Takeaways

- Call `start()`, not `run()`, when you want a new thread.
- Prefer separating work into `Runnable` tasks; use executors to manage execution in application code.
- Shared mutable state requires a thread-safety strategy.
- `volatile` provides visibility, not atomicity.
- `wait()` releases a monitor; `sleep()` does not.
- Acquire locks consistently to reduce deadlock risk.
- Virtual threads are useful for scalable I/O-heavy concurrency and require Java 21 or later.

## Official References

- [Java `Thread` API documentation (Java 21)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
- [Oracle guide to virtual threads (Java 21)](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
