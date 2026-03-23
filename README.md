# ☕ Java Multithreading — Complete Guide (Beginner to Advanced)

> A structured, mentor-style guide to Java Multithreading — covering concepts, real-world analogies, code examples, and interview preparation.

---

## 📚 Table of Contents

| # | Topic | Level |
|---|-------|-------|
| 1 | [What is Multithreading?](#chapter-1-what-is-multithreading) | 🟢 Beginner |
| 2 | [Thread Lifecycle](#chapter-2-thread-lifecycle) | 🟢 Beginner |
| 3 | [Creating Threads — 3 Ways](#chapter-3-creating-threads--3-ways) | 🟢 Beginner |
| 4 | [Thread Priority & Sleep](#chapter-4-thread-priority--sleep) | 🟡 Intermediate |
| 5 | [Race Condition Problem](#chapter-5-the-race-condition-problem-critical) | 🟡 Intermediate |
| 6 | [synchronized — The Fix](#chapter-6-synchronized--the-fix) | 🟡 Intermediate |
| 7 | [wait(), notify(), notifyAll()](#chapter-7-wait-notify-notifyall--thread-communication) | 🟡 Intermediate |
| 8 | [Locks — ReentrantLock & ReadWriteLock](#chapter-8-locks--reentrantlock--readwritelock) | 🔴 Advanced |
| 9 | [Executor Framework](#chapter-9-executor-framework) | 🔴 Advanced |
| 10 | [Interview Questions](#chapter-10-top-interview-questions) | 🎯 Interview |

---

## Chapter 1: What is Multithreading?

### 🧠 Definition

**Multithreading** means running multiple parts of a program (**threads**) simultaneously.

> 👉 A **thread** = the smallest unit of execution inside a program.

### 🧾 Real-World Example — WhatsApp

| Thread | Task |
|--------|------|
| Thread 1 | Sending a message |
| Thread 2 | Receiving a message |
| Thread 3 | Handling notifications |

All run **in parallel** — that's multithreading in action.

---

### ⚙️ Process vs Thread

| Feature | Process | Thread |
|---------|---------|--------|
| Definition | Independent program | Part of a process |
| Memory | Separate | Shared |
| Communication | Slow | Fast |
| Example | Chrome browser | Tabs inside Chrome |

> 👉 Threads are **lightweight** → faster execution.

---

## Chapter 2: Thread Lifecycle

Every thread passes through **5 states** managed by the JVM:

```
NEW ──► RUNNABLE ──► RUNNING ──► WAITING / BLOCKED
                        │                │
                        │◄───────────────┘
                        │
                        ▼
                   TERMINATED
```

| State | Description |
|-------|-------------|
| `NEW` | Thread object created, `.start()` not called yet |
| `RUNNABLE` | Ready to run, waiting for CPU time |
| `RUNNING` | Actively executing on CPU |
| `WAITING / BLOCKED` | Paused — waiting for a lock or signal |
| `TERMINATED` | Finished execution, cannot be restarted |

> 💡 The JVM scheduler decides when to move a thread from RUNNABLE → RUNNING.

---

## Chapter 3: Creating Threads — 3 Ways

### ✅ Way 1 — Extend `Thread` *(simplest, but inflexible)*

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread running: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        MyThread t2 = new MyThread();
        t1.start(); // NEVER call run() directly — that won't create a new thread!
        t2.start();
    }
}
```

---

### ✅ Way 2 — Implement `Runnable` *(preferred — allows extending other classes)*

```java
class PrintTask implements Runnable {
    private String message;

    PrintTask(String message) {
        this.message = message;
    }

    @Override
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println(message + " - count: " + i);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(new PrintTask("Hello from Thread-1"));
        Thread t2 = new Thread(new PrintTask("Hello from Thread-2"));
        t1.start();
        t2.start();
    }
}
```

---

### ✅ Way 3 — Lambda *(modern, clean)*

```java
public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(() -> System.out.println("Lambda Thread!"));
        t1.start();
    }
}
```

> 🔑 **Mentor Tip:** Always use `Runnable` or lambdas in real projects. `extends Thread` is a design smell — it wastes your one inheritance slot.

---

## Chapter 4: Thread Priority & Sleep

```java
public class PriorityDemo {
    public static void main(String[] args) throws InterruptedException {

        Thread low = new Thread(() -> System.out.println("Low priority task"));
        Thread high = new Thread(() -> System.out.println("High priority task"));

        low.setPriority(Thread.MIN_PRIORITY);  // 1
        high.setPriority(Thread.MAX_PRIORITY); // 10

        low.start();
        high.start();

        // Sleep the main thread for 2 seconds
        Thread.sleep(2000);
        System.out.println("Main thread woke up");
    }
}
```

### Priority Constants

| Constant | Value |
|----------|-------|
| `Thread.MIN_PRIORITY` | 1 |
| `Thread.NORM_PRIORITY` | 5 (default) |
| `Thread.MAX_PRIORITY` | 10 |

> ⚠️ **Note:** Priority is a **hint** to the JVM — it does **not** guarantee execution order. The OS scheduler has the final say.

---

## Chapter 5: The Race Condition Problem *(CRITICAL)*

### 🧠 What is a Race Condition?

When two or more threads access **shared data** at the same time and the result depends on **who gets there first** — that's a race condition.

### 🏧 Real-World Analogy

Two people (Husband & Wife) withdrawing from the same ATM at the same time.

```java
class BankAccount {
    private int balance = 1000;

    public void withdraw(int amount) {
        if (balance >= amount) {
            // ⚠️ DANGER ZONE: another thread can sneak in right here!
            System.out.println(Thread.currentThread().getName() + " withdrawing " + amount);
            balance -= amount;
            System.out.println("Balance after: " + balance);
        }
    }
}

public class RaceConditionDemo {
    public static void main(String[] args) {
        BankAccount account = new BankAccount();

        // Both threads try to withdraw 800 from a balance of 1000
        Thread t1 = new Thread(() -> account.withdraw(800), "Wife");
        Thread t2 = new Thread(() -> account.withdraw(800), "Husband");

        t1.start();
        t2.start();
        // Result: balance can go NEGATIVE! Bug!
    }
}
```

### ❌ What Goes Wrong — Step by Step

```
Wife    checks balance → 1000 >= 800 ✅ (decides to proceed)
                                          ← context switch happens here!
Husband checks balance → 1000 >= 800 ✅ (also decides to proceed)
Wife    withdraws 800  → balance = 200
Husband withdraws 800  → balance = -600  💥 BUG!
```

> 👉 **Fix:** Use `synchronized` — covered next.

---

## Chapter 6: `synchronized` — The Fix

### 🧠 What is `synchronized`?

`synchronized` means: **"only one thread at a time may enter this method or block."**

Think of it like a **lock on the ATM door** — only one person can be inside at a time.

### ✅ Fix: synchronized Method

```java
class BankAccount {
    private int balance = 1000;

    // synchronized keyword fixes the race condition
    public synchronized void withdraw(int amount) {
        if (balance >= amount) {
            System.out.println(Thread.currentThread().getName() + " withdrawing " + amount);
            balance -= amount;
            System.out.println("Balance: " + balance);
        } else {
            System.out.println("Insufficient funds for " + Thread.currentThread().getName());
        }
    }

    public synchronized int getBalance() {
        return balance;
    }
}
```

### ✅ synchronized Block *(more efficient)*

Lock only what **needs** to be locked, not the whole method:

```java
public void withdraw(int amount) {
    synchronized (this) {  // only this block is locked
        if (balance >= amount) {
            balance -= amount;
        }
    }
}
```

### 📊 How synchronized Works Internally

```
Thread-1 enters synchronized method
    └── acquires object lock 🔒
    └── Thread-2 tries to enter → BLOCKED 🚫
    └── Thread-1 finishes work
    └── releases lock 🔓
Thread-2 now enters → runs safely ✅
```

> 💡 Every Java object has a built-in **monitor lock**. `synchronized` uses this lock automatically.

---

## Chapter 7: `wait()`, `notify()`, `notifyAll()` — Thread Communication

### 🧠 Why Do We Need This?

Sometimes threads need to **coordinate** with each other:
- "I'm waiting for you to produce something, then I'll consume it."
- "I'm done producing — wake up and take over!"

These methods are used inside `synchronized` blocks for **thread-to-thread signaling**.

### 🍞 Real-World Analogy — Bakery

| Role | Thread | Action |
|------|--------|--------|
| Baker | Producer | Makes bread, puts it on the shelf |
| Customer | Consumer | Buys bread from the shelf |

- Customer **waits** if no bread is available
- Baker **waits** if the shelf is full
- Each **notifies** the other when the situation changes

### ✅ Producer-Consumer Example

```java
class Bakery {
    private int bread = 0;
    private final int MAX = 5;

    // Baker produces bread
    public synchronized void produceBread() throws InterruptedException {
        while (bread == MAX) {
            System.out.println("Baker waiting — shelf full");
            wait(); // releases lock and waits
        }
        bread++;
        System.out.println("Baker made bread. Total: " + bread);
        notifyAll(); // wake up all waiting threads
    }

    // Customer consumes bread
    public synchronized void buyBread() throws InterruptedException {
        while (bread == 0) {
            System.out.println("Customer waiting — no bread");
            wait();
        }
        bread--;
        System.out.println("Customer bought bread. Total: " + bread);
        notifyAll();
    }
}

public class BakeryDemo {
    public static void main(String[] args) {
        Bakery bakery = new Bakery();

        Thread baker = new Thread(() -> {
            try {
                for (int i = 0; i < 10; i++) bakery.produceBread();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread customer = new Thread(() -> {
            try {
                for (int i = 0; i < 10; i++) bakery.buyBread();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        baker.start();
        customer.start();
    }
}
```

### 📊 Flow Diagram

```
Baker starts
    │
    ▼
Is shelf full? ──YES──► wait() ◄─────────────────┐
    │ NO                                           │
    ▼                                              │
Produce bread                                      │
    │                                              │
notifyAll() ──► wakes up Customer                  │
                                                   │
Customer: Is shelf empty? ──YES──► wait() ─────────┘
    │ NO
    ▼
Buy bread
    │
notifyAll() ──► wakes up Baker
```

### 🔑 Key Methods

| Method | What it does |
|--------|-------------|
| `wait()` | Releases the lock; thread goes to WAITING state |
| `notify()` | Wakes up **one** waiting thread |
| `notifyAll()` | Wakes up **all** waiting threads |

> ⚠️ All three must be called **inside a `synchronized` block**, otherwise you get `IllegalMonitorStateException`.

> 💡 Always use `while` (not `if`) before `wait()` — to re-check the condition after waking up (spurious wakeups).

---

## Chapter 8: Locks — ReentrantLock & ReadWriteLock

### 🧠 What is a Lock?

A **Lock** is an advanced, manual synchronization mechanism — more flexible than `synchronized`.

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;
```

### ⚖️ Lock vs synchronized

| Feature | `synchronized` | `Lock` |
|---------|---------------|--------|
| Control | Automatic | Manual |
| Flexibility | Less | More |
| `tryLock()` | ❌ No | ✅ Yes |
| Fairness | ❌ No | ✅ Yes |
| Unlock | Auto on block exit | Must call manually |

> ⚠️ **Golden Rule:** Always call `unlock()` inside a `finally` block — or you risk a **deadlock**.

---

### 🔁 ReentrantLock — Basic Example

```java
import java.util.concurrent.locks.*;

class Counter {
    private int count = 0;
    private Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();       // acquire lock 🔒
        try {
            count++;
            System.out.println(Thread.currentThread().getName() + " -> " + count);
        } finally {
            lock.unlock(); // ALWAYS release in finally 🔓
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Counter counter = new Counter();

        Runnable task = () -> {
            for (int i = 0; i < 3; i++) counter.increment();
        };

        new Thread(task, "Thread-1").start();
        new Thread(task, "Thread-2").start();
    }
}
```

**Output:**
```
Thread-1 -> 1
Thread-1 -> 2
Thread-1 -> 3
Thread-2 -> 4
Thread-2 -> 5
Thread-2 -> 6
```

### 💡 Why "Reentrant"?

The **same thread** can acquire the same lock multiple times without blocking itself:

```java
void outer() {
    lock.lock();
    try {
        inner(); // same thread enters lock again — no problem!
    } finally {
        lock.unlock();
    }
}

void inner() {
    lock.lock();
    try {
        System.out.println("Inside inner method");
    } finally {
        lock.unlock();
    }
}
```

---

### ⚡ tryLock() — Avoid Waiting Forever

```java
if (lock.tryLock()) {
    try {
        System.out.println("Lock acquired — doing work");
    } finally {
        lock.unlock();
    }
} else {
    System.out.println("Lock busy — skipping or retrying later");
}
```

### ⏳ tryLock with Timeout

```java
if (lock.tryLock(2, TimeUnit.SECONDS)) {
    try {
        System.out.println("Got the lock within 2 seconds!");
    } finally {
        lock.unlock();
    }
} else {
    System.out.println("Timeout — could not get lock");
}
```

> 💡 **Use case:** Banking, payment servers — you don't want a transaction waiting forever.

---

### ⚖️ Fair Lock

```java
Lock lock = new ReentrantLock(true); // true = fairness enabled (FIFO order)
```

| Mode | Behavior | Speed |
|------|----------|-------|
| Fair (`true`) | Threads get lock in arrival order | Slower |
| Non-fair (`false`, default) | Any thread can grab the lock | Faster |

---

### 🛡️ Deadlock — and How to Avoid It

```
Thread-1 → holds Lock A → waiting for Lock B
Thread-2 → holds Lock B → waiting for Lock A
               💥 Both wait forever = Deadlock
```

**Fix using `tryLock()`:**

```java
if (lock1.tryLock()) {
    try {
        if (lock2.tryLock()) {
            try {
                // safe work with both locks
            } finally {
                lock2.unlock();
            }
        }
    } finally {
        lock1.unlock();
    }
}
```

---

### 📖 ReadWriteLock — For Read-Heavy Systems

#### 🧠 The Problem

In many systems (caches, databases, APIs):
- **Reads** happen 100× more than writes
- Using a full exclusive lock for reads wastes performance

#### ✅ ReadWriteLock Rules

```
Multiple threads can READ simultaneously  ✅
Only ONE thread can WRITE at a time       ✅
No reading allowed while writing          ✅
```

```java
import java.util.concurrent.locks.*;

class BankAccount {
    private int balance = 1000;
    private ReadWriteLock lock = new ReentrantReadWriteLock();

    // Many users can check balance at the same time
    public void checkBalance() {
        lock.readLock().lock();
        try {
            System.out.println(Thread.currentThread().getName() + " Balance: " + balance);
        } finally {
            lock.readLock().unlock();
        }
    }

    // Only one user can deposit at a time
    public void deposit(int amount) {
        lock.writeLock().lock();
        try {
            balance += amount;
            System.out.println(Thread.currentThread().getName() + " Deposited: " + amount);
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

### 🔑 Lock Summary

| Lock Type | Best For |
|-----------|----------|
| `ReentrantLock` | General purpose, replaces `synchronized` |
| `tryLock()` | Avoid deadlocks, time-sensitive systems |
| `Fair Lock` | When thread order matters |
| `ReadWriteLock` | Read-heavy systems (cache, DB, APIs) |

---

## Chapter 9: Executor Framework

### 🧠 Why Does It Exist?

**The old (manual) way:**

```java
Thread t1 = new Thread(() -> System.out.println("Task"));
t1.start(); // Creates a brand new thread every single time — expensive!
```

**Problems with manual threads:**
- Creating threads is **expensive** (memory + time)
- Too many threads → **system crash or slowdown**
- No control over how many threads run simultaneously

**The Fix:** Executor Framework — you give tasks, it manages threads for you.

```java
import java.util.concurrent.*;
```

---

### 🍽️ Real-World Analogy — Restaurant Kitchen

| Concept | Restaurant |
|---------|------------|
| Thread Pool | Kitchen workers |
| Task | Customer order |
| Queue | Order ticket queue |
| Executor | Restaurant manager |

> Workers are **reused** — a new worker isn't hired for every single order.

---

### ✅ Basic Example — Fixed Thread Pool

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        // Step 1: Create a pool of 2 worker threads
        ExecutorService executor = Executors.newFixedThreadPool(2);

        // Step 2: Define tasks
        Runnable task1 = () -> System.out.println("Task 1 by " + Thread.currentThread().getName());
        Runnable task2 = () -> System.out.println("Task 2 by " + Thread.currentThread().getName());
        Runnable task3 = () -> System.out.println("Task 3 by " + Thread.currentThread().getName());

        // Step 3: Submit tasks
        executor.execute(task1);
        executor.execute(task2);
        executor.execute(task3);

        // Step 4: Shutdown
        executor.shutdown();
    }
}
```

**Output:**
```
Task 1 by pool-1-thread-1
Task 2 by pool-1-thread-2
Task 3 by pool-1-thread-1   ← thread reused! 🔥
```

---

### ⚡ Types of Thread Pools

```java
// 1. Fixed — set number of threads (best for controlled environments)
ExecutorService ex = Executors.newFixedThreadPool(3);

// 2. Cached — grows/shrinks as needed (best for many short-lived tasks)
ExecutorService ex = Executors.newCachedThreadPool();

// 3. Single — one thread only, tasks run sequentially
ExecutorService ex = Executors.newSingleThreadExecutor();

// 4. Scheduled — run after a delay or at fixed intervals
ScheduledExecutorService ex = Executors.newScheduledThreadPool(2);
ex.schedule(() -> System.out.println("Run after 3 sec"), 3, TimeUnit.SECONDS);
```

| Pool Type | Use When |
|-----------|----------|
| `FixedThreadPool` | Controlled, limited resources |
| `CachedThreadPool` | Many short-lived tasks |
| `SingleThreadExecutor` | Tasks must run in order |
| `ScheduledThreadPool` | Cron jobs, reminders, retries |

---

### 🔁 execute() vs submit()

```java
// execute() — fire and forget, no return value
executor.execute(() -> System.out.println("Just run this"));

// submit() — returns a Future so you can get the result later
Future<Integer> result = executor.submit(() -> 10 + 20);
System.out.println("Result: " + result.get()); // Output: Result: 30
```

---

### 🧠 Future — Getting Results Back from Threads

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) throws Exception {

        ExecutorService executor = Executors.newFixedThreadPool(2);

        Callable<Integer> task = () -> {
            Thread.sleep(1000); // simulate work
            return 10 + 20;
        };

        Future<Integer> future = executor.submit(task);

        System.out.println("Doing other work while task runs...");
        System.out.println("Result: " + future.get()); // blocks until result is ready

        executor.shutdown();
    }
}
```

**Key `Future` methods:**

| Method | What it does |
|--------|-------------|
| `get()` | Wait and retrieve result |
| `isDone()` | Check if task has finished |
| `cancel(true)` | Attempt to stop the task |

---

### 🔄 Callable vs Runnable

| Feature | `Runnable` | `Callable` |
|---------|-----------|------------|
| Return value | ❌ No | ✅ Yes |
| Throws checked exception | ❌ No | ✅ Yes |
| Used with | `execute()` or `submit()` | `submit()` only |

---

### 🏦 Real-World Example — Banking System

```java
import java.util.concurrent.*;

class BankAccount {
    private int balance = 1000;

    public synchronized void withdraw(int amount) {
        if (balance >= amount) {
            System.out.println(Thread.currentThread().getName() + " withdrawing " + amount);
            balance -= amount;
            System.out.println("Remaining Balance: " + balance);
        } else {
            System.out.println("Insufficient balance for " + Thread.currentThread().getName());
        }
    }
}

public class Main {
    public static void main(String[] args) {

        BankAccount account = new BankAccount();
        ExecutorService executor = Executors.newFixedThreadPool(3);

        executor.execute(() -> account.withdraw(500));
        executor.execute(() -> account.withdraw(700));
        executor.execute(() -> account.withdraw(300));

        executor.shutdown();
    }
}
```

---

### 🛑 Shutdown — Always Required

```java
executor.shutdown();     // Finish current tasks, reject new ones ✅ (preferred)
executor.shutdownNow();  // Try to stop everything immediately ⚡ (emergency)
```

> ❌ **Forgetting `shutdown()`** = your program never terminates.

---

### 📊 Executor Framework — Internal Flow

```
You call executor.submit(task)
         │
         ▼
    Task Queue
  [ task1, task2, task3 ]
         │
         ▼
   Thread Pool (2 threads)
  ┌──────────┬──────────┐
  │ Thread-1 │ Thread-2 │
  └──────────┴──────────┘
       │            │
    task1        task2
    done ──────► picks task3 (thread reused!)
```

---

## Chapter 10: Top Interview Questions

### 🎯 Must-Know Questions

**Q1. What is the difference between `Thread` and `Runnable`?**
> Use `Runnable` — it doesn't force you to extend `Thread`, keeping your design flexible. Since Java doesn't support multiple inheritance, extending `Thread` wastes your one inheritance slot.

**Q2. What is a race condition? How do you fix it?**
> When two threads access shared data simultaneously and produce incorrect results based on timing. Fix: use `synchronized`, `Lock`, or atomic classes.

**Q3. What is `synchronized`?**
> A keyword that allows only one thread at a time to execute a method or block, using the object's built-in monitor lock.

**Q4. What is the difference between `wait()` and `sleep()`?**

| `wait()` | `sleep()` |
|----------|-----------|
| Releases the lock | Keeps the lock |
| Must be inside `synchronized` | Can be called anywhere |
| Woken by `notify()` / `notifyAll()` | Woken by timer automatically |

**Q5. What is `ExecutorService`?**
> A high-level API for managing a pool of threads. You submit tasks; it handles thread creation, reuse, queuing, and lifecycle — far more efficient than manual `new Thread()`.

**Q6. What is a `Future`?**
> Represents the result of an asynchronous task. Call `.get()` to block and retrieve the result once it's ready.

**Q7. What is `ReentrantLock`?**
> A lock that allows the same thread to acquire it multiple times. Provides more control than `synchronized` — includes `tryLock()`, timeouts, and fairness.

**Q8. What is `ReadWriteLock`?**
> Allows multiple threads to read simultaneously, but gives exclusive access for writing. Ideal for read-heavy systems like caches and databases.

**Q9. `execute()` vs `submit()`?**
> `execute()` is fire-and-forget with no return value. `submit()` returns a `Future` so you can retrieve the result or catch exceptions.

**Q10. What is a deadlock?**
> Two threads each hold a lock the other needs, so both wait forever. Fix: use `tryLock()` with a timeout, or always acquire multiple locks in a consistent order.

---

## 🛠️ How to Run Any Example

1. Make sure you have **Java 8+** installed
2. Save the example as `Main.java`
3. Compile:
   ```bash
   javac Main.java
   ```
4. Run:
   ```bash
   java Main
   ```

---

## 🗺️ Recommended Learning Path

```
Chapters 1–2  →  Understand what threads ARE and their lifecycle
Chapters 3–4  →  Learn how to CREATE and control threads
Chapters 5–6  →  Understand race conditions and fix with synchronized
Chapter  7    →  Thread COMMUNICATION (Producer-Consumer pattern)
Chapter  8    →  Advanced LOCKS (ReentrantLock, ReadWriteLock)
Chapter  9    →  EXECUTOR FRAMEWORK (production-level thread management)
Chapter  10   →  INTERVIEW READY 🎯
```

---

## 🤝 Contributing

Pull requests are welcome! If you have improvements, additional examples, or new chapters to add, feel free to open an issue or PR.

---

## ⭐ Author

Tejas Gaikwad ...