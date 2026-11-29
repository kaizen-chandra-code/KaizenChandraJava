# **Java Multithreading & Concurrency — Top 150 Interview Gotcha Questions**

## **Batch 4 of 15 — synchronized and Intrinsic Locks**

**Question range:** Q031–Q040\
**Target audience:** Senior, Staff and Principal Engineers, Solution Architects\
**Java baseline:** Java 17/21\
**Primary focus:** Monitor ownership, lock identity, reentrancy, critical sections, wait sets, guarded suspension, notification semantics, lock contention and JVM locking internals.

Previously completed

**30 / 150 — 20%**

## **Batch 4 — Master question index**

| ID   | Interview topic                                   | Difficulty |
| ---- | ------------------------------------------------- | ---------- |
| Q031 | Static versus instance synchronized monitors      | Advanced   |
| Q032 | Critical-section boundaries and lock granularity  | Expert     |
| Q033 | Intrinsic lock reentrancy                         | Advanced   |
| Q034 | Mutable monitor references                        | Advanced   |
| Q035 | Interned strings and cached boxed integers        | Advanced   |
| Q036 | Monitor release during exception propagation      | Advanced   |
| Q037 | Monitor ownership and wait-set operations         | Advanced   |
| Q038 | Guarded blocks and spurious wakeups               | Expert     |
| Q039 | Missed notifications and incorrect notify() usage | Expert     |
| Q040 | Coarse-grained locking and scalability            | Expert     |

The fundamental engineering principle for this module is:

**A lock protects shared state only when its identity, ownership, acquisition boundaries and coordination protocol are consistently defined.**

## **Foundational model — Java intrinsic synchronization**

```mermaid
stateDiagram-v2
    [*] --> Unowned
    Unowned --> Owned: Acquire monitor
    Owned --> Owned: Owner reenters
    Owned --> Unowned: Owner releases final acquisition
    Owned --> Waiting: Owner calls wait and releases monitor
    Waiting --> Reacquiring: Notification, timeout, interruption or spurious wakeup
    Reacquiring --> Owned: Reacquire monitor before wait returns or throws
```

Every Java object has an associated monitor at the language-model level. This does not mean the JVM must eagerly allocate a heavyweight operating-system mutex for every object.

This is a conceptual model. HotSpot's object headers, lock records, monitor inflation, contention queues and parking mechanisms are implementation details rather than mandatory JLS data structures.

### **Specification versus implementation**

| Concern          | Java specification guarantee                          | JVM implementation detail                  |
| ---------------- | ----------------------------------------------------- | ------------------------------------------ |
| Monitor identity | Associated with an object                             | Object-header representation               |
| Mutual exclusion | One owning thread at a time                           | Fast-path acquisition strategy             |
| Reentrancy       | Supported                                             | Ownership bookkeeping                      |
| Visibility       | Unlock happens-before subsequent lock on same monitor | Compiler and hardware barriers             |
| Waiting          | Object wait-set semantics                             | Parking and scheduling implementation      |
| Notification     | Removes eligible threads from wait set                | Internal queue management                  |
| Fairness         | No general fairness guarantee                         | Contention scheduling heuristics           |
| Optimization     | Observable semantics must be preserved                | Lock elimination, coarsening and inflation |

# **Q031. Do static synchronized and instance synchronized methods acquire the same lock?**

| Attribute          | Details                                 |
| ------------------ | --------------------------------------- |
| Topic              | Object-level versus class-level locking |
| Difficulty         | Advanced                                |
| Interview level    | Senior / Staff                          |
| Question type      | Gotcha / Code Review                    |
| Java version       | Java 17/21                              |
| Interview priority | Critical                                |

## **1. Interview Answer — 60 Seconds**

No. An instance synchronized method acquires the monitor associated with its receiver object, whereas a static synchronized method acquires the monitor associated with the Class object representing the declaring class.

Consequently, two synchronized instance methods on different instances can execute concurrently. A static synchronized method and an instance synchronized method can also execute concurrently because they acquire different monitors.

This becomes dangerous when instance methods and static methods modify the same static mutable state while assuming their synchronized declarations provide mutual exclusion.

I define synchronization according to the ownership of the protected state. Instance-owned state normally uses an instance-specific lock, while class-wide shared state requires a common class-wide synchronization mechanism. For independent counters, atomic classes may be simpler.

## **2. The Gotcha**

The following methods acquire different monitors:

```java
public synchronized void instanceMethod() {
    // Monitor: this
}

public static synchronized void staticMethod() {
    // Monitor: DeclaringClass.class
}
```

Their approximate synchronized-block equivalents are:

```java
public void instanceMethod() {
    synchronized (this) {
        // Business logic
    }
}

public static void staticMethod() {
    synchronized (Example.class) {
        // Business logic
    }
}
```

### **Monitor identity matrix**

| Operation A                 | Operation B                    | Same monitor?              |
| --------------------------- | ------------------------------ | -------------------------- |
| instanceA.method1()         | instanceA.method2()            | Yes                        |
| instanceA.method1()         | instanceB.method1()            | No, for distinct instances |
| Example.staticMethod1()     | Example.staticMethod2()        | Yes                        |
| instanceA.method1()         | Example.staticMethod1()        | No                         |
| synchronized(instanceA)     | instanceA.synchronizedMethod() | Yes                        |
| synchronized(Example.class) | Example.staticMethod()         | Yes                        |

The static monitor is associated with the actual Class object. Different defining class loaders can produce distinct Class objects for classes with the same binary name.

## **3. Problematic Java Code**

```java
public final class GlobalCounterProblem {

    private static int count;

    public synchronized void increment() {

        // Protects this instance, not the class-wide state.
        count++;
    }

    public static synchronized int getCount() {

        // Acquires GlobalCounterProblem.class.
        return count;
    }

    public static void main(String[] args)
            throws InterruptedException {

        GlobalCounterProblem first =
                new GlobalCounterProblem();

        GlobalCounterProblem second =
                new GlobalCounterProblem();

        Thread t1 = new Thread(() -> {

            for (int i = 0; i < 100_000; i++) {
                first.increment();
            }
        });

        Thread t2 = new Thread(() -> {

            for (int i = 0; i < 100_000; i++) {
                second.increment();
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Expected: 200000");
        System.out.println("Actual: " + getCount());
    }
}
```

The shared static variable is accessed through three potentially different monitors:

- The first instance.
- The second instance.
- The Class object.

## **4. Possible Output or Failure Scenario**

Illustrative output:

```
Expected: 200000
Actual: 157832
```

The exact result is nondeterministic. The expected result is also possible.

The final join operations ensure completion-related visibility to the main thread, but they do not retroactively repair the lost updates.

## **5. Corrected Java Code**

### **Solution A — Consistent class-wide synchronization**

```java
public final class GlobalCounter {

    private static final Object LOCK = new Object();

    private static long count;

    public void increment() {

        synchronized (LOCK) {
            count++;
        }
    }

    public static long getCount() {

        synchronized (LOCK) {
            return count;
        }
    }
}
```

All instances use the same private static monitor.

### **Solution B — AtomicLong for independent shared state**

```java
import java.util.concurrent.atomic.AtomicLong;

public final class GlobalAtomicCounter {

    private static final AtomicLong COUNT =
            new AtomicLong();

    public long increment() {
        return COUNT.incrementAndGet();
    }

    public static long getCount() {
        return COUNT.get();
    }
}
```

For this independent counter, AtomicLong is a reasonable default.

## **6. Why the Solution Works — JMM Proof**

The monitor synchronization rule states:

> An unlock on a monitor happens-before every subsequent lock on that monitor.

Let \\(L\\) represent the common private static monitor.

\\[ W_1 \xrightarrow{hb} Unlock(L) \\]

\\[ Unlock(L) \xrightarrow{sw} Lock(L) \\]

\\[ Lock(L) \xrightarrow{hb} R_2 \\]

Therefore:

\\[ W_1 \xrightarrow{hb} R_2 \\]

Where:

- \\(hb\\) represents happens-before.
- \\(sw\\) represents synchronizes-with.

The original implementation uses different monitors:

\\[ Unlock(L_1) \not\xrightarrow{sw} Lock(L_2) \\]

Those monitor operations alone do not establish the required synchronization relationship.

The corrected implementation provides both mutual exclusion and the necessary visibility guarantees.

## **7. Production Considerations and Trade-offs**

| State ownership                      | Recommended synchronization                    |
| ------------------------------------ | ---------------------------------------------- |
| Per-instance mutable state           | Private instance lock                          |
| Class-wide mutable state             | Private static lock                            |
| Independent numeric counter          | AtomicLong                                     |
| High-contention monitoring counter   | LongAdder                                      |
| Multi-field class-wide invariant     | Common static lock or atomic aggregate         |
| State shared across service replicas | Authoritative database or distributed protocol |

Prefer private lock objects when callers should not participate in the synchronization policy.

Publicly accessible monitors, including `this` and Class objects, can be acquired by unrelated code and introduce unexpected contention or deadlocks.

In Spring Boot, a static lock does not provide distributed coordination across pods, processes or independent class loaders.

## **8. Follow-up Interview Question**

**Question:** Can two different objects execute the same synchronized instance method simultaneously?

**Answer:** Yes. Each invocation acquires the monitor associated with its own receiver. Distinct receiver objects have distinct monitors, even when their classes and method implementations are identical.

## **9. Key Takeaway**

**Synchronization is associated with monitor identity, not method name, class name or the presence of the synchronized keyword.**

## **10. Authoritative References**

- [JLS §8.4.3.6 — synchronized Methods](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.4.3.6)
- [JLS §17.1 — Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JVMS §2.11.10 — Synchronization](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html?utm_source=chatgpt.com#jvms-2.11.10)

# **Q032. When does replacing a synchronized method with a smaller synchronized block break correctness?**

| Attribute          | Details                                             |
| ------------------ | --------------------------------------------------- |
| Topic              | Critical-section boundaries and compound invariants |
| Difficulty         | Expert                                              |
| Interview level    | Staff / Principal                                   |
| Question type      | Code Review / Architecture                          |
| Java version       | Java 17/21                                          |
| Interview priority | Critical                                            |

## **1. Interview Answer — 60 Seconds**

Replacing a synchronized method with a smaller synchronized block is safe only when the reduced critical section still protects every shared-state access and the complete business invariant.

A common optimization mistake is moving validation, state-dependent calculations or related updates outside the lock to reduce contention. This creates a window in which another thread can invalidate the assumptions used by the operation.

Even if the remaining reads and writes are individually synchronized, the complete workflow may no longer be atomic. I first identify the operation's linearization point and invariant, then minimize the critical section without weakening correctness. Independent calculations and external I/O can often move outside the lock, but state-dependent decisions must remain protected or be explicitly revalidated before committing the update.

## **2. The Gotcha**

The following transformation is not automatically safe.

Original:

```java
public synchronized boolean reserve(int quantity) {

    if (available < quantity) {
        return false;
    }

    available -= quantity;

    return true;
}
```

Incorrect optimization:

```java
public boolean reserve(int quantity) {

    if (getAvailable() < quantity) {
        return false;
    }

    synchronized (this) {
        available -= quantity;
    }

    return true;
}
```

Although `getAvailable()` may itself be synchronized, the validation and mutation are now separated.

The optimization reduces lock duration but destroys operation-level atomicity.

## **3. Problematic Java Code**

```java
public final class CapacityLimiterProblem {

    private final int capacity;

    private int allocated;

    public CapacityLimiterProblem(int capacity) {

        if (capacity <= 0) {
            throw new IllegalArgumentException();
        }

        this.capacity = capacity;
    }

    public synchronized int remaining() {
        return capacity - allocated;
    }

    public boolean allocate(int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        // Incorrect: validation outside the update lock.
        if (remaining() < quantity) {
            return false;
        }

        synchronized (this) {
            allocated += quantity;
        }

        return true;
    }

    public synchronized int allocated() {
        return allocated;
    }
}
```

The intended invariant is:

\\[ 0 \leq allocated \leq capacity \\]

Every access to `allocated` is synchronized, but the complete allocation operation is not.

## **4. Possible Output or Failure Scenario**

Assume:

```
Capacity: 100
Allocated: 0
Request A: 80
Request B: 80
```

Possible outcome:

```
Request A: SUCCESS
Request B: SUCCESS
Allocated: 160
Remaining: -60
```

This is a logical race condition despite the absence of an ordinary data race on `allocated`.

## **5. Corrected Java Code**

```java
public final class CapacityLimiter {

    private final Object lock = new Object();

    private final int capacity;

    private int allocated;

    public CapacityLimiter(int capacity) {

        if (capacity <= 0) {
            throw new IllegalArgumentException();
        }

        this.capacity = capacity;
    }

    public boolean allocate(int quantity) {

        // Independent validation can remain outside.
        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        synchronized (lock) {

            // State-dependent validation stays inside.
            if (capacity - allocated < quantity) {
                return false;
            }

            allocated += quantity;

            return true;
        }
    }

    public void release(int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        synchronized (lock) {

            if (quantity > allocated) {
                throw new IllegalStateException(
                        "Release exceeds allocation"
                );
            }

            allocated -= quantity;
        }
    }

    public int remaining() {

        synchronized (lock) {
            return capacity - allocated;
        }
    }
}
```

Expected result for two concurrent allocations of 80:

```
One allocation succeeds.
One allocation fails.
Allocated: 80
Remaining: 20
```

The example models aggregate capacity rather than ownership-specific permits. A real resource allocator may also need to prevent one caller from releasing another caller's allocation.

## **6. Why the Solution Works — Invariant Proof**

Let:

- \\(C\\) be total capacity.
- \\(A\\) be currently allocated capacity.
- \\(q\\) be requested capacity.

The precondition is:

\\[ 0\<q\leq C-A \\]

The update is:

\\[ A'=A+q \\]

Therefore:

\\[ A'\leq C \\]

Because validation and mutation execute under the same monitor, another allocation cannot invalidate the precondition between those steps.

The monitor release also establishes happens-before with subsequent acquisitions of that monitor.

## **7. Production Considerations and Trade-offs**

### **What can safely move outside a critical section?**

| Operation                             | Usually safe outside?               |
| ------------------------------------- | ----------------------------------- |
| Validate positive request quantity    | Yes                                 |
| Parse immutable request data          | Yes                                 |
| Calculate from immutable inputs       | Yes                                 |
| Read mutable protected state          | No, without another valid mechanism |
| Validate a mutable business invariant | No, unless revalidated              |
| Perform remote HTTP calls             | Prefer outside                      |
| Publish a captured immutable result   | Often yes                           |
| Invoke arbitrary external callbacks   | Prefer outside                      |

### **Optimistic computation pattern**

For expensive state-dependent calculations:

This approach is appropriate only when:

- Every relevant state modification updates the version.
- Captured state is immutable or safely copied.
- The calculation is repeatable without unintended side effects.
- Retry behavior is bounded or otherwise controlled.

For simple concurrency limits, `Semaphore` may be preferable to maintaining a custom allocator.

## **8. Follow-up Interview Question**

**Question:** Does reducing the number of lines inside a synchronized block always improve performance?

**Answer:** No. Performance depends on actual lock-hold time, contention and acquisition frequency. Splitting one critical section into several smaller acquisitions may increase overhead and introduce correctness problems. Optimize measured bottlenecks while preserving the complete invariant.

## **9. Key Takeaway**

**Minimize critical-section duration, not the correctness boundary of the protected operation.**

## **10. Authoritative References**

- [JLS §14.19 — The synchronized Statement](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html?utm_source=chatgpt.com#jls-14.19)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [Semaphore API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapters 2 and 11.

# **Q033. Why does calling one synchronized method from another not normally cause self-deadlock?**

| Attribute          | Details                   |
| ------------------ | ------------------------- |
| Topic              | Reentrant intrinsic locks |
| Difficulty         | Advanced                  |
| Interview level    | Senior / Staff            |
| Question type      | JVM Internals / Gotcha    |
| Java version       | Java 17/21                |
| Interview priority | Very High                 |

## **1. Interview Answer — 60 Seconds**

Java intrinsic monitors are reentrant. A thread that already owns a monitor can acquire the same monitor again without blocking itself. This allows one synchronized instance method to invoke another synchronized method on the same object.

Conceptually, the monitor tracks ownership and an acquisition count. Each successful reentrant acquisition increases that count, and each corresponding release decreases it. The monitor becomes available to another thread only after the owning thread releases its final acquisition.

Reentrancy supports nested synchronized operations, recursive methods and inheritance. However, it does not prevent deadlocks involving different monitors or asynchronous tasks. It also does not guarantee that callbacks observe valid intermediate business state. I therefore distinguish lock reentrancy from broader workflow safety and avoid invoking uncontrolled external code while holding locks.

## **2. The Gotcha**

A developer may assume:

```java
public synchronized void outer() {
    inner();
}

public synchronized void inner() {
    // Business logic
}
```

The call to `inner()` attempts to acquire a monitor already owned by the current thread.

For a non-reentrant lock, this could block indefinitely.

For a Java intrinsic monitor, it is permitted.

## **3. Problematic Java Code**

The following example demonstrates the incorrect assumption that reentrancy extends to a different thread.

```java
import java.util.concurrent.*;

public final class ReentrancyProblem {

    private int value;

    public synchronized int read() {
        return value;
    }

    public synchronized int updateAndRead(
            ExecutorService executor)
            throws InterruptedException,
                   ExecutionException,
                   TimeoutException {

        value++;

        Future<Integer> result =
                executor.submit(this::read);

        try {

            // Current thread holds the monitor.
            // Worker requires the same monitor.
            return result.get(1, TimeUnit.SECONDS);

        } finally {
            result.cancel(true);
        }
    }

    public static void main(String[] args)
            throws Exception {

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        try {

            ReentrancyProblem service =
                    new ReentrancyProblem();

            service.updateAndRead(executor);

        } catch (TimeoutException e) {

            System.out.println(
                    "Timed out waiting for worker"
            );

        } finally {

            executor.shutdownNow();

            executor.awaitTermination(
                    5, TimeUnit.SECONDS
            );
        }
    }
}
```

The timeout intentionally bounds the demonstration.

Cancellation does not necessarily interrupt a worker blocked while acquiring an intrinsic monitor.

## **4. Possible Output or Failure Scenario**

Expected under normal execution:

```
Timed out waiting for worker
```

Without a timeout or another way to break the dependency, this workflow can wait indefinitely.

The monitor is reentrant only for the owning thread, not for tasks logically associated with that thread.

## **5. Corrected Java Code**

### **Solution A — Same-thread reentrant invocation**

```java
public final class ReentrantCounter {

    private int value;

    public synchronized int incrementAndRead() {

        value++;

        return read();
    }

    public synchronized int read() {
        return value;
    }

    public static void main(String[] args) {

        ReentrantCounter counter =
                new ReentrantCounter();

        System.out.println(
                counter.incrementAndRead()
        );
    }
}
```

Expected output:

```
1
```

### **Solution B — Capture state before asynchronous work**

```java
import java.util.concurrent.*;

public final class AsyncCounter {

    private final Object lock = new Object();

    private int value;

    public Future<Integer> incrementAndProcess(
            ExecutorService executor) {

        final int snapshot;

        synchronized (lock) {

            value++;

            snapshot = value;
        }

        // No monitor held during submission.
        return executor.submit(
                () -> process(snapshot)
        );
    }

    private int process(int snapshot) {
        return snapshot;
    }
}
```

The executor lifecycle is owned by the caller.

This example returns a captured snapshot rather than promising that the asynchronous operation observes the latest counter value.

## **6. Why the Solution Works — Monitor Ownership Proof**

```mermaid
sequenceDiagram
    participant T as Thread 1
    participant M as Counter Monitor
    T->>M: Enter synchronized outer method
    Note over M: Acquisition count 1
    T->>M: Enter synchronized inner method
    Note over M: Acquisition count 2
    T->>M: Exit inner method
    Note over M: Acquisition count 1
    T->>M: Exit outer method
    Note over M: Monitor released
```

The acquisition count is a conceptual representation of reentrancy semantics, not a mandatory HotSpot object-header field.

The monitor remains exclusively owned by Thread 1 throughout the nested invocation.

For the asynchronous solution:

\\[ SnapshotWrites \xrightarrow{hb} TaskSubmission \xrightarrow{hb} TaskExecution \\]

ExecutorService provides the documented memory-consistency guarantee for actions preceding task submission.

The worker no longer needs to acquire a monitor held by a waiting caller.

## **7. Production Considerations and Trade-offs**

### **Reentrancy comparison**

| Synchronization mechanism | Reentrant?                        |
| ------------------------- | --------------------------------- |
| synchronized              | Yes                               |
| ReentrantLock             | Yes                               |
| ReentrantReadWriteLock    | Yes, subject to acquisition rules |
| StampedLock               | No                                |
| Semaphore                 | No ownership-based reentrancy     |

A binary Semaphore can be used as a mutual-exclusion mechanism, but acquiring its single permit twice from the same thread can block.

### **Reentrancy does not prevent logical inconsistency**

```java
synchronized (lock) {

    state.beginUpdate();

    externalCallback.run();

    state.finishUpdate();
}
```

If the callback re-enters the component on the same thread, it may observe state between `beginUpdate()` and `finishUpdate()`.

Reentrancy preserves monitor ownership, not necessarily domain invariants at every intermediate point.

Avoid:

- Blocking on Future.get() while holding a monitor needed by the task.
- Waiting for another executor task that requires the same protected resource.
- Invoking unknown callbacks under locks.
- Assuming reentrancy prevents lock-order deadlocks.

## **8. Follow-up Interview Question**

**Question:** If a thread has acquired the same monitor three times and calls Object.wait(), does it release only one acquisition?

**Answer:** No. Object.wait() releases all synchronization claims on that particular monitor and restores the previous acquisition state before returning or throwing InterruptedException after the wait. It does not release other monitors owned by the thread.

## **9. Key Takeaway**

**Reentrancy belongs to the owning thread and monitor, not to a logical request or asynchronous workflow.**

## **10. Authoritative References**

- [JLS §17.1 — Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)
- [JLS §17.2.1 — Wait](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.2.1)
- [JVMS — monitorenter](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html?utm_source=chatgpt.com#jvms-6.5.monitorenter)
- [ExecutorService API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html?utm_source=chatgpt.com)

# **Q034. What happens when the object used as a monitor is reassigned?**

| Attribute          | Details               |
| ------------------ | --------------------- |
| Topic              | Mutable lock identity |
| Difficulty         | Advanced              |
| Interview level    | Senior / Staff        |
| Question type      | Gotcha / Code Review  |
| Java version       | Java 17/21            |
| Interview priority | Critical              |

## **1. Interview Answer — 60 Seconds**

When a synchronization reference is reassigned, threads may start acquiring different monitors while believing they are protecting the same shared state. A synchronized block evaluates its monitor expression when entering the block and continues to own that specific object until the corresponding exit.

Reassigning the field does not transfer monitor ownership or release the original monitor. Consequently, one thread can remain inside a critical section protected by the old object while another thread enters using the new object.

Declaring the lock reference volatile does not solve this problem; it only affects visibility of the reference replacement. I use private final lock objects to establish stable monitor identity. If the protected data must be replaced, I replace the data while preserving the synchronization mechanism.

## **2. The Gotcha**

```java
private Object lock = new Object();

public void reset() {
    lock = new Object();
}
```

The developer may assume replacing the lock resets its synchronization state.

Instead, it creates a different synchronization domain.

Both threads can simultaneously access the supposedly protected state.

## **3. Problematic Java Code**

This demonstration uses latches to coordinate the monitor replacement rather than relying on arbitrary sleeps.

```java
import java.util.concurrent.CountDownLatch;

public final class MutableMonitorProblem {

    private volatile Object lock = new Object();

    private int count;

    public static void main(String[] args)
            throws InterruptedException {

        MutableMonitorProblem state =
                new MutableMonitorProblem();

        CountDownLatch firstEntered =
                new CountDownLatch(1);

        CountDownLatch secondFinished =
                new CountDownLatch(1);

        Thread first = new Thread(() -> {

            synchronized (state.lock) {

                int previous = state.count;

                firstEntered.countDown();

                try {
                    secondFinished.await();

                    state.count = previous + 1;

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        });

        Thread second = new Thread(() -> {

            try {
                firstEntered.await();

                // Replace the monitor.
                state.lock = new Object();

                synchronized (state.lock) {
                    state.count++;
                }

            } catch (InterruptedException e) {

                Thread.currentThread().interrupt();

            } finally {

                secondFinished.countDown();
            }
        });

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println("Expected: 2");
        System.out.println("Actual: " + state.count);
    }
}
```

The latch operations deliberately coordinate the lost update. The failure demonstrates broken mutual exclusion, not necessarily a data race on every access in this particular coordinated test.

## **4. Possible Output or Failure Scenario**

Under normal uninterrupted execution:

```
Expected: 2
Actual: 1
```

## **5. Corrected Java Code**

```java
public final class StableMonitorCounter {

    private final Object lock = new Object();

    private long count;

    public long increment() {

        synchronized (lock) {
            return ++count;
        }
    }

    public void reset() {

        synchronized (lock) {
            count = 0;
        }
    }

    public long getCount() {

        synchronized (lock) {
            return count;
        }
    }
}
```

The reset operation modifies the protected state rather than replacing the monitor.

### **Replacing protected data safely**

```java
import java.util.HashMap;
import java.util.Map;

public final class ReplaceableRegistry {

    private final Object lock = new Object();

    private Map<String, String> entries =
            new HashMap<>();

    public void put(String key, String value) {

        synchronized (lock) {
            entries.put(key, value);
        }
    }

    public void reset() {

        synchronized (lock) {
            entries = new HashMap<>();
        }
    }

    public String get(String key) {

        synchronized (lock) {
            return entries.get(key);
        }
    }
}
```

The map can change identity because the lock identity remains stable.

## **6. Why the Solution Works — JMM Proof**

A synchronized statement conceptually performs:

```java
Object monitor = lock;

// Acquire monitor.

try {
    // Critical section.
} finally {
    // Release the same monitor.
}
```

This is pseudocode explaining the semantics, not executable Java monitor-acquisition syntax.

The monitor expression is evaluated before entry. Subsequent reassignment of the original field does not change the acquired monitor.

For the corrected implementation:

\\[ L\_{before}=L\_{after}=L \\]

Every protected access uses the same monitor, restoring mutual exclusion and the monitor-based happens-before relationship.

For the problematic implementation:

\\[ L\_{before}\neq L\_{after} \\]

The old and new critical sections can overlap.

## **7. Production Considerations and Trade-offs**

| Lock declaration                        | Assessment                                     |
| --------------------------------------- | ---------------------------------------------- |
| `private Object lock`                   | Reassignment risk                              |
| `private volatile Object lock`          | Visible reassignment, but broken lock identity |
| `private final Object lock`             | Stable per-instance monitor                    |
| `private static final Object LOCK`      | Stable class-wide monitor                      |
| Synchronize on replaceable collection   | Unsafe if identity changes                     |
| Synchronize on freshly allocated object | No shared mutual exclusion                     |

A related mistake is synchronizing on a boxed counter:

```java
private Integer count = 0;

public void increment() {

    synchronized (count) {
        count++;
    }
}
```

The increment performs unboxing, arithmetic and boxing. It can replace the object used as the monitor.

Additionally, Integer is a value-based class, making it inappropriate for identity-sensitive synchronization.

## **8. Follow-up Interview Question**

**Question:** Does declaring a mutable monitor reference volatile make replacing the monitor safe?

**Answer:** No. Volatile ensures the relevant reference visibility and ordering guarantees. It does not merge the old and new monitors, transfer ownership or prevent concurrent entry through different monitor objects.

## **9. Key Takeaway**

**Keep the synchronization identity stable even when the protected state changes.**

## **10. Authoritative References**

- [JLS §14.19 — The synchronized Statement](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html?utm_source=chatgpt.com#jls-14.19)
- [JLS §17.1 — Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JEP 390 — Warnings for Value-Based Classes](https://openjdk.org/jeps/390?utm_source=chatgpt.com)

# **Q035. Why is synchronizing on interned strings or cached boxed integers dangerous?**

| Attribute          | Details                                             |
| ------------------ | --------------------------------------------------- |
| Topic              | Shared object identity and accidental lock coupling |
| Difficulty         | Advanced                                            |
| Interview level    | Senior / Staff                                      |
| Question type      | Gotcha / Security / Code Review                     |
| Java version       | Java 17/21                                          |
| Interview priority | Very High                                           |

## **1. Interview Answer — 60 Seconds**

Interned strings and cached boxed integers can share object identity across otherwise unrelated parts of an application. Synchronizing on such objects can therefore accidentally couple independent components through the same monitor.

String literals and interned strings have canonical identities under the documented rules. Integer boxing and valueOf also reuse objects for specified values, with implementations potentially caching additional values.

This creates unexpected contention, external interference and possible deadlocks. Boxed primitive classes are additionally value-based classes and should not be used for identity-sensitive synchronization.

I use private final Object instances for ordinary locking. For per-key synchronization, I prefer carefully managed lock striping or a concurrency mechanism with explicit ownership and lifecycle management rather than synchronizing on externally supplied strings or boxed identifiers.

## **2. The Gotcha**

Consider:

```java
String a = "inventory";
String b = "inventory";

System.out.println(a == b);
```

Expected:

```
true
```

Both literals refer to the same interned string.

Similarly:

```java
Integer a = Integer.valueOf(42);
Integer b = Integer.valueOf(42);

System.out.println(a == b);
```

Expected:

```
true
```

Integer.valueOf guarantees caching for values from -128 through 127 and may cache additional values.

Therefore, apparently unrelated code can acquire the same monitor.

## **3. Problematic Java Code**

```java
public final class StringLockProblem {

    static final class PaymentService {

        public void process() {

            synchronized ("processing") {

                System.out.println(
                        "Processing payment"
                );
            }
        }
    }

    static final class InventoryService {

        public void reserve() {

            synchronized ("processing") {

                System.out.println(
                        "Reserving inventory"
                );
            }
        }
    }

    public static void main(String[] args) {

        String paymentLock = "processing";
        String inventoryLock = "processing";

        System.out.println(
                "Same monitor: "
                        + (paymentLock == inventoryLock)
        );
    }
}
```

Expected output:

```
Same monitor: true
```

The services have no intentional shared-state dependency, but they accidentally serialize through the same interned string.

## **4. Possible Output or Failure Scenario**

Representative execution:

| Step | Payment thread          | Inventory thread      |
| ---- | ----------------------- | --------------------- |
| 1    | Acquires string monitor | —                     |
| 2    | Performs payment work   | Attempts same monitor |
| 3    | Continues work          | BLOCKED               |
| 4    | Releases monitor        | Acquires monitor      |

This creates a hidden dependency between unrelated subsystems.

An additional risk is that code with access to the same canonical string can deliberately or accidentally hold the monitor and delay service operations.

## **5. Corrected Java Code**

### **Solution A — Encapsulated private locks**

```java
public final class PaymentService {

    private final Object lock = new Object();

    private long processed;

    public void process() {

        synchronized (lock) {
            processed++;
        }
    }

    public long processedCount() {

        synchronized (lock) {
            return processed;
        }
    }
}
```

Each independent service owns its synchronization mechanism.

### **Solution B — Bounded lock striping for per-key coordination**

```java
import java.util.Objects;
import java.util.function.Supplier;

public final class StripedLocks {

    private final Object[] stripes;

    public StripedLocks(int stripeCount) {

        if (stripeCount <= 0) {
            throw new IllegalArgumentException();
        }

        stripes = new Object[stripeCount];

        for (int i = 0; i < stripeCount; i++) {
            stripes[i] = new Object();
        }
    }

    public <T> T execute(
            String key,
            Supplier<T> operation) {

        Objects.requireNonNull(key);
        Objects.requireNonNull(operation);

        int index = Math.floorMod(
                key.hashCode(),
                stripes.length
        );

        synchronized (stripes[index]) {
            return operation.get();
        }
    }
}
```

Example:

```java
StripedLocks locks = new StripedLocks(64);

boolean result = locks.execute(
        "SKU-101",
        () -> updateLocalInventory("SKU-101")
);
```

The operation should be short, trusted and non-blocking. This generic callback-based example is illustrative; domain-specific methods provide stronger control over what executes while holding a lock.

## **6. Why the Solution Works — Identity Proof**

Private lock objects have explicitly controlled identity.

For two independently created service instances:

\\[ L\_{payment}\neq L\_{inventory} \\]

Therefore, they do not contend merely because they use the same textual label.

For lock striping:

\\[ stripe(key)=floorMod(hash(key),N) \\]

Where \\(N\\) is the number of stripes.

Equal String keys produce the same hash code and therefore map to the same stripe.

Different keys can map to the same stripe. This reduces concurrency but does not invalidate per-key mutual exclusion, provided all relevant operations use the same stable striping instance.

## **7. Production Considerations and Trade-offs**

### **Locking mechanism comparison**

| Strategy                     | Memory cost                             | Contention scope          |
| ---------------------------- | --------------------------------------- | ------------------------- |
| One global lock              | O(1)                                    | All operations            |
| One lock per key             | O(number of retained keys)              | Individual key            |
| Fixed lock stripes           | O(number of stripes)                    | Keys sharing a stripe     |
| String.intern() locking      | Depends on retained strings and runtime | Canonical string identity |
| Cached boxed integer locking | Runtime-dependent cache                 | Shared boxed identity     |

### **Per-key lock registry gotcha**

```java
Object lock = locks.computeIfAbsent(
        key,
        ignored -> new Object()
);

synchronized (lock) {
    update();
}

locks.remove(key);
```

Removing a lock immediately after use is unsafe when another thread has already obtained a reference to that lock and is waiting to acquire it.

A third thread can install a replacement lock and enter concurrently.

This is another form of mutable monitor identity, as discussed in Q034.

Use fixed striping or a correctly designed reference-counted lock registry if per-key lifecycle management is necessary.

## **8. Follow-up Interview Question**

**Question:** Is `synchronized(new String(key))` a safe alternative to synchronizing on an interned string?

**Answer:** No. A newly allocated String normally has a different object identity on each invocation. Competing threads would acquire different monitors, defeating mutual exclusion. Use a stable private monitor or an explicitly managed per-key synchronization mechanism.

## **9. Key Takeaway**

**Never use globally shared, externally controlled or value-based objects as private synchronization identities.**

## **10. Authoritative References**

- [JLS §3.10.5 — String Literals](https://docs.oracle.com/javase/specs/jls/se21/html/jls-3.html?utm_source=chatgpt.com#jls-3.10.5)
- [JLS §5.1.7 — Boxing Conversion](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html?utm_source=chatgpt.com#jls-5.1.7)
- [String API — intern()](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html?utm_source=chatgpt.com#intern\(\))
- [Integer API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html?utm_source=chatgpt.com)
- [JEP 390 — Warnings for Value-Based Classes](https://openjdk.org/jeps/390?utm_source=chatgpt.com)

# **Q036. Is an intrinsic lock released when a synchronized method throws an exception?**

| Attribute          | Details                                |
| ------------------ | -------------------------------------- |
| Topic              | Abrupt completion and exception safety |
| Difficulty         | Advanced                               |
| Interview level    | Senior / Staff                         |
| Question type      | JVM Internals / Code Review            |
| Java version       | Java 17/21                             |
| Interview priority | Critical                               |

## **1. Interview Answer — 60 Seconds**

Yes. Java guarantees that an intrinsic monitor is released when execution exits a synchronized method or block, whether completion is normal or abrupt because of an exception.

Unlike ReentrantLock, developers do not manually call unlock for intrinsic synchronization. The language and JVM enforce the corresponding monitor-release semantics.

However, automatic monitor release does not provide transactional rollback. If an exception occurs after one field has been modified but before another related field is updated, subsequent threads can acquire the monitor and observe an inconsistent state.

I therefore design critical sections with exception safety in mind. I validate inputs and perform potentially failing calculations before committing mutations, or atomically replace a fully constructed immutable state. Lock release guarantees synchronization cleanup, not preservation of business invariants.

## **2. The Gotcha**

Developers may incorrectly assume:

```
synchronized = atomic transaction with rollback
```

Intrinsic synchronization provides:

- Mutual exclusion.
- Memory visibility and ordering.
- Automatic monitor release when the synchronized region exits.

It does not provide:

- Rollback of field modifications.
- Compensation for external side effects.
- Database transaction semantics.
- Recovery of corrupted business invariants.

## **3. Problematic Java Code**

```java
public final class TransferProblem {

    private long source = 100;

    private long destination = Long.MAX_VALUE;

    public synchronized void transfer(long amount) {

        if (amount <= 0 || source < amount) {
            throw new IllegalArgumentException();
        }

        // First mutation succeeds.
        source -= amount;

        // Second mutation throws on overflow.
        destination = Math.addExact(
                destination,
                amount
        );
    }

    public synchronized Snapshot snapshot() {

        return new Snapshot(
                source,
                destination
        );
    }

    public record Snapshot(
            long source,
            long destination
    ) {}

    public static void main(String[] args) {

        TransferProblem account =
                new TransferProblem();

        try {
            account.transfer(50);

        } catch (ArithmeticException e) {

            System.out.println("Transfer failed");
        }

        System.out.println(account.snapshot());
    }
}
```

## **4. Possible Output or Failure Scenario**

Expected output:

```
Transfer failed
Snapshot[source=50, destination=9223372036854775807]
```

The source was debited, but the destination was not credited.

The monitor behaves correctly. The business operation does not.

## **5. Corrected Java Code**

### **Solution A — Validate and calculate before mutation**

```java
public final class SafeTransfer {

    private long source = 100;

    private long destination = Long.MAX_VALUE;

    public synchronized void transfer(long amount) {

        if (amount <= 0 || source < amount) {
            throw new IllegalArgumentException();
        }

        // Perform potentially failing calculations first.
        long nextSource = source - amount;

        long nextDestination = Math.addExact(
                destination,
                amount
        );

        // Commit only after validation succeeds.
        source = nextSource;
        destination = nextDestination;
    }

    public synchronized Snapshot snapshot() {

        return new Snapshot(
                source,
                destination
        );
    }

    public record Snapshot(
            long source,
            long destination
    ) {}
}
```

Expected state after the same failed transfer:

```
Snapshot[source=100, destination=9223372036854775807]
```

### **Solution B — Immutable aggregate replacement**

```java
public final class ImmutableTransfer {

    public record Balances(
            long source,
            long destination
    ) {}

    private volatile Balances balances =
            new Balances(100, Long.MAX_VALUE);

    public synchronized void transfer(long amount) {

        Balances current = balances;

        if (amount <= 0 || current.source() < amount) {
            throw new IllegalArgumentException();
        }

        Balances next = new Balances(
                current.source() - amount,
                Math.addExact(
                        current.destination(),
                        amount
                )
        );

        // Publish only a fully constructed valid state.
        balances = next;
    }

    public Balances snapshot() {
        return balances;
    }
}
```

The volatile immutable aggregate also permits readers to capture a consistent snapshot without acquiring the writer's monitor.

## **6. Why the Solution Works — Exception Safety and JMM Proof**

For the corrected operation, the ordinary validation and arithmetic failure paths occur before mutation.

This provides the strong exception-safety guarantee for the modeled failures:

\\[ OperationFailure \Rightarrow State'=State \\]

For monitor release:

\\[ ProtectedWrites \xrightarrow{hb} Unlock \xrightarrow{sw} SubsequentLock \\]

Importantly, this same happens-before guarantee applies to partially completed writes in the problematic implementation. Synchronization can reliably publish an invalid state.

The corrected mutable implementation is not a general rollback mechanism for arbitrary asynchronous failures or external side effects.

## **7. Production Considerations and Trade-offs**

### **synchronized versus ReentrantLock cleanup**

```java
synchronized (lock) {
    performOperation();
}
```

Equivalent explicit-lock cleanup pattern:

```java
lock.lock();

try {
    performOperation();

} finally {
    lock.unlock();
}
```

| Property                        | synchronized | ReentrantLock                    |
| ------------------------------- | ------------ | -------------------------------- |
| Automatic release on block exit | Yes          | No                               |
| Manual finally required         | No           | Normally yes                     |
| Business rollback               | No           | No                               |
| Interruptible acquisition       | No           | Supported by lockInterruptibly() |
| Timed acquisition               | No           | Supported by tryLock()           |

### **JVM bytecode distinction**

Synchronized methods use the `ACC_SYNCHRONIZED` method flag. Synchronized blocks are represented through monitorenter and monitorexit instructions, with appropriate exception-handling paths.

The JVM guarantees the language-level synchronization semantics. It may optimize the physical implementation while preserving observable behavior.

For actual payment transfers, use durable transactions and ledger consistency rather than relying on an in-memory synchronized block.

## **8. Follow-up Interview Question**

**Question:** If a nested synchronized method throws an exception that is caught inside the outer synchronized method, is the monitor fully released?

**Answer:** No. Exiting the inner method releases its corresponding reentrant acquisition. The outer method still owns its acquisition. Another thread cannot acquire the monitor until the final acquisition is released.

## **9. Key Takeaway**

**Automatic lock release provides synchronization cleanup, not transactional rollback or exception-safe business state.**

## **10. Authoritative References**

- [JLS §14.19 — The synchronized Statement](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html?utm_source=chatgpt.com#jls-14.19)
- [JLS §8.4.3.6 — synchronized Methods](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.4.3.6)
- [JVMS §2.11.10 — Synchronization](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html?utm_source=chatgpt.com#jvms-2.11.10)
- [ReentrantLock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html?utm_source=chatgpt.com)

# **Q037. Why must wait(), notify(), and notifyAll() be called while owning the corresponding monitor?**

| Attribute          | Details                                |
| ------------------ | -------------------------------------- |
| Topic              | Monitor ownership and object wait sets |
| Difficulty         | Advanced                               |
| Interview level    | Senior / Staff                         |
| Question type      | JVM Internals / Debugging              |
| Java version       | Java 17/21                             |
| Interview priority | Critical                               |

## **1. Interview Answer — 60 Seconds**

Object.wait(), notify() and notifyAll() are monitor-based coordination operations. Java requires the calling thread to own the monitor associated with the object on which the operation is invoked.

Wait atomically participates in the object's wait-set protocol and releases the thread's synchronization claims on that monitor. Before returning, the thread must reacquire it. Notify selects one eligible waiting thread, while notifyAll removes all waiting threads from that object's wait set.

Notification does not immediately release the monitor or transfer ownership to the awakened thread. The ownership requirement allows condition checks, state changes and waiting to form a consistent synchronization protocol. Calling these methods without owning the corresponding monitor throws IllegalMonitorStateException. For application-level producer-consumer workflows, I generally prefer higher-level concurrency utilities.

## **2. The Gotcha**

The following is incorrect:

```java
synchronized (lockA) {
    lockB.wait();
}
```

Owning `lockA` does not authorize wait operations on `lockB`.

Likewise:

```java
synchronized (this) {
    lock.notifyAll();
}
```

This is invalid unless the current thread also owns `lock` or `lock` happens to be `this`.

### **Monitor operations**

| Operation          | Requires corresponding monitor ownership? | Releases monitor?  |
| ------------------ | ----------------------------------------- | ------------------ |
| wait()             | Yes                                       | Yes, while waiting |
| wait(timeout)      | Yes                                       | Yes, while waiting |
| notify()           | Yes                                       | No                 |
| notifyAll()        | Yes                                       | No                 |
| Thread.sleep()     | No                                        | No                 |
| Thread.yield()     | No                                        | No                 |
| LockSupport.park() | No                                        | No                 |

## **3. Problematic Java Code**

```java
public final class MonitorOwnershipProblem {

    private final Object lock = new Object();

    private boolean ready;

    public synchronized void awaitReady()
            throws InterruptedException {

        while (!ready) {

            // Owns this, not lock.
            lock.wait();
        }
    }

    public synchronized void signalReady() {

        ready = true;

        // Owns this, not lock.
        lock.notifyAll();
    }

    public static void main(String[] args)
            throws InterruptedException {

        MonitorOwnershipProblem state =
                new MonitorOwnershipProblem();

        state.awaitReady();
    }
}
```

## **4. Possible Output or Failure Scenario**

Expected failure:

```
java.lang.IllegalMonitorStateException
```

The exact stack trace depends on the runtime and compilation environment.

The signal method has an additional exception-safety problem: it changes `ready` before throwing during notification.

## **5. Corrected Java Code**

```java
public final class ReadinessGate {

    private final Object lock = new Object();

    private boolean ready;

    public void awaitReady()
            throws InterruptedException {

        synchronized (lock) {

            while (!ready) {
                lock.wait();
            }
        }
    }

    public void signalReady() {

        synchronized (lock) {

            ready = true;

            lock.notifyAll();
        }
    }

    public boolean isReady() {

        synchronized (lock) {
            return ready;
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        ReadinessGate gate = new ReadinessGate();

        Thread worker = new Thread(() -> {

            try {
                gate.awaitReady();

                System.out.println("Worker started");

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        worker.start();

        gate.signalReady();

        worker.join();
    }
}
```

Expected output:

```
Worker started
```

The solution remains correct whether the signal occurs before or after the worker begins waiting because the readiness condition is persistent.

### **Simpler one-shot alternative**

```java
import java.util.concurrent.CountDownLatch;

public final class LatchReadinessGate {

    private final CountDownLatch ready =
            new CountDownLatch(1);

    public void awaitReady()
            throws InterruptedException {

        ready.await();
    }

    public void signalReady() {
        ready.countDown();
    }
}
```

CountDownLatch directly expresses a one-time readiness transition.

## **6. Why the Solution Works — Wait-Set and JMM Proof**

The relevant visibility chain is:

\\[ Write(ready=true) \xrightarrow{hb} Unlock(L) \xrightarrow{sw} Lock(L) \xrightarrow{hb} Read(ready) \\]

The notification enables progress by removing waiting threads from the wait set.

The monitor release and reacquisition establish the relevant happens-before relationship for protected state.

### **Thread-state model**

```mermaid
stateDiagram-v2
    RUNNABLE --> WAITING: wait without timeout
    RUNNABLE --> TIMED_WAITING: wait with timeout
    WAITING --> BLOCKED: Eligible to run, monitor still owned
    TIMED_WAITING --> BLOCKED: Eligible to run, monitor still owned
    BLOCKED --> RUNNABLE: Reacquire monitor
    WAITING --> RUNNABLE: Monitor immediately reacquired
    TIMED_WAITING --> RUNNABLE: Monitor immediately reacquired
```

These are conceptual Java thread-state transitions. A thread need not visibly pass through every intermediate state in a sampled thread dump.

## **7. Production Considerations and Trade-offs**

| Requirement                       | Preferred abstraction         |
| --------------------------------- | ----------------------------- |
| One-time readiness signal         | CountDownLatch                |
| Bounded producer-consumer queue   | BlockingQueue                 |
| Concurrency permits               | Semaphore                     |
| Multiple condition predicates     | ReentrantLock with Conditions |
| Reusable coordination phases      | Phaser or CyclicBarrier       |
| Custom monitor-based coordination | wait()/notifyAll()            |

Additional considerations:

- Object.wait() releases only the monitor on which it is invoked.
- Other held locks remain owned.
- Notification does not guarantee immediate scheduling.
- Monitor reacquisition is not generally fair.
- InterruptedException clears the interrupt status when thrown; propagate it or restore the status when appropriate.

## **8. Follow-up Interview Question**

**Question:** Why does notifyAll() not immediately allow all waiting threads to execute their synchronized blocks?

**Answer:** Because the notifying thread still owns the monitor. Awakened threads must compete to reacquire it after release, and only one thread can own the monitor at a time.

## **9. Key Takeaway**

**The condition predicate, wait operation and notification must participate in the same monitor ownership protocol.**

## **10. Authoritative References**

- [JLS §17.2 — Wait Sets and Notification](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.2)
- [Object API — wait(), notify(), notifyAll()](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html?utm_source=chatgpt.com)
- [Thread.State API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html?utm_source=chatgpt.com)
- [CountDownLatch API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CountDownLatch.html?utm_source=chatgpt.com)

# **Q038. Why must Object.wait() be guarded by a while loop instead of an if statement?**

| Attribute          | Details                                 |
| ------------------ | --------------------------------------- |
| Topic              | Guarded suspension and spurious wakeups |
| Difficulty         | Expert                                  |
| Interview level    | Staff / Principal                       |
| Question type      | Gotcha / Predict Output                 |
| Java version       | Java 17/21                              |
| Interview priority | Critical                                |

## **1. Interview Answer — 60 Seconds**

Object.wait() must normally be guarded by a while loop because returning from wait does not guarantee that the application's condition predicate is true.

A thread can wake because of notification, timeout or a permitted spurious wakeup. Even when a notification corresponds to a genuine state change, another thread may acquire the monitor first and consume the resource before the original waiter reacquires it.

Using an if statement checks the condition only before waiting. A while loop rechecks the predicate after every normal return while holding the monitor, ensuring that the operation proceeds only when its actual precondition is satisfied.

This is the guarded-suspension pattern. I apply the same principle to Condition.await() and prefer BlockingQueue or other higher-level abstractions when they already implement the required coordination protocol.

## **2. The Gotcha**

Incorrect:

```java
synchronized (lock) {

    if (!condition) {
        lock.wait();
    }

    performOperation();
}
```

Correct:

```java
synchronized (lock) {

    while (!condition) {
        lock.wait();
    }

    performOperation();
}
```

The condition must be checked while holding the monitor that protects its state.

### **Why can wait return?**

| Cause           | Condition necessarily true?                                         |
| --------------- | ------------------------------------------------------------------- |
| notify()        | No                                                                  |
| notifyAll()     | No                                                                  |
| Timeout         | No                                                                  |
| Spurious wakeup | No                                                                  |
| Interruption    | Normally throws InterruptedException rather than returning normally |

A wakeup is an opportunity to re-evaluate the condition, not proof that it is satisfied.

## **3. Problematic Java Code**

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Objects;

public final class IfWaitQueueProblem<T> {

    private final Deque<T> queue =
            new ArrayDeque<>();

    public synchronized void put(T value) {

        queue.addLast(
                Objects.requireNonNull(value)
        );

        notifyAll();
    }

    public synchronized T take()
            throws InterruptedException {

        // Incorrect: condition checked only once.
        if (queue.isEmpty()) {
            wait();
        }

        return queue.removeFirst();
    }
}
```

Assume two consumers are waiting for one item.

## **4. Possible Output or Failure Scenario**

Possible output:

```
Consumer 1 received Item A
Consumer 2 failed: NoSuchElementException
```

This failure requires no spurious wakeup. Ordinary contention after notifyAll() is sufficient.

## **5. Corrected Java Code**

### **Solution A — Bounded monitor-based queue**

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Objects;

public final class MonitorBoundedQueue<T> {

    private final Object lock = new Object();

    private final Deque<T> queue =
            new ArrayDeque<>();

    private final int capacity;

    public MonitorBoundedQueue(int capacity) {

        if (capacity <= 0) {
            throw new IllegalArgumentException();
        }

        this.capacity = capacity;
    }

    public void put(T value)
            throws InterruptedException {

        Objects.requireNonNull(value);

        synchronized (lock) {

            while (queue.size() == capacity) {
                lock.wait();
            }

            queue.addLast(value);

            lock.notifyAll();
        }
    }

    public T take()
            throws InterruptedException {

        synchronized (lock) {

            while (queue.isEmpty()) {
                lock.wait();
            }

            T value = queue.removeFirst();

            lock.notifyAll();

            return value;
        }
    }

    public int size() {

        synchronized (lock) {
            return queue.size();
        }
    }
}
```

This example supports interruptible waiting and bounded capacity. A complete managed queue may additionally require closure semantics, timed operations and lifecycle coordination.

### **Solution B — Production-preferred BlockingQueue**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public final class EventBuffer {

    private final BlockingQueue<String> queue =
            new ArrayBlockingQueue<>(256);

    public void publish(String event)
            throws InterruptedException {

        queue.put(event);
    }

    public String consume()
            throws InterruptedException {

        return queue.take();
    }
}
```

The library already implements the required coordination protocol.

## **6. Why the Solution Works — Guarded Suspension Proof**

The consumer precondition is:

\\[ size>0 \\]

The producer precondition is:

\\[ size\<capacity \\]

The queue invariant is:

\\[ 0\leq size\leq capacity \\]

The predicate is re-evaluated after reacquisition.

Because removal occurs under the same monitor as the successful predicate check, another consumer cannot remove the item between validation and mutation.

The while loop handles:

- Spurious wakeups.
- Competing consumers.
- Notifications for unrelated predicates.
- State changes before monitor reacquisition.

## **7. Production Considerations and Trade-offs**

### **Timed waiting gotcha**

This is incorrect for enforcing a total timeout:

```java
while (!ready) {
    lock.wait(1_000);
}
```

Every wakeup restarts a full one-second wait, potentially extending the total duration indefinitely.

A deadline-based approach is better:

```java
import java.util.concurrent.TimeUnit;

public final class TimedReadinessGate {

    private final Object lock = new Object();

    private boolean ready;

    public boolean await(long timeout, TimeUnit unit)
            throws InterruptedException {

        if (timeout < 0) {
            throw new IllegalArgumentException();
        }

        long budget = unit.toNanos(timeout);
        long started = System.nanoTime();

        synchronized (lock) {

            while (!ready) {

                long elapsed =
                        System.nanoTime() - started;

                long remaining = budget - elapsed;

                if (remaining <= 0) {
                    return false;
                }

                TimeUnit.NANOSECONDS.timedWait(
                        lock,
                        remaining
                );
            }

            return true;
        }
    }

    public void signal() {

        synchronized (lock) {

            ready = true;

            lock.notifyAll();
        }
    }
}
```

This recomputes the remaining wait budget after each wakeup using a monotonic elapsed-time source.

However, intrinsic monitor acquisition itself is not timed or interruptible. Consequently, this is not a strict upper bound on method response time. Monitor reacquisition and thread scheduling can also delay completion.

Use timed ReentrantLock acquisition or an appropriate higher-level API when acquisition deadlines matter.

## **8. Follow-up Interview Question**

**Question:** If the JVM never produces spurious wakeups on a particular platform, can we safely replace while with if?

**Answer:** No. Another thread can consume the resource or invalidate the condition before the awakened thread reacquires the monitor. The while loop is required by the coordination protocol independently of spurious wakeups.

## **9. Key Takeaway**

**A notification indicates that state may have changed; only a successful predicate check authorizes progress.**

## **10. Authoritative References**

- [JLS §17.2.1 — Wait](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.2.1)
- [Object API — wait()](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html?utm_source=chatgpt.com)
- [Condition API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html?utm_source=chatgpt.com)
- [BlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 14 — Building Custom Synchronizers.

# **Q039. How do missed notifications and incorrect notify() usage cause indefinite waiting?**

| Attribute          | Details                                               |
| ------------------ | ----------------------------------------------------- |
| Topic              | Lost notifications, condition predicates and liveness |
| Difficulty         | Expert                                                |
| Interview level    | Staff / Principal                                     |
| Question type      | Debugging / Architecture                              |
| Java version       | Java 17/21                                            |
| Interview priority | Critical                                              |

## **1. Interview Answer — 60 Seconds**

A missed notification occurs when a thread relies on notification as a persistent event rather than checking a shared condition. Object.notify does not store a permit for future waiters. If no thread is waiting when notification occurs, a later unconditional wait may block indefinitely.

Another failure occurs when multiple condition predicates share one object's wait set. Notify selects an arbitrary waiting thread, which may not be eligible to proceed. The eligible waiter can remain blocked even though its condition is satisfied.

I protect the predicate check, state transition and waiting protocol with the same monitor, and always recheck conditions in a loop. For multiple predicates, I use notifyAll or separate Condition objects. Higher-level utilities such as CountDownLatch, Semaphore and BlockingQueue often express the required semantics more safely.

## **2. The Gotcha**

There are two distinct failure modes.

### **Failure A — Notification before waiting**

```mermaid
sequenceDiagram
    participant P as Notifying Thread
    participant M as Monitor Wait Set
    participant W as Waiting Thread
    P->>M: notify()
    Note over M: No waiter, no notification retained
    W->>M: wait()
    Note over W,M: Earlier notification cannot wake this thread
```

### **Failure B — Wrong waiter selected**

Suppose one wait set contains:

- Producers waiting for available capacity.
- Consumers waiting for available items.

A notification can select a producer when only a consumer can proceed, or vice versa.

The specification does not guarantee selection based on application predicates.

## **3. Problematic Java Code**

### **Problem A — Unconditional wait**

```java
public final class MissedSignalProblem {

    private final Object lock = new Object();

    public void signal() {

        synchronized (lock) {
            lock.notify();
        }
    }

    public void awaitSignal()
            throws InterruptedException {

        synchronized (lock) {

            // Incorrect: no persistent predicate.
            lock.wait();
        }
    }
}
```

If `signal()` executes before `awaitSignal()`, the notification is not retained.

### **Problem B — One wait set with incorrect notify()**

```java
public final class SingleSlotProblem<T> {

    private T item;

    public synchronized void put(T value)
            throws InterruptedException {

        if (value == null) {
            throw new NullPointerException();
        }

        while (item != null) {
            wait();
        }

        item = value;

        // May select another producer.
        notify();
    }

    public synchronized T take()
            throws InterruptedException {

        while (item == null) {
            wait();
        }

        T result = item;

        item = null;

        // May select another consumer.
        notify();

        return result;
    }
}
```

The while loops preserve the slot's safety invariant, but notify() can still introduce a liveness defect.

## **4. Possible Output or Failure Scenario**

Consider two consumers, C1 and C2, and two producers, P1 and P2.

| Step | Action                                  | Slot state |
| ---- | --------------------------------------- | ---------- |
| 1    | C1 waits                                | Empty      |
| 2    | C2 waits                                | Empty      |
| 3    | P1 inserts item and notifies C1         | Full       |
| 4    | P2 acquires monitor before C1 and waits | Full       |
| 5    | C1 reacquires monitor and consumes item | Empty      |
| 6    | C1 notifies C2 instead of P2            | Empty      |
| 7    | C2 wakes, finds no item and waits again | Empty      |

Final situation:

```
Slot: EMPTY
Producer P2: WAITING
Consumer C2: WAITING
No further progress without another event
```

This is a permitted interleaving, not a guaranteed scheduling outcome. A later interruption, spurious wakeup or new operation might restore progress, but correctness must not depend on those events.

## **5. Corrected Java Code**

### **Solution A — Persistent condition and notifyAll()**

```java
public final class PersistentSignal {

    private final Object lock = new Object();

    private boolean signaled;

    public void signal() {

        synchronized (lock) {

            signaled = true;

            lock.notifyAll();
        }
    }

    public void awaitSignal()
            throws InterruptedException {

        synchronized (lock) {

            while (!signaled) {
                lock.wait();
            }
        }
    }
}
```

This is a one-shot signal. If the signal occurs before waiting, the waiter observes the persistent predicate and proceeds.

### **Solution B — Separate condition queues**

```java
import java.util.Objects;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public final class ConditionSingleSlot<T> {

    private final ReentrantLock lock =
            new ReentrantLock();

    private final Condition notEmpty =
            lock.newCondition();

    private final Condition notFull =
            lock.newCondition();

    private T item;

    public void put(T value)
            throws InterruptedException {

        Objects.requireNonNull(value);

        lock.lockInterruptibly();

        try {

            while (item != null) {
                notFull.await();
            }

            item = value;

            notEmpty.signal();

        } finally {
            lock.unlock();
        }
    }

    public T take()
            throws InterruptedException {

        lock.lockInterruptibly();

        try {

            while (item == null) {
                notEmpty.await();
            }

            T result = item;

            item = null;

            notFull.signal();

            return result;

        } finally {
            lock.unlock();
        }
    }
}
```

Producers wait on `notFull`; consumers wait on `notEmpty`.

For this single-slot protocol, a successful insertion enables one consumer, and a successful removal enables one producer. Targeted signaling is appropriate.

### **Solution C — Use the standard abstraction**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

BlockingQueue<String> slot =
        new ArrayBlockingQueue<>(1);
```

This is the simplest production choice for a bounded single-slot queue.

## **6. Why the Solution Works — Safety and Liveness Reasoning**

The state invariant is:

\\[ size\in\\{0,1\\} \\]

The producer guard is:

\\[ size=0 \\]

The consumer guard is:

\\[ size=1 \\]

Separate Condition objects prevent a producer signal from selecting an unrelated producer when a consumer is needed.

The associated lock provides monitor-equivalent memory synchronization effects for successful lock and unlock operations.

The design removes the specific wrong-waiter liveness failure. It does not guarantee starvation freedom or bounded scheduling latency.

## **7. Production Considerations and Trade-offs**

### **Notification mechanism selection**

| Mechanism                      | Retains state for future waiters? | Typical semantics               |
| ------------------------------ | --------------------------------- | ------------------------------- |
| Object.notify() alone          | No                                | Wake one arbitrary waiter       |
| Object.notifyAll() alone       | No                                | Wake all current waiters        |
| Boolean predicate with monitor | Yes, according to state           | Readiness condition             |
| CountDownLatch                 | Yes                               | One-time countdown              |
| Semaphore                      | Yes, as permits                   | Resource availability           |
| BlockingQueue                  | Yes, as queued items              | Data transfer                   |
| Condition.signal() alone       | No                                | Targeted condition notification |

### **notifyAll() and the thundering-herd effect**

If \\(N\\) threads are waiting and only one can proceed, notifyAll() can cause up to \\(N\\) waiters to become eligible for monitor reacquisition.

This can increase:

- Scheduling activity.
- Lock contention.
- Cache-coherence traffic.
- Tail latency.

However, using notify() solely to avoid this overhead is incorrect unless the coordination protocol justifies single-waiter selection.

Prefer separate Conditions when distinct predicates need targeted signaling.

### **Operational guidance**

For a production work queue, define:

- Bounded capacity.
- Producer admission behavior.
- Consumer shutdown semantics.
- Interrupt handling.
- Timed enqueue/dequeue policies.
- Queue-depth and oldest-item-age metrics.

## **8. Follow-up Interview Question**

**Question:** When is notify() a reasonable choice instead of notifyAll()?

**Answer:** When the synchronization protocol proves that eligible waiters are interchangeable, one state transition enables at most one waiter, and waking an arbitrary waiter cannot strand necessary progress. With heterogeneous predicates, notifyAll or separate Condition queues are generally safer.

## **9. Key Takeaway**

**Persist the condition, not the notification, and ensure signaling can reach a waiter capable of making progress.**

## **10. Authoritative References**

- [JLS §17.2.2 — Notification](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.2.2)
- [JLS §17.2.4 — Interactions of Waits, Notification and Interruption](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.2.4)
- [Condition API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html?utm_source=chatgpt.com)
- [ArrayBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 14.

# **Q040. When does coarse-grained synchronization become a scalability bottleneck?**

| Attribute          | Details                                          |
| ------------------ | ------------------------------------------------ |
| Topic              | Lock contention, granularity and JVM scalability |
| Difficulty         | Expert                                           |
| Interview level    | Principal / Solution Architect                   |
| Question type      | Performance Engineering / Architecture           |
| Java version       | Java 17/21                                       |
| Interview priority | Critical                                         |

## **1. Interview Answer — 60 Seconds**

Coarse-grained synchronization becomes a scalability bottleneck when many concurrent operations contend for one monitor, especially when the protected region contains expensive computation, blocking I/O or unrelated state transitions.

Although the design may be correct, the shared monitor serializes otherwise independent work. As arrival rates approach the lock's service capacity, waiting time and tail latency can increase substantially. Additional threads then increase contention rather than useful throughput.

I begin with measurements from Java Flight Recorder, thread dumps and representative load tests. Depending on the invariant, I reduce lock-hold duration, partition state, use per-key coordination, publish immutable snapshots or select an appropriate concurrent collection. I do not assume fine-grained locking or lock-free algorithms are universally faster, because they introduce coordination overhead and correctness complexity.

## **2. The Gotcha**

A service can be completely thread-safe and still perform poorly under concurrent load.

```java
public synchronized Response process(Request request) {

    validate(request);

    Response response = remoteClient.call(request);

    updateState(response);

    return response;
}
```

The monitor is held during the remote call.

All other invocations on the same object must wait, even when their requests are independent.

The problem is not simply the cost of entering synchronized. It is the amount of otherwise concurrent work serialized by the monitor.

## **3. Problematic Java Code**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public final class GlobalRegistryProblem {

    private final Map<String, String> entries =
            new HashMap<>();

    private final RemoteLoader loader;

    public GlobalRegistryProblem(RemoteLoader loader) {
        this.loader = Objects.requireNonNull(loader);
    }

    public synchronized String get(String key) {

        Objects.requireNonNull(key);

        String existing = entries.get(key);

        if (existing != null) {
            return existing;
        }

        // Potentially slow remote operation
        // while holding the global monitor.
        String loaded = Objects.requireNonNull(
                loader.load(key)
        );

        entries.put(key, loaded);

        return loaded;
    }

    @FunctionalInterface
    public interface RemoteLoader {
        String load(String key);
    }
}
```

Even cache hits for unrelated keys are blocked while one cache miss performs remote loading.

## **4. Possible Output or Failure Scenario**

Assume:

- Request A loads key A in 200 milliseconds.
- Request B loads key B in 200 milliseconds.
- Request C accesses an already cached key.
- All operations arrive at approximately the same time.
- The monitor is acquired in A, B, C order.

Illustrative timeline:

| Request | Service work       | Illustrative completion time |
| ------- | ------------------ | ---------------------------- |
| A       | 200 ms             | 200 ms                       |
| B       | 200 ms             | 400 ms                       |
| C       | Approximately 1 ms | 401 ms                       |

These are modeled values, not measured benchmark results.

### **Failure characteristics**

- Head-of-line blocking.
- Lock convoying.
- Increased p95/p99 latency.
- Request-thread accumulation.
- Upstream timeouts.
- Retry amplification.
- Reduced effective throughput.

## **5. Corrected Java Code**

### **Solution A — Concurrent reads and per-key single-flight loading**

```java
import java.util.Objects;
import java.util.concurrent.*;

public final class ConcurrentRegistry {

    private final ConcurrentHashMap<String, String> cache =
            new ConcurrentHashMap<>();

    private final ConcurrentHashMap<String, CompletableFuture<String>>
            inFlight = new ConcurrentHashMap<>();

    private final RemoteLoader loader;

    private final Semaphore loadPermits;

    public ConcurrentRegistry(
            RemoteLoader loader,
            int maxConcurrentLoads) {

        this.loader = Objects.requireNonNull(loader);

        if (maxConcurrentLoads <= 0) {
            throw new IllegalArgumentException();
        }

        this.loadPermits =
                new Semaphore(maxConcurrentLoads);
    }

    public String get(
            String key,
            long timeout,
            TimeUnit unit)
            throws InterruptedException,
                   ExecutionException,
                   TimeoutException {

        Objects.requireNonNull(key);
        Objects.requireNonNull(unit);

        if (timeout <= 0) {
            throw new IllegalArgumentException();
        }

        String cached = cache.get(key);

        if (cached != null) {
            return cached;
        }

        CompletableFuture<String> candidate =
                new CompletableFuture<>();

        CompletableFuture<String> existing =
                inFlight.putIfAbsent(key, candidate);

        if (existing != null) {
            return existing.get(timeout, unit);
        }

        boolean acquired = false;

        try {

            // Recheck after claiming ownership.
            cached = cache.get(key);

            if (cached != null) {

                candidate.complete(cached);

                return cached;
            }

            // Bound active remote loads.
            acquired = loadPermits.tryAcquire(
                    timeout,
                    unit
            );

            if (!acquired) {
                throw new TimeoutException(
                        "Remote load capacity exhausted"
                );
            }

            String loaded = Objects.requireNonNull(
                    loader.load(key)
            );

            cache.put(key, loaded);

            candidate.complete(loaded);

            return loaded;

        } catch (InterruptedException |
                 TimeoutException e) {

            candidate.completeExceptionally(e);

            throw e;

        } catch (RuntimeException | Error e) {

            candidate.completeExceptionally(e);

            throw e;

        } finally {

            if (acquired) {
                loadPermits.release();
            }

            inFlight.remove(key, candidate);
        }
    }

    @FunctionalInterface
    public interface RemoteLoader {

        String load(String key)
                throws InterruptedException;
    }
}
```

This production-oriented example provides:

- Concurrent cache hits.
- Deduplication of overlapping loads for the same key.
- Concurrent loading of different keys.
- Bounded active remote loading.
- Exception propagation to waiting callers.
- Conditional removal of the owned in-flight entry.

**Remaining limitations:** The cache and number of waiting distinct keys are not bounded. The timeout applies to permit acquisition or waiting for an existing load, not to the entire method. The remote loader must enforce its own I/O deadline. Recursive loading dependencies must be prohibited or explicitly managed.

For production caching, a mature library such as Caffeine is usually preferable to maintaining custom eviction, refresh and loading infrastructure.

### **Solution B — Partition independent mutable state**

```java
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public final class PartitionedCounters {

    private final ConcurrentHashMap<String, Counter>
            counters = new ConcurrentHashMap<>();

    public long increment(String tenantId) {

        Objects.requireNonNull(tenantId);

        Counter counter = counters.computeIfAbsent(
                tenantId,
                ignored -> new Counter()
        );

        return counter.increment();
    }

    private static final class Counter {

        private long value;

        synchronized long increment() {
            return ++value;
        }
    }
}
```

Independent tenants no longer share one global counter monitor.

This assumes entries are not removed or replaced while callers retain references. A production tenant registry also needs a cardinality and lifecycle policy.

## **6. Why the Solution Works — Concurrency and Mathematical Analysis**

### **A. Global locking versus partitioned locking**

```mermaid
flowchart LR
    requestA["Tenant A request"] --> global["One shared monitor"]
    requestB["Tenant B request"] --> global
    global --> serial["Updates execute serially"]
    requestA --> lockA["Tenant A monitor"] --> updateA["Update tenant A"]
    requestB --> lockB["Tenant B monitor"] --> updateB["Update tenant B"]
```

Independent state transitions can execute concurrently because their invariants do not require a common global lock.

### **B. Lock throughput upper bound**

For one exclusive monitor with average lock-hold duration \\(S\\):

\\[ X\_{max}\lesssim\frac{1}{S} \\]

If the lock is held for 200 milliseconds:

\\[ X\_{max}\lesssim\frac{1}{0.2}=5 \\]

Approximately five such critical sections per second is the idealized upper bound for that workload, ignoring other overhead.

### **Exclusive-lock throughput calculator**

Average lock-hold duration

**200 ms**

Idealized capacity

# **5.00**

Critical sections/sec

Capacity for 10 independent locks

# **50.00**

Critical sections/sec

Assumes continuously available work, evenly distributed independent locks and no other CPU, I/O or downstream bottlenecks. This is a theoretical capacity model, not a benchmark.

### **C. Amdahl's Law**

If a fraction \\(s\\) of work is inherently serialized, idealized speedup with \\(N\\) processing units is:

\\[ Speedup(N)=\frac{1}{s+\frac{1-s}{N}} \\]

For a serialized fraction of 20%:

| Processing units | Theoretical speedup |
| ---------------- | ------------------- |
| 1                | 1.00×               |
| 2                | 1.67×               |
| 4                | 2.50×               |
| 8                | 3.33×               |
| 16               | 4.00×               |
| 32               | 4.44×               |
| Infinite         | 5.00×               |

Theoretical speedupMaximum speedup

0×2×4×6×121416164

Even unlimited processing capacity cannot eliminate the serialized fraction.

Actual applications can perform worse because of coordination overhead, memory bandwidth and contention.

### **D. Queueing theory and lock saturation**

Under a simplified M/M/1 model:

\\[ \rho=\lambda S \\]

Where:

- \\(\lambda\\) is the average arrival rate.
- \\(S\\) is the mean service duration.
- \\(\rho\\) is utilization.

For \\(\rho<1\\), the mean time in the modeled system is:

\\[ W=\frac{S}{1-\rho} \\]

Assume an average critical-section duration of 10 milliseconds.

0 ms300 ms600 ms900 ms1.2K ms10%25%50%75%90%95%99%

As utilization approaches 100%, modeled waiting time increases sharply.

This is an explanatory queueing approximation, not a claim that Java intrinsic monitors follow an M/M/1 queue or FIFO scheduling discipline.

## **7. Production Considerations and Trade-offs**

### **A. JLS guarantees versus HotSpot monitor implementation**

The Java specification requires monitor semantics, but it does not mandate a particular locking representation.

This is a simplified implementation model. It does not prescribe an exact HotSpot state machine.

### **B. HotSpot locking mechanisms**

| Mechanism         | Purpose                                             | Specification guarantee? |
| ----------------- | --------------------------------------------------- | ------------------------ |
| Fast-path locking | Reduce uncontended acquisition overhead             | No                       |
| Monitor inflation | Support runtime monitor representation when needed  | No                       |
| Adaptive spinning | Avoid parking for some short waits                  | No                       |
| Thread parking    | Reduce CPU consumption during contention            | No                       |
| Lock elimination  | Remove unnecessary synchronization when proven safe | No                       |
| Lock coarsening   | Combine acquisitions when optimization permits      | No                       |
| Biased locking    | Historical uncontended-lock optimization            | No                       |

### **C. Java 17 versus Java 21 locking distinctions**

| Feature                                | Java 17 HotSpot                                                       | Java 21 HotSpot                                                      |
| -------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Intrinsic monitor semantics            | Supported                                                             | Supported                                                            |
| Biased locking                         | Disabled by default since JDK 15; legacy implementation still present | Historical implementation removed                                    |
| Legacy stack-locking mechanism         | Used in typical configurations                                        | Available and used by default in standard configurations             |
| New lightweight locking implementation | Not the newer JDK 21 mode                                             | Introduced as an alternative locking mode                            |
| Virtual threads                        | Not a standard feature                                                | Finalized by JEP 444                                                 |
| Monitor-related virtual-thread pinning | Not applicable to standard virtual threads                            | Relevant when virtual threads block while holding intrinsic monitors |

Exact implementation behavior depends on JVM vendor, build, architecture and runtime configuration.

Do not describe the historical biased-locking → lightweight-locking → heavyweight-locking progression as a universal mandatory sequence for every modern JVM.

JEP 491, delivered in JDK 24, substantially changes virtual-thread synchronization behavior by removing monitor-related pinning in the relevant cases. That improvement must not be assumed to exist in Java 21.

### **D. Java 21 virtual-thread gotcha**

```java
public synchronized void callRemoteService() {

    remoteClient.call();
}
```

On Java 21, a virtual thread that performs a blocking operation while holding an intrinsic monitor can pin its carrier thread.

Pinning is primarily a scalability concern rather than an intrinsic correctness violation.

Where measurements identify problematic long-duration pinning, consider moving blocking work outside the synchronized region or using an appropriate ReentrantLock-based design.

Replacing synchronized everywhere is unnecessary.

### **E. Production diagnostics**

Representative commands for a supported HotSpot JDK:

```
jcmd <pid> Thread.print -l
```

```
jcmd <pid> JFR.start \
  name=lock-profile \
  settings=profile \
  duration=60s \
  filename=/tmp/lock-profile.jfr
```

```
jfr print \
  --events jdk.JavaMonitorEnter,jdk.JavaMonitorWait,jdk.ThreadPark \
  /tmp/lock-profile.jfr
```

For Java 21 virtual-thread diagnostics:

```
jfr print \
  --events jdk.VirtualThreadPinned \
  /tmp/lock-profile.jfr
```

Event availability, thresholds and recording configuration should be checked for the actual JDK.

Traditional thread dumps are not a complete virtual-thread inventory. Java 21 also provides virtual-thread-aware thread-dump facilities through `jcmd Thread.dump_to_file`.

### **F. Thread dump interpretation**

Illustrative output:

```
"request-worker-12"
   java.lang.Thread.State: BLOCKED
   at com.example.Registry.get(Registry.java:42)
   - waiting to lock <0x0000000123456789>

"request-worker-03"
   java.lang.Thread.State: RUNNABLE
   at com.example.RemoteClient.load(RemoteClient.java:81)
   - locked <0x0000000123456789>
```

The shared monitor identifier indicates a relationship between the contending thread and the owning thread.

A RUNNABLE owner may be executing Java code or waiting in native I/O. RUNNABLE does not necessarily mean actively consuming CPU.

### **G. Optimization decision matrix**

| Observed bottleneck                   | Preferred intervention                              |
| ------------------------------------- | --------------------------------------------------- |
| Remote I/O inside monitor             | Move I/O outside protected region                   |
| Unrelated keys share global lock      | Partition state or use per-key coordination         |
| Read-heavy immutable configuration    | Volatile immutable snapshots                        |
| Independent shared counter            | AtomicLong                                          |
| High-contention metrics               | LongAdder                                           |
| Multiple condition predicates         | Separate Condition queues                           |
| Long-duration Java 21 carrier pinning | Refactor critical section or consider ReentrantLock |
| Distributed invariant                 | Authoritative database transaction                  |
| Unmeasured contention                 | Instrument before redesigning                       |

## **8. Follow-up Interview Question**

**Question:** Does lock striping always improve scalability?

**Answer:** No. Hot keys can concentrate contention on one stripe, and operations spanning multiple stripes require consistent lock ordering or another coordination strategy. Additional locks also increase implementation complexity. Striping is useful when independent state can genuinely be partitioned and the workload distributes reasonably across partitions.

## **9. Key Takeaway**

**Optimize the amount of serialized work and the scope of shared invariants before optimizing the lock implementation itself.**

## **10. Authoritative References**

- [JLS §17.1 — Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)
- [JEP 374 — Disable and Deprecate Biased Locking](https://openjdk.org/jeps/374?utm_source=chatgpt.com)
- [OpenJDK JDK-8291555 — Lightweight Locking](https://bugs.openjdk.org/browse/JDK-8291555?utm_source=chatgpt.com)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444?utm_source=chatgpt.com)
- [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491?utm_source=chatgpt.com)
- [Java 21 jcmd Documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html?utm_source=chatgpt.com)
- [OpenJDK JMH](https://openjdk.org/projects/code-tools/jmh/?utm_source=chatgpt.com)

# **Batch 4 — synchronized and Intrinsic Locks Revision Material**

## **1. Top 10 interview gotchas**

| ID   | Incorrect assumption                         | Correct engineering principle                    |
| ---- | -------------------------------------------- | ------------------------------------------------ |
| Q031 | All synchronized methods share one lock      | Monitor identity determines mutual exclusion     |
| Q032 | Smaller synchronized blocks are always safe  | Preserve complete invariant boundaries           |
| Q033 | Nested synchronization causes self-deadlock  | Intrinsic monitors are reentrant for their owner |
| Q034 | Replacing a lock resets synchronization      | Replacement creates a different monitor          |
| Q035 | Strings and boxed integers are private locks | Canonical and cached identities can be shared    |
| Q036 | Exceptions roll back synchronized operations | Monitor release is not business rollback         |
| Q037 | Any synchronized block permits wait()        | The corresponding monitor must be owned          |
| Q038 | Notification proves the condition is true    | Recheck the predicate in a while loop            |
| Q039 | notify() reliably wakes the correct waiter   | Selection is not based on business predicates    |
| Q040 | More threads overcome global lock contention | Serialized work limits scalability               |

## **2. Intrinsic monitor lifecycle**

```mermaid
stateDiagram-v2
    [*] --> OutsideMonitor
    OutsideMonitor --> Acquiring: Enter synchronized region
    Acquiring --> Owning: Monitor acquired
    Owning --> Owning: Reenter or exit inner synchronized region
    Owning --> OutsideMonitor: Final exit releases monitor
    Owning --> Waiting: wait releases monitor
    Waiting --> Acquiring: Ready to reacquire monitor
```

This represents ownership from the perspective of a particular thread. While that thread waits, another thread may acquire and release the monitor.

## **3. synchronized versus explicit locking**

| Capability                                     | synchronized            | ReentrantLock                           |
| ---------------------------------------------- | ----------------------- | --------------------------------------- |
| Mutual exclusion                               | Yes                     | Yes                                     |
| Reentrancy                                     | Yes                     | Yes                                     |
| Happens-before on release/acquisition          | Yes                     | Yes                                     |
| Automatic cleanup on region exit               | Yes                     | No                                      |
| Interruptible acquisition                      | No                      | Yes                                     |
| Timed acquisition                              | No                      | Yes                                     |
| Non-blocking acquisition attempt               | No                      | Yes                                     |
| Configurable fairness                          | No                      | Yes                                     |
| Multiple condition queues                      | No, one object wait set | Yes                                     |
| Ownership diagnostics                          | JVM diagnostics         | Additional API methods                  |
| Java 21 monitor-related virtual-thread pinning | Possible                | Avoids that intrinsic-monitor mechanism |
| Implementation complexity                      | Lower                   | Higher                                  |

Prefer synchronized for simple, short critical sections. Introduce explicit locks when their additional capabilities solve a concrete requirement.

## **4. wait() versus sleep() versus join() versus park()**

| Characteristic                                           | wait()                           | sleep()                     | join()                                  | park()                                        |
| -------------------------------------------------------- | -------------------------------- | --------------------------- | --------------------------------------- | --------------------------------------------- |
| Primary purpose                                          | Condition coordination           | Timed suspension            | Thread completion                       | Low-level suspension                          |
| Requires monitor ownership                               | Yes                              | No                          | No caller-owned monitor required        | No                                            |
| Releases caller-held monitors                            | Target monitor only              | No                          | Not generally                           | No                                            |
| Can return without application condition being satisfied | Yes                              | Not a condition mechanism   | Timed join can return before completion | Yes                                           |
| Interrupt behavior                                       | Throws InterruptedException      | Throws InterruptedException | Throws InterruptedException             | Returns with interrupt status retained        |
| Retains notification permit                              | No                               | Not applicable              | Completion is persistent                | One permit per thread                         |
| Independent memory-publication guarantee                 | Through synchronization protocol | No                          | Successful completion detection         | Requires appropriate synchronization protocol |

## **5. Monitor-based producer-consumer state machine**

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Partial: Put first item
    Partial --> Partial: Put or take with space and items remaining
    Partial --> Empty: Take last item
    Partial --> Full: Put final item
    Full --> Partial: Take one item
```

This model assumes capacity greater than one. A single-slot queue transitions directly between Empty and Full.

The complete safety invariant is:

\\[ 0\leq queueSize\leq capacity \\]

Liveness additionally requires appropriate signaling, scheduling and lifecycle management.

## **6. Principal Engineer synchronization decision tree**

```mermaid
flowchart TD
    shared{"Can mutable sharing be eliminated?"}
    shared -->|Yes| immutable["Use immutable state or thread confinement"]
    shared -->|No| predicate{"Need a waiting or handoff protocol?"}
    predicate -->|Yes| coordination["Consider a queue, latch, or separate Conditions"]
    predicate -->|No| atomic{"Is the invariant one independent value?"}
    atomic -->|Yes| value["Consider an atomic class"]
    atomic -->|No| timed{"Need timed or interruptible acquisition?"}
    timed -->|Yes| explicit["Consider ReentrantLock"]
    timed -->|No| monitor["Use a stable private monitor"]
```

## **7. Production incident troubleshooting playbook**

### **Scenario**

A Spring Boot service experiences:

```
CPU utilization: Moderate
Request latency: Increasing
Throughput: Flat
Request threads: Increasing
Database utilization: Moderate
```

One possible cause is monitor contention around a slow shared operation.

### **Diagnostic interpretation matrix**

| Observation                                  | Possible explanation                       |
| -------------------------------------------- | ------------------------------------------ |
| Many BLOCKED threads on one monitor          | Intrinsic lock contention                  |
| Many WAITING threads in BlockingQueue.take() | Idle workers or unavailable work           |
| Many WAITING threads in Future.get()         | Task dependency or downstream delay        |
| Many TIMED_WAITING threads                   | Timed coordination, retry or sleep         |
| Repeated monitor-owner stack                 | Long critical section or stalled owner     |
| High CPU with atomic retries                 | CAS contention or spinning                 |
| VirtualThreadPinned events                   | Carrier pinning on applicable JDK versions |
| Growing queue depth with flat throughput     | Service capacity saturation                |

These observations are diagnostic indicators, not independent proof of a root cause.

## **8. Concurrency code-review checklist**

### **Intrinsic synchronization review**

## **0/14**

Every shared mutable field has an explicit synchronization policy.

Monitor references are stable and preferably private final.

Static and instance state use appropriate ownership boundaries.

All state-dependent validation and mutation share the required atomic boundary.

No mutable protected state escapes through getters or callbacks.

Critical sections preserve invariants when ordinary exceptions occur.

Every wait operation uses the corresponding owned monitor.

Every condition wait rechecks its predicate in a while loop.

Notifications cannot strand eligible waiters.

Blocking I/O and uncontrolled callbacks are avoided inside critical sections.

Nested lock acquisition follows a consistent ordering policy.

Timeouts, interruption and shutdown behavior are explicitly defined.

JVM-local locks are not used as distributed consistency mechanisms.

Performance decisions are supported by representative measurements.

Reset checklist

# **Batch 4 — Principal Engineer Interview Readiness**

You should now be able to defend the following distinctions during a technical interview.

| Concept A                 | Concept B                    | Essential distinction                                         |
| ------------------------- | ---------------------------- | ------------------------------------------------------------- |
| Monitor identity          | Object equality              | Synchronization uses identity                                 |
| Reentrancy                | Deadlock freedom             | Reentrancy prevents only certain self-blocking cases          |
| Lock release              | Transaction rollback         | Releasing ownership does not restore state                    |
| Notification              | Condition satisfaction       | Wakeup does not prove predicate truth                         |
| Wait set                  | Monitor contention           | Waiting for notification differs from waiting for acquisition |
| Safety                    | Liveness                     | Correct state does not guarantee progress                     |
| Fine-grained locking      | Higher throughput            | Performance depends on actual workload                        |
| JLS semantics             | HotSpot implementation       | Portable contract versus optimization strategy                |
| Virtual threads           | Parallel processing capacity | Lightweight concurrency does not remove serialization         |
| JVM-local synchronization | Distributed transactions     | Different correctness boundaries                              |

The overarching engineering model is:

\\[ \text{Synchronization correctness} = \text{Stable identity} + \text{Ownership discipline} + \text{Invariant protection} + \text{Valid coordination} \\]

Performance requires an additional evaluation of contention, lock-hold duration, workload distribution and downstream capacity.

# **Batch 4 — Completion Report**

### **Overall curriculum progress**

Batch 4 complete

# **40 / 150**

26.67% of the complete interview curriculum

Completed batches

# **4 / 15**

Remaining questions

# **110**

Completed mandatory sections

# **400**

Follow-up interview questions

# **40**

**Module 1 — Thread Fundamentals**

Q001–Q008 · 8/8 completed

**Module 2 — Java Memory Model**

Q009–Q020 · 12/12 completed

**Module 3 — Race Conditions and Atomicity**

Q021–Q030 · 10/10 completed

**Module 4 — synchronized and Intrinsic Locks**

Q031–Q040 · 10/10 completed

**Module 5 — volatile and Safe Publication**

Q041–Q048 · Upcoming

## **Verification, assumptions and limitations**

All ten questions retain their original master-index titles and numbering and contain the ten mandatory technical sections.

The Java examples and synchronization proofs have been reviewed conceptually but have not been compiled, executed, stress-tested or benchmarked during this session. Illustrative outputs and performance calculations are not measured results.

Official specification and API references are provided without live retrieval. The version-specific HotSpot locking details in Q040 should therefore be checked against the actual JVM vendor, build and runtime configuration before using them for production tuning.

The custom queue, lock-striping and single-flight implementations are educational or production-oriented excerpts, not fully validated libraries. Their lifecycle, admission-control and timeout limitations are identified in the relevant sections.

# **Next Batch — Q041–Q050**

## **volatile, Safe Publication and Explicit Locks**

The next batch completes Module 5 and begins Module 6.

| ID   | Upcoming interview question                                                                  |
| ---- | -------------------------------------------------------------------------------------------- |
| Q041 | Why doesn't volatile make increment operations atomic?                                       |
| Q042 | Does a volatile object reference make subsequent mutations of that object thread-safe?       |
| Q043 | Why is double-checked locking broken without volatile?                                       |
| Q044 | Why is the initialization-on-demand holder idiom thread-safe without explicit locking?       |
| Q045 | Does declaring an array reference volatile make every array element volatile?                |
| Q046 | When is a volatile shutdown flag insufficient for stopping a worker thread?                  |
| Q047 | How can immutable snapshots and volatile references implement lock-free configuration reads? |
| Q048 | Which safe-publication mechanisms should be used when sharing objects across threads?        |
| Q049 | Why must ReentrantLock.unlock() normally be called inside finally?                           |
| Q050 | Can ReentrantReadWriteLock safely upgrade a read lock to a write lock?                       |

Batch 5 will cover volatile memory semantics, double-checked locking, class initialization, volatile arrays, cooperative cancellation, immutable configuration snapshots, safe-publication mechanisms, explicit lock cleanup and read-to-write lock upgrade deadlocks.

Continue — Batch 5: volatile and Explicit Locks&#x20;