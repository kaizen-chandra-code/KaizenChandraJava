# **Batch 7 — Atomic Classes, CAS and Lock-Free Algorithms**

**Java Multithreading and Concurrency — Top 150 Interview Gotchas**

This batch moves from lock-based synchronization to atomic state transitions, optimistic concurrency, nonblocking algorithms, memory-ordering semantics and distributed consistency boundaries.

The emphasis is on understanding not only how atomic APIs work, but also when they are appropriate, what correctness guarantees they provide, and where their performance or scalability assumptions break down.

| Attribute            | Details                                               |
| -------------------- | ----------------------------------------------------- |
| Batch                | 7 of 15                                               |
| Question range       | Q061–Q070                                             |
| Module               | Atomic Classes and CAS                                |
| Target Java versions | Java 17 and Java 21                                   |
| Interview level      | Senior / Staff / Principal Engineer                   |
| Primary focus        | Atomicity, linearizability, JMM, nonblocking progress |
| Architecture focus   | JVM-local versus distributed atomicity                |
| Diagram format       | Standard editable fenced Mermaid                      |

## **Batch 7 — Question Index**

| ID   | Interview question                                                                            | Difficulty |
| ---- | --------------------------------------------------------------------------------------------- | ---------- |
| Q061 | How does compare-and-set provide atomic updates without conventional mutual exclusion?        | Expert     |
| Q062 | Why can a CAS retry loop perform worse than locking under heavy contention?                   | Expert     |
| Q063 | What is the ABA problem, and why can a successful CAS still be logically incorrect?           | Expert     |
| Q064 | Why does an AtomicInteger get() followed by set() still introduce a race?                     | Advanced   |
| Q065 | Can AtomicLong generate globally unique identifiers across JVM instances and restarts?        | Advanced   |
| Q066 | How can AtomicReference atomically update an immutable aggregate containing multiple fields?  | Expert     |
| Q067 | How does AtomicStampedReference mitigate ABA, and what limitations remain?                    | Expert     |
| Q068 | Why is LongAdder better for some metrics but unsuitable for strict sequence generation?       | Expert     |
| Q069 | Why must AtomicReference.updateAndGet() functions be free of externally visible side effects? | Expert     |
| Q070 | How do VarHandle access modes differ, and why doesn't CAS alone guarantee wait-free progress? | Expert     |

## **Foundational distinctions**

Before examining individual questions, distinguish these four independent correctness properties.

| Property           | Meaning                                                                                                                 |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Atomicity          | An operation is indivisible with respect to relevant concurrent observations.                                           |
| Visibility         | One thread can observe another thread's writes under the applicable memory-model guarantees.                            |
| Linearizability    | Each operation appears to take effect at a single point between invocation and response, respecting real-time ordering. |
| Progress guarantee | Describes whether and under what conditions concurrent operations eventually complete.                                  |

An atomic instruction does not automatically make an entire algorithm linearizable, lock-free, wait-free or correct with respect to business invariants.

# **Q061. How does compare-and-set provide atomic updates without conventional mutual exclusion?**

| Attribute          | Details                                         |
| ------------------ | ----------------------------------------------- |
| Topic              | CAS, atomic read-modify-write and linearization |
| Difficulty         | Expert                                          |
| Interview level    | Staff / Principal                               |
| Question type      | Conceptual / Code Review / JMM                  |
| Java version       | Java 17/21                                      |
| Interview priority | Critical                                        |

## **1. Interview Answer — 60 Seconds**

Compare-and-set, or CAS, performs an atomic conditional update: it compares a memory location with an expected value and replaces it with a new value only if the comparison succeeds.

Unlike conventional mutual exclusion, competing threads do not need to acquire an application-level lock before attempting the update. Each thread calculates a candidate state, attempts CAS and retries if another thread changed the state first.

The successful CAS is typically the linearization point of the operation. Java's strong atomic compareAndSet operations also provide volatile-style memory-ordering guarantees.

However, CAS protects only the targeted state transition. It does not automatically protect multiple independent variables, external side effects or guarantee bounded retries. I use CAS for small, retry-safe state transitions where contention and complexity justify it.

## **2. The Gotcha**

Developers frequently confuse atomic reads and writes with atomic read-modify-write operations.

```java
volatile int counter;

counter++;
```

Although the volatile field provides visibility and ordering, incrementing it involves three logical operations:

```
Read current value
Calculate next value
Write next value
```

Another thread can intervene between those operations.

CAS instead implements a conditional transition:

\\[ CAS(V,E,N)= \begin{cases} V\leftarrow N,\ true & V=E\\\ false & V\ne E \end{cases} \\]

Where:

- \\(V\\): Current value.
- \\(E\\): Expected value.
- \\(N\\): Proposed new value.

The comparison and conditional update occur atomically.

## **3. Problematic Java Code**

```java
public final class VolatileCounter {

    private volatile int count;

    public int increment() {

        return ++count;
    }

    public int get() {

        return count;
    }
}
```

The volatile declaration does not make `++count` an atomic compound operation.

## **4. Possible Output or Failure Scenario**

Initial value:

```
count = 0
```

Two threads increment concurrently.

| Step | Thread A     | Thread B     | Shared count |
| ---- | ------------ | ------------ | ------------ |
| 1    | Reads 0      | —            | 0            |
| 2    | —            | Reads 0      | 0            |
| 3    | Calculates 1 | —            | 0            |
| 4    | —            | Calculates 1 | 0            |
| 5    | Writes 1     | —            | 1            |
| 6    | —            | Writes 1     | 1            |

Expected final count:

```
2
```

Permitted incorrect result:

```
1
```

One increment is lost despite the volatile memory semantics.

## **5. Corrected Java Code**

### **Solution A — Explicit CAS retry loop**

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class CasCounter {

    private final AtomicInteger count =
            new AtomicInteger();

    public int increment() {

        for (;;) {

            int current = count.get();

            int next = Math.incrementExact(current);

            if (count.compareAndSet(current, next)) {

                return next;
            }

            Thread.onSpinWait();
        }
    }

    public int get() {

        return count.get();
    }
}
```

`Math.incrementExact()` makes integer overflow an explicit failure rather than silently wrapping.

`Thread.onSpinWait()` is an optional processor hint. It does not establish synchronization, guarantee fairness or introduce a bounded retry policy.

### **Solution B — Prefer the built-in atomic operation**

When wraparound is acceptable:

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class AtomicCounter {

    private final AtomicInteger count =
            new AtomicInteger();

    public int increment() {

        return count.incrementAndGet();
    }

    public int get() {

        return count.get();
    }
}
```

When checked overflow is required:

```java
public int increment() {

    return count.updateAndGet(Math::incrementExact);
}
```

Prefer the built-in operation unless the domain requires a custom conditional transition.

## **6. Why the Solution Works — CAS Linearizability and JMM Proof**

### **Representative CAS interleaving**

```mermaid
sequenceDiagram
    participant A as Thread A
    participant C as AtomicInteger
    participant B as Thread B
    A->>C: get()
    C-->>A: 0
    B->>C: get()
    C-->>B: 0
    A->>C: compareAndSet(0, 1)
    C-->>A: true
    Note over A: A linearizes at successful CAS
    B->>C: compareAndSet(0, 1)
    C-->>B: false
    B->>C: get()
    C-->>B: 1
    B->>C: compareAndSet(1, 2)
    C-->>B: true
    Note over B: B linearizes at successful CAS
```

### **A. Linearization proof**

For every successful increment operation, define its linearization point as the successful CAS.

At that point:

\\[ S\_{new}=S\_{old}+1 \\]

The atomic comparison ensures the state used to calculate the candidate is still the expected state when the update occurs.

For \\(n\\) successful increments, assuming no overflow and no other modifications:

\\[ S\_{final}=S\_{initial}+n \\]

Failed CAS attempts do not modify the counter.

### **B. JMM publication proof**

For a strong CAS with volatile memory effects, a successful update can publish preceding ordinary writes.

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class CasPublication {

    private int payload;

    private final AtomicInteger state =
            new AtomicInteger(0);

    // Single publisher.
    public void publish() {

        payload = 42;

        state.compareAndSet(0, 1);
    }

    public int readIfPublished() {

        return state.get() == 1
                ? payload
                : -1;
    }
}
```

Under the stated single-publisher, one-shot protocol:

\\[ Write(payload) \xrightarrow{po} CAS\_{release} \xrightarrow{sw} Get\_{acquire} \xrightarrow{po} Read(payload) \\]

Where `po` means program order and `sw` means synchronizes-with.

By transitivity:

\\[ Write(payload)\xrightarrow{hb}Read(payload) \\]

The payload must not subsequently be mutated without another appropriate synchronization protocol.

### **C. Specification versus implementation**

| Layer                 | Responsibility                                                    |
| --------------------- | ----------------------------------------------------------------- |
| Java atomic API       | Atomic conditional update and documented memory effects           |
| JVM/JIT               | Implements or intrinsifies the operation                          |
| CPU architecture      | Supplies appropriate atomic instructions or instruction sequences |
| Application algorithm | Preserves business invariants and progress properties             |

CAS may map to hardware compare-and-exchange instructions, load-linked/store-conditional sequences or other implementation mechanisms.

The Java specification does not require a particular machine instruction.

## **7. Production Considerations and Trade-offs**

CAS is particularly useful for:

- Atomic counters and sequence values.
- Immutable aggregate replacement.
- One-time initialization.
- State-machine transitions.
- Concurrent data-structure algorithms.

### **Spring Boot example — JVM-local lifecycle transition**

```java
import org.springframework.stereotype.Service;

import java.util.concurrent.atomic.AtomicReference;

@Service
public final class LocalLifecycleService {

    public enum State {

        NEW,
        STARTING,
        RUNNING,
        STOPPING,
        STOPPED
    }

    private final AtomicReference<State> state =
            new AtomicReference<>(State.NEW);

    public boolean beginStart() {

        return state.compareAndSet(
                State.NEW,
                State.STARTING
        );
    }

    public boolean markRunning() {

        return state.compareAndSet(
                State.STARTING,
                State.RUNNING
        );
    }

    public boolean beginStop() {

        return state.compareAndSet(
                State.RUNNING,
                State.STOPPING
        );
    }

    public boolean markStopped() {

        return state.compareAndSet(
                State.STOPPING,
                State.STOPPED
        );
    }

    public State currentState() {

        return state.get();
    }
}
```

```mermaid
stateDiagram-v2
    NEW --> STARTING: Successful CAS
    STARTING --> RUNNING: Successful CAS
    RUNNING --> STOPPING: Successful CAS
    STOPPING --> STOPPED: Successful CAS
```

This demonstrates legal local state transitions. A complete lifecycle implementation also requires startup failure, shutdown failure, resource cleanup and cancellation handling.

A successful transition to `STARTING` does not guarantee that the subsequent initialization succeeds.

### **Distributed boundary**

A JVM-local CAS cannot coordinate the lifecycle state of multiple service replicas.

Distributed equivalents include conditional database updates, DynamoDB conditional expressions and version-checked writes in authoritative storage.

## **8. Follow-up Interview Questions**

**Question:** Is a failed strong CAS a spurious failure?

**Answer:** No. Strong compareAndSet fails when the expected value does not match the value observed during the atomic operation. Weak CAS variants may additionally fail spuriously.

**Question:** Does using CAS automatically make an algorithm lock-free?

**Answer:** No. Progress depends on the entire algorithm, including retry behavior, allocation, callbacks, dependencies and the underlying atomic implementation.

## **9. Key Takeaway**

**CAS makes a conditional state transition atomic; the surrounding algorithm must still establish correctness, visibility and progress.**

## **10. Authoritative References**

- [Java 21 AtomicInteger API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html?utm_source=chatgpt.com)
- [Java 21 AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [Java 21 VarHandle API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/VarHandle.html?utm_source=chatgpt.com)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- Herlihy and Wing, *Linearizability: A Correctness Condition for Concurrent Objects*, 1990.

# **Q062. Why can a CAS retry loop perform worse than locking under heavy contention?**

| Attribute          | Details                                                 |
| ------------------ | ------------------------------------------------------- |
| Topic              | CAS contention, retry amplification and cache coherence |
| Difficulty         | Expert                                                  |
| Interview level    | Staff / Principal                                       |
| Question type      | Performance / JVM Internals / Architecture              |
| Java version       | Java 17/21                                              |
| Interview priority | Critical                                                |

## **1. Interview Answer — 60 Seconds**

CAS avoids conventional lock acquisition, but it does not eliminate contention over shared memory.

When many threads repeatedly update the same atomic variable, they compete for ownership of the underlying cache line. One thread succeeds while others may fail, reload the state, recalculate their candidate values and retry.

Under heavy contention, these failed attempts introduce CPU consumption, cache-coherence traffic and potentially significant allocation overhead when immutable objects are being replaced.

A blocking lock can perform better when it parks waiting threads instead of allowing continuous speculative work.

I choose between atomic operations, locks, striped counters and partitioned state based on the required consistency guarantees, critical-section complexity, contention distribution and measured throughput and latency rather than assuming lock-free means faster.

## **2. The Gotcha**

The following statements are not equivalent:

```
Lock-free.
Contention-free.
Wait-free.
CPU-efficient.
High-throughput.
Low-latency.
```

A lock-free algorithm can consume substantial CPU while delivering relatively poor throughput.

Consider 100 threads attempting to update one AtomicReference. If all observe the same original reference, only one can successfully install a different replacement using that expected reference before an intervening change.

The other threads may have to discard their speculative results.

### **Contention amplification**

Define:

\\[ A=S+F \\]

Where:

- \\(A\\): Total CAS attempts.
- \\(S\\): Successful CAS attempts.
- \\(F\\): Failed CAS attempts.

The retry amplification factor is:

\\[ R=\frac{A}{S} \\]

For 100 successful updates and 900 failed attempts:

\\[ R=\frac{1000}{100}=10 \\]

Each committed update requires ten attempts on average in this hypothetical example.

## **3. Problematic Java Code**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.concurrent.atomic.AtomicReference;

public final class CasSnapshotRegistry {

    private final AtomicReference<List<String>> entries =
            new AtomicReference<>(List.of());

    public void register(String entry) {

        Objects.requireNonNull(entry);

        for (;;) {

            List<String> current = entries.get();

            // Expensive speculative computation.
            List<String> candidate =
                    new ArrayList<>(current);

            candidate.add(entry);

            List<String> immutable =
                    List.copyOf(candidate);

            if (entries.compareAndSet(current, immutable)) {

                return;
            }

            // Every failed CAS discards the copied state.
        }
    }

    public List<String> snapshot() {

        return entries.get();
    }
}
```

This code can be correct with respect to append operations and immutable snapshots.

The problem is its potentially expensive behavior under concurrent writes to a growing list.

## **4. Possible Output or Failure Scenario**

Assume four threads append concurrently.

```mermaid
sequenceDiagram
    participant A as Writer A
    participant B as Writer B
    participant C as Writer C
    participant D as Writer D
    participant R as AtomicReference
    A->>R: Read snapshot S0
    B->>R: Read snapshot S0
    C->>R: Read snapshot S0
    D->>R: Read snapshot S0
    Note over A,D: All independently copy S0
    A->>R: CAS S0 to S1
    R-->>A: Success
    B->>R: CAS S0 to S2
    R-->>B: Failure
    C->>R: CAS S0 to S3
    R-->>C: Failure
    D->>R: CAS S0 to S4
    R-->>D: Failure
    Note over B,D: Discard candidates and retry
```

Possible operational effects include increased CPU utilization, allocation rate, garbage collection activity and p99 latency.

There is no guaranteed numerical slowdown. It depends on workload, hardware, JVM implementation and contention.

## **5. Corrected Java Code**

### **Solution A — Serialize expensive writers, retain inexpensive readers**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.concurrent.locks.ReentrantLock;

public final class SnapshotRegistry {

    private final ReentrantLock writerLock =
            new ReentrantLock();

    private volatile List<String> snapshot =
            List.of();

    public void register(String entry)
            throws InterruptedException {

        Objects.requireNonNull(entry);

        writerLock.lockInterruptibly();

        try {

            List<String> updated =
                    new ArrayList<>(snapshot);

            updated.add(entry);

            snapshot = List.copyOf(updated);

        } finally {

            writerLock.unlock();
        }
    }

    public List<String> snapshot() {

        return snapshot;
    }
}
```

This hybrid design provides:

- Serialized writers.
- No writer-side CAS retry amplification.
- Nonblocking immutable snapshot reads.
- Safe publication through the volatile reference.

It still incurs O(N) copying per write. For write-heavy workloads, redesigning the representation may be necessary.

### **Solution B — Use a striped counter for statistical aggregation**

```java
import java.util.concurrent.atomic.LongAdder;

public final class RequestMetrics {

    private final LongAdder requests =
            new LongAdder();

    public void recordRequest() {

        requests.increment();
    }

    public long totalRequests() {

        return requests.sum();
    }
}
```

This is appropriate when a strict atomic snapshot is unnecessary.

It is not a replacement for sequence generation or admission control.

## **6. Why the Solution Works — Cache Coherence and Synchronization**

### **A. Single-location contention**

```mermaid
flowchart TD
    core1["CPU core 1"] --> line["Shared atomic cache line"]
    core2["CPU core 2"] --> line
    core3["CPU core 3"] --> line
    core4["CPU core 4"] --> line
    line --> coherence["Cache coherence protocol"]
    coherence --> exclusive["Exclusive modification ownership"]
    exclusive --> success["One successful conditional transition"]
    exclusive --> contention["Competing attempts may fail"]
```

Modern cache-coherent processors coordinate access to shared cache lines. Contended atomic modifications can require ownership transfers and invalidation traffic.

The exact behavior varies across x86-64, AArch64 and other platforms.

CAS does not necessarily lock the entire memory bus, and a failed CAS does not necessarily generate identical coherence traffic on every architecture.

### **B. Speculative work cost**

For an operation with candidate computation cost \\(C\\), CAS attempt cost \\(M\\) and average attempt count \\(R\\):

\\[ T\_{CAS}\approx R(C+M) \\]

For serialized writers:

\\[ T\_{Lock}\approx W+L+C \\]

Where \\(W\\) is acquisition waiting and \\(L\\) represents locking overhead.

These equations are simplified analytical models, not benchmark predictions.

When \\(C\\) is expensive and \\(R\\) grows, serializing writers may avoid considerable wasted computation.

### **C. JMM proof for the hybrid design**

Writer-to-writer ordering:

\\[ Mutation_A \xrightarrow{po} Unlock_A \xrightarrow{hb} Lock_B \xrightarrow{po} Mutation_B \\]

Writer-to-reader publication:

\\[ ConstructImmutableSnapshot \xrightarrow{po} VolatileWrite \xrightarrow{sw} VolatileRead \\]

Readers observe a safely published immutable list.

Because all writers use the same private lock, concurrent append operations cannot overwrite one another's changes.

## **7. Production Considerations and Trade-offs**

| Strategy                    | Best suited for                 | Main limitation                  |
| --------------------------- | ------------------------------- | -------------------------------- |
| AtomicLong                  | Small exact atomic updates      | Shared-location contention       |
| Explicit CAS loop           | Custom conditional transitions  | Unbounded retries                |
| ReentrantLock               | Complex serialized mutations    | Waiting and scheduling overhead  |
| Volatile immutable snapshot | Read-heavy configuration        | Copying and allocation           |
| LongAdder                   | Statistical counters            | Non-atomic aggregate observation |
| Partitioned state           | Naturally independent workloads | Cross-partition consistency      |

### **Production architecture recommendation**

Before optimizing the synchronization primitive, determine whether the shared state can be partitioned.

```mermaid
flowchart TD
    requests["Incoming requests"] --> partition["Partition by tenant or aggregate ID"]
    partition --> one["Partition 1 state"] --> coordinateOne["Independent coordination"]
    partition --> two["Partition 2 state"] --> coordinateTwo["Independent coordination"]
    partition --> three["Partition 3 state"] --> coordinateThree["Independent coordination"]
```

Partitioning can reduce contention more effectively than replacing a lock with an atomic variable.

For a multi-tenant service, partitioning by tenant or aggregate must also address hot keys, bounded partition cardinality, eviction and cross-partition invariants.

### **Recommended measurements**

| Metric                         | Diagnostic purpose             |
| ------------------------------ | ------------------------------ |
| CAS failures per operation     | Retry amplification            |
| CPU utilization                | Speculative computation cost   |
| Allocation bytes per operation | Discarded candidate objects    |
| GC pause and allocation rate   | Memory-management impact       |
| Throughput                     | Committed work rate            |
| p95/p99 operation latency      | Tail latency                   |
| Cache-to-cache transfers       | Hardware contention indicators |

Use hardware performance counters where supported, alongside JFR and application-level measurements.

## **8. Follow-up Interview Questions**

**Question:** Does Thread.onSpinWait solve CAS contention?

**Answer:** No. It supplies a processor hint for spin loops. It does not reduce the number of competing writers or guarantee progress.

**Question:** Can exponential backoff improve a CAS algorithm?

**Answer:** It can reduce retry collisions but may increase latency. Backoff must preserve the required progress, interruption and deadline semantics.

**Question:** Is a blocking lock always preferable under high contention?

**Answer:** No. The outcome depends on critical-section duration, scheduling overhead, processor topology and the alternative algorithm's retry cost.

## **9. Key Takeaway**

**Removing a lock does not remove contention; reducing shared-state competition and speculative work is often the more valuable optimization.**

## **10. Authoritative References**

- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [Thread.onSpinWait API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html?utm_source=chatgpt.com#onSpinWait\(\))
- [JEP 285 — Spin-Wait Hints](https://openjdk.org/jeps/285?utm_source=chatgpt.com)
- [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)
- *The Art of Multiprocessor Programming*, Herlihy et al.
- *Java Concurrency in Practice*, Chapter 15.

# **Q063. What is the ABA problem, and why can a successful CAS still be logically incorrect?**

| Attribute          | Details                                       |
| ------------------ | --------------------------------------------- |
| Topic              | ABA, Treiber stacks and state identity        |
| Difficulty         | Expert                                        |
| Interview level    | Staff / Principal                             |
| Question type      | Gotcha / Algorithm Analysis / Linearizability |
| Java version       | Java 17/21                                    |
| Interview priority | Critical                                      |

## **1. Interview Answer — 60 Seconds**

The ABA problem occurs when a thread observes state A, another thread changes it to B and later restores A, and the first thread's CAS succeeds because the current value again matches its original expectation.

CAS detects current-value equality, not the complete history of intervening changes.

This becomes dangerous when an operation also depends on information captured from the original state, such as the next pointer in a lock-free stack whose nodes can be removed and reused.

A successful CAS can therefore install a stale successor and corrupt the logical data structure.

Solutions include version-stamped references, immutable fresh-state identities, disciplined node ownership and memory-reclamation strategies. Java garbage collection prevents certain reclamation hazards but does not prevent logical ABA caused by application-level object reuse.

## **2. The Gotcha**

The incorrect assumption is:

```
CAS succeeded, therefore the state did not change
between my original read and the update.
```

CAS only establishes equality at the atomic comparison point.

Consider:

\\[ A\rightarrow B\rightarrow A \\]

The final comparison with A succeeds despite two intervening transitions.

ABA is not inherently incorrect. A counter or an idempotent state transition may tolerate it.

It becomes a correctness problem when the algorithm requires the absence of intervening changes or relies on stale dependent information.

## **3. Problematic Java Code**

### **Reusable-node lock-free stack**

```java
import java.util.Objects;
import java.util.concurrent.atomic.AtomicReference;

public final class ReusableNodeStack {

    public static final class Node {

        private final int value;

        private volatile Node next;

        public Node(int value) {

            this.value = value;
        }

        public int value() {

            return value;
        }
    }

    private final AtomicReference<Node> head =
            new AtomicReference<>();

    public void push(Node node) {

        Objects.requireNonNull(node);

        for (;;) {

            Node current = head.get();

            // Reuses and modifies an existing node.
            node.next = current;

            if (head.compareAndSet(current, node)) {

                return;
            }
        }
    }

    public Node pop() {

        for (;;) {

            Node current = head.get();

            if (current == null) {

                return null;
            }

            Node successor = current.next;

            if (head.compareAndSet(current, successor)) {

                return current;
            }
        }
    }
}
```

The example assumes callers push only detached nodes they own. Even under that ownership discipline, node recycling introduces ABA.

Making `next` volatile improves visibility but does not solve the stale successor problem.

## **4. Possible Output or Failure Scenario**

Initial stack:

```
Head -> A -> B -> C
```

Thread T1 attempts to pop A.

| Step | Thread T1          | Thread T2      | Stack     |
| ---- | ------------------ | -------------- | --------- |
| 1    | Reads head A       | —              | A → B → C |
| 2    | Saves successor B  | —              | A → B → C |
| 3    | Paused             | Pops A         | B → C     |
| 4    | Paused             | Pops B         | C         |
| 5    | Paused             | Pushes A again | A → C     |
| 6    | CAS(A, B) succeeds | —              | B → C     |

Final result incorrectly restores B, which T2 already removed.

```mermaid
sequenceDiagram
    participant T1 as Thread T1
    participant H as Atomic Head
    participant T2 as Thread T2
    Note over H: A points to B, B points to C
    T1->>H: Read head A
    Note over T1: Save successor B
    Note over T1: Paused before CAS
    T2->>H: Pop A
    Note over H: Head B
    T2->>H: Pop B
    Note over H: Head C
    T2->>H: Push reused A
    Note over H: A now points to C
    T1->>H: CAS expected A, replacement B
    H-->>T1: Success
    Note over H: Removed node B incorrectly restored
```

The atomic operation itself is correct. The overall stack algorithm is not linearizable for this history.

## **5. Corrected Java Code**

### **Solution A — Fresh immutable internal nodes**

```java
import java.util.Objects;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicReference;

public final class ImmutableNodeStack<E> {

    private record Node<E>(
            E value,
            Node<E> next
    ) {}

    private final AtomicReference<Node<E>> head =
            new AtomicReference<>();

    public void push(E value) {

        Objects.requireNonNull(value);

        for (;;) {

            Node<E> current = head.get();

            Node<E> updated =
                    new Node<>(value, current);

            if (head.compareAndSet(current, updated)) {

                return;
            }
        }
    }

    public Optional<E> pop() {

        for (;;) {

            Node<E> current = head.get();

            if (current == null) {

                return Optional.empty();
            }

            Node<E> successor = current.next();

            if (head.compareAndSet(current, successor)) {

                return Optional.of(current.value());
            }
        }
    }
}
```

Important properties:

- Internal nodes never escape.
- Node links are immutable.
- Every push constructs a fresh node.
- Removed nodes cannot be reinserted through the public API.

A head reference can still transition from A to a newly pushed node and back to A. That ABA is harmless for this pop protocol because A's immutable successor remains valid.

The solution prevents the dangerous reuse pattern rather than claiming that every possible A-B-A transition disappears.

### **Solution B — Prefer a production collection**

```java
import java.util.Objects;
import java.util.concurrent.ConcurrentLinkedDeque;

public final class ConcurrentStack<E> {

    private final ConcurrentLinkedDeque<E> deque =
            new ConcurrentLinkedDeque<>();

    public void push(E value) {

        deque.push(Objects.requireNonNull(value));
    }

    public E popOrNull() {

        return deque.pollFirst();
    }
}
```

Prefer the standard concurrent collection unless a custom stack has a demonstrated requirement.

## **6. Why the Solution Works — Linearizability and Node Lifetime**

### **Linearization points**

| Operation       | Linearization point               |
| --------------- | --------------------------------- |
| Successful push | Successful head CAS               |
| Successful pop  | Successful head CAS               |
| Empty pop       | Atomic observation of a null head |

Let the stack abstraction be:

\\[ S=[a_1,a_2,\ldots,a_n] \\]

Push:

\\[ Push(x,S)=[x,a_1,a_2,\ldots,a_n] \\]

Pop:

\\[ Pop(S)=(a_1,[a_2,\ldots,a_n]) \\]

The immutable internal node representation ensures the successor captured from a currently valid head cannot be independently rewritten.

### **JMM publication**

\\[ ConstructNode \xrightarrow{po} SuccessfulCAS(head) \xrightarrow{sw} AtomicRead(head) \xrightarrow{po} ReadNodeFields \\]

Final node fields additionally receive appropriate final-field initialization guarantees when construction is correct.

### **Garbage collection versus ABA**

Garbage collection keeps a referenced node alive while T1 retains it. It does not stop T2 from mutating or logically reusing the same object.

In native implementations, hazard pointers and epoch-based reclamation can prevent reclamation or reuse while other threads retain access.

They solve a related lifetime problem; they do not automatically detect every possible logical ABA scenario.

## **7. Production Considerations and Trade-offs**

| Technique                      | Addresses                      | Limitation                     |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Fresh immutable internal nodes | Dangerous mutable node reuse   | Allocation and GC              |
| AtomicStampedReference         | Intervening version changes    | Finite stamp range             |
| AtomicMarkableReference        | Logical deletion state         | Only a boolean marker          |
| Hazard pointers                | Safe native node reclamation   | Tracking and scanning overhead |
| Epoch reclamation              | Deferred native reclamation    | Delayed reclamation            |
| Standard concurrent collection | Encapsulated proven algorithms | Less control over internals    |

### **Object-pooling trade-off**

Pooling objects to reduce allocation can introduce:

- Ownership violations.
- Mutable state leakage.
- Reference reuse and ABA.
- More complex synchronization.
- Difficult reclamation semantics.

For small short-lived Java objects, benchmark allocation and garbage collection before introducing pooling.

### **Distributed equivalent**

A distributed inventory record can undergo:

```
AVAILABLE → RESERVED → AVAILABLE
```

A client holding an old `AVAILABLE` observation may incorrectly conclude that no reservation occurred.

When intermediate history matters, use a version or generation number rather than comparing only the current business status.

## **8. Follow-up Interview Questions**

**Question:** Does Java GC completely eliminate ABA?

**Answer:** No. It prevents certain memory reclamation problems, but application-level reference recycling and repeated logical values can still produce ABA.

**Question:** Is ABA always a correctness violation?

**Answer:** No. It is problematic only when intervening transitions invalidate information or assumptions used by the operation.

## **9. Key Takeaway**

**Successful CAS proves current-value equality, not the absence of intervening state transitions.**

## **10. Authoritative References**

- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [AtomicStampedReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicStampedReference.html?utm_source=chatgpt.com)
- [ConcurrentLinkedDeque API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentLinkedDeque.html?utm_source=chatgpt.com)
- R. Kent Treiber, *Systems Programming: Coping with Parallelism*, IBM Research Report RJ 5118, 1986.
- Maged M. Michael, *Hazard Pointers: Safe Memory Reclamation for Lock-Free Objects*, 2004.

# **Q064. Why does an AtomicInteger get() followed by set() still introduce a race?**

| Attribute          | Details                                       |
| ------------------ | --------------------------------------------- |
| Topic              | Compound atomic operations and check-then-act |
| Difficulty         | Advanced                                      |
| Interview level    | Senior / Staff                                |
| Question type      | Gotcha / Code Review                          |
| Java version       | Java 17/21                                    |
| Interview priority | Critical                                      |

## **1. Interview Answer — 60 Seconds**

AtomicInteger guarantees atomicity for its individual operations, not for arbitrary sequences of operations.

Calling get, calculating a replacement value and subsequently calling set leaves a window in which another thread can modify the integer.

The final set then overwrites the intervening update. The same issue appears in check-then-act workflows, such as checking available capacity before decrementing it.

Volatile-style memory semantics ensure visibility and ordering but do not make separate method invocations an indivisible transaction.

For unconditional increments or additions, I use the built-in atomic read-modify-write APIs. For conditional business transitions, I use a CAS retry loop or a lock that encompasses both validation and mutation. Atomic classes must be selected according to the complete invariant being protected.

## **2. The Gotcha**

```java
AtomicInteger counter = new AtomicInteger();

counter.set(counter.get() + 1);
```

This is thread-safe at the individual API invocation level but not as an increment operation.

The same issue applies to:

```java
if (available.get() >= requested) {

    available.addAndGet(-requested);
}
```

Although `addAndGet` is atomic, it does not atomically enforce the preceding condition.

## **3. Problematic Java Code**

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class BrokenInventory {

    private final AtomicInteger available =
            new AtomicInteger(10);

    public boolean reserve(int quantity) {

        if (quantity <= 0) {

            throw new IllegalArgumentException();
        }

        int current = available.get();

        if (current < quantity) {

            return false;
        }

        // Another reservation may intervene.

        available.set(current - quantity);

        return true;
    }

    public int available() {

        return available.get();
    }
}
```

## **4. Possible Output or Failure Scenario**

Two requests independently reserve seven units from ten units of inventory.

```mermaid
sequenceDiagram
    participant A as Reservation A
    participant I as AtomicInteger Inventory
    participant B as Reservation B
    A->>I: get()
    I-->>A: 10
    B->>I: get()
    I-->>B: 10
    Note over A: Validate 10 >= 7
    Note over B: Validate 10 >= 7
    A->>I: set(3)
    B->>I: set(3)
    Note over A,B: Both return success
    Note over I: Stored remaining quantity is 3
```

Result:

| Property                              | Value |
| ------------------------------------- | ----- |
| Initial stock                         | 10    |
| Reservations reported successful      | 2     |
| Total reserved according to responses | 14    |
| Stored available quantity             | 3     |
| Oversold quantity                     | 4     |

A nonnegative final integer does not prove business correctness.

The implementation has lost one reservation update while acknowledging both reservations.

## **5. Corrected Java Code**

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class AtomicInventory {

    private final AtomicInteger available;

    public AtomicInventory(int initialStock) {

        if (initialStock < 0) {

            throw new IllegalArgumentException();
        }

        available = new AtomicInteger(initialStock);
    }

    public boolean reserve(int quantity) {

        if (quantity <= 0) {

            throw new IllegalArgumentException();
        }

        for (;;) {

            int current = available.get();

            if (current < quantity) {

                return false;
            }

            int updated = current - quantity;

            if (available.compareAndSet(
                    current,
                    updated)) {

                return true;
            }
        }
    }

    public int available() {

        return available.get();
    }
}
```

For unconditional arithmetic, use the appropriate built-in operation instead:

```java
counter.incrementAndGet();

counter.getAndIncrement();

counter.addAndGet(delta);

counter.getAndAdd(delta);
```

The conditional inventory reservation requires explicit validation and an atomic commit of the validated transition.

## **6. Why the Solution Works — Invariant Preservation**

Define the invariant:

\\[ Available\geq0 \\]

A successful reservation of quantity \\(q\\) requires:

\\[ q>0 \\]

\\[ Available\geq q \\]

The next state is:

\\[ Available'=Available-q \\]

Therefore:

\\[ Available'\geq0 \\]

More importantly, successful reservation responses correspond to actual committed decrements.

The CAS ensures the checked value remains the value from which the decrement is performed at the linearization point.

A failed reservation linearizes at the observation of insufficient available inventory.

### **Correct interleaving**

| Step | Thread A           | Thread B        | Inventory |
| ---- | ------------------ | --------------- | --------- |
| 1    | Reads 10           | Reads 10        | 10        |
| 2    | CAS(10,3) succeeds | —               | 3         |
| 3    | —                  | CAS(10,3) fails | 3         |
| 4    | —                  | Reads 3         | 3         |
| 5    | Returns true       | Returns false   | 3         |

### **JMM distinction**

The problematic program already uses operations with appropriate visibility guarantees.

Its defect is atomic composition, not the absence of volatile memory semantics.

A program can be data-race-free and still contain a race condition at the business-operation level.

## **7. Production Considerations and Trade-offs**

### **Distributed inventory reservation**

A Spring Boot singleton containing AtomicInteger protects only its own JVM-local inventory representation.

For multiple application replicas, use an atomic conditional update in the authoritative database.

```
UPDATE inventory
SET available = available - :quantity,
    version = version + 1
WHERE sku = :sku
  AND available >= :quantity;
```

Interpret the affected-row count:

| Updated rows | Meaning                           |
| ------------ | --------------------------------- |
| 1            | Reservation decrement succeeded   |
| 0            | Inventory missing or insufficient |

Distinguish those failure causes separately if required by the API.

A complete reservation service must additionally address idempotency, durable reservation records, expiration, cancellation, transaction rollback and outbox publication.

### **Avoid returning the wrong outcome from updateAndGet**

This expression can maintain nonnegative stock:

```java
available.updateAndGet(
        current -> current >= quantity
                ? current - quantity
                : current
);
```

But the returned value alone does not reliably indicate whether this invocation performed a reservation.

An explicit CAS loop is clearer when mutation success is part of the business result.

## **8. Follow-up Interview Questions**

**Question:** Would replacing set with addAndGet solve the original problem?

**Answer:** Not by itself. The condition check remains separate from the atomic decrement and can permit negative inventory.

**Question:** Would synchronizing only the get operation fix the problem?

**Answer:** No. The entire check-and-update transition must use the same synchronization protocol.

## **9. Key Takeaway**

**Atomic methods do not automatically compose into atomic business operations.**

## **10. Authoritative References**

- [AtomicInteger API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html?utm_source=chatgpt.com)
- [java.util.concurrent.atomic Package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/package-summary.html?utm_source=chatgpt.com)
- [PostgreSQL UPDATE](https://www.postgresql.org/docs/current/sql-update.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapters 2 and 15.

# **Q065. Can AtomicLong generate globally unique identifiers across JVM instances and restarts?**

| Attribute          | Details                                               |
| ------------------ | ----------------------------------------------------- |
| Topic              | Local sequences and distributed identifier generation |
| Difficulty         | Advanced                                              |
| Interview level    | Staff / Principal / Solution Architect                |
| Question type      | Architecture / Distributed Systems / Gotcha           |
| Java version       | Java 17/21                                            |
| Interview priority | Critical                                              |

## **1. Interview Answer — 60 Seconds**

AtomicLong can generate distinct sequence values across concurrent threads sharing the same atomic instance, provided its numeric range is not exhausted.

It cannot independently guarantee uniqueness across different JVM instances, application restarts, multiple class loaders or independently initialized counters.

Distributed identifier generation requires either coordination, disjoint identifier namespaces or a probabilistic uniqueness strategy.

Database sequences provide coordinated allocation, UUIDs provide decentralized probabilistic uniqueness, and Snowflake-style identifiers combine time, worker identity and sequence components.

The appropriate choice depends on whether we require strict uniqueness, ordering, compact representation, database locality, offline generation or tolerance of clock anomalies.

For ordinary distributed application identifiers, I generally prefer UUIDs or database-generated identifiers rather than implementing a custom distributed sequence generator.

## **2. The Gotcha**

```java
private static final AtomicLong SEQUENCE =
        new AtomicLong();
```

The `static` declaration does not create a cluster-wide singleton.

It creates state associated with the class definition loaded into a particular JVM and class-loader context.

Every replica can independently generate the same values.

## **3. Problematic Java Code**

```java
import org.springframework.stereotype.Service;

import java.util.concurrent.atomic.AtomicLong;

@Service
public final class OrderIdGenerator {

    private final AtomicLong sequence =
            new AtomicLong();

    public String nextOrderId() {

        return "ORD-" + sequence.incrementAndGet();
    }
}
```

This implementation is unsafe if the generated ID must be globally unique across application replicas or process lifetimes.

## **4. Possible Output or Failure Scenario**

```mermaid
flowchart TD
    load["Load balancer"] --> replicaA["Order service replica A"]
    load --> replicaB["Order service replica B"]
    load --> replicaC["Order service replica C"]
    replicaA --> counterA["AtomicLong starts at zero"] --> idA["ORD-1"] --> db["Shared order database"]
    replicaB --> counterB["AtomicLong starts at zero"] --> idB["ORD-1"] --> db
    replicaC --> counterC["AtomicLong starts at zero"] --> idC["ORD-1"] --> db
```

| Instance                | Generated identifiers |
| ----------------------- | --------------------- |
| Replica A               | ORD-1, ORD-2, ORD-3   |
| Replica B               | ORD-1, ORD-2, ORD-3   |
| Replica C               | ORD-1, ORD-2, ORD-3   |
| Replica A after restart | ORD-1, ORD-2, ORD-3   |

Possible consequences include duplicate-key violations, ambiguous event identities, failed idempotency processing and incorrect record association when storage constraints are insufficient.

## **5. Corrected Java Code**

### **Solution A — UUID-based decentralized identifiers**

```java
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service
public final class OrderIdGenerator {

    public UUID nextOrderId() {

        return UUID.randomUUID();
    }
}
```

Java 17 and Java 21 support version 4 UUID generation through `UUID.randomUUID()`.

UUID v4 provides extremely low collision probability, not mathematical impossibility of collisions.

Maintain a database uniqueness constraint even when using UUIDs.

### **Solution B — PostgreSQL-generated sequence**

```
CREATE SEQUENCE order_id_seq
    AS BIGINT
    NO CYCLE;

CREATE TABLE orders (
    id BIGINT PRIMARY KEY
        DEFAULT nextval('order_id_seq'),
    customer_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Spring Boot adapter:

```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import java.util.UUID;

@Repository
public final class OrderRepository {

    private final JdbcTemplate jdbc;

    public OrderRepository(JdbcTemplate jdbc) {

        this.jdbc = jdbc;
    }

    public long create(UUID customerId) {

        Long id = jdbc.queryForObject(
                """
                INSERT INTO orders(customer_id)
                VALUES (?)
                RETURNING id
                """,
                Long.class,
                customerId
        );

        if (id == null) {

            throw new IllegalStateException(
                    "Order identifier was not returned"
            );
        }

        return id;
    }
}
```

This delegates identifier allocation to the database responsible for storing orders.

The example assumes the PostgreSQL schema and Spring JDBC configuration are present.

## **6. Why the Solution Works — Uniqueness Scope**

### **JVM-local guarantee**

For a single AtomicLong, without overflow or external resets:

\\[ ID_n=ID_0+n \\]

Therefore:

\\[ i\ne j\Rightarrow ID_i\ne ID_j \\]

For independent JVM counters:

\\[ ID\_{A,n}=ID\_{B,n} \\]

There is no common atomic state or JMM synchronization relationship between the processes.

### **UUID collision probability**

A UUID v4 contains 122 random bits after the fixed version and variant bits.

Under an independent uniform randomness assumption, the approximate birthday collision probability for \\(n\\) generated identifiers is:

\\[ P\approx\frac{n(n-1)}{2\cdot2^{122}} \\]

For one billion identifiers:

\\[ P\approx9.4\times10^{-20} \\]

This is a theoretical probability under the stated randomness assumptions, not an observed collision rate.

### **Distributed uniqueness approaches**

```mermaid
flowchart TD
    generation["Distributed identifier generation"] --> central["Centralized allocation"]
    generation --> random["Decentralized random allocation"]
    generation --> partition["Partitioned identifier namespace"]
    central --> db["Database sequence"]
    central --> allocator["Dedicated ID allocator"]
    random --> uuid4["UUID v4"]
    random --> uuid7["UUID v7 with suitable implementation"]
    partition --> worker["Worker ID plus local sequence"]
    partition --> range["Allocated sequence ranges"]
```

Disjoint namespaces require a reliable mechanism for assigning and reusing namespaces without overlap.

## **7. Production Considerations and Trade-offs**

### **Distributed identifier decision matrix**

| Strategy          | Uniqueness model                                  | Ordering                | Main risk                              |
| ----------------- | ------------------------------------------------- | ----------------------- | -------------------------------------- |
| AtomicLong        | Single atomic instance                            | Local allocation order  | Restart and replica collisions         |
| Database sequence | Coordinated sequence allocation                   | Sequence semantics      | Database dependency                    |
| UUID v4           | Probabilistic                                     | No time ordering        | Index locality and larger keys         |
| UUID v7           | Timestamp plus random fields under common schemes | Time-oriented           | Clock behavior and collision policy    |
| Snowflake-style   | Worker namespace plus time and sequence           | Approximate time order  | Worker ID conflicts and clock rollback |
| Hi/Lo allocator   | Disjoint allocated ranges                         | Not strict global order | Range reuse or allocator errors        |

### **Snowflake-style bit allocation**

One illustrative design uses:

| Component                | Bits |
| ------------------------ | ---- |
| Sign bit                 | 1    |
| Millisecond timestamp    | 41   |
| Worker identifier        | 10   |
| Per-millisecond sequence | 12   |
| Total                    | 64   |

Theoretical capacity:

\\[ Workers=2^{10}=1024 \\]

\\[ SequenceCapacity=2^{12}=4096 \\]

\\[ IDsPerWorkerPerSecond=4096\times1000 \\]

Approximately 4.096 million IDs per second per worker as a namespace capacity, not measured throughput.

A robust implementation must handle clock rollback, worker ID assignment, process restart, sequence exhaustion, epoch exhaustion and namespace reuse.

### **Critical distinction: allocation order versus commit order**

Database sequences do not guarantee:

- Gap-free business numbering.
- Transaction commit ordering.
- Event causality.
- Global temporal ordering across arbitrary stores.

Allocated sequence values can be lost through transaction rollback or caching.

For legal invoice numbering or regulated business sequences, design a dedicated business-numbering protocol rather than assuming a primary-key allocator provides the necessary semantics.

### **Multi-region considerations**

An independently active database in each region can allocate overlapping numeric identifiers unless their namespaces or ranges are coordinated.

If strict globally ordered numbering is mandatory, coordination introduces latency and availability trade-offs during network partitions.

## **8. Follow-up Interview Questions**

**Question:** Can an AtomicLong generate duplicate values after overflow?

**Answer:** Yes. Standard increment operations wrap around the long range. Checked arithmetic can fail on exhaustion but does not solve distributed uniqueness.

**Question:** Is UUID uniqueness sufficient for request idempotency?

**Answer:** No. The client must reuse the same operation identifier across retries, and the authoritative service must durably enforce the idempotency protocol.

**Question:** Is UUID v7 natively generated by UUID.randomUUID in Java 21?

**Answer:** No. That method generates version 4 UUIDs. Version 7 requires a suitable implementation for Java 17/21.

## **9. Key Takeaway**

**AtomicLong provides local sequence allocation; distributed uniqueness is an explicit architectural responsibility.**

## **10. Authoritative References**

- [AtomicLong API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html?utm_source=chatgpt.com)
- [Java UUID API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/UUID.html?utm_source=chatgpt.com)
- [RFC 9562 — Universally Unique IDentifiers](https://www.rfc-editor.org/rfc/rfc9562?utm_source=chatgpt.com)
- [PostgreSQL Sequence Functions](https://www.postgresql.org/docs/current/functions-sequence.html?utm_source=chatgpt.com)
- [PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html?utm_source=chatgpt.com)

# **Q066. How can AtomicReference atomically update an immutable aggregate containing multiple fields?**

| Attribute          | Details                                                 |
| ------------------ | ------------------------------------------------------- |
| Topic              | Immutable aggregates and multi-field atomic transitions |
| Difficulty         | Expert                                                  |
| Interview level    | Staff / Principal                                       |
| Question type      | Design / JMM / DDD                                      |
| Java version       | Java 17/21                                              |
| Interview priority | Critical                                                |

## **1. Interview Answer — 60 Seconds**

AtomicReference can represent several related fields as one immutable state object and replace that complete state through CAS.

Instead of updating each field independently, a thread reads the current aggregate, validates its business invariants, constructs a new aggregate and conditionally installs the replacement.

The successful CAS becomes the linearization point for the entire state transition. Readers obtain one coherent snapshot rather than potentially observing fields from different versions.

This technique is especially useful for configuration, lifecycle state, bounded resource accounting and small domain aggregates.

However, immutability must include transitively reachable mutable data where relevant. Large aggregates introduce copying, allocation and retry costs. The technique also remains JVM-local; durable distributed aggregates require authoritative transactional or conditional-write mechanisms.

## **2. The Gotcha**

Multiple AtomicInteger fields do not create a transaction.

```java
AtomicInteger available = new AtomicInteger(100);

AtomicInteger reserved = new AtomicInteger(0);
```

Suppose the domain invariant is:

\\[ Available+Reserved=100 \\]

Two independent atomic updates cannot preserve that invariant at every observable point.

## **3. Problematic Java Code**

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class BrokenStockAggregate {

    private final AtomicInteger available =
            new AtomicInteger(100);

    private final AtomicInteger reserved =
            new AtomicInteger();

    public boolean reserve(int quantity) {

        if (quantity <= 0) {

            throw new IllegalArgumentException();
        }

        if (available.get() < quantity) {

            return false;
        }

        available.addAndGet(-quantity);

        reserved.addAndGet(quantity);

        return true;
    }

    public StockSnapshot snapshot() {

        return new StockSnapshot(
                available.get(),
                reserved.get()
        );
    }

    public record StockSnapshot(
            int available,
            int reserved
    ) {}
}
```

Problems include overselling through check-then-act and inconsistent snapshots between the two modifications.

## **4. Possible Output or Failure Scenario**

Initial state:

```
available = 100
reserved  = 0
```

Writer reserves 20 units.

| Step | Writer               | Reader               |
| ---- | -------------------- | -------------------- |
| 1    | Sets available to 80 | —                    |
| 2    | Paused               | Reads available = 80 |
| 3    | Paused               | Reads reserved = 0   |
| 4    | Sets reserved to 20  | Returns (80,0)       |

The reader observes:

\\[ 80+0=80 \\]

Twenty units appear to be missing.

```mermaid
sequenceDiagram
    participant W as Writer
    participant A as Available AtomicInteger
    participant R as Reserved AtomicInteger
    participant O as Observer
    W->>A: addAndGet(-20)
    O->>A: get()
    A-->>O: 80
    O->>R: get()
    R-->>O: 0
    Note over O: Observed aggregate total = 80
    W->>R: addAndGet(20)
```

## **5. Corrected Java Code**

### **Immutable aggregate with invariant validation**

```java
import java.util.concurrent.atomic.AtomicReference;

public final class AtomicStockAggregate {

    public record Stock(
            int available,
            int reserved,
            int capacity,
            long version
    ) {

        public Stock {

            if (available < 0
                    || reserved < 0
                    || capacity < 0
                    || version < 0
                    || (long) available + reserved
                            != capacity) {

                throw new IllegalArgumentException(
                        "Invalid stock invariant"
                );
            }
        }

        Stock reserve(int quantity) {

            return new Stock(
                    available - quantity,
                    reserved + quantity,
                    capacity,
                    Math.incrementExact(version)
            );
        }

        Stock release(int quantity) {

            return new Stock(
                    available + quantity,
                    reserved - quantity,
                    capacity,
                    Math.incrementExact(version)
            );
        }
    }

    private final AtomicReference<Stock> state;

    public AtomicStockAggregate(int capacity) {

        state = new AtomicReference<>(
                new Stock(capacity, 0, capacity, 0)
        );
    }

    public boolean reserve(int quantity) {

        validateQuantity(quantity);

        for (;;) {

            Stock current = state.get();

            if (current.available() < quantity) {

                return false;
            }

            Stock updated = current.reserve(quantity);

            if (state.compareAndSet(current, updated)) {

                return true;
            }
        }
    }

    public boolean release(int quantity) {

        validateQuantity(quantity);

        for (;;) {

            Stock current = state.get();

            if (current.reserved() < quantity) {

                return false;
            }

            Stock updated = current.release(quantity);

            if (state.compareAndSet(current, updated)) {

                return true;
            }
        }
    }

    public Stock snapshot() {

        return state.get();
    }

    private void validateQuantity(int quantity) {

        if (quantity <= 0) {

            throw new IllegalArgumentException();
        }
    }
}
```

Every published version satisfies the stock invariant.

The explicit version supports diagnostics and domain revision tracking. Fresh aggregate identity is already sufficient for CAS comparison within this particular representation.

## **6. Why the Solution Works — Aggregate Invariant Proof**

Define state:

\\[ S=(A,R,C,V) \\]

Where available, reserved and capacity are \\(A,R,C\\), with version \\(V\\).

The invariant is:

\\[ A+R=C \\]

For a successful reservation of quantity \\(q\\):

\\[ A'=A-q \\]

\\[ R'=R+q \\]

\\[ V'=V+1 \\]

Therefore:

\\[ A'+R'=(A-q)+(R+q)=C \\]

A successful CAS publishes the entire replacement reference atomically.

```mermaid
sequenceDiagram
    participant A as Writer A
    participant R as AtomicReference
    participant B as Writer B
    participant O as Observer
    Note over R: State S0 = 100 available, 0 reserved
    A->>R: Read S0
    B->>R: Read S0
    Note over A: Construct S1 = 80 available, 20 reserved
    Note over B: Construct candidate from S0
    A->>R: CAS S0 to S1
    R-->>A: Success
    O->>R: Read snapshot
    R-->>O: Complete S1
    B->>R: CAS using S0
    R-->>B: Failure
    B->>R: Read S1 and recalculate
```

### **Safe-publication proof**

\\[ Construct(S') \xrightarrow{po} CAS(state,S,S') \xrightarrow{sw} Read(state) \xrightarrow{po} ReadFields(S') \\]

Readers see a safely published immutable state.

The proof depends on maintaining immutability after publication.

Java records are only shallowly immutable. A record containing a mutable list or array still needs defensive copying and an appropriate ownership policy.

## **7. Production Considerations and Trade-offs**

### **DDD aggregate design**

AtomicReference can serve as a concurrency boundary when an aggregate is:

- Small enough for inexpensive replacement.
- Owned by one JVM.
- Expressible as a pure state transition.
- Not dependent on transactional external resources.

For durable aggregates, persistence remains the consistency boundary.

### **Spring Boot and PostgreSQL optimistic concurrency**

```
CREATE TABLE stock (
    sku VARCHAR(100) PRIMARY KEY,
    available INTEGER NOT NULL CHECK (available >= 0),
    reserved INTEGER NOT NULL CHECK (reserved >= 0),
    capacity INTEGER NOT NULL CHECK (capacity >= 0),
    version BIGINT NOT NULL,
    CHECK (
        available::BIGINT + reserved::BIGINT = capacity
    )
);
```

Version-checked state transition:

```
UPDATE stock
SET available = available - :quantity,
    reserved = reserved + :quantity,
    version = version + 1
WHERE sku = :sku
  AND version = :expected_version
  AND available >= :quantity;
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Boot Service
    participant D as PostgreSQL
    participant O as Outbox
    C->>S: Reserve stock with idempotency key
    S->>D: Begin transaction
    S->>D: Read aggregate and version
    S->>D: Conditional state update
    alt Update succeeds
        S->>D: Persist reservation
        S->>O: Write outbox in same transaction
        S->>D: Commit
        S-->>C: Reservation successful
    else Version conflict or insufficient stock
        S->>D: Roll back
        S-->>C: Retryable conflict or business rejection
    end
```

The outbox represents a table participating in the same database transaction, not a separate remote system.

Where a conditional arithmetic update can directly enforce the invariant, a separate read and version check may be unnecessary. Version checks are more valuable when the transition depends on the full prior aggregate.

## **8. Follow-up Interview Questions**

**Question:** Does AtomicReference compare objects using equals?

**Answer:** No. compareAndSet uses reference identity. Two logically equal records are not interchangeable expected references.

**Question:** Can readers observe partially updated fields?

**Answer:** Not if the aggregate is properly constructed, safely published and immutable after publication, and readers obtain the snapshot through one atomic reference read.

**Question:** Does a version field automatically prevent ABA?

**Answer:** Only if the version protocol is enforced and the comparison actually incorporates the relevant version or fresh state identity.

## **9. Key Takeaway**

**Represent related fields as one immutable aggregate and atomically replace the entire invariant-preserving state.**

## **10. Authoritative References**

- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [JLS §8.10 — Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.10)
- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html?utm_source=chatgpt.com)
- *Effective Java*, Item 17 — Minimize Mutability.

# **Q067. How does AtomicStampedReference mitigate ABA, and what limitations remain?**

| Attribute          | Details                                                 |
| ------------------ | ------------------------------------------------------- |
| Topic              | Version stamping, ABA mitigation and finite generations |
| Difficulty         | Expert                                                  |
| Interview level    | Staff / Principal                                       |
| Question type      | Algorithm / JVM Internals / Architecture                |
| Java version       | Java 17/21                                              |
| Interview priority | Very High                                               |

## **1. Interview Answer — 60 Seconds**

AtomicStampedReference associates an integer stamp with an object reference and allows both to be compared and updated atomically.

Instead of comparing only reference identity, the algorithm compares the reference and the expected version. If a reference changes from A to B and back to A while the stamp advances, an older CAS attempt fails.

This mitigates ABA when every relevant transition advances the stamp and readers obtain the reference-stamp pair consistently.

However, the stamp is finite, can wrap around or be reset, and does not protect arbitrary mutations inside the referenced object. It also does not solve object lifetime or distributed coordination problems.

For many Java applications, immutable fresh-state objects are simpler. Version stamping is appropriate when detecting intervening transitions is a genuine algorithmic requirement.

## **2. The Gotcha**

An unstamped comparison checks:

\\[ Reference\_{current}=Reference\_{expected} \\]

A stamped comparison checks:

\\[ Reference\_{current}=Reference\_{expected} \\]

and:

\\[ Stamp\_{current}=Stamp\_{expected} \\]

For example:

```
(A, 10) → (B, 11) → (A, 12)
```

An operation expecting `(A,10)` cannot successfully overwrite `(A,12)` using the normal stamped CAS protocol.

But if stamps are reused or relevant changes occur without advancing the stamp, the protection can fail.

## **3. Problematic Java Code**

```java
import java.util.concurrent.atomic.AtomicReference;

public final class UnversionedResource {

    public enum Status {

        AVAILABLE,
        RESERVED
    }

    private final AtomicReference<Status> status =
            new AtomicReference<>(Status.AVAILABLE);

    public Status observe() {

        return status.get();
    }

    public boolean reserve(Status expected) {

        return status.compareAndSet(
                expected,
                Status.RESERVED
        );
    }

    public boolean release() {

        return status.compareAndSet(
                Status.RESERVED,
                Status.AVAILABLE
        );
    }
}
```

This is problematic if the business operation requires reservation only when no intervening reservation/release occurred after the original observation.

It would be acceptable for some simpler availability-only semantics.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as Resource State
    participant B as Client B
    A->>R: Observe AVAILABLE
    R-->>A: AVAILABLE
    B->>R: Reserve
    Note over R: RESERVED
    B->>R: Release
    Note over R: AVAILABLE
    A->>R: CAS AVAILABLE to RESERVED
    R-->>A: Success
    Note over A: Intervening reservation is undetected
```

The stale observation passes because the enum identity has returned to its original value.

## **5. Corrected Java Code**

```java
import java.util.Objects;
import java.util.concurrent.atomic.AtomicStampedReference;

public final class VersionedResource {

    public enum Status {

        AVAILABLE,
        RESERVED
    }

    public record Snapshot(
            Status status,
            int version
    ) {}

    private final AtomicStampedReference<Status> state =
            new AtomicStampedReference<>(
                    Status.AVAILABLE,
                    0
            );

    public Snapshot observe() {

        int[] stamp = new int[1];

        Status current = state.get(stamp);

        return new Snapshot(
                current,
                stamp[0]
        );
    }

    public boolean reserve(Snapshot expected) {

        Objects.requireNonNull(expected);

        if (expected.status() != Status.AVAILABLE) {

            return false;
        }

        return state.compareAndSet(
                Status.AVAILABLE,
                Status.RESERVED,
                expected.version(),
                Math.incrementExact(expected.version())
        );
    }

    public boolean release(Snapshot expected) {

        Objects.requireNonNull(expected);

        if (expected.status() != Status.RESERVED) {

            return false;
        }

        return state.compareAndSet(
                Status.RESERVED,
                Status.AVAILABLE,
                expected.version(),
                Math.incrementExact(expected.version())
        );
    }
}
```

The checked stamp increment intentionally fails when the positive integer version range is exhausted.

This prevents silent version wraparound but introduces a version-exhaustion lifecycle requirement.

This snapshot is a concurrency token, not an authorization credential.

### **Important coherent-read requirement**

Avoid:

```java
Status status = state.getReference();

int version = state.getStamp();
```

Another update can occur between the two reads.

Use:

```java
int[] holder = new int[1];

Status status = state.get(holder);
```

This obtains the reference and stamp from one coherent observation.

## **6. Why the Solution Works — Stamped State Proof**

Let:

\\[ S=(Reference,Version) \\]

Every successful transition changes both the reference when needed and the version:

\\[ (A,v)\rightarrow(B,v+1) \\]

\\[ (B,v+1)\rightarrow(A,v+2) \\]

A pending operation expecting:

\\[ (A,v) \\]

Cannot match:

\\[ (A,v+2) \\]

Provided no stamp reuse or wraparound has occurred.

```mermaid
sequenceDiagram
    participant A as Client A
    participant R as AtomicStampedReference
    participant B as Client B
    A->>R: Read reference and stamp
    R-->>A: AVAILABLE, 10
    B->>R: CAS AVAILABLE 10 to RESERVED 11
    R-->>B: Success
    B->>R: CAS RESERVED 11 to AVAILABLE 12
    R-->>B: Success
    A->>R: CAS AVAILABLE 10 to RESERVED 11
    R-->>A: Failure
    Note over A: Stale generation detected
```

### **Specification versus OpenJDK implementation**

The Java API defines atomic updates of the pair. Its implementation note describes an internal object containing both the reference and stamp.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.oracle.com\&sz=32)

Oracle Documentation



Conceptually:

```java
final class Pair<V> {

    final V reference;

    final int stamp;

    Pair(V reference, int stamp) {

        this.reference = reference;

        this.stamp = stamp;
    }
}
```

This does not require a processor instruction capable of atomically updating two arbitrary independent fields.

In OpenJDK, an internal pair reference is the atomic replacement target.

The pair replacement mechanism is implementation-specific; callers should depend on the public pair semantics.

### **JMM reasoning**

For the OpenJDK volatile-pair implementation, constructing a replacement pair before publishing it through the atomic pair update and reading that published pair provides the corresponding publication relationship.

This does not make subsequent mutations inside the referenced object automatically safe.

## **7. Production Considerations and Trade-offs**

### **Stamp wraparound**

An int has:

\\[ 2^{32} \\]

distinct bit patterns.

With unchecked integer increments, the original stamp can eventually recur.

At one million version advances per second:

\\[ \frac{2^{32}}{10^6} \approx4295\ seconds \\]

Approximately 71.6 minutes to traverse the complete unsigned bit-pattern cycle.

The example's checked increment, beginning at zero, fails earlier at the positive signed limit.

Wraparound becomes a practical ABA problem only if a stale observation can survive until the same reference-stamp combination recurs.

### **Alternative — Immutable state containing a long version**

```java
import java.util.concurrent.atomic.AtomicReference;

public final class LongVersionState {

    public record State(
            String value,
            long version
    ) {}

    private final AtomicReference<State> state =
            new AtomicReference<>(
                    new State("AVAILABLE", 0)
            );

    public State observe() {

        return state.get();
    }

    public boolean update(
            State expected,
            String nextValue) {

        State next = new State(
                nextValue,
                Math.incrementExact(
                        expected.version()
                )
        );

        return state.compareAndSet(expected, next);
    }
}
```

Fresh state identity and a larger explicit revision range are often easier to integrate with domain aggregate designs.

### **Distributed fencing distinction**

A version-stamped CAS and a distributed fencing token have related but different purposes.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant L as Lease Authority
    participant B as Worker B
    participant S as Protected Storage
    A->>L: Acquire lease
    L-->>A: Fencing token 41
    Note over A: Worker pauses
    B->>L: Acquire replacement lease
    L-->>B: Fencing token 42
    B->>S: Write with token 42
    S-->>B: Accepted
    A->>S: Delayed write with token 41
    S-->>A: Rejected as stale
```

Distributed fencing requires a token authority and enforcement at the protected resource.

Merely attaching an increasing number to requests does not prevent stale writes if downstream storage ignores it.

## **8. Follow-up Interview Questions**

**Question:** Does AtomicStampedReference protect mutations inside the referenced object?

**Answer:** No. It protects the paired reference and integer stamp. Object mutation must participate in the appropriate synchronization and versioning protocol.

**Question:** Can AtomicMarkableReference replace AtomicStampedReference?

**Answer:** Only if a boolean marker captures the required state distinction. It cannot generally represent an arbitrarily advancing revision.

**Question:** Does the weakCompareAndSet method on AtomicStampedReference guarantee the same ordering as its strong variant?

**Answer:** Do not assume so. The documented weak operation permits spurious failure and does not promise ordering guarantees.

## **9. Key Takeaway**

**Version stamping detects intervening transitions only when stamp advancement, coherent observation and stamp lifetime are correctly managed.**

## **10. Authoritative References**

- [AtomicStampedReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicStampedReference.html?utm_source=chatgpt.com)
- [AtomicMarkableReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicMarkableReference.html?utm_source=chatgpt.com)
- [OpenJDK AtomicStampedReference Source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/atomic/AtomicStampedReference.java?utm_source=chatgpt.com)
- *The Art of Multiprocessor Programming*, nonblocking data structures and ABA.

# **Q068. Why is LongAdder better for some metrics but unsuitable for strict sequence generation?**

| Attribute          | Details                                               |
| ------------------ | ----------------------------------------------------- |
| Topic              | Striped counters, Striped64 and aggregation semantics |
| Difficulty         | Expert                                                |
| Interview level    | Staff / Principal                                     |
| Question type      | Performance / Internals / Architecture                |
| Java version       | Java 17/21                                            |
| Interview priority | Critical                                              |

## **1. Interview Answer — 60 Seconds**

AtomicLong maintains one atomic value, so concurrent writers contend on the same shared location.

LongAdder distributes updates across multiple internal cells when contention increases. This reduces competition for individual locations and can improve write throughput for statistical counters.

The trade-off is that sum combines the cells and base value without providing a globally atomic snapshot while updates are occurring.

LongAdder also does not offer incrementAndGet semantics that return a unique sequence value for each increment.

It is therefore suitable for request counts, error counts and frequency maps, but not for unique ID generation, strict admission control, balance accounting or invariant-sensitive coordination.

I use AtomicLong when exact atomic transitions are required and LongAdder when scalable aggregation is the actual requirement.

## **2. The Gotcha**

```java
LongAdder sequence = new LongAdder();

sequence.increment();

return sequence.sum();
```

This does not implement an atomic increment-and-return operation.

Even if every sum invocation happened to observe an accurate aggregate, the increment and sum remain separate operations.

## **3. Problematic Java Code**

```java
import java.util.concurrent.atomic.LongAdder;

public final class BrokenSequenceGenerator {

    private final LongAdder counter =
            new LongAdder();

    public long nextId() {

        counter.increment();

        return counter.sum();
    }
}
```

## **4. Possible Output or Failure Scenario**

| Step | Thread A        | Thread B        | Aggregate |
| ---- | --------------- | --------------- | --------- |
| 1    | increment()     | —               | 1         |
| 2    | —               | increment()     | 2         |
| 3    | sum() returns 2 | —               | 2         |
| 4    | —               | sum() returns 2 | 2         |

Both callers receive identifier 2.

This failure requires no inconsistent sum snapshot. The composition itself is incorrect.

## **5. Corrected Java Code**

### **Solution A — Exact JVM-local sequence**

```java
import java.util.concurrent.atomic.AtomicLong;

public final class LocalSequenceGenerator {

    private final AtomicLong sequence =
            new AtomicLong();

    public long nextId() {

        return sequence.updateAndGet(
                Math::incrementExact
        );
    }
}
```

### **Solution B — Scalable statistical counter**

```java
import java.util.concurrent.atomic.LongAdder;

public final class HttpRequestStatistics {

    private final LongAdder requests =
            new LongAdder();

    private final LongAdder errors =
            new LongAdder();

    public void record(boolean failed) {

        requests.increment();

        if (failed) {

            errors.increment();
        }
    }

    public long requestCount() {

        return requests.sum();
    }

    public long errorCount() {

        return errors.sum();
    }
}
```

The two statistical counters do not form a coherent aggregate snapshot.

For monitoring, that can be acceptable. For strict accounting or exact point-in-time ratios, use an appropriate aggregate representation.

## **6. Why the Solution Works — Striped64 Internals**

### **AtomicLong contention topology**

```mermaid
flowchart TD
    one["Writer 1"] --> value["Single atomic long"]
    two["Writer 2"] --> value
    three["Writer 3"] --> value
    four["Writer 4"] --> value
```

### **LongAdder contention topology**

```mermaid
flowchart TD
    one["Writer 1"] --> cell1["Cell 0"]
    two["Writer 2"] --> cell2["Cell 1"]
    three["Writer 3"] --> cell3["Cell 2"]
    four["Writer 4"] --> cell1
    cell1 --> sum["sum aggregation"]
    cell2 --> sum
    cell3 --> sum
    base["Base value"] --> sum
```

### **OpenJDK implementation model**

LongAdder extends the internal Striped64 implementation.

Important implementation concepts include:

| Internal component | Purpose                                  |
| ------------------ | ---------------------------------------- |
| base               | Fast-path accumulated value              |
| cells              | Dynamically allocated striped storage    |
| Cell.value         | Individually updated partial sum         |
| cellsBusy          | Coordination of structural cell changes  |
| Thread probe       | Selection and redistribution among cells |
| Cell padding       | Mitigation of false sharing              |

Conceptually:

```java
if (lowContention) {

    tryUpdateBase();

} else {

    tryUpdateSelectedCell();

    if (collisionDetected) {

        adjustProbeOrExpandCells();
    }
}
```

This is explanatory pseudocode, not the OpenJDK implementation.

OpenJDK implementations use adaptive striping and atomic cell updates. Internal field layouts, probing and expansion algorithms are not Java API commitments.

### **Aggregate semantics**

Conceptually:

\\[ Sum=Base+\sum\_{i=0}^{N-1}Cell_i \\]

The reads of the individual components do not occur at one globally atomic instant.

The API documents weaker observation semantics during concurrent updates and accurate summation when there are no concurrent modifications.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.oracle.com\&sz=32)

Oracle Documentation



### **Quiescent JMM proof**

When workers finish updating an adder and the coordinator successfully joins them:

\\[ Increment_i \xrightarrow{po} WorkerTermination_i \xrightarrow{hb} SuccessfulJoin_i \xrightarrow{po} Sum \\]

If no other updates occur, the coordinator can read the accurate accumulated result.

The adder itself does not substitute for an independent completion or publication protocol.

## **7. Production Considerations and Trade-offs**

| Property                        | AtomicLong                  | LongAdder                        |
| ------------------------------- | --------------------------- | -------------------------------- |
| Exact atomic scalar read        | Yes                         | Not an atomic aggregate snapshot |
| Unique increment-and-return     | Yes, before wraparound      | No                               |
| Conditional CAS                 | Yes                         | No public equivalent             |
| Shared-location contention      | Higher potential            | Mitigated by striping            |
| Memory consumption              | Lower                       | Potentially higher               |
| Read cost                       | Constant-size scalar access | Aggregation over allocated cells |
| Statistical counter suitability | Good                        | Often excellent                  |
| Strict accounting suitability   | Depends on invariant        | Generally unsuitable             |

### **Spring Boot metrics example**

In a production Spring Boot service, prefer the monitoring abstraction supplied by Micrometer rather than manually exposing every counter.

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

@Service
public final class OrderMetrics {

    private final Counter accepted;

    private final Counter rejected;

    public OrderMetrics(MeterRegistry registry) {

        accepted = Counter.builder("orders.processed")
                .tag("outcome", "accepted")
                .register(registry);

        rejected = Counter.builder("orders.processed")
                .tag("outcome", "rejected")
                .register(registry);
    }

    public void recordAccepted() {

        accepted.increment();
    }

    public void recordRejected() {

        rejected.increment();
    }
}
```

Micrometer's implementation details differ by registry and meter type; do not assume every counter is internally a LongAdder.

Metrics are operational telemetry, not a durable authoritative order ledger.

### **Frequency map**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

public final class OutcomeHistogram {

    public enum Outcome {

        SUCCESS,
        TIMEOUT,
        REJECTED,
        FAILURE
    }

    private final ConcurrentHashMap<Outcome, LongAdder> counts =
            new ConcurrentHashMap<>();

    public void record(Outcome outcome) {

        counts.computeIfAbsent(
                outcome,
                ignored -> new LongAdder()
        ).increment();
    }

    public long count(Outcome outcome) {

        LongAdder value = counts.get(outcome);

        return value == null
                ? 0L
                : value.sum();
    }
}
```

The bounded enum key space prevents uncontrolled metric cardinality growth.

Concurrent removal of counters would introduce additional lifecycle issues, so this example intentionally never removes them.

### **reset and sumThenReset gotchas**

Do not interpret:

```java
long intervalCount = adder.sumThenReset();
```

as a strictly atomic accounting boundary while writers continue updating.

For monitoring, prefer monotonically accumulated counters and calculate interval rates in the telemetry backend when appropriate.

## **8. Follow-up Interview Questions**

**Question:** Does LongAdder maintain exactly one cell per thread?

**Answer:** No. Its cells are shared stripes. Multiple threads can update the same cell, and striping adapts to contention.

**Question:** Is LongAdder always faster?

**Answer:** No. For low contention, frequent reads or memory-sensitive workloads, AtomicLong may perform equally well or better.

**Question:** Is LongAdder a wait-free counter?

**Answer:** Its public contract does not establish such a progress guarantee. OpenJDK uses retry-based updates and structural coordination.

## **9. Key Takeaway**

**LongAdder trades strict atomic aggregate observation for scalable statistical updates.**

## **10. Authoritative References**

- [LongAdder API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)
- [LongAccumulator API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAccumulator.html?utm_source=chatgpt.com)
- [OpenJDK Striped64 Source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/atomic/Striped64.java?utm_source=chatgpt.com)
- [OpenJDK LongAdder Source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/atomic/LongAdder.java?utm_source=chatgpt.com)
- [Micrometer Counter Documentation](https://docs.micrometer.io/micrometer/reference/concepts/counters.html?utm_source=chatgpt.com)

# **Q069. Why must AtomicReference.updateAndGet() functions be free of externally visible side effects?**

| Attribute          | Details                                                                    |
| ------------------ | -------------------------------------------------------------------------- |
| Topic              | Retry-safe functions, speculative execution and transactional side effects |
| Difficulty         | Expert                                                                     |
| Interview level    | Staff / Principal                                                          |
| Question type      | Code Review / Architecture / Reliability                                   |
| Java version       | Java 17/21                                                                 |
| Interview priority | Critical                                                                   |

## **1. Interview Answer — 60 Seconds**

AtomicReference.updateAndGet applies a function to the current value and atomically installs the resulting value.

Under contention, the original state may change before the update is committed, requiring the function to be evaluated again. Therefore, function invocation count is not equivalent to successfully committed update count.

If the function sends a message, charges a customer, writes a database record or mutates shared state, those effects can occur multiple times even though the atomic update succeeds only once.

The update function should calculate a replacement value without externally visible side effects.

For local state changes, perform any necessary effects after successful CAS while recognizing the remaining failure window. For durable business workflows, use transactions, idempotency and transactional outbox patterns instead of assuming CAS provides exactly-once external execution.

## **2. The Gotcha**

```java
state.updateAndGet(current -> {

    sendNotification();

    return nextState(current);
});
```

Incorrect assumption:

```
The atomic update occurs once,
therefore the function executes once.
```

The AtomicReference API allows reevaluation when concurrent updates interfere. The function must be retry-safe.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.oracle.com\&sz=32)

Oracle Documentation



Some OpenJDK implementations may reuse a previously calculated candidate when the observed state has not changed. This optimization does not establish an exactly-once callback guarantee.

## **3. Problematic Java Code**

```java
import java.util.Objects;
import java.util.concurrent.atomic.AtomicReference;
import java.util.function.Consumer;

public final class BrokenBillingState {

    public record Balance(long amount) {}

    private final AtomicReference<Balance> balance =
            new AtomicReference<>(
                    new Balance(1_000)
            );

    private final Consumer<Long> paymentGateway;

    public BrokenBillingState(
            Consumer<Long> paymentGateway) {

        this.paymentGateway =
                Objects.requireNonNull(paymentGateway);
    }

    public Balance debit(long amount) {

        if (amount <= 0) {

            throw new IllegalArgumentException();
        }

        return balance.updateAndGet(current -> {

            if (current.amount() < amount) {

                throw new IllegalStateException(
                        "Insufficient balance"
                );
            }

            // Incorrect: external side effect
            // inside speculative computation.
            paymentGateway.accept(amount);

            return new Balance(
                    current.amount() - amount
            );
        });
    }
}
```

The code can invoke the payment gateway multiple times during one logical debit.

It can also perform a payment on an attempt that subsequently fails local validation after a retry.

## **4. Possible Output or Failure Scenario**

Initial local balance: 1,000 units.

Thread A requests a debit of 100. Thread B requests a debit of 200.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant R as AtomicReference
    participant B as Thread B
    participant P as Payment Gateway
    A->>R: Read balance 1000
    A->>P: Charge 100
    B->>R: Read balance 1000
    B->>P: Charge 200
    B->>R: Commit balance 800
    R-->>B: Success
    A->>R: Attempt commit balance 900
    R-->>A: Conflict
    A->>R: Read balance 800
    A->>P: Charge 100 again
    A->>R: Commit balance 700
    R-->>A: Success
```

Possible result:

| Property                   | Value |
| -------------------------- | ----- |
| Initial local balance      | 1,000 |
| Final local balance        | 700   |
| Local debits committed     | 300   |
| External charges performed | 400   |
| Excess external charge     | 100   |

This is one permitted conflicting execution, not a guaranteed outcome for every invocation.

## **5. Corrected Java Code**

### **Solution A — Pure atomic state update**

```java
import java.util.concurrent.atomic.AtomicReference;

public final class PureBalanceUpdater {

    public record Balance(
            long amount,
            long version
    ) {}

    private final AtomicReference<Balance> state =
            new AtomicReference<>(
                    new Balance(1_000, 0)
            );

    public Balance debit(long amount) {

        if (amount <= 0) {

            throw new IllegalArgumentException();
        }

        return state.updateAndGet(current -> {

            if (current.amount() < amount) {

                throw new IllegalStateException(
                        "Insufficient balance"
                );
            }

            return new Balance(
                    current.amount() - amount,
                    Math.incrementExact(
                            current.version()
                    )
            );
        });
    }

    public Balance snapshot() {

        return state.get();
    }
}
```

The lambda only validates and constructs a candidate immutable state.

### **Solution B — Explicit local commit followed by an effect**

```java
import java.util.Objects;
import java.util.concurrent.atomic.AtomicLong;
import java.util.function.LongConsumer;

public final class LocalUpdateNotifier {

    private final AtomicLong value =
            new AtomicLong();

    public long increment(LongConsumer afterCommit) {

        Objects.requireNonNull(afterCommit);

        long committed = value.updateAndGet(
                Math::incrementExact
        );

        // Invoked once on this successful normal
        // execution path, outside speculative updates.
        afterCommit.accept(committed);

        return committed;
    }
}
```

This avoids repeated callback invocation due to atomic retries.

It does not guarantee transactional consistency between the local update and callback.

If the callback throws, the atomic update remains committed. If the process crashes between the update and callback, the side effect may never occur.

Concurrent callbacks may also execute out of commit order.

## **6. Why the Solution Works — Pure Transition Proof**

Let:

\\[ S'=f(S,Command) \\]

The function \\(f\\) should be retry-safe:

\\[ f(S,Command)\rightarrow CandidateState \\]

Evaluating and discarding a candidate must not change authoritative external state.

```mermaid
flowchart LR
    read["Read current state"] --> calculate["Calculate pure candidate"]
    calculate --> commit{"Atomic commit succeeds?"}
    commit -->|No| discard["Discard candidate"] --> read
    commit -->|Yes| committed["Committed local state"]
    committed --> effects["Apply separately managed effects"]
```

### **Linearizability**

For a successful atomic operation, the linearization point is the atomic state update, not invocation of the update function.

An update function can run before the operation linearizes, run more than once or throw without committing its candidate.

### **Pure versus idempotent**

| Property                       | Meaning                                                                            |
| ------------------------------ | ---------------------------------------------------------------------------------- |
| Pure function                  | No externally visible side effects; result depends on its inputs                   |
| Idempotent operation           | Repeating the logical operation does not introduce additional intended effects     |
| Atomic operation               | Indivisible with respect to the relevant state                                     |
| Exactly-once processing effect | End-to-end property requiring a defined durable operation identity and enforcement |

An idempotent remote call is not necessarily appropriate inside an atomic update function: it can still create latency, consume resources, fail and introduce cancellation complexity.

## **7. Production Considerations and Trade-offs**

### **Transactional outbox architecture**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Boot Service
    participant D as Transactional Database
    participant P as Outbox Publisher
    participant K as Kafka
    participant R as Downstream Consumer
    C->>S: Command with idempotency key
    S->>D: Begin transaction
    S->>D: Claim operation identity
    S->>D: Validate and update aggregate
    S->>D: Insert outbox event
    S->>D: Commit
    S-->>C: Committed operation result
    P->>D: Read committed outbox
    P->>K: Publish event
    K->>R: Deliver event
    Note over R: Deduplicate and apply effect
```

### **Illustrative Spring Boot transaction boundary**

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Service
public class DebitCommandService {

    public interface DebitStore {

        UUID claimAndGetOperation(
                UUID requestId,
                UUID accountId,
                long amount
        );

        boolean isCompleted(UUID operationId);

        boolean debitIfSufficient(
                UUID accountId,
                long amount
        );

        void markCompleted(UUID operationId);
    }

    public interface OutboxStore {

        void appendDebitRequested(
                UUID eventId,
                UUID accountId,
                long amount
        );
    }

    private final DebitStore debitStore;

    private final OutboxStore outboxStore;

    public DebitCommandService(
            DebitStore debitStore,
            OutboxStore outboxStore) {

        this.debitStore = debitStore;

        this.outboxStore = outboxStore;
    }

    @Transactional
    public UUID debit(
            UUID requestId,
            UUID accountId,
            long amount) {

        if (amount <= 0) {

            throw new IllegalArgumentException();
        }

        UUID operationId =
                debitStore.claimAndGetOperation(
                        requestId,
                        accountId,
                        amount
                );

        if (debitStore.isCompleted(operationId)) {

            return operationId;
        }

        if (!debitStore.debitIfSufficient(
                accountId,
                amount)) {

            throw new IllegalStateException(
                    "Insufficient balance"
            );
        }

        outboxStore.appendDebitRequested(
                operationId,
                accountId,
                amount
        );

        debitStore.markCompleted(operationId);

        return operationId;
    }
}
```

This is an integration-oriented architecture skeleton, not a complete financial transaction implementation.

Its correctness requires the DebitStore implementation to acquire exclusive transactional ownership of the operation record, validate the original request payload for duplicate keys, and enforce a database uniqueness constraint. Both stores must participate in the same transaction.

If the external payment ultimately fails, a domain-appropriate pending state and failure or compensation workflow may be necessary. A local debit and an external payment are not automatically one atomic transaction.

### **Failure model**

| Failure point                                            | Required behavior                          |
| -------------------------------------------------------- | ------------------------------------------ |
| Before database commit                                   | Roll back local mutation and outbox        |
| After commit, before response                            | Recover result using idempotency key       |
| After event publication, before publisher acknowledgment | Tolerate duplicate publication             |
| Consumer receives duplicate                              | Deduplicate operation                      |
| External payment result is ambiguous                     | Query or retry with stable idempotency key |

Kafka's transactional capabilities do not automatically extend exactly-once semantics to arbitrary external HTTP services or databases.

## **8. Follow-up Interview Questions**

**Question:** Can logging inside updateAndGet produce duplicate log entries?

**Answer:** Yes. Logging records attempts unless moved to an appropriate post-commit location.

**Question:** Is incrementing another AtomicLong inside the function safe?

**Answer:** The secondary counter's increment may be individually thread-safe, but it can overcount successful primary updates because function evaluations may repeat.

**Question:** Does moving payment execution after CAS create exactly-once billing?

**Answer:** No. It avoids retry-driven callback duplication but leaves a failure window between the local commit and external effect.

## **9. Key Takeaway**

**Atomic update functions compute candidates; they must not treat speculative evaluation as a committed business event.**

## **10. Authoritative References**

- [AtomicReference.updateAndGet API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com#updateAndGet\(java.util.function.UnaryOperator\))
- [AtomicInteger API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html?utm_source=chatgpt.com)
- [Spring Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html?utm_source=chatgpt.com)
- [Debezium Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html?utm_source=chatgpt.com)
- [Kafka Design Documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com#design)

# **Q070. How do VarHandle access modes differ, and why doesn't CAS alone guarantee wait-free progress?**

| Attribute          | Details                                                        |
| ------------------ | -------------------------------------------------------------- |
| Topic              | VarHandle, memory ordering and nonblocking progress guarantees |
| Difficulty         | Expert                                                         |
| Interview level    | Staff / Principal / Distinguished Engineer                     |
| Question type      | JMM / JVM Internals / Algorithm Analysis                       |
| Java version       | Java 17/21                                                     |
| Interview priority | Critical                                                       |

## **1. Interview Answer — 60 Seconds**

VarHandle provides typed access to fields and array elements with different memory-ordering strengths.

Plain accesses behave like ordinary field accesses. Opaque accesses provide atomicity and coherence for the targeted location without general cross-variable publication guarantees. Release writes and matching acquire reads support directional publication protocols. Volatile accesses provide stronger ordering, including the required total ordering of volatile operations.

VarHandle also exposes atomic read-modify-write operations with distinct ordering semantics and strong or weak comparison variants.

However, an atomic CAS instruction does not make a retry-based algorithm wait-free. A competing thread may repeatedly win, leaving another thread retrying indefinitely.

Wait-freedom requires a bounded number of algorithmic steps for every operation. Lock-freedom requires system-wide progress, not guaranteed completion for every participant.

## **2. The Gotcha**

Two common but incorrect assumptions are:

```
Opaque reads are equivalent to volatile reads.

CAS-based algorithms always guarantee
that every thread eventually completes.
```

The first confuses per-location coherence with cross-location memory ordering.

The second confuses atomicity with algorithmic progress.

### **VarHandle access-mode matrix**

| Mode     | Read API    | Write API   | Ordering characteristics                                  |
| -------- | ----------- | ----------- | --------------------------------------------------------- |
| Plain    | get         | set         | Ordinary access semantics                                 |
| Opaque   | getOpaque   | setOpaque   | Atomic and coherent access to the targeted variable       |
| Acquire  | getAcquire  | —           | Orders relevant later accesses after matching publication |
| Release  | —           | setRelease  | Orders relevant earlier accesses before publication       |
| Volatile | getVolatile | setVolatile | Stronger volatile ordering                                |

Plain accesses guarantee bitwise atomicity for references and primitive values up to 32 bits; plain long and double accesses do not have the same universal guarantee.

The stronger modes provide the documented ordering and atomicity properties.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.oracle.com\&sz=32)

Oracle Documentation



## **3. Problematic Java Code**

### **Incorrect opaque publication**

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public final class OpaquePublicationProblem
```
