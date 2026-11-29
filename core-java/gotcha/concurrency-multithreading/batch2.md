# **Java Multithreading & Concurrency — Top 150 Interview Gotcha Questions**

## **Batch 2 of 15 — Java Memory Model and Happens-Before**

**Questions:** Q011–Q020\
**Target level:** Senior, Staff and Principal Engineer\
**Focus:** JVM internals, memory ordering, instruction reordering, synchronization semantics, object construction and safe publication.

Previously completed

**10 / 150**

## **Batch 2 — Learning roadmap**

| ID   | Topic                                       | Difficulty |
| ---- | ------------------------------------------- | ---------- |
| Q011 | Instruction reordering and store buffering  | Expert     |
| Q012 | JIT optimization and infinite polling loops | Expert     |
| Q013 | Memory barriers and CPU caches              | Expert     |
| Q014 | Synchronization on different monitors       | Advanced   |
| Q015 | Volatile release and acquire semantics      | Expert     |
| Q016 | Final field semantics                       | Expert     |
| Q017 | Object construction and unsafe publication  | Advanced   |
| Q018 | Escaping this during construction           | Advanced   |
| Q019 | Data races, race conditions and DRF-SC      | Expert     |
| Q020 | Word tearing and hardware guarantees        | Expert     |

The central principle for this batch is that **Java concurrency correctness must be established using specification-level guarantees, not assumptions about execution timing, processor architecture or observed test results.**

# **Q011. How can two threads both read zero in an instruction-reordering example?**

| Attribute          | Details                                    |
| ------------------ | ------------------------------------------ |
| Topic              | Instruction reordering and store buffering |
| Interview level    | Staff / Principal                          |
| Question type      | JVM Internals / Predict Output             |
| Interview priority | Critical                                   |

### **1. Interview Answer — 60 Seconds**

Two threads can both read zero when each writes to one shared variable and then reads another without synchronization. Although this outcome appears impossible under sequential consistency, the Java Memory Model permits it because the conflicting accesses are not ordered by happens-before.

Compiler optimizations and processor mechanisms such as store buffering can produce observations inconsistent with a single global interleaving of source-level operations. This does not necessarily mean the processor physically reordered the instructions.

Declaring both shared variables volatile prevents the both-zero outcome in this example because volatile accesses participate in a total synchronization order. Alternatively, synchronization using the same monitor can establish the required ordering. I reason about allowed observations using the JMM rather than relying on a particular processor's behavior.

### **2. The Gotcha**

Consider the following initial state:

```java
int x = 0;
int y = 0;
```

Two threads execute:

| Thread 1  | Thread 2  |
| --------- | --------- |
| `x = 1;`  | `y = 1;`  |
| `r1 = y;` | `r2 = x;` |

Most developers expect only three possible outcomes:

- `(0, 1)`
- `(1, 0)`
- `(1, 1)`

However, `(0, 0)` is also permitted without synchronization.

This is commonly known as the **store-buffering litmus test**.

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant B1 as Store Buffer 1
    participant M as Shared Memory
    participant B2 as Store Buffer 2
    participant T2 as Thread 2
    T1->>B1: x = 1
    T2->>B2: y = 1
    T1->>M: Read y
    M-->>T1: y = 0
    T2->>M: Read x
    M-->>T2: x = 0
    Note over T1,T2: Result r1 = 0, r2 = 0
    B1->>M: Make x = 1 observable
    B2->>M: Make y = 1 observable
```

This is a simplified hardware-level illustration of one possible mechanism, not a requirement of the JMM.

### **3. Problematic Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class StoreBufferingProblem {

    private static class State {
        int x;
        int y;
        int r1;
        int r2;
    }

    public static void main(String[] args)
            throws InterruptedException {

        int bothZero = 0;

        for (int i = 0; i < 10_000; i++) {

            State state = new State();
            CountDownLatch start =
                    new CountDownLatch(1);

            Thread t1 = new Thread(() -> {
                try {
                    start.await();

                    state.x = 1;
                    state.r1 = state.y;

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });

            Thread t2 = new Thread(() -> {
                try {
                    start.await();

                    state.y = 1;
                    state.r2 = state.x;

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });

            t1.start();
            t2.start();

            start.countDown();

            t1.join();
            t2.join();

            if (state.r1 == 0 && state.r2 == 0) {
                bothZero++;
            }
        }

        System.out.println(
                "Both-zero outcomes: " + bothZero
        );
    }
}
```

The latch coordinates the start of both workers but does not establish ordering between their subsequent conflicting accesses.

### **4. Possible Output or Failure Scenario**

| r1 | r2 | Permitted without synchronization? |
| -- | -- | ---------------------------------- |
| 0  | 0  | Yes                                |
| 0  | 1  | Yes                                |
| 1  | 0  | Yes                                |
| 1  | 1  | Yes                                |

Illustrative output:

```
Both-zero outcomes: 0
```

Or a positive count may be observed.

A zero count does not prove correctness. Thread creation, scheduling, JIT compilation, processor architecture and incidental runtime behavior influence the likelihood of observing the outcome.

### **5. Corrected Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class StoreBufferingSolution {

    private static class State {
        volatile int x;
        volatile int y;

        int r1;
        int r2;
    }

    public static void main(String[] args)
            throws InterruptedException {

        State state = new State();
        CountDownLatch start =
                new CountDownLatch(1);

        Thread t1 = new Thread(() -> {
            try {
                start.await();

                state.x = 1;
                state.r1 = state.y;

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread t2 = new Thread(() -> {
            try {
                start.await();

                state.y = 1;
                state.r2 = state.x;

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        t1.start();
        t2.start();

        start.countDown();

        t1.join();
        t2.join();

        if (state.r1 == 0 && state.r2 == 0) {
            throw new AssertionError(
                    "Forbidden volatile outcome"
            );
        }

        System.out.printf(
                "r1=%d, r2=%d%n",
                state.r1,
                state.r2
        );
    }
}
```

Assuming both workers complete their operations normally, the both-zero outcome is forbidden.

### **6. Why the Solution Works — JMM Proof**

Define four synchronization actions:

- \\(W_x\\): volatile write `x = 1`
- \\(R_y\\): volatile read of `y`
- \\(W_y\\): volatile write `y = 1`
- \\(R_x\\): volatile read of `x`

Program order requires:

\\[ W_x <\_{so} R_y \\]

\\[ W_y <\_{so} R_x \\]

Here, \\(so\\) denotes synchronization order.

For both reads to return zero, synchronization-order consistency would require:

\\[ R_y <\_{so} W_y \\]

\\[ R_x <\_{so} W_x \\]

Combining these constraints produces:

\\[ W_x <\_{so} R_y <\_{so} W_y <\_{so} R_x <\_{so} W_x \\]

This is a cycle in a total order, which is impossible.

```mermaid
flowchart LR
    WX["Volatile write x = 1"] -->|Program order| RY["Volatile read y = 0"]
    RY -->|Required for zero| WY["Volatile write y = 1"]
    WY -->|Program order| RX["Volatile read x = 0"]
    RX -->|Required for zero| WX
```

**Therefore, the both-zero outcome is forbidden when both shared variables are volatile.**

### **7. Production Considerations and Trade-offs**

| Mechanism                    | Relevant guarantee                                        |
| ---------------------------- | --------------------------------------------------------- |
| Plain fields                 | No required cross-thread ordering                         |
| Volatile fields              | Volatile synchronization-order guarantees                 |
| Acquire/release accesses     | Directional ordering, weaker than full volatile semantics |
| Same-monitor synchronization | Mutual exclusion and happens-before                       |
| Atomic classes               | Atomic operations with documented memory semantics        |

Do not assume that replacing volatile operations with `VarHandle.setRelease()` and `getAcquire()` preserves every guarantee of this example. Acquire/release semantics alone do not necessarily forbid the store-buffering outcome.

For verification, use JCStress rather than treating repeated conventional unit tests as proof of memory-model correctness.

### **8. Follow-up Interview Question**

**Question:** Would declaring only `x` volatile necessarily prevent the both-zero outcome?

**Answer:** No. A volatile access to one variable does not automatically establish the complete ordering required across both variables. The synchronization protocol must cover the relevant conflicting accesses.

### **9. Key Takeaway**

**Source-code order within individual threads does not imply a globally sequentially consistent execution.**

### **10. Authoritative References**

- [JLS §17.4.3 — Programs and Program Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.3)
- [JLS §17.4.4 — Synchronization Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.4)
- [JLS §17.4.7 — Well-Formed Executions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.7)
- [OpenJDK JCStress](https://openjdk.org/projects/code-tools/jcstress/?utm_source=chatgpt.com)

# **Q012. Can the JIT compiler legally optimize a non-volatile polling loop into an infinite loop?**

| Attribute          | Details                                |
| ------------------ | -------------------------------------- |
| Topic              | JIT optimization and memory visibility |
| Interview level    | Staff / Principal                      |
| Question type      | JVM Internals / Code Review            |
| Interview priority | Critical                               |

### **1. Interview Answer — 60 Seconds**

Yes. When a thread repeatedly reads a non-volatile field without synchronization, the Java Memory Model does not require it to observe concurrent updates from another thread. The JIT compiler may legally reuse a previously loaded value or move the field read outside the loop when the resulting execution is permitted by the memory model.

This means a worker can continue running even after another thread updates its shutdown flag. The problem is not necessarily stale CPU cache data; compiler optimization alone can produce the behavior.

Declaring the field volatile prevents this invalid polling assumption by establishing the required visibility and ordering semantics. However, for production background workers, I generally prefer cooperative interruption and blocking coordination rather than continuously consuming CPU in a polling loop.

### **2. The Gotcha**

Developers frequently assume the following loop reads the field from shared memory on every iteration:

```java
while (running) {
    doWork();
}
```

Without synchronization, and depending on the behavior of `doWork()`, the compiler may legally perform optimizations conceptually equivalent to:

```java
boolean cachedRunning = running;

while (cachedRunning) {
    doWork();
}
```

This is an illustrative transformation, not a claim that HotSpot always generates this exact machine code.

Relevant optimizations include loop-invariant code motion, redundant load elimination, register allocation and common subexpression elimination.

### **3. Problematic Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class NonVolatilePollingProblem {

    private boolean running = true;

    public static void main(String[] args)
            throws InterruptedException {

        NonVolatilePollingProblem state =
                new NonVolatilePollingProblem();

        CountDownLatch entered =
                new CountDownLatch(1);

        Thread worker = new Thread(() -> {

            entered.countDown();

            while (state.running) {
                // No synchronization
            }

            System.out.println("Worker terminated");

        }, "polling-worker");

        // Bound the intentionally broken demonstration.
        worker.setDaemon(true);
        worker.start();

        entered.await();

        state.running = false;

        worker.join(1_000);

        System.out.println(
                "Worker alive: " + worker.isAlive()
        );
    }
}
```

### **4. Possible Output or Failure Scenario**

Possible output:

```
Worker terminated
Worker alive: false
```

Another possible output:

```
Worker alive: true
```

The second outcome does not independently prove JIT optimization occurred. Scheduling delays and other factors can also explain the observation.

```mermaid
flowchart TD
    subgraph Main["Main Thread"]
        Write["Write running = false"]
    end
    subgraph Worker["Worker Thread"]
        Read["Read running = true"] --> Reuse["Reuse previously loaded value"]
        Reuse --> Check{"Cached value true?"}
        Check -->|Yes| Reuse
        Check -->|No| Stop["Terminate"]
    end
    Write -.->|No happens-before guarantee| Reuse
```

### **5. Corrected Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class VolatilePollingSolution {

    private volatile boolean running = true;

    public static void main(String[] args)
            throws InterruptedException {

        VolatilePollingSolution state =
                new VolatilePollingSolution();

        CountDownLatch entered =
                new CountDownLatch(1);

        Thread worker = new Thread(() -> {

            entered.countDown();

            while (state.running) {
                Thread.onSpinWait();
            }

            System.out.println("Worker terminated");

        }, "polling-worker");

        worker.start();

        try {
            entered.await();
        } finally {
            state.running = false;
        }

        worker.join();

        System.out.println(
                "Worker alive: " + worker.isAlive()
        );
    }
}
```

Expected output after normal completion:

```
Worker terminated
Worker alive: false
```

### **6. Why the Solution Works — JMM Proof**

Let:

- \\(W\\) represent the volatile write `running = false`.
- \\(R\\) represent a subsequent volatile read of `running`.

The volatile synchronization rule establishes:

\\[ W \xrightarrow{sw} R \\]

Therefore:

\\[ W \xrightarrow{hb} R \\]

The compiler must preserve the observable semantics of volatile accesses. It cannot replace repeated volatile reads with a permanently cached ordinary value.

This does not prohibit all optimization around volatile accesses. Optimizations remain legal when they preserve the required memory semantics.

**Important:** `Thread.onSpinWait()` is only a performance hint. It does not independently establish happens-before.

### **7. Production Considerations and Trade-offs**

For ordinary enterprise workers, prefer interruptible blocking.

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ArrayBlockingQueue;

public class BlockingWorker implements Runnable {

    private final BlockingQueue<Runnable> queue =
            new ArrayBlockingQueue<>(256);

    public boolean submit(Runnable task) {
        return queue.offer(task);
    }

    @Override
    public void run() {

        try {
            while (!Thread.currentThread().isInterrupted()) {
                queue.take().run();
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

This illustrative worker avoids continuous CPU consumption while idle. Production use additionally requires task-failure handling, admission control and a shutdown policy.

| Approach                           | CPU consumption while idle | Suitable use               |
| ---------------------------------- | -------------------------- | -------------------------- |
| Plain polling                      | High                       | Incorrect for shared flags |
| Volatile polling                   | High                       | Short, specialized waits   |
| Volatile polling with onSpinWait() | Still active               | Low-latency algorithms     |
| BlockingQueue.take()               | Low                        | Background workers         |
| LockSupport.park()                 | Low while parked           | Low-level synchronizers    |

### **8. Follow-up Interview Question**

**Question:** Does adding `System.out.println()` inside the loop fix the visibility problem?

**Answer:** Not reliably. Logging can change timing, compiler optimization and incidental synchronization behavior, potentially hiding the defect. Unless the synchronization establishes a valid happens-before relationship covering the shared field, the program remains incorrect.

### **9. Key Takeaway**

**A non-volatile polling loop can legally keep observing an old value indefinitely.**

### **10. Authoritative References**

- [JLS §17.3 — Sleep and Yield](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.3)
- [JLS §17.4 — Memory Model](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4)
- [Thread.onSpinWait()](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html?utm_source=chatgpt.com#onSpinWait\(\))

# **Q013. What are memory barriers, and why are they not equivalent to flushing CPU caches?**

| Attribute          | Details                                       |
| ------------------ | --------------------------------------------- |
| Topic              | Memory barriers, fences and hardware ordering |
| Interview level    | Principal                                     |
| Question type      | JVM Internals / Architecture                  |
| Interview priority | Very High                                     |

### **1. Interview Answer — 60 Seconds**

Memory barriers constrain the ordering of memory operations so that compiler and processor optimizations preserve required concurrency semantics. They are not equivalent to flushing an entire CPU cache into main memory.

Modern processors use coherent caches, store buffers and architecture-specific ordering rules. Cache coherence addresses consistency of individual memory locations, while memory ordering determines how operations involving different locations may be observed.

The JVM implements Java Memory Model guarantees using appropriate compiler constraints, atomic instructions and hardware barriers depending on the target architecture. Java developers should normally use volatile, locks, atomic classes or documented VarHandle access modes instead of manually inserting fences. Low-level fences are useful for specialized concurrent algorithms, but a fence alone does not automatically establish a complete communication protocol or make compound operations atomic.

### **2. The Gotcha**

The following explanation is technically misleading:

> A volatile write flushes every CPU cache into RAM, and a volatile read reloads everything from RAM.

A better conceptual model separates cache coherence, memory ordering and Java-level synchronization.

```mermaid
flowchart TD
    Java["Java concurrency operation"] --> JMM["JMM visibility and ordering requirements"]
    JMM --> JIT["JIT compiler ordering constraints"]
    JIT --> Instructions["Architecture-specific instructions"]
    Instructions --> Ordering["CPU memory ordering mechanisms"]
    Ordering --- Coherence["Cache coherence protocol"]
```

The actual JVM implementation can vary across processor architectures.

### **Conceptual barrier categories**

| Barrier    | Ordering constraint                     |
| ---------- | --------------------------------------- |
| LoadLoad   | Earlier loads before subsequent loads   |
| LoadStore  | Earlier loads before subsequent stores  |
| StoreStore | Earlier stores before subsequent stores |
| StoreLoad  | Earlier stores before subsequent loads  |

These are conceptual ordering categories, not a promise that every Java synchronization operation generates four separate hardware instructions.

### **3. Problematic Java Code**

```java
import java.lang.invoke.VarHandle;

public class FenceCounterProblem {

    private int count;

    public void increment() {

        VarHandle.fullFence();

        // Still a non-atomic read-modify-write
        count++;

        VarHandle.fullFence();
    }

    public int getCount() {
        VarHandle.fullFence();
        return count;
    }
}
```

The developer assumes full fences turn ordinary operations into atomic operations.

They do not.

### **4. Possible Output or Failure Scenario**

Assume `count = 10`.

| Step | Thread 1      | Thread 2      |
| ---- | ------------- | ------------- |
| 1    | Full fence    | Full fence    |
| 2    | Reads 10      | —             |
| 3    | —             | Reads 10      |
| 4    | Calculates 11 | Calculates 11 |
| 5    | Writes 11     | Writes 11     |
| 6    | Full fence    | Full fence    |

Final value:

```
11
```

Expected after two increments:

```
12
```

Memory barriers do not provide mutual exclusion or make the read-modify-write sequence indivisible.

### **5. Corrected Java Code**

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class AtomicVarHandleCounter {

    private int count;

    private static final VarHandle COUNT;

    static {
        try {
            COUNT = MethodHandles.lookup()
                    .findVarHandle(
                            AtomicVarHandleCounter.class,
                            "count",
                            int.class
                    );
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public int increment() {
        int previous =
                (int) COUNT.getAndAdd(this, 1);

        return previous + 1;
    }

    public int getCount() {
        return (int) COUNT.getVolatile(this);
    }
}
```

The recommended simpler implementation for normal application code is:

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicCounter {

    private final AtomicInteger count =
            new AtomicInteger();

    public int increment() {
        return count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

### **6. Why the Solution Works — JMM Proof**

`VarHandle.getAndAdd()` performs an atomic read-modify-write operation with the documented volatile memory effects.

For two successful increments starting at 10, the atomic operations have a linearization order.

\\[ 10 \rightarrow 11 \rightarrow 12 \\]

Either thread can perform the first increment, but the second atomic operation cannot independently overwrite the first with the same stale calculation.

The distinction is fundamental:

- Fences constrain ordering.
- Atomic read-modify-write operations provide atomic updates.
- Locks can protect larger critical sections and compound invariants.

### **VarHandle memory access modes**

| Mode          | Representative API           | Semantics                                     |
| ------------- | ---------------------------- | --------------------------------------------- |
| Plain         | get(), set()                 | Ordinary field-like access                    |
| Opaque        | getOpaque(), setOpaque()     | Coherent access with weak ordering            |
| Acquire       | getAcquire()                 | Orders subsequent operations                  |
| Release       | setRelease()                 | Orders preceding operations                   |
| Volatile      | getVolatile(), setVolatile() | Volatile ordering semantics                   |
| Atomic update | compareAndSet(), getAndAdd() | Atomic updates with documented memory effects |

These modes should not be treated as interchangeable performance settings. Changing the mode can invalidate a concurrent algorithm's correctness proof.

### **7. Production Considerations and Trade-offs**

| Requirement                    | Recommendation                             |
| ------------------------------ | ------------------------------------------ |
| Shared configuration           | Volatile immutable snapshot                |
| Independent counter            | AtomicInteger / AtomicLong                 |
| High-contention metric         | LongAdder                                  |
| Multi-field invariant          | Lock or immutable aggregate CAS            |
| Specialized concurrent library | VarHandle with formal correctness analysis |

On x86-64, relatively strong hardware ordering may reduce the number of explicit barrier instructions needed for certain operations. ARM64 generally requires different instruction sequences to implement the same Java guarantees.

Do not derive Java correctness from x86-specific observations. Cloud-native Java applications may run on both x86-64 and ARM64 infrastructure.

### **8. Follow-up Interview Question**

**Question:** Does cache coherence guarantee sequential consistency?

**Answer:** No. Cache coherence primarily concerns consistent observations of individual memory locations. Sequential consistency additionally requires operations across locations to appear in a single global order consistent with each thread's program order. Store buffering demonstrates why coherence alone is insufficient.

### **9. Key Takeaway**

**Memory fences constrain ordering; they do not automatically provide atomicity, mutual exclusion or a complete synchronization protocol.**

### **10. Authoritative References**

- [JEP 193 — Variable Handles](https://openjdk.org/jeps/193?utm_source=chatgpt.com)
- [VarHandle API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/VarHandle.html?utm_source=chatgpt.com)
- [JLS §17.4 — Memory Model](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4)

# **Q014. Why does synchronization on different monitor objects fail to establish the intended visibility guarantee?**

| Attribute          | Details                                   |
| ------------------ | ----------------------------------------- |
| Topic              | Monitor synchronization and lock identity |
| Interview level    | Senior / Staff                            |
| Question type      | Gotcha / Code Review                      |
| Interview priority | Critical                                  |

### **1. Interview Answer — 60 Seconds**

Synchronization establishes mutual exclusion and memory-ordering guarantees through the identity of the monitor object. An unlock on a monitor happens-before a subsequent lock on that same monitor.

If a writer synchronizes on one object and a reader synchronizes on another, their critical sections can execute concurrently. Those monitor operations do not establish the intended happens-before relationship between the shared-state accesses.

This is a common bug when developers create separate locks for reading and writing, synchronize on newly allocated objects, or accidentally mix static and instance synchronization. I associate every shared invariant with a clearly defined synchronization policy and use a stable private final lock where appropriate. All accesses that depend on that policy must consistently use the same lock or another correctly established synchronization mechanism.

### **2. The Gotcha**

Both methods can contain synchronized blocks while the class remains thread-unsafe.

```mermaid
flowchart LR
    subgraph Writer["Writer Thread"]
        WriteLock["Acquire writeLock"] --> Modify["Modify shared state"] --> WriteUnlock["Release writeLock"]
    end
    subgraph Reader["Reader Thread"]
        ReadLock["Acquire readLock"] --> Read["Read shared state"] --> ReadUnlock["Release readLock"]
    end
    WriteUnlock -.->|No same-monitor synchronization| ReadLock
```

The `synchronized` keyword is not a global lock.

### **3. Problematic Java Code**

```java
public class InventoryProblem {

    private final Object writeLock =
            new Object();

    private final Object readLock =
            new Object();

    private int available;
    private int reserved;

    public InventoryProblem(int initialStock) {
        this.available = initialStock;
    }

    public boolean reserve(int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        synchronized (writeLock) {

            if (available < quantity) {
                return false;
            }

            available -= quantity;
            reserved += quantity;

            return true;
        }
    }

    public int totalStock() {

        synchronized (readLock) {

            // Different monitor: inconsistent snapshot
            return available + reserved;
        }
    }
}
```

The business invariant is:

\\[ available + reserved = initialStock \\]

### **4. Possible Output or Failure Scenario**

Initial state:

```
available = 100
reserved = 0
```

Representative interleaving:

| Step | Writer             | Reader               |
| ---- | ------------------ | -------------------- |
| 1    | Acquires writeLock | —                    |
| 2    | available = 90     | —                    |
| 3    | —                  | Acquires readLock    |
| 4    | —                  | Reads available = 90 |
| 5    | —                  | Reads reserved = 0   |
| 6    | reserved = 10      | Returns total = 90   |

The reader observes an intermediate state that violates the invariant.

Other stale or inconsistent observations may also be permitted because the reader and writer have conflicting accesses without the necessary happens-before ordering.

### **5. Corrected Java Code**

```java
public class InventorySolution {

    private final Object lock = new Object();

    private int available;
    private int reserved;

    public InventorySolution(int initialStock) {

        if (initialStock < 0) {
            throw new IllegalArgumentException();
        }

        this.available = initialStock;
    }

    public boolean reserve(int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        synchronized (lock) {

            if (available < quantity) {
                return false;
            }

            available -= quantity;
            reserved += quantity;

            return true;
        }
    }

    public Snapshot snapshot() {

        synchronized (lock) {
            return new Snapshot(
                    available,
                    reserved
            );
        }
    }

    public record Snapshot(
            int available,
            int reserved
    ) {
        public int totalStock() {
            return available + reserved;
        }
    }
}
```

### **6. Why the Solution Works — JMM Proof**

```mermaid
flowchart LR
    subgraph Writer["Writer"]
        WLock["Acquire lock"] --> Available["Update available"] --> Reserved["Update reserved"] --> WUnlock["Release lock"]
    end
    subgraph Reader["Reader"]
        RLock["Acquire same lock"] --> Read["Read both fields"] --> RUnlock["Release lock"]
    end
    WUnlock -->|Synchronizes-with| RLock
```

For a reader acquiring the monitor after the writer releases it:

\\[ W\_{available} \xrightarrow{hb} Unlock \\]

\\[ Unlock \xrightarrow{sw} Lock \\]

\\[ Lock \xrightarrow{hb} R\_{available} \\]

By transitivity, the writer's updates happen-before the reader's observations.

The same reasoning applies to `reserved`.

Mutual exclusion also prevents the reader from observing the intermediate state while the writer is inside the critical section.

### **7. Production Considerations and Trade-offs**

Common monitor-identity mistakes:

```java
// Wrong: new monitor on every invocation
synchronized (new Object()) {
    update();
}
```

```java
// Dangerous: lock identity can change
private Object lock = new Object();
```

```java
// Preferred stable, encapsulated monitor
private final Object lock = new Object();
```

For read-heavy workloads, `ReentrantReadWriteLock` can provide coordinated read and write locking through a single synchronizer. Two independent `ReentrantLock` instances are not equivalent.

For inventory across Kubernetes replicas, a JVM-local lock is insufficient. Use database atomic updates, transactions, optimistic versioning or another appropriate cross-instance consistency mechanism.

### **8. Follow-up Interview Question**

**Question:** Do synchronized instance methods and static synchronized methods acquire the same monitor?

**Answer:** No. Instance synchronized methods acquire the receiver object's monitor. Static synchronized methods acquire the declaring class's Class object monitor. They do not mutually exclude each other merely because they belong to the same class.

### **9. Key Takeaway**

**Synchronization correctness depends on lock identity and a consistent shared-state ownership policy.**

### **10. Authoritative References**

- [JLS §17.1 — Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [ReentrantReadWriteLock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html?utm_source=chatgpt.com)

# **Q015. How does a volatile write safely publish preceding ordinary writes?**

| Attribute          | Details                                           |
| ------------------ | ------------------------------------------------- |
| Topic              | Volatile publication and release/acquire ordering |
| Interview level    | Staff / Principal                                 |
| Question type      | JMM / Predict Output                              |
| Interview priority | Critical                                          |

### **1. Interview Answer — 60 Seconds**

A volatile write can safely publish ordinary writes that occur before it because the Java Memory Model establishes a happens-before relationship between a volatile write and subsequent reads of the same volatile field.

When a writer initializes ordinary fields and then writes a volatile readiness flag, a reader that observes the published flag and subsequently accesses those fields is guaranteed the visibility provided by that synchronization chain.

The ordering direction is critical. Writing the volatile flag before initializing the data does not publish the later writes. Similarly, reading the data before acquiring the flag is not equivalent to reading it afterward.

I use this pattern for one-time publication or immutable snapshots. For repeated mutable updates or multi-writer state transitions, I prefer immutable aggregate replacement, atomic references or locking.

### **2. The Gotcha**

The presence of `volatile` does not automatically make every nearby ordinary field access safe.

The ordering of operations matters.

| Writer                         | Reader                           | Correct publication?             |
| ------------------------------ | -------------------------------- | -------------------------------- |
| Write data, then volatile flag | Read flag, then data             | Yes, for the published state     |
| Write volatile flag, then data | Read flag, then data             | No                               |
| Write data, then volatile flag | Read data, then flag             | No                               |
| Write data, then flag A        | Read unrelated flag B, then data | Not through these accesses alone |

### **3. Problematic Java Code**

```java
public class PublicationOrderingProblem {

    private int timeoutMillis;

    private String endpoint;

    private volatile boolean initialized;

    public void initialize() {

        // Incorrect: publish before initialization
        initialized = true;

        timeoutMillis = 2_000;
        endpoint = "https://payment.example";
    }

    public String configuration() {

        if (!initialized) {
            return "NOT_READY";
        }

        return endpoint + ":" + timeoutMillis;
    }
}
```

### **4. Possible Output or Failure Scenario**

Possible output:

```
null:0
```

Or:

```
null:2000
```

Or the fully initialized configuration.

The reader can observe the flag before the remaining initialization writes occur.

```mermaid
sequenceDiagram
    participant W as Writer
    participant R as Reader
    W->>W: initialized = true
    Note over W,R: Volatile flag published too early
    R->>R: Read initialized = true
    R->>R: Read endpoint = null
    R->>R: Read timeoutMillis = 0
    W->>W: timeoutMillis = 2000
    W->>W: endpoint = payment URL
```

### **5. Corrected Java Code**

```java
public class PublicationOrderingSolution {

    private int timeoutMillis;

    private String endpoint;

    private volatile boolean initialized;

    // Contract: invoked once by a single initializer
    public void initialize() {

        timeoutMillis = 2_000;
        endpoint = "https://payment.example";

        // Publish only after initialization completes
        initialized = true;
    }

    public String configuration() {

        // Acquire before reading ordinary fields
        if (!initialized) {
            return "NOT_READY";
        }

        return endpoint + ":" + timeoutMillis;
    }
}
```

This solution assumes one-time initialization and no subsequent unsynchronized mutation of the published fields.

### **6. Why the Solution Works — JMM Proof**

```mermaid
flowchart LR
    Timeout["Write timeoutMillis"] --> Endpoint["Write endpoint"]
    Endpoint -->|Happens-before| Write["Volatile write initialized = true"]
    Write -->|Synchronizes-with| Read["Volatile read initialized = true"]
    Read -->|Happens-before| ReadTimeout["Read timeoutMillis"]
    Read -->|Happens-before| ReadEndpoint["Read endpoint"]
```

Let \\(W_d\\) represent ordinary data writes, \\(W_v\\) the volatile write, \\(R_v\\) the corresponding subsequent volatile read, and \\(R_d\\) the ordinary data reads.

\\[ W_d \xrightarrow{hb} W_v \\]

\\[ W_v \xrightarrow{sw} R_v \\]

\\[ R_v \xrightarrow{hb} R_d \\]

Therefore:

\\[ W_d \xrightarrow{hb} R_d \\]

The ordinary fields do not individually need to be volatile under this specific publication protocol.

### **7. Production Considerations and Trade-offs**

For dynamic configuration, an immutable snapshot is usually simpler and safer.

```java
import java.time.Duration;
import java.util.Objects;

public class DynamicConfiguration {

    public record Config(
            String endpoint,
            Duration timeout
    ) {
        public Config {
            Objects.requireNonNull(endpoint);
            Objects.requireNonNull(timeout);
        }
    }

    private volatile Config current =
            new Config(
                    "https://payment.example",
                    Duration.ofSeconds(2)
            );

    public Config get() {
        return current;
    }

    public void update(Config next) {
        current = Objects.requireNonNull(next);
    }
}
```

A reader captures one snapshot:

```java
DynamicConfiguration.Config snapshot =
        configuration.get();

String endpoint = snapshot.endpoint();
Duration timeout = snapshot.timeout();
```

This avoids reading different configuration versions during a single operation.

| Approach                     | Suitable use                              |
| ---------------------------- | ----------------------------------------- |
| Volatile readiness flag      | One-time initialization                   |
| Volatile immutable reference | Complete snapshot replacement             |
| AtomicReference              | Atomic read-modify-write snapshot updates |
| Lock                         | Coordinated mutable state                 |
| Concurrent collection        | Independently managed entries             |

A volatile reference replacement is atomic, but multiple concurrent writers deriving new snapshots from old snapshots may still lose updates.

### **8. Follow-up Interview Question**

**Question:** Can a volatile write publish changes performed after that write?

**Answer:** Not through that volatile write alone. Its publication guarantee covers preceding actions in the relevant happens-before chain. Later ordinary mutations require an additional valid synchronization mechanism.

### **9. Key Takeaway**

**Initialize first, publish second; acquire first, consume second.**

### **10. Authoritative References**

- [JLS §17.4.4 — Synchronization Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.4)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [VarHandle API — Memory Ordering](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/VarHandle.html?utm_source=chatgpt.com)

# **Q016. What special visibility guarantees do final fields receive under the JMM?**

| Attribute          | Details                                         |
| ------------------ | ----------------------------------------------- |
| Topic              | Final field semantics and initialization safety |
| Interview level    | Staff / Principal                               |
| Question type      | JVM Internals / Gotcha                          |
| Interview priority | Critical                                        |

### **1. Interview Answer — 60 Seconds**

Final fields receive special initialization-safety guarantees under the Java Memory Model. When an object is properly constructed and its reference does not escape during construction, a thread that obtains the object reference is guaranteed to observe the initialized values of its final fields, even when the reference was published without ordinary synchronization.

The guarantee also covers certain constructor-time state reachable through final reference fields. However, it does not make referenced mutable objects immutable, guarantee visibility of subsequent mutations, or ensure that another thread observes the published reference promptly.

I use final fields to establish immutable object state, defensive copies to prevent mutable-state leakage, and explicit safe-publication mechanisms for object references. Final-field semantics complement synchronization; they are not a general replacement for it.

### **2. The Gotcha**

There are three different guarantees that developers frequently confuse.

| Concept               | Guarantee                                          |
| --------------------- | -------------------------------------------------- |
| Final primitive field | Cannot normally be reassigned after initialization |
| Final reference field | Reference cannot normally be reassigned            |
| Immutable object      | Observable state cannot change after construction  |

A final reference does not automatically make the referenced object immutable.

### **3. Problematic Java Code**

```java
public class FinalFieldProblem {

    static class Configuration {

        final int maxConnections;

        int timeoutMillis;

        Configuration() {
            maxConnections = 100;
            timeoutMillis = 2_000;
        }
    }

    private static Configuration shared;

    public static void publish() {

        // Plain, unsynchronized publication
        shared = new Configuration();
    }

    public static String read() {

        Configuration local = shared;

        if (local == null) {
            return "NOT_PUBLISHED";
        }

        return local.maxConnections
                + ":"
                + local.timeoutMillis;
    }
}
```

### **4. Possible Output or Failure Scenario**

When one thread publishes and another concurrently reads:

| Observation     | Permitted?                                           |
| --------------- | ---------------------------------------------------- |
| `NOT_PUBLISHED` | Yes                                                  |
| `100:2000`      | Yes                                                  |
| `100:0`         | Yes                                                  |
| `0:2000`        | No, under the stated proper-construction assumptions |

The final field receives special initialization guarantees, while the ordinary field does not receive the same guarantee through this publication mechanism.

The reader is not guaranteed to observe the non-null reference promptly.

### **5. Corrected Java Code**

```java
import java.util.List;
import java.util.Objects;

public class FinalFieldSolution {

    public static final class Configuration {

        private final int maxConnections;

        private final int timeoutMillis;

        private final List<String> endpoints;

        public Configuration(
                int maxConnections,
                int timeoutMillis,
                List<String> endpoints) {

            if (maxConnections <= 0
                    || timeoutMillis <= 0) {
                throw new IllegalArgumentException();
            }

            this.maxConnections = maxConnections;
            this.timeoutMillis = timeoutMillis;

            // Prevent caller-owned list mutations
            this.endpoints = List.copyOf(
                    Objects.requireNonNull(endpoints)
            );
        }

        public int maxConnections() {
            return maxConnections;
        }

        public int timeoutMillis() {
            return timeoutMillis;
        }

        public List<String> endpoints() {
            return endpoints;
        }
    }

    private static volatile Configuration shared;

    public static void publish() {

        shared = new Configuration(
                100,
                2_000,
                List.of("https://service.example")
        );
    }

    public static Configuration read() {
        return shared;
    }
}
```

The design combines properly constructed immutable state with explicit safe publication.

### **6. Why the Solution Works — JMM Proof**

Final-field semantics involve a special **freeze action** associated with constructor completion.

```mermaid
flowchart TD
    subgraph Construction["Object Construction"]
        Allocate["Allocate object"] --> Initialize["Initialize final fields"]
        Initialize --> State["Initialize referenced immutable state"]
        State --> Complete["Constructor completes"]
    end
    Complete --> Freeze["Final-field freeze semantics"]
    Freeze --> Publish["Publish object reference"]
    Publish --> Obtain["Reader obtains reference"]
    Obtain --> Read["Read initialized final fields"]
```

Under the conditions defined by JLS §17.5, the freeze action and relevant memory/dereference chains provide initialization-safety guarantees for final fields.

This is a special memory-model rule, not simply an ordinary happens-before edge between every constructor operation and every reader operation.

The corrected implementation additionally provides an ordinary publication proof:

\\[ ConstructorWrites \xrightarrow{hb} VolatileWrite \\]

\\[ VolatileWrite \xrightarrow{sw} VolatileRead \\]

\\[ VolatileRead \xrightarrow{hb} FieldReads \\]

Consequently, the volatile publication covers the initialized object state.

### **7. Production Considerations and Trade-offs**

Consider this apparently immutable class:

```java
import java.util.ArrayList;
import java.util.List;

public class MutableConfiguration {

    private final List<String> endpoints =
            new ArrayList<>();

    public List<String> endpoints() {
        return endpoints;
    }
}
```

It is not immutable because callers can modify the returned list.

A safer representation:

```java
import java.util.List;

public record ServiceConfiguration(
        List<String> endpoints
) {
    public ServiceConfiguration {
        endpoints = List.copyOf(endpoints);
    }
}
```

Because `String` is immutable, this representation avoids mutable-element leakage.

For lists containing mutable objects, `List.copyOf()` is only a shallow copy. Additional defensive copying or immutable element types may be required.

Typical applications include configuration snapshots, domain value objects, event payloads, immutable cache entries and read-mostly service metadata.

### **8. Follow-up Interview Question**

**Question:** If an object has only final fields, can it be shared without any synchronization?

**Answer:** Proper construction provides special final-field initialization guarantees once another thread obtains the reference. However, reference visibility, publication timing, subsequent mutable referenced state and object lifecycle may still require synchronization. Explicit safe publication remains the preferred design.

### **9. Key Takeaway**

**Final fields provide initialization safety, not universal thread safety or deep immutability.**

### **10. Authoritative References**

- [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [JLS §17.5.1 — Semantics of final Fields](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5.1)
- [JLS §4.12.4 — final Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.12.4)
- *Java Concurrency in Practice*, Chapter 3 — Sharing Objects.

# **Q017. Does a constructor completing successfully guarantee safe publication?**

| Attribute          | Details                                    |
| ------------------ | ------------------------------------------ |
| Topic              | Object construction and unsafe publication |
| Interview level    | Senior / Staff                             |
| Question type      | Code Review / Gotcha                       |
| Interview priority | Critical                                   |

### **1. Interview Answer — 60 Seconds**

No. Constructor completion establishes that initialization has completed from the constructing thread's perspective, but it does not automatically establish a happens-before relationship with arbitrary threads that later access the object.

If the reference is assigned to a plain shared field without synchronization, another thread may observe the reference without being guaranteed visibility of all ordinary constructor writes. Properly initialized final fields receive special guarantees, but ordinary mutable fields do not.

Safe publication requires a valid synchronization mechanism, such as a volatile reference, class initialization, a correctly synchronized handoff, or a concurrent collection with documented memory-consistency guarantees. I also distinguish safe publication from ongoing thread safety: publishing a fully initialized mutable object does not make future concurrent modifications safe.

### **2. The Gotcha**

Object construction and object publication are separate operations.

```mermaid
flowchart TD
    Allocate["Allocate object"] --> Construct["Execute constructor"] --> Complete["Constructor completes"]
    Complete --> Publish["Publish reference"]
    Publish -.->|Unsafe publication may lack happens-before| Obtain["Another thread obtains reference"]
    Obtain --> Read["Read object state"]
```

A correctly written constructor does not repair an incorrect publication protocol.

### **3. Problematic Java Code**

```java
public class UnsafeServiceRegistry {

    public static class Service {

        private String endpoint;

        private int timeout;

        public Service() {
            endpoint = "https://service.example";
            timeout = 2_000;
        }

        public String describe() {
            return endpoint + ":" + timeout;
        }
    }

    private Service service;

    public void initialize() {

        // Constructor completes before assignment
        // in source-level program order.
        service = new Service();
    }

    public String handleRequest() {

        Service local = service;

        if (local == null) {
            return "NOT_INITIALIZED";
        }

        return local.describe();
    }
}
```

Assume `initialize()` and `handleRequest()` are invoked by different threads without additional synchronization.

### **4. Possible Output or Failure Scenario**

Possible observations include:

```
NOT_INITIALIZED
```

```
https://service.example:2000
```

Or partially observed ordinary field state:

```
null:0
```

Such outcomes are permitted by the missing publication guarantee, although their manifestation depends on execution and implementation behavior.

Do not conclude that the constructor literally failed to execute. The issue concerns what the reader is permitted to observe.

### **5. Corrected Java Code**

```java
import java.util.Objects;

public class SafeServiceRegistry {

    public static final class Service {

        private final String endpoint;

        private final int timeout;

        public Service(
                String endpoint,
                int timeout) {

            this.endpoint =
                    Objects.requireNonNull(endpoint);

            if (timeout <= 0) {
                throw new IllegalArgumentException();
            }

            this.timeout = timeout;
        }

        public String describe() {
            return endpoint + ":" + timeout;
        }
    }

    private volatile Service service;

    public void initialize() {

        service = new Service(
                "https://service.example",
                2_000
        );
    }

    public String handleRequest() {

        Service local = service;

        if (local == null) {
            return "NOT_INITIALIZED";
        }

        return local.describe();
    }
}
```

### **6. Why the Solution Works — JMM Proof**

```mermaid
flowchart LR
    Endpoint["Constructor writes endpoint"] --> Timeout["Constructor writes timeout"]
    Timeout -->|Happens-before| Publish["Volatile reference publication"]
    Publish -->|Synchronizes-with| Acquire["Volatile reference acquisition"]
    Acquire -->|Happens-before| Read["Read initialized object state"]
```

The volatile publication creates a synchronization boundary after constructor initialization.

A reader observing the published reference subsequently observes the initialized state, subject to the object's mutation policy.

### **7. Production Considerations and Trade-offs**

Safe-publication mechanisms include:

| Mechanism             | Appropriate use                           |
| --------------------- | ----------------------------------------- |
| Static initialization | Application-wide singleton                |
| Volatile reference    | Replaceable shared state                  |
| AtomicReference       | Atomic replacement and state transitions  |
| Same-monitor handoff  | Shared mutable object                     |
| BlockingQueue         | Producer-consumer transfer                |
| ConcurrentHashMap     | Shared registry or cache                  |
| Executor submission   | Passing initialized task state to workers |
| Thread.start()        | Initial state passed to a new thread      |

For a lazily initialized singleton, the initialization-on-demand holder idiom is often simpler than double-checked locking.

```java
public final class ServiceProvider {

    private ServiceProvider() {
    }

    private static class Holder {

        private static final ServiceProvider INSTANCE =
                new ServiceProvider();
    }

    public static ServiceProvider getInstance() {
        return Holder.INSTANCE;
    }
}
```

Class initialization provides the relevant synchronization guarantees.

In Spring Boot, prefer normal container-managed dependency construction and publication. Do not introduce additional unsynchronized static registries or manually publish partially initialized beans.

Also remember that a safely published singleton Spring bean must still be designed for concurrent request handling.

### **8. Follow-up Interview Question**

**Question:** If a mutable object is safely published through ConcurrentHashMap, are all future mutations to that object automatically thread-safe?

**Answer:** No. The concurrent collection provides documented guarantees for the handoff and its own operations. Subsequent mutations to the stored object require their own synchronization or an immutable replacement strategy.

### **9. Key Takeaway**

**Construction initializes an object; safe publication makes its initialized state reliably observable by other threads.**

### **10. Authoritative References**

- [JLS §12.4.2 — Detailed Initialization Procedure](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html?utm_source=chatgpt.com#jls-12.4.2)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [java.util.concurrent — Memory Consistency Properties](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html?utm_source=chatgpt.com)

# **Q018. How does escaping this during construction expose partially initialized objects?**

| Attribute          | Details                                      |
| ------------------ | -------------------------------------------- |
| Topic              | Constructor escape and initialization safety |
| Interview level    | Staff / Principal                            |
| Question type      | Code Review / Architecture                   |
| Interview priority | Critical                                     |

### **1. Interview Answer — 60 Seconds**

A this escape occurs when an object makes its own reference accessible to external code before its constructor has completed. Common examples include registering listeners, starting threads, submitting lambdas to executors, storing this in a shared registry, or invoking overridable methods during construction.

Another thread or callback can then access the object before all fields and invariants are initialized. Even final fields lose their normal initialization-safety protection for accesses through prematurely escaped references.

I avoid externally observable behavior during construction. Constructors should establish valid state, while a factory method or explicit lifecycle operation performs registration and asynchronous startup afterward. The handoff must also use an appropriate safe-publication mechanism. This separation is particularly important in dependency-injection frameworks, event-driven components and background workers.

### **2. The Gotcha**

The following operations can expose a partially constructed object:

```java
registry.register(this);
```

```java
executor.execute(this::process);
```

```java
new Thread(this::run).start();
```

```java
eventBus.subscribe(event -> handle(event));
```

A lambda or method reference can capture `this` implicitly.

### **3. Problematic Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class ConstructorEscapeProblem {

    static class PaymentProcessor {

        private final int batchSize;

        PaymentProcessor()
                throws InterruptedException {

            CountDownLatch observed =
                    new CountDownLatch(1);

            Thread worker = new Thread(() -> {
                try {
                    process();
                } finally {
                    observed.countDown();
                }
            });

            // Publishes this before initialization
            worker.start();

            try {
                observed.await();
            } finally {
                // Deliberately initialized too late
                batchSize = 100;
            }

            worker.join();
        }

        private void process() {
            System.out.println(
                    "Batch size: " + batchSize
            );
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        new PaymentProcessor();
    }
}
```

The latch deliberately coordinates the incorrect execution so that the worker reads the field before its constructor assignment.

### **4. Possible Output or Failure Scenario**

Under normal, uninterrupted execution:

```
Batch size: 0
```

Unlike many weak-memory examples, this particular failure is intentionally coordinated.

```mermaid
sequenceDiagram
    participant C as Constructing Thread
    participant P as PaymentProcessor
    participant W as Worker Thread
    C->>P: Allocate object
    C->>P: Begin constructor
    P->>W: Start thread with captured this
    W->>P: process()
    P-->>W: batchSize = 0
    W-->>C: Signal observation complete
    C->>P: batchSize = 100
    P-->>C: Constructor completes
```

The final field does not help because the worker accesses it before the constructor assigns it.

### **5. Corrected Java Code**

```java
import java.util.Objects;
import java.util.concurrent.*;

public final class PaymentProcessor {

    private final int batchSize;

    private PaymentProcessor(int batchSize) {

        if (batchSize <= 0) {
            throw new IllegalArgumentException();
        }

        this.batchSize = batchSize;
    }

    public static PaymentProcessor create(
            int batchSize) {

        // Construction completes before publication
        return new PaymentProcessor(batchSize);
    }

    public Future<?> submit(
            ExecutorService executor) {

        Objects.requireNonNull(executor);

        // Called only after construction
        return executor.submit(this::process);
    }

    private void process() {

        System.out.println(
                "Batch size: " + batchSize
        );
    }

    public static void main(String[] args)
            throws InterruptedException,
                   ExecutionException {

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        try {
            PaymentProcessor processor =
                    PaymentProcessor.create(100);

            processor.submit(executor).get();

        } finally {
            executor.shutdown();

            try {
                if (!executor.awaitTermination(
                        5, TimeUnit.SECONDS)) {
                    executor.shutdownNow();
                }
            } catch (InterruptedException e) {
                executor.shutdownNow();
                Thread.currentThread().interrupt();
                throw e;
            }
        }
    }
}
```

Expected output:

```
Batch size: 100
```

### **6. Why the Solution Works — JMM Proof**

The constructor no longer starts threads or publishes its own reference.

```mermaid
sequenceDiagram
    participant A as Application Thread
    participant P as PaymentProcessor
    participant E as Executor
    participant W as Worker
    A->>P: create(100)
    P->>P: Initialize final fields
    P-->>A: Fully constructed instance
    A->>E: Submit processor task
    E->>W: Execute task
    W->>P: Read batchSize
    P-->>W: 100
```

ExecutorService provides a documented memory-consistency guarantee: actions before task submission happen-before actions performed by the task.

Therefore:

\\[ ConstructorWrites \xrightarrow{hb} Submission \\]

\\[ Submission \xrightarrow{hb} TaskExecution \\]

By transitivity:

\\[ ConstructorWrites \xrightarrow{hb} WorkerReads \\]

### **7. Production Considerations and Trade-offs**

For Spring-managed components, constructor-based dependency injection should establish valid object state. Starting workers or registering callbacks should occur in an appropriate managed lifecycle phase.

| Lifecycle phase         | Responsibility                                 |
| ----------------------- | ---------------------------------------------- |
| Constructor             | Validate dependencies and establish invariants |
| Initialization callback | Local initialization after injection           |
| Managed startup         | Register listeners and start workers           |
| Readiness               | Accept traffic when dependencies are ready     |
| Managed shutdown        | Stop admission and terminate workers           |

Spring's `SmartLifecycle` can help manage startup and shutdown ordering. However, a lifecycle callback alone does not guarantee every external dependency is ready or make arbitrary publication safe.

A related constructor gotcha involves invoking overridable methods:

```java
class Parent {

    Parent() {
        initialize();
    }

    void initialize() {
    }
}

class Child extends Parent {

    private final String name = "ready";

    @Override
    void initialize() {
        System.out.println(name);
    }
}
```

Constructing `Child` can print `null` because the superclass constructor invokes the overridden method before the subclass field initializer executes.

This related initialization hazard can occur even without multiple threads.

### **8. Follow-up Interview Question**

**Question:** Does marking every field final prevent constructor escape?

**Answer:** No. Final-field initialization guarantees depend on proper construction. Publishing this prematurely can allow another thread to access fields before assignment or before the relevant constructor freeze semantics apply.

### **9. Key Takeaway**

**Construct valid objects first; publish, register and start them afterward.**

### **10. Authoritative References**

- [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [JLS §12.5 — Creation of New Class Instances](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html?utm_source=chatgpt.com#jls-12.5)
- [ExecutorService API — Memory Consistency Effects](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 3 — Sharing Objects.

# **Q019. What is the difference between a data race and a race condition, and what does DRF-SC guarantee?**

| Attribute          | Details                                              |
| ------------------ | ---------------------------------------------------- |
| Topic              | Data races, logical races and sequential consistency |
| Interview level    | Principal                                            |
| Question type      | JMM / Architecture / Code Review                     |
| Interview priority | Critical                                             |

### **1. Interview Answer — 60 Seconds**

A data race occurs when two conflicting accesses to the same variable, at least one being a write, are not ordered by happens-before. A race condition is a broader correctness problem where the outcome depends on an undesirable ordering or timing of operations.

A program can avoid data races while still containing logical race conditions. For example, separately atomic or synchronized operations may form an incorrect check-then-act workflow.

The Java Memory Model provides the data-race-free sequential-consistency guarantee: correctly synchronized programs have executions that appear sequentially consistent. However, sequential consistency does not guarantee that business invariants are preserved. I therefore verify both memory-level synchronization and operation-level atomicity, using linearizable operations, locks or database transactions according to the invariant's ownership boundary.

### **2. The Gotcha**

**Data-race freedom is necessary for many conventional synchronization designs, but it is not sufficient for business correctness.**

| Property                                 | Data race                         | Race condition              |
| ---------------------------------------- | --------------------------------- | --------------------------- |
| Scope                                    | Memory accesses                   | Logical operations          |
| Formal JMM definition                    | Yes                               | Broader engineering concept |
| Requires conflicting memory accesses     | Yes                               | Not necessarily             |
| Can occur with thread-safe APIs          | Depends on usage                  | Yes                         |
| Can occur across JVMs                    | Not as a single JVM JMM data race | Yes                         |
| Prevented by individually atomic methods | Not universally                   | No                          |

### **3. Problematic Java Code**

```java
public class BankAccountProblem {

    private int balance = 100;

    public synchronized int getBalance() {
        return balance;
    }

    private synchronized void debit(int amount) {
        balance -= amount;
    }

    public boolean withdraw(int amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException();
        }

        // Each method is synchronized,
        // but the workflow is not atomic.
        if (getBalance() >= amount) {

            debit(amount);

            return true;
        }

        return false;
    }
}
```

All accesses to `balance` are protected by the same monitor, assuming the object is properly constructed and published.

Nevertheless, the withdrawal workflow is incorrect.

### **4. Possible Output or Failure Scenario**

Initial balance:

```
100
```

Two threads concurrently withdraw 80.

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant A as Bank Account
    participant T2 as Thread 2
    T1->>A: getBalance()
    A-->>T1: 100
    T2->>A: getBalance()
    A-->>T2: 100
    T1->>A: debit(80)
    A-->>T1: Balance = 20
    T2->>A: debit(80)
    A-->>T2: Balance = -60
    Note over T1,T2: Data-race-free but business invariant violated
```

Both withdrawals return success.

Final balance:

```
-60
```

This execution is sequentially consistent and still incorrect.

### **5. Corrected Java Code**

```java
public class BankAccountSolution {

    private int balance = 100;

    public synchronized int getBalance() {
        return balance;
    }

    public synchronized boolean withdraw(
            int amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException();
        }

        if (balance < amount) {
            return false;
        }

        // Validation and mutation are atomic
        // relative to other same-monitor operations.
        balance -= amount;

        return true;
    }
}
```

A concurrent test harness:

```java
import java.util.concurrent.CountDownLatch;

public class BankAccountTest {

    public static void main(String[] args)
            throws InterruptedException {

        BankAccountSolution account =
                new BankAccountSolution();

        CountDownLatch start =
                new CountDownLatch(1);

        Runnable task = () -> {

            try {
                start.await();

                System.out.println(
                        account.withdraw(80)
                );

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);

        t1.start();
        t2.start();

        start.countDown();

        t1.join();
        t2.join();

        if (account.getBalance() != 20) {
            throw new AssertionError(
                    "Unexpected balance"
            );
        }
    }
}
```

Assuming normal execution, exactly one withdrawal succeeds and the final balance is 20.

### **6. Why the Solution Works — JMM Proof**

The corrected method protects both validation and mutation under the same monitor acquisition.

```mermaid
flowchart TD
    Lock["Acquire account monitor"] --> Check{"Balance sufficient?"}
    Check -->|Yes| Debit["Debit amount"] --> Success["Return success"]
    Check -->|No| Failure["Return failure"]
    Success --> Unlock["Release monitor"]
    Failure --> Unlock
```

The invariant is:

\\[ balance \geq 0 \\]

For any valid withdrawal amount \\(a > 0\\):

\\[ balance \geq a \\]

Therefore:

\\[ balance' = balance-a \geq 0 \\]

Because the validation and mutation occur in one critical section, another withdrawal cannot invalidate the precondition between them.

### **DRF-SC guarantee**

The Java Memory Model states that correctly synchronized programs exhibit behavior that appears sequentially consistent.

A sequentially consistent execution has a global order of actions that is consistent with each thread's program order, with reads observing the appropriate preceding writes in that order.

The important distinction is:

\\[ \text{Data-race freedom} \not\Rightarrow \text{Business correctness} \\]

The original account implementation is an example: its synchronized method executions can be placed in a valid sequential order, but that order violates the withdrawal invariant.

### **7. Production Considerations and Trade-offs**

For a single JVM, synchronizing the complete operation is sufficient for this simple account.

For a distributed banking or inventory system, use the authoritative data store to protect the invariant.

Example PostgreSQL-style conditional update:

```sql
UPDATE account
SET balance = balance - :amount
WHERE account_id = :accountId
  AND balance >= :amount;
```

The application must validate that the amount is positive and inspect the affected-row count.

| Updated rows | Meaning                                 |
| ------------ | --------------------------------------- |
| 1            | Conditional debit succeeded             |
| 0            | Account missing or insufficient balance |

A complete financial workflow additionally requires appropriate transaction boundaries, idempotency, auditability, ledger consistency and error classification.

```mermaid
flowchart LR
    A["Service Instance A"] --> Database["Authoritative Database"]
    B["Service Instance B"] --> Database
    Database --> Update["Atomic conditional update"]
```

Local Java locks do not protect invariants shared across independent service replicas.

### **8. Follow-up Interview Question**

**Question:** Is a program that uses only AtomicInteger operations automatically free of race conditions?

**Answer:** No. Individual AtomicInteger operations provide their documented atomicity guarantees, but multiple operations can still form an invalid check-then-act sequence. Atomicity must cover the complete business state transition.

### **9. Key Takeaway**

**Memory-level thread safety and business-level invariant correctness are different properties.**

### **10. Authoritative References**

- [JLS §17.4.3 — Programs and Program Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.3)
- [JLS §17.4.5 — Happens-before Order and Correct Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- *Java Concurrency in Practice*, Chapter 2 — Thread Safety.

# **Q020. Can non-volatile long and double accesses tear, and how does the JMM differ from physical CPU memory behavior?**

| Attribute          | Details                                                        |
| ------------------ | -------------------------------------------------------------- |
| Topic              | Non-atomic 64-bit access, tearing and specification guarantees |
| Interview level    | Staff / Principal                                              |
| Question type      | JVM Internals / Gotcha                                         |
| Interview priority | Very High                                                      |

### **1. Interview Answer — 60 Seconds**

Yes. The Java Language Specification permits ordinary non-volatile long and double accesses to be treated as two separate 32-bit operations. Consequently, a concurrent reader may theoretically observe a torn value containing parts of different writes.

Many modern 64-bit JVM implementations provide atomic ordinary 64-bit accesses in practice, but portable Java code should distinguish implementation behavior from specification guarantees. Declaring long or double volatile guarantees atomic reads and writes together with volatile memory semantics.

However, volatile does not make compound operations such as increment atomic. For atomic numeric updates, I use AtomicLong or another appropriate synchronization mechanism. I also distinguish 64-bit tearing from word tearing between adjacent variables, which the Java Memory Model prohibits for ordinary independently addressable fields and array elements.

### **2. The Gotcha**

The following statement is not universally guaranteed by the Java specification:

> All primitive variable reads and writes are atomic.

| Java type        | Ordinary read/write atomicity guaranteed? |
| ---------------- | ----------------------------------------- |
| boolean          | Yes                                       |
| byte             | Yes                                       |
| short            | Yes                                       |
| char             | Yes                                       |
| int              | Yes                                       |
| float            | Yes                                       |
| Object reference | Yes                                       |
| long             | Not universally                           |
| double           | Not universally                           |
| volatile long    | Yes                                       |
| volatile double  | Yes                                       |

Atomic reads and writes still do not independently guarantee cross-thread visibility.

### **3. Problematic Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class LongTearingProblem {

    private static final long VALUE_A =
            0xAAAAAAAAAAAAAAAAL;

    private static final long VALUE_B =
            0x5555555555555555L;

    private long value = VALUE_A;

    public static void main(String[] args)
            throws InterruptedException {

        LongTearingProblem state =
                new LongTearingProblem();

        CountDownLatch start =
                new CountDownLatch(1);

        Thread writer = new Thread(() -> {

            try {
                start.await();

                for (int i = 0; i < 1_000_000; i++) {
                    state.value = VALUE_A;
                    state.value = VALUE_B;
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread reader = new Thread(() -> {

            try {
                start.await();

                for (int i = 0; i < 1_000_000; i++) {

                    long observed = state.value;

                    if (observed != VALUE_A
                            && observed != VALUE_B) {

                        System.out.printf(
                                "Unexpected value: %016X%n",
                                observed
                        );

                        return;
                    }
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        writer.start();
        reader.start();

        start.countDown();

        writer.join();
        reader.join();
    }
}
```

### **4. Possible Output or Failure Scenario**

The following diagram illustrates a theoretically permitted torn read of a non-volatile long.

Editable Mermaid representation:

```mermaid
flowchart TD
    A["Value A: AAAAAAAAAAAAAAAA"] --> High["High bits: AAAAAAAA"]
    B["Value B: 5555555555555555"] --> Low["Low bits: 55555555"]
    High --> Torn["Torn value: AAAAAAAA55555555"]
    Low --> Torn
```

Theoretically permitted mixed values include:

```
AAAAAAAA55555555
55555555AAAAAAAA
```

On modern 64-bit HotSpot configurations, this demonstration may never produce a torn value. That does not change the specification-level portability concern.

### **5. Corrected Java Code**

```java
public class VolatileLongSolution {

    private volatile long value =
            0xAAAAAAAAAAAAAAAAL;

    public void update(long next) {
        value = next;
    }

    public long read() {
        return value;
    }
}
```

For atomic arithmetic updates:

```java
import java.util.concurrent.atomic.AtomicLong;

public class AtomicSequenceGenerator {

    private final AtomicLong sequence =
            new AtomicLong();

    public long next() {
        return sequence.incrementAndGet();
    }

    public long current() {
        return sequence.get();
    }
}
```

This sequence generator is local to the object/JVM and does not guarantee uniqueness across service instances, restarts or numeric overflow.

### **6. Why the Solution Works — JMM Proof**

JLS §17.7 explicitly permits non-volatile long and double accesses to be treated as two separate 32-bit operations.

It also specifies that volatile long and double reads and writes are atomic.

For the corrected volatile implementation:

- Each write is an indivisible 64-bit write.
- Each read observes a complete value rather than a mixture of separate writes.
- Volatile accesses participate in the relevant synchronization order.

```mermaid
flowchart TD
    A["Complete volatile write of Value A"] --> Read["Volatile read"]
    B["Complete volatile write of Value B"] --> Read
    Read --> Observe["Observe complete A or B"]
    Observe --> Forbidden["Mixed 32-bit value forbidden"]
```

The actual value observed depends on synchronization order and other relevant actions.

For `AtomicLong.incrementAndGet()`, the entire read-modify-write operation is atomic, which is stronger than separate volatile reads and writes.

### **7. Production Considerations and Trade-offs**

#### **Distinguish tearing, word tearing and false sharing**

| Concept        | Description                                                          | Correctness impact                               |
| -------------- | -------------------------------------------------------------------- | ------------------------------------------------ |
| 64-bit tearing | Reading mixed parts of different 64-bit writes                       | Potential incorrect value                        |
| Word tearing   | Updating one variable unintentionally modifies an adjacent variable  | Prohibited by Java's ordinary variable semantics |
| False sharing  | Independent variables share a cache line and cause coherence traffic | Primarily performance                            |
| Lost update    | Concurrent read-modify-write operations overwrite each other         | Incorrect state                                  |

Java requires distinct fields and array elements to be treated as distinct variables. An update to one ordinary byte-array element must not corrupt a neighboring element.

False sharing is different: independent writes remain logically correct but can suffer cache-line contention.

```mermaid
flowchart TD
    T1["Thread 1"] -->|Updates A| A
    T2["Thread 2"] -->|Updates B| B
    subgraph CacheLine["One CPU Cache Line"]
        A["Counter A"]
        B["Counter B"]
    end
    CacheLine --> Traffic["Cache coherence traffic"] --> Throughput["Potential throughput degradation"]
```

False sharing will be examined in detail in Q141.

For production code:

| Requirement                            | Preferred approach                                      |
| -------------------------------------- | ------------------------------------------------------- |
| Publish a 64-bit timestamp             | volatile long                                           |
| Atomic sequence update                 | AtomicLong                                              |
| High-contention metrics                | LongAdder                                               |
| Concurrent floating-point accumulation | DoubleAdder, where approximate snapshots are acceptable |
| Multiple related numeric fields        | Lock or immutable aggregate                             |
| Specialized memory access              | VarHandle with documented semantics                     |

### **8. Follow-up Interview Question**

**Question:** If volatile long reads and writes are atomic, is `volatile long sequence; sequence++;` thread-safe?

**Answer:** No. The read and write are individually atomic, but increment is a compound read-modify-write operation. Concurrent threads can read the same previous value and overwrite each other's updates. Use AtomicLong.incrementAndGet() or an appropriate lock.

### **9. Key Takeaway**

**Distinguish Java specification guarantees from hardware behavior, and individual access atomicity from compound-operation atomicity.**

### **10. Authoritative References**

- [JLS §17.6 — Word Tearing](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.6)
- [JLS §17.7 — Non-atomic Treatment of double and long](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.7)
- [AtomicLong API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html?utm_source=chatgpt.com)
- [LongAdder API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)

# **Batch 2 — Java Memory Model Revision Cheat Sheet**

## **Top 10 gotchas**

| Question | Incorrect assumption                                | Correct engineering principle                                 |
| -------- | --------------------------------------------------- | ------------------------------------------------------------- |
| Q011     | Source-code order guarantees global execution order | Unsynchronized executions need not be sequentially consistent |
| Q012     | A polling loop always reloads a field               | The JIT may legally reuse ordinary field values               |
| Q013     | Memory barriers flush CPU caches                    | Barriers constrain memory ordering                            |
| Q014     | Any synchronized block provides visibility          | Synchronization must establish the correct relationship       |
| Q015     | Volatile publishes all nearby writes                | Publication covers preceding actions in the relevant chain    |
| Q016     | Final fields make objects thread-safe               | Final provides special initialization guarantees              |
| Q017     | Constructor completion guarantees publication       | Construction and publication are separate concerns            |
| Q018     | Starting workers in constructors is safe            | Constructor escape can expose incomplete state                |
| Q019     | Data-race-free means logically correct              | Business invariants require operation-level correctness       |
| Q020     | All primitive accesses are atomic                   | Ordinary long/double accesses have specification exceptions   |

## **JMM synchronization guarantee matrix**

| Mechanism           | Visibility                                      | Atomic update                | Mutual exclusion                     | Ordering                  |
| ------------------- | ----------------------------------------------- | ---------------------------- | ------------------------------------ | ------------------------- |
| Plain field         | No guarantee                                    | Access only, subject to type | No                                   | Limited                   |
| final field         | Initialization safety                           | Access only                  | No                                   | Special final-field rules |
| volatile field      | Yes                                             | Individual access            | No                                   | Yes                       |
| AtomicInteger       | Yes                                             | Yes                          | No conventional lock required by API | Yes                       |
| AtomicReference     | Yes                                             | Reference update             | No conventional lock required by API | Yes                       |
| synchronized        | Yes                                             | Protected critical section   | Yes                                  | Yes                       |
| ReentrantLock       | Yes                                             | Protected critical section   | Yes                                  | Yes                       |
| Thread.start()      | Pre-start state                                 | No                           | No                                   | Yes                       |
| Thread.join()       | Completed thread actions                        | No                           | No                                   | Yes                       |
| CountDownLatch      | Relevant pre-countDown actions                  | Latch state only             | No                                   | Yes                       |
| Future.get()        | Completed computation actions                   | No                           | No                                   | Yes                       |
| Executor submission | Pre-submission state                            | No                           | No                                   | Yes                       |
| Full fence alone    | Ordering constraint, not standalone publication | No                           | No                                   | Yes                       |

The guarantees apply under each mechanism's documented conditions. For example, a timed wait that expires without successful completion may not provide the same completion-related memory guarantees.

## **JMM correctness decision tree**

```mermaid
flowchart TD
    Shared{"State shared across threads?"} -->|No| Confine["Thread confinement"]
    Shared -->|Yes| Immutable{"Can state be immutable?"}
    Immutable -->|Yes| SafePublish["Final fields and safe publication"]
    Immutable -->|No| Scope{"Shared across JVM instances?"}
    Scope -->|Yes| Transaction["Database transaction or distributed protocol"]
    Scope -->|No| Local["JVM-local synchronization"]
    Local --> State{"Independent state or compound invariant?"}
    State -->|Independent publication| Volatile["volatile"]
    State -->|Atomic single-value update| Atomic["Atomic class"]
    State -->|Compound invariant| Lock["Lock or immutable aggregate CAS"]
    SafePublish --> Verify["Verify publication protocol"]
    Volatile --> Verify
    Atomic --> Verify
    Lock --> Verify
    Verify --> Proof["Construct happens-before proof"] --> Validate["Validate invariants and failure behavior"]
    Confine --> Validate
    Transaction --> Validate
```

## **Principal Engineer — Happens-before review framework**

When reviewing concurrent Java code, apply these seven checks:

| Step                    | Review question                                                             |
| ----------------------- | --------------------------------------------------------------------------- |
| 1. State ownership      | Which threads can access each mutable variable?                             |
| 2. Conflicting accesses | Can concurrent reads and writes conflict?                                   |
| 3. Publication          | How does the object reference cross thread boundaries?                      |
| 4. Synchronization      | Which exact operation establishes happens-before?                           |
| 5. Invariants           | Is the complete business state transition atomic?                           |
| 6. Progress             | Can the algorithm deadlock, starve or spin indefinitely?                    |
| 7. Verification         | What specification, stress test or diagnostic evidence supports the design? |

A useful mental model is:

\\[ \text{Concurrent correctness} = \text{Safety} + \text{Liveness} + \text{Invariant preservation} \\]

Performance optimization should follow correctness, not replace it.

# **Batch 2 — Interview Self-Assessment**

### **Java Memory Model readiness**

## **0/12**

Explain why the store-buffering both-zero outcome is permitted.

Prove why two volatile fields forbid that outcome.

Explain how JIT optimization can affect a non-volatile polling loop.

Distinguish memory barriers from CPU cache flushing.

Identify monitor-identity synchronization bugs.

Construct a volatile publication happens-before proof.

Explain final-field freeze semantics and their limitations.

Distinguish construction from safe publication.

Identify explicit and implicit constructor escape.

Distinguish data races from logical race conditions.

Explain the DRF-SC guarantee and its limitations.

Distinguish 64-bit tearing, word tearing and false sharing.

Mark each topic complete when you can explain its specification guarantees, demonstrate the failure and defend the corrected design during an interview\.Reset assessment

# **Batch 2 — Completion Report**

### **Overall curriculum progress**

Batch 2 complete

# **20 / 150**

13.33% of the complete interview curriculum

Completed batches

# **2 / 15**

Remaining questions

# **130**

Problem–solution examples

# **40+**

Follow-up questions

# **20**

**Module 1 — Thread Fundamentals**

Q001–Q008 · 8/8 completed

**Module 2 — Java Memory Model**

Q009–Q020 · 12/12 completed

**Module 3 — Race Conditions and Atomicity**

Q021–Q030 · Upcoming

## **Verification and limitations**

All ten questions follow the established master index and include the requested interview answers, problematic implementations, corrected implementations, technical explanations, production considerations and authoritative reference links.

The examples and JMM proofs have been reviewed conceptually, but the code has not been compiled, executed, benchmarked or validated using JCStress in this session. Official reference links are supplied without live retrieval. Hardware diagrams are simplified explanatory models, not verified HotSpot machine-code traces.

# **Next Batch — Q021–Q030**

## **Race Conditions, Atomicity and Visibility**

| ID   | Upcoming interview question                                                     |
| ---- | ------------------------------------------------------------------------------- |
| Q021 | Why does count++ lose updates under concurrent execution?                       |
| Q022 | Why is checking a balance before withdrawing money not thread-safe?             |
| Q023 | Can individually atomic reads and writes form a non-atomic operation?           |
| Q024 | Why does composing thread-safe methods not guarantee a thread-safe workflow?    |
| Q025 | When does thread confinement eliminate synchronization requirements?            |
| Q026 | Why are mutable fields in singleton Spring services dangerous?                  |
| Q027 | Does a final collection reference make the collection immutable?                |
| Q028 | Can exposing internal mutable state break a thread-safe class?                  |
| Q029 | Why can't two AtomicInteger fields automatically preserve a business invariant? |
| Q030 | How do TOCTOU races affect distributed inventory reservation?                   |

The next batch moves from JVM memory-model fundamentals into **practical enterprise concurrency correctness**, including Spring Boot singleton services, financial transactions, inventory reservation, shared-state invariants and distributed race conditions.

Continue — Batch 3: Race Conditions and Atomicity&#x20;
