# **Java Collections & Generics — Batch 7**

## **Q061–Q070: Advanced Concurrent Collections, Thread Safety and Java Memory Model**

**Target audience:** Senior Software Engineer, Staff Engineer, Principal Engineer, Solution Architect\
**Java versions:** Java 17 and Java 21, with historical Java 7/8 comparisons\
**Master index:** 100 questions\
**Previous completion:** 60/100\
**Completion after this batch:** 70/100

This batch focuses on the distinction between data-structure thread safety, atomic operations, safe publication, snapshot consistency, application-level invariants and distributed-system correctness.

### **Batch 7 question index**

| ID   | Interview question                                                                                     | Difficulty |
| ---- | ------------------------------------------------------------------------------------------------------ | ---------- |
| Q061 | How does modern ConcurrentHashMap achieve concurrency without segment-based locking?                   | Expert     |
| Q062 | Why does ConcurrentHashMap.computeIfAbsent not guarantee exactly-once business execution?              | Expert     |
| Q063 | Why does storing ArrayList inside ConcurrentHashMap not make the list thread-safe?                     | Advanced   |
| Q064 | Why can ConcurrentHashMap with LongAdder still produce an inconsistent aggregate snapshot?             | Expert     |
| Q065 | Why must synchronized collections be externally synchronized during iteration?                         | Advanced   |
| Q066 | Why can compound operations on Collections.synchronizedMap still race?                                 | Advanced   |
| Q067 | Why can CopyOnWriteArrayList cause excessive allocation and retain old elements?                       | Advanced   |
| Q068 | Why is ConcurrentLinkedQueue.size unsuitable for frequent flow-control decisions?                      | Advanced   |
| Q069 | Why can BlockingQueue consumers observe inconsistent state when objects are mutated after publication? | Expert     |
| Q070 | Why is ConcurrentSkipListMap not a drop-in replacement for ConcurrentHashMap in every workload?        | Expert     |

### **Technical correctness conventions**

Throughout this batch, distinguish the following layers:

| Layer                                                 | Authority                                                      |
| ----------------------------------------------------- | -------------------------------------------------------------- |
| Language and memory-model guarantees                  | Java Language Specification                                    |
| Collection behavior and operation contracts           | Java SE API documentation                                      |
| CAS, node structures, locking and resizing mechanisms | Version-specific OpenJDK implementation                        |
| Algorithmic complexity                                | Mathematical analysis under stated assumptions                 |
| Throughput, allocation rate and latency               | Workload-dependent empirical measurements                      |
| Distributed business correctness                      | Application protocols, persistence and failure-recovery design |

# **Q061. How does modern ConcurrentHashMap achieve concurrency without segment-based locking?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Expert\
**Interview type:** Data Structure Internals / CAS / Synchronization / JMM / Scalability\
**Java version:** Java 7 historical comparison; Java 8–21 modern architecture

## **1. Interview-style answer — 60 seconds**

Java 7 ConcurrentHashMap used a segmented architecture in which multiple independently locked segments managed separate portions of the hash table.

Since Java 8, ConcurrentHashMap has used a unified table with finer-grained update coordination. Inserting into an empty bin can use CAS, while updates to occupied bins can synchronize on the bin's first node. Heavily collided bins can use tree-based structures.

Retrievals generally avoid monitor locking through atomic table access and volatile node fields. Resizing is cooperative, allowing multiple threads to transfer bins into a new table using forwarding nodes and shared resize-control state.

This improves concurrency across independent bins without relying on a fixed segment count. However, hot keys, hash collisions, expensive mapping functions and resizing can still introduce contention. Modern ConcurrentHashMap is not a universally lock-free data structure.

## **2. Gotcha and common misconceptions**

| Misconception                                         | Reality                                                              |
| ----------------------------------------------------- | -------------------------------------------------------------------- |
| ConcurrentHashMap always uses 16 segments             | Modern implementations do not use fixed segment-based update locking |
| concurrencyLevel determines the number of locks       | In modern implementations it primarily influences initial sizing     |
| ConcurrentHashMap is completely lock-free             | Certain updates use synchronization                                  |
| Every key has an independent lock                     | Different keys can share a bin                                       |
| CAS never blocks or retries                           | CAS may repeatedly fail under contention                             |
| Resizing locks the entire map                         | Modern resizing is cooperative                                       |
| ConcurrentHashMap guarantees constant-time operations | Complexity depends on hashing, collisions, resizing and contention   |

The most important architectural distinction is that modern ConcurrentHashMap combines multiple concurrency mechanisms instead of relying on a single locking strategy.

## **3. Problematic Java code**

### **Gotcha: Adding a global lock around independent map updates**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

public class GlobalLockGotcha {

    private final ConcurrentHashMap<String, Integer> map =
            new ConcurrentHashMap<>();

    public void increment(String key) {

        synchronized (map) {

            map.merge(key, 1, Integer::sum);
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        var registry = new GlobalLockGotcha();

        var start = new CountDownLatch(1);

        Thread first = new Thread(() -> {

            await(start);

            for (int i = 0; i < 100_000; i++) {

                registry.increment("orders");
            }
        });

        Thread second = new Thread(() -> {

            await(start);

            for (int i = 0; i < 100_000; i++) {

                registry.increment("payments");
            }
        });

        first.start();
        second.start();

        start.countDown();

        first.join();
        second.join();

        System.out.println(
                registry.map.get("orders")
        );

        System.out.println(
                registry.map.get("payments")
        );
    }

    private static void await(CountDownLatch latch) {

        try {

            latch.await();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(ex);
        }
    }
}
```

## **4. Expected output or behavior**

```
100000
100000
```

The implementation is logically correct for the demonstrated counters.

The problem is unnecessary global serialization.

Both threads must acquire the same external monitor even though they update independent keys.

This example demonstrates a scalability design flaw, not a data race. No particular throughput degradation is asserted without benchmarking.

## **5. Corrected Java code**

### **Solution: Use the map's atomic per-mapping operations**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

public class FineGrainedUpdateSolution {

    private final ConcurrentHashMap<String, Integer> map =
            new ConcurrentHashMap<>();

    public void increment(String key) {

        map.merge(key, 1, Integer::sum);
    }

    public static void main(String[] args)
            throws InterruptedException {

        var registry = new FineGrainedUpdateSolution();

        var start = new CountDownLatch(1);

        Thread first = new Thread(() -> {

            await(start);

            for (int i = 0; i < 100_000; i++) {

                registry.increment("orders");
            }
        });

        Thread second = new Thread(() -> {

            await(start);

            for (int i = 0; i < 100_000; i++) {

                registry.increment("payments");
            }
        });

        first.start();
        second.start();

        start.countDown();

        first.join();
        second.join();

        System.out.println(
                registry.map.get("orders")
        );

        System.out.println(
                registry.map.get("payments")
        );
    }

    private static void await(CountDownLatch latch) {

        try {

            latch.await();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(ex);
        }
    }
}
```

**Expected output:**

```
100000
100000
```

The unnecessary application-level monitor has been removed.

The map now coordinates updates through its own concurrency mechanisms.

## **6. Why the solution works**

### **Java 7 segmented architecture**
```mermaid
flowchart TD
    map["Java 7 ConcurrentHashMap"]
    map --> first["Segment 1 with its own lock"] & second["Segment 2 with its own lock"]
    first --> firstBins["Segment 1 bins"]
    second --> secondBins["Segment 2 bins"]
```

Updates within a segment competed for that segment's lock.

Updates to different segments could proceed independently.

### **Java 8–21 architecture**
```mermaid
flowchart TD
    update["Locate the target bin in the unified table"] --> state{"Bin state"}
    state -->|Empty| cas["Try CAS to install the first node"]
    state -->|Occupied| monitor["Coordinate the update on the bin"]
    state -->|Forwarded during resize| migrate["Help transfer and retry"]
```

Modern implementations coordinate updates according to the current state of the relevant bin.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 Principal implementation fields**

Conceptually, OpenJDK 17/21 ConcurrentHashMap contains fields resembling:

```java
transient volatile Node<K, V>[] table;

private transient volatile Node<K, V>[] nextTable;

private transient volatile long baseCount;

private transient volatile int sizeCtl;

private transient volatile int transferIndex;

private transient volatile CounterCell[] counterCells;
```

These are implementation details, not Java SE API requirements.

| Field         | Responsibility                             |
| ------------- | ------------------------------------------ |
| table         | Current hash table                         |
| nextTable     | Destination table during resizing          |
| baseCount     | Base mapping-count accumulator             |
| counterCells  | Distributed count updates under contention |
| sizeCtl       | Initialization and resize-control state    |
| transferIndex | Coordinates allocation of transfer work    |

### **7.2 Node representation**

Simplified representation:

```java
static class Node<K, V> {

    final int hash;

    final K key;

    volatile V val;

    volatile Node<K, V> next;
}
```

The final key and hash fields support stable node identity.

Volatile value and next fields support visibility of mapping replacements and linked-node changes.

This does not make the objects referenced by key or val immutable.

### **7.3 Hash spreading and bin selection**

Modern ConcurrentHashMap uses a hash-spreading operation conceptually equivalent to:

```java
static int spread(int hash) {

    return (hash ^ (hash >>> 16))
            & 0x7fffffff;
}
```

For a table of length \\(n\\), where \\(n\\) is a power of two:

\\[ index=(n-1)\mathbin{\&}hash \\]

The spread operation incorporates higher-order hash bits into the lower bits used for indexing.

The sign bit is cleared because negative hash values are used for special internal node types.

### **7.4 Empty-bin CAS insertion**

Simplified algorithm:

```java
if (bin == null) {

    if (casTabAt(
            table,
            index,
            null,
            new Node<>(hash, key, value)
    )) {

        // Mapping installed successfully.
    }
}
```

CAS atomically verifies that the table slot remains empty before publishing the new node.

CAS failure does not imply that the complete map operation fails. The implementation can retry or choose another update path.

### **7.5 Occupied-bin synchronization**

For an ordinary occupied bin, an update can conceptually follow this pattern:

```java
synchronized (firstNode) {

    if (tabAt(table, index) == firstNode) {

        // Traverse and update the current bin.
    }
}
```

The revalidation is important because the table slot may have changed before the thread acquired the monitor.

For example, resizing or treeification may have replaced the original bin head.

Different bins can be updated concurrently, but keys colliding into the same bin may contend.

### **7.6 Tree bins**

Representative OpenJDK 17/21 constants:

```java
TREEIFY_THRESHOLD = 8;

UNTREEIFY_THRESHOLD = 6;

MIN_TREEIFY_CAPACITY = 64;
```

These thresholds participate in treeification, untreeification and resize decisions.

They should not be interpreted as a universal promise that exactly eight colliding insertions always produce a tree.

Tree bins use red-black tree structures and additional coordination mechanisms.

Ordinary tree searches can achieve logarithmic behavior when keys support effective ordering. However, pathological equal-hash keys without a useful comparison order can require broader searches.

Therefore, unconditional worst-case O(log N) lookup for all tree-bin workloads is an oversimplification.

### **7.7 Cooperative resizing**

When the table needs to grow, the implementation allocates a destination table and coordinates transfer work among participating threads.

The implementation uses transferIndex to allocate ranges of bins to resizing participants.

A ForwardingNode indicates that the old bin has already been transferred and that operations should consult the new table.

### **7.8 ForwardingNode lookup behavior**

A lookup encountering a forwarding node can follow the destination table.

An update encountering a resize marker may also participate in transfer work.

### **7.9 Resize splitting mathematics**

When table capacity doubles from \\(n\\) to \\(2n\\):

\\[ oldIndex=hash\mathbin{\&}(n-1) \\]

\\[ newIndex=hash\mathbin{\&}(2n-1) \\]

Only one additional index bit becomes relevant.

Therefore:

\\[ newIndex= \begin{cases} oldIndex,& hash\mathbin{\&}n=0\\\ oldIndex+n,& hash\mathbin{\&}n\ne0 \end{cases} \\]

Example:

| Spread hash | Old capacity | Old index | New capacity | New index |
| ----------- | ------------ | --------- | ------------ | --------- |
| 5           | 16           | 5         | 32           | 5         |
| 21          | 16           | 5         | 32           | 21        |
| 37          | 16           | 5         | 32           | 5         |
| 53          | 16           | 5         | 32           | 21        |

The implementation can partition an old bin into low and high destinations without invoking every key's hashCode again.

### **7.10 sizeCtl semantics**

| State                          | General meaning                   |
| ------------------------------ | --------------------------------- |
| Zero before initialization     | Default initialization behavior   |
| Positive before initialization | Initial table-sizing control      |
| Positive after initialization  | Resize threshold                  |
| -1                             | Initialization in progress        |
| Other negative values          | Encoded resize coordination state |

The negative resize state incorporates a resize stamp and participation-control information.

Do not assume that the absolute value of sizeCtl directly equals the number of resizing threads.

### **7.11 Java Memory Model proof**

The Java SE ConcurrentHashMap contract provides a happens-before relationship between an update for a key and a non-null retrieval reporting that update.

By transitivity:

\\[ Initialization\xrightarrow{hb}ReaderAccess \\]

This guarantees visibility of the relevant pre-publication writes.

It does not automatically synchronize mutations performed on the value after insertion.

### **7.12 Contention mathematics**

Assume \\(T\\) concurrent updates are independently and uniformly distributed across \\(B\\) bins.

The expected number of colliding update pairs is:

\\[ E[C]=\frac{T(T-1)}{2B} \\]

For 32 concurrent updates:

| Effective bins | Expected colliding pairs |
| -------------- | ------------------------ |
| 16             | 31                       |
| 64             | 7.75                     |
| 256            | 1.94                     |
| 1,024          | 0.48                     |

This is an illustrative occupancy model, not a throughput benchmark or a direct prediction of lock contention.

Real workloads often violate uniform-distribution assumptions because of hot tenants, popular products or skewed access patterns.

### **7.13 Complexity analysis**

| Operation       | Typical algorithmic cost                     | Important qualification                        |
| --------------- | -------------------------------------------- | ---------------------------------------------- |
| get             | Expected O(1)                                | Collision-dependent                            |
| put             | Expected amortized O(1)                      | Resize and contention costs                    |
| putIfAbsent     | Expected O(1)                                | Atomic conditional update                      |
| compute         | Lookup plus function cost                    | Competing updates may wait                     |
| Resize          | O(N+B) total work under ordinary assumptions | Distributed among participating threads        |
| Tree-bin lookup | Often O(log K)                               | Depends on key ordering and collision behavior |
| Iteration       | O(N+B) for ordinary stable table traversal   | Weakly consistent                              |

N is the number of mappings, B is the table capacity and K is the number of entries in a bin.

## **8. Production-grade engineering best practices**

### **Spring Boot concurrent service registry**

```java
import java.net.URI;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

public final class ServiceRegistry {

    public record Endpoint(
            URI address,
            long version
    ) {}

    private final ConcurrentHashMap<String, Endpoint>
            endpoints = new ConcurrentHashMap<>();

    public void register(
            String service,
            Endpoint candidate
    ) {

        endpoints.compute(
                service,
                (key, existing) ->
                        existing == null
                        || candidate.version() > existing.version()
                                ? candidate
                                : existing
        );
    }

    public Optional<Endpoint> find(String service) {

        return Optional.ofNullable(
                endpoints.get(service)
        );
    }
}
```

The registry uses immutable values and atomic version-aware replacement.

This design assumes version ordering is authoritative for each service.

### **Production architecture**
```mermaid
flowchart TD
    events["Versioned configuration events"] --> first["Application instance 1"]
    events --> second["Application instance 2"]
    first --> firstMap["Local ConcurrentHashMap"]
    second --> secondMap["Local ConcurrentHashMap"]
```

For Kubernetes deployments, each application instance maintains its own registry. Kafka or another configuration distribution mechanism must address replay, ordering, missed updates and recovery.

Local ConcurrentHashMap atomicity does not establish cross-pod consistency.

### **Engineering trade-offs**

| Requirement                        | Recommendation                           |
| ---------------------------------- | ---------------------------------------- |
| Independent concurrent key updates | ConcurrentHashMap                        |
| Hot-key frequency counting         | Consider LongAdder                       |
| Atomic multi-key configuration     | Immutable aggregate with AtomicReference |
| Bounded cache with expiration      | Caffeine or equivalent                   |
| Durable shared business state      | Transactional persistence                |
| Ordered concurrent range queries   | ConcurrentSkipListMap                    |

Avoid adding global locks unless a higher-level invariant genuinely requires them.

## **9. Interviewer follow-up questions**

**Q: Is ConcurrentHashMap.get wait-free?**

The API does not establish a formal wait-free guarantee. Retrievals generally avoid locking and do not entail ordinary update-monitor acquisition, but implementation traversal, resizing and collision behavior must be considered.

**Q: Can different keys block one another?**

Yes. Keys sharing a bin can contend during updates. Expensive mapping functions and tree-bin coordination can also affect competing operations.

**Q: Does concurrencyLevel still determine segment count?**

No. In modern implementations it is retained as a constructor sizing hint rather than a fixed segment-lock count.

## **10. Key takeaway**

**Modern ConcurrentHashMap combines CAS, bin-level synchronization, volatile publication, tree bins and cooperative resizing. It improves concurrency through finer-grained coordination, but it is neither universally lock-free nor immune to hot-key contention.**

# **Q062. Why does ConcurrentHashMap.computeIfAbsent not guarantee exactly-once business execution?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Expert\
**Interview type:** Atomic Computation / Reservation Nodes / Idempotency / Distributed Transactions\
**Java version:** Java 8–21

## **1. Interview-style answer — 60 seconds**

ConcurrentHashMap.computeIfAbsent atomically establishes a mapping when a key is absent. It coordinates competing computations so that successful initialization does not require an application-level check-then-act sequence.

However, its atomicity applies to the map operation, not the complete lifecycle of an external business action.

If the mapping function returns null, throws an exception or the mapping is subsequently removed, a later invocation can execute the function again. A process restart also loses the in-memory mapping.

For example, charging a payment provider inside computeIfAbsent can duplicate a charge if the provider succeeds but the mapping function fails before returning.

Therefore, use computeIfAbsent for appropriate local initialization. For durable business execution, use persistent idempotency records, transactional state transitions, external idempotency keys and recovery mechanisms.

## **2. Gotcha and common misconceptions**

```java
cache.computeIfAbsent(
        orderId,
        id -> paymentProvider.charge(id)
);
```

This does not guarantee that the payment provider charges an order exactly once.

| Guarantee                                      | Provided by computeIfAbsent? |
| ---------------------------------------------- | ---------------------------- |
| Atomic local mapping computation               | Yes                          |
| Safe publication of a successful mapping       | Yes                          |
| Mapping function executes once per key forever | No                           |
| Rollback of external side effects              | No                           |
| Durability after process restart               | No                           |
| Coordination across Kubernetes pods            | No                           |
| Exactly-once distributed business execution    | No                           |

The Java SE contract describes the computation as atomic and specifies mapping-function invocation behavior for an individual method invocation. It does not promise lifetime uniqueness of execution.

## **3. Problematic Java code**

The following deterministic example simulates a successful external side effect followed by a local failure.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public class ComputeFailureGotcha {

    private static final AtomicInteger charges =
            new AtomicInteger();

    private static final ConcurrentHashMap<String, String>
            payments = new ConcurrentHashMap<>();

    private static String charge(String orderId) {

        int attempt = charges.incrementAndGet();

        if (attempt == 1) {

            throw new IllegalStateException(
                    "Failure after external charge"
            );
        }

        return "PAID";
    }

    public static void main(String[] args) {

        for (int i = 0; i < 2; i++) {

            try {

                System.out.println(
                        payments.computeIfAbsent(
                                "order-101",
                                ComputeFailureGotcha::charge
                        )
                );

            } catch (IllegalStateException ex) {

                System.out.println(ex.getMessage());
            }
        }

        System.out.println(
                "External charges: " + charges.get()
        );

        System.out.println(
                "Cached mappings: " + payments.size()
        );
    }
}
```

## **4. Expected output or behavior**

```
Failure after external charge
PAID
External charges: 2
Cached mappings: 1
```

The first mapping computation fails and establishes no mapping.

The second invocation sees an absent key and executes the function again.

The final map appears correct, but the simulated external charge occurred twice.

No concurrency is required to expose this failure.

## **5. Corrected Java code**

### **Solution A: Restrict computeIfAbsent to local initialization**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

public class LocalInitializationSolution {

    record Customer(String id) {}

    public static void main(String[] args)
            throws InterruptedException {

        var cache =
                new ConcurrentHashMap<String, Customer>();

        var creations = new AtomicInteger();

        var start = new CountDownLatch(1);

        Runnable task = () -> {

            try {

                start.await();

                cache.computeIfAbsent(
                        "customer-101",
                        id -> {

                            creations.incrementAndGet();

                            return new Customer(id);
                        }
                );

            } catch (InterruptedException ex) {

                Thread.currentThread().interrupt();
            }
        };

        Thread first = new Thread(task);
        Thread second = new Thread(task);

        first.start();
        second.start();

        start.countDown();

        first.join();
        second.join();

        System.out.println(
                "Created: " + creations.get()
        );

        System.out.println(
                cache.get("customer-101")
        );
    }
}
```

**Expected output under normal execution:**

```
Created: 1
Customer[id=customer-101]
```

The initializer succeeds, returns a non-null value and no thread removes or replaces the mapping.

### **Solution B: Coordinate in-flight work without executing remote I/O inside the map computation**

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Supplier;

public final class SingleFlight {

    private final ConcurrentHashMap<
            String,
            CompletableFuture<String>
            > inFlight = new ConcurrentHashMap<>();

    public CompletableFuture<String> execute(
            String key,
            Supplier<String> operation
    ) {

        var candidate = new CompletableFuture<String>();

        var existing = inFlight.putIfAbsent(
                key,
                candidate
        );

        if (existing != null) {

            return existing.copy();
        }

        try {

            candidate.complete(operation.get());

        } catch (RuntimeException ex) {

            candidate.completeExceptionally(ex);

        } catch (Error error) {

            candidate.completeExceptionally(error);

            throw error;

        } finally {

            inFlight.remove(key, candidate);
        }

        return candidate.copy();
    }

    public static void main(String[] args) {

        var singleFlight = new SingleFlight();

        System.out.println(
                singleFlight.execute(
                        "customer-101",
                        () -> "Alice"
                ).join()
        );

        System.out.println(
                singleFlight.execute(
                        "customer-101",
                        () -> "Alice"
                ).join()
        );
    }
}
```

**Output:**

```
Alice
Alice
```

This is a process-local single-flight coordinator, not a persistent cache.

The winning caller executes the operation synchronously. Overlapping callers that observe the installed future share its result. Later callers can start new work after removal.

Returning a copy of the future prevents callers from directly completing or cancelling the shared internal future.

A production asynchronous implementation would additionally require bounded execution, timeout handling, admission control and careful cancellation semantics.

## **6. Why the solution works**

### **Mapping-function failure lifecycle**
```mermaid
flowchart TD
    lookup["Call computeIfAbsent"] --> cached{"Mapping present?"}
    cached -->|Yes| current["Return existing value"]
    cached -->|No| compute["Call mapping function"]
    compute --> outcome{"Function outcome"}
    outcome -->|Returns a value| stored["Publish mapping and return value"]
    outcome -->|Returns null| absent["Leave mapping absent"]
    outcome -->|Throws| failed["Propagate error and leave mapping absent"]
```

### **Exactly-once failure boundary**
```mermaid
sequenceDiagram
    participant Caller
    participant Map as ConcurrentHashMap
    participant Pay as Payment provider
    Caller->>Map: computeIfAbsent for order-101
    Map->>Pay: Charge payment
    Pay-->>Map: Charge succeeds
    Note over Map: Mapping function throws before returning
    Map-->>Caller: Exception with no mapping installed
    Caller->>Map: Retry computeIfAbsent
    Map->>Pay: Charge again
```

Map atomicity cannot roll back a successful external side effect.

### **Single-flight coordination**
```mermaid
flowchart TD
    submit["Caller offers a future using putIfAbsent"] --> owner{"Caller installed the future?"}
    owner -->|Yes| execute["Run the operation and complete the future"]
    owner -->|No| wait["Observe the existing future"]
    execute --> remove["Remove the completed in-flight entry"]
    wait --> result["Receive the shared outcome"]
    execute --> result
```

This coordinates overlapping work within one process without holding the map's internal update coordination throughout remote I/O.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 ReservationNode**

For certain absent-bin computation paths, modern ConcurrentHashMap uses a special internal ReservationNode.

Simplified conceptual algorithm:

```java
if (bin == null) {

    ReservationNode<K, V> reservation =
            new ReservationNode<>();

    synchronized (reservation) {

        if (casTabAt(
                table,
                index,
                null,
                reservation
        )) {

            Node<K, V> replacement = null;

            try {

                V value = mappingFunction.apply(key);

                if (value != null) {

                    replacement =
                            new Node<>(
                                    hash,
                                    key,
                                    value
                            );
                }

            } finally {

                setTabAt(
                        table,
                        index,
                        replacement
                );
            }
        }
    }
}
```

This is explanatory pseudocode, not a complete OpenJDK implementation.

Reservation nodes are not the universal mechanism for every computeIfAbsent execution path.

Occupied bins use other coordination paths.

### **7.2 Recursive computation gotcha**

```java
import java.util.concurrent.ConcurrentHashMap;

public class RecursiveComputationGotcha {

    public static void main(String[] args) {

        var map =
                new ConcurrentHashMap<String, String>();

        try {

            map.computeIfAbsent(
                    "A",
                    key -> map.computeIfAbsent(
                            key,
                            ignored -> "value"
                    )
            );

        } catch (IllegalStateException ex) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }

        System.out.println(map.size());
    }
}
```

**Expected OpenJDK 17/21 output:**

```
IllegalStateException
0
```

The API permits IllegalStateException when a recursive update is detectably incompatible with computation completion.

Not every possible recursive dependency is guaranteed to be detected.

Mapping functions must not attempt to update other mappings of the same map in violation of the computation contract.

### **7.3 Computation result matrix**

| Mapping-function outcome      | Mapping established?         | Later computation possible?      |
| ----------------------------- | ---------------------------- | -------------------------------- |
| Returns non-null value        | Yes                          | After removal or later absence   |
| Returns null                  | No                           | Yes                              |
| Throws exception              | No                           | Yes                              |
| Never completes               | Not successfully established | Competing updates may be delayed |
| Recursive incompatible update | May fail                     | Depends on resulting state       |

### **7.4 Hot-bin throughput model**

Assume a serialized computation region is occupied for average duration \\(S\\).

An idealized upper bound for operations requiring that same serialized region is:

\\[ \mu\leq\frac{1}{S} \\]

For a mapping function taking 100 milliseconds:

\\[ \mu\leq10\text{ computations/second} \\]

This is a simplified serialized-region model.

It does not imply that the entire map is limited to ten operations per second. Other bins and ordinary retrievals can behave differently.

### **7.5 JMM publication**

A successfully established mapping safely publishes the relevant pre-insertion writes to a reader that observes it.

For the single-flight example, completing the future provides the result-publication mechanism. The map claim itself does not establish completion of the downstream operation.

A caller observing the future reference must still await its completion.

## **8. Production-grade engineering best practices**

### **Durable idempotency architecture**
```mermaid
stateDiagram-v2
    [*] --> Received: Persist idempotency key
    Received --> Processing: Claim request conditionally
    Processing --> Completed: Persist successful outcome
    Processing --> Reconcile: Outcome is unknown
    Reconcile --> Completed: Confirm provider outcome
```

For payment processing, use a persistent state machine instead of treating a concurrent map as the authoritative execution record.

### **PostgreSQL uniqueness boundary**

```
CREATE TABLE payment_execution (
    tenant_id VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(200) NOT NULL,
    request_hash VARCHAR(128) NOT NULL,
    status VARCHAR(30) NOT NULL,
    provider_reference VARCHAR(200),
    version BIGINT NOT NULL DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (tenant_id, idempotency_key)
);
```

Atomic conditional transition:

```
UPDATE payment_execution
SET status = 'PROCESSING',
    version = version + 1,
    updated_at = now()
WHERE tenant_id = :tenantId
  AND idempotency_key = :idempotencyKey
  AND status = 'PENDING'
  AND version = :expectedVersion;
```

Only the worker whose update affects one row has successfully acquired that state transition.

### **Distributed execution design**

The database transaction should not remain open while waiting for an arbitrary remote payment call.

The design must account for worker crashes, duplicate delivery, claim recovery, request-hash conflicts and provider-specific idempotency guarantees.

Kafka transactions can coordinate supported Kafka operations, but they do not automatically make external database or payment side effects exactly once.

## **9. Interviewer follow-up questions**

**Q: Can computeIfAbsent invoke its mapping function again after an exception?**

Yes. A failed computation does not establish the mapping. A subsequent invocation can attempt initialization again.

**Q: Is putIfAbsent better than computeIfAbsent for expensive remote calls?**

Installing an in-flight future with putIfAbsent can move remote execution outside internal map computation. It is useful for single-flight coordination but requires explicit failure, timeout and lifecycle management.

**Q: Does a distributed lock solve exactly-once payment execution?**

Not by itself. Lease expiration, process pauses, network partitions and ambiguous external outcomes still require durable state and appropriate external idempotency.

## **10. Key takeaway**

**computeIfAbsent guarantees atomic local mapping computation, not exactly-once external execution. Keep initialization and business-side-effect guarantees within their appropriate consistency boundaries.**

# **Q063. Why does storing ArrayList inside ConcurrentHashMap not make the list thread-safe?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Advanced\
**Interview type:** Nested Mutable State / Safe Publication / Ownership / Lost Updates\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

ConcurrentHashMap protects its own mapping operations, not arbitrary mutable objects stored as values.

If a map contains an ArrayList, computeIfAbsent can safely initialize and publish that list. However, once multiple threads retrieve the same list, concurrent calls to add, remove or set are governed by ArrayList's own thread-safety limitations.

The map does not intercept those operations or acquire locks on behalf of the list.

This can cause lost updates, inconsistent traversal and data races.

Solutions include storing an appropriate concurrent collection, using immutable values with atomic map replacement, or introducing explicit per-key synchronization that protects every access to the mutable value.

The correct choice depends on read/write frequency, snapshot requirements, value size and lifecycle management. Safe publication must not be confused with ongoing mutation safety.

## **2. Gotcha and common misconceptions**

```java
map.computeIfAbsent(
        customerId,
        ignored -> new ArrayList<>()
).add(order);
```

The atomic map computation ends before the subsequent list.add operation executes.

| Operation                             | Protected by map? |
| ------------------------------------- | ----------------- |
| Initialize list mapping               | Yes               |
| Retrieve list reference               | Yes               |
| Add to retrieved ArrayList            | No                |
| Iterate retrieved ArrayList           | No                |
| Mutate objects stored inside the list | No                |
| Atomically replace mapping            | Yes               |

## **3. Problematic Java code**

The following example deterministically demonstrates a lost update on a nested ArrayList value.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CyclicBarrier;

public class NestedMutableValueGotcha {

    public static void main(String[] args)
            throws InterruptedException {

        var map =
                new ConcurrentHashMap<String, List<Integer>>();

        map.put(
                "orders",
                new ArrayList<>(List.of(0))
        );

        var bothRead = new CyclicBarrier(2);

        Runnable increment = () -> {

            List<Integer> values = map.get("orders");

            int previous = values.get(0);

            await(bothRead);

            values.set(0, previous + 1);
        };

        Thread first = new Thread(increment);
        Thread second = new Thread(increment);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(map.get("orders"));
    }

    private static void await(CyclicBarrier barrier) {

        try {

            barrier.await();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(ex);

        } catch (
                java.util.concurrent.BrokenBarrierException ex
        ) {

            throw new IllegalStateException(ex);
        }
    }
}
```

## **4. Expected output or behavior**

```
[1]
```

The expected business result after two increments is:

```
[2]
```

Both threads read zero before either writes the replacement.

Both subsequently write one.

The barrier establishes the required ordering for the demonstration, but the two writes to the same list element remain conflicting unsynchronized accesses.

Concurrent structural modifications using ArrayList.add can produce additional failures, including lost elements or inconsistent internal state.

## **5. Corrected Java code**

### **Solution A: Immutable values with atomic replacement**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

public class ImmutableNestedValueSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var map =
                new ConcurrentHashMap<String, List<Integer>>();

        map.put("orders", List.of(0));

        var start = new CountDownLatch(1);

        Runnable increment = () -> {

            try {

                start.await();

                map.compute("orders", (key, previous) -> {

                    var replacement =
                            new ArrayList<>(previous);

                    replacement.set(
                            0,
                            replacement.get(0) + 1
                    );

                    return List.copyOf(replacement);
                });

            } catch (InterruptedException ex) {

                Thread.currentThread().interrupt();
            }
        };

        Thread first = new Thread(increment);
        Thread second = new Thread(increment);

        first.start();
        second.start();

        start.countDown();

        first.join();
        second.join();

        System.out.println(map.get("orders"));
    }
}
```

**Output:**

```
[2]
```

Each computation creates and publishes a replacement list.

No thread mutates the previously published list.

### **Solution B: Store a concurrent collection**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentLinkedQueue;

public class ConcurrentNestedCollection {

    public static void main(String[] args)
            throws InterruptedException {

        var map =
                new ConcurrentHashMap<
                        String,
                        ConcurrentLinkedQueue<Integer>
                        >();

        Runnable append = () -> {

            for (int i = 0; i < 10_000; i++) {

                map.computeIfAbsent(
                        "orders",
                        ignored ->
                                new ConcurrentLinkedQueue<>()
                ).offer(i);
            }
        };

        Thread first = new Thread(append);
        Thread second = new Thread(append);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(
                map.get("orders").size()
        );
    }
}
```

**Output:**

```
20000
```

This assumes the queue mapping is never removed or replaced during the operation.

The final size is queried after both producers finish.

### **Solution C: Encapsulate mutable state behind a lock**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;

public final class CustomerOrderRegistry {

    static final class OrderBucket {

        private final List<String> orders =
                new ArrayList<>();

        synchronized void append(String orderId) {

            orders.add(orderId);
        }

        synchronized List<String> snapshot() {

            return List.copyOf(orders);
        }
    }

    private final ConcurrentHashMap<String, OrderBucket>
            customers = new ConcurrentHashMap<>();

    public void add(
            String customerId,
            String orderId
    ) {

        customers.computeIfAbsent(
                customerId,
                ignored -> new OrderBucket()
        ).append(orderId);
    }

    public List<String> find(String customerId) {

        OrderBucket bucket = customers.get(customerId);

        return bucket == null
                ? List.of()
                : bucket.snapshot();
    }

    public static void main(String[] args) {

        var registry = new CustomerOrderRegistry();

        registry.add("customer-1", "order-1");
        registry.add("customer-1", "order-2");

        System.out.println(
                registry.find("customer-1")
        );
    }
}
```

**Output:**

```
[order-1, order-2]
```

The mutable list never escapes its owning bucket.

## **6. Why the solution works**

### **Incorrect concurrency boundary**
```mermaid
flowchart TD
    map["ConcurrentHashMap publishes one ArrayList"]
    map --> first["Thread 1 obtains the list"] & second["Thread 2 obtains the same list"]
    first --> appendFirst["Append outside map coordination"]
    second --> appendSecond["Append outside map coordination"]
    appendFirst & appendSecond --> race["Append operations can race"]
```

### **Correct immutable replacement boundary**
```mermaid
flowchart LR
    previous["Current immutable list"]
    previous --> update["Atomic per-key computation"]
    update --> copy["Copy elements and append the new value"]
    copy --> published["Publish a new immutable list"]
```

Atomic replacement protects the complete per-key transition.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 ArrayList append is a compound operation**

Conceptually:

```java
int index = size;

elementData[index] = element;

size = index + 1;
```

The actual implementation also handles modification counts and capacity growth.

Two threads can observe the same size and target the same array index.

| Step | Thread 1                 | Thread 2                 |
| ---- | ------------------------ | ------------------------ |
| 1    | Read size = 5            |                          |
| 2    |                          | Read size = 5            |
| 3    | Write element at index 5 |                          |
| 4    |                          | Write element at index 5 |
| 5    | Write size = 6           |                          |
| 6    |                          | Write size = 6           |

Two logical appends can result in only one additional visible element.

### **7.2 Safe publication versus subsequent mutation**

ConcurrentHashMap safely publishes the value reference and relevant initialization.

It does not extend its synchronization guarantees to every future operation on that object.

### **7.3 Detached-value race**

Even a thread-safe nested collection can suffer a lifecycle race:

```java
var queue = map.get(key);

// Another thread removes key here.

queue.offer(event);
```

The event can be appended to a queue no longer reachable through the map.

This is not a queue-internal thread-safety failure. It is a mapping-lifecycle correctness failure.

### **7.4 Immutable append complexity**

If every append copies a list of size \\(k\\), then growing a list from zero to N elements requires approximately:

\\[ \sum\_{k=0}^{N-1}k = \frac{N(N-1)}{2} \\]

reference copies.

Thus, repeated immutable append can have total:

\\[ O(N^2) \\]

copying work.

For N = 10,000:

\\[ \frac{10,000\times9,999}{2} = 49,995,000 \\]

existing-reference copies, before accounting for additional implementation-specific copying.

### **7.5 Solution comparison**

| Strategy                      | Append cost                      | Snapshot behavior          | Main limitation                    |
| ----------------------------- | -------------------------------- | -------------------------- | ---------------------------------- |
| Immutable list replacement    | O(K)                             | Stable structural snapshot | Copy amplification                 |
| ConcurrentLinkedQueue         | Typically O(1), retries possible | Weakly consistent          | Unbounded growth unless controlled |
| CopyOnWriteArrayList          | O(K)                             | Structural snapshot        | Expensive writes                   |
| Encapsulated locked ArrayList | Amortized O(1)                   | O(K) snapshot copy         | Per-bucket contention              |
| Atomic scalar value           | O(1) algorithmic work            | Individual atomic value    | Not suitable for arbitrary lists   |

## **8. Production-grade engineering best practices**

For a Spring Boot order aggregation service, avoid exposing mutable collection references through singleton beans.

Choose the ownership strategy according to the workload.

For high-volume event accumulation, a locked bucket or concurrent queue may be more economical than copying an entire list for each event.

For configuration rules and small read-heavy aggregates, immutable replacement can be preferable.

For business-critical order history, process-local memory should generally be a projection or cache of durable state rather than the sole source of truth.

## **9. Interviewer follow-up questions**

**Q: Does Collections.synchronizedList solve every nested-list race?**

No. It coordinates individual list operations. Compound operations and iteration still require appropriate external synchronization.

**Q: Is List.copyOf deeply immutable?**

No. It prevents structural changes to the resulting list but does not freeze mutable element objects.

**Q: Can compute protect an in-place mutation of a nested ArrayList?**

Only if every relevant reader and writer follows a compatible coordination policy. Readers retrieving the same list through get can otherwise observe unsynchronized mutation.

## **10. Key takeaway**

**ConcurrentHashMap protects mappings, not arbitrary mutable object graphs. Establish explicit ownership, immutability or synchronization for stored values and their lifecycle.**

# **Q064. Why can ConcurrentHashMap with LongAdder still produce an inconsistent aggregate snapshot?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Expert\
**Interview type:** Striped Counters / Cache Coherence / Snapshot Consistency / JMM\
**Java version:** Java 8–21

## **1. Interview-style answer — 60 seconds**

ConcurrentHashMap with LongAdder is a useful high-throughput frequency-counter design. LongAdder reduces contention by distributing updates across a base counter and dynamically allocated cells.

However, LongAdder.sum is not an atomic snapshot while updates are occurring. It reads and combines multiple counter locations without freezing all writers.

Additionally, ConcurrentHashMap traversal is weakly consistent, so aggregating multiple LongAdder values introduces another independent consistency boundary.

The resulting total can combine observations from different moments and need not represent a consistent global business state.

This is acceptable for many operational metrics but unsuitable for financial balances, strict quotas or invariants requiring exact multi-counter snapshots.

For exact snapshots, coordinate writers and readers through a shared lock, atomically replace immutable aggregate state or use an appropriate transactional persistence mechanism.

## **2. Gotcha and common misconceptions**

```java
long total = counters.values()
        .stream()
        .mapToLong(LongAdder::sum)
        .sum();
```

The individual components are thread-safe.

The complete aggregation is not necessarily atomic.

There are two independent consistency limitations:

- ConcurrentHashMap does not provide an atomic global traversal snapshot.
- LongAdder.sum does not freeze concurrent counter updates.

## **3. Problematic Java code**

The following example forces an inconsistent observation of two counters representing a conserved quantity.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.LongAdder;

public class AggregateSnapshotGotcha {

    public static void main(String[] args)
            throws InterruptedException {

        var counters =
                new ConcurrentHashMap<String, LongAdder>();

        var available = new LongAdder();
        var reserved = new LongAdder();

        available.add(100);

        counters.put("available", available);
        counters.put("reserved", reserved);

        var firstRead = new CountDownLatch(1);
        var transferDone = new CountDownLatch(1);

        Thread writer = new Thread(() -> {

            await(firstRead);

            available.add(-10);
            reserved.add(10);

            transferDone.countDown();
        });

        writer.start();

        long observedAvailable =
                counters.get("available").sum();

        firstRead.countDown();

        transferDone.await();

        long observedReserved =
                counters.get("reserved").sum();

        writer.join();

        System.out.println(
                "Observed total: "
                        + (observedAvailable + observedReserved)
        );

        System.out.println(
                "Final total: "
                        + (available.sum() + reserved.sum())
        );
    }

    private static void await(CountDownLatch latch) {

        try {

            latch.await();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(ex);
        }
    }
}
```

## **4. Expected output or behavior**

```
Observed total: 110
Final total: 100
```

The reader observes:

```
Available before transfer = 100
Reserved after transfer   = 10
```

The combined observation never represented the actual total in this execution.

Importantly, this demonstration does not depend on LongAdder's internal non-atomic sum behavior. Even replacing both adders with AtomicLong would not make the two-counter read atomic.

## **5. Corrected Java code**

### **Solution A: Atomic immutable aggregate**

```java
import java.util.concurrent.atomic.AtomicReference;

public class AtomicInventorySnapshot {

    record Inventory(
            long available,
            long reserved
    ) {

        Inventory {

            if (available < 0 || reserved < 0) {

                throw new IllegalArgumentException(
                        "Negative inventory"
                );
            }
        }

        long total() {

            return Math.addExact(
                    available,
                    reserved
            );
        }
    }

    private final AtomicReference<Inventory> state =
            new AtomicReference<>(
                    new Inventory(100, 0)
            );

    public boolean reserve(long quantity) {

        if (quantity <= 0) {

            throw new IllegalArgumentException(
                    "Quantity must be positive"
            );
        }

        while (true) {

            Inventory previous = state.get();

            if (previous.available() < quantity) {

                return false;
            }

            Inventory replacement =
                    new Inventory(
                            previous.available() - quantity,
                            Math.addExact(
                                    previous.reserved(),
                                    quantity
                            )
                    );

            if (state.compareAndSet(
                    previous,
                    replacement
            )) {

                return true;
            }
        }
    }

    public Inventory snapshot() {

        return state.get();
    }

    public static void main(String[] args)
            throws InterruptedException {

        var inventory = new AtomicInventorySnapshot();

        Thread first = new Thread(
                () -> inventory.reserve(10)
        );

        Thread second = new Thread(
                () -> inventory.reserve(20)
        );

        first.start();
        second.start();

        first.join();
        second.join();

        Inventory snapshot = inventory.snapshot();

        System.out.println(snapshot);

        System.out.println(
                "Total: " + snapshot.total()
        );
    }
}
```

**Output:**

```
Inventory[available=70, reserved=30]
Total: 100
```

### **Solution B: Protect the aggregate with a shared monitor**

```java
public final class LockedInventory {

    private long available = 100;

    private long reserved;

    record Snapshot(
            long available,
            long reserved
    ) {}

    public synchronized boolean reserve(long quantity) {

        if (quantity <= 0) {

            throw new IllegalArgumentException();
        }

        if (available < quantity) {

            return false;
        }

        available -= quantity;
        reserved += quantity;

        return true;
    }

    public synchronized Snapshot snapshot() {

        return new Snapshot(
                available,
                reserved
        );
    }

    public static void main(String[] args) {

        var inventory = new LockedInventory();

        inventory.reserve(10);

        System.out.println(
                inventory.snapshot()
        );
    }
}
```

**Output:**

```
Snapshot[available=90, reserved=10]
```

### **Solution C: Retain LongAdder for approximate operational metrics**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

public class RequestMetrics {

    private final ConcurrentHashMap<String, LongAdder>
            counters = new ConcurrentHashMap<>();

    public void increment(String operation) {

        counters.computeIfAbsent(
                operation,
                ignored -> new LongAdder()
        ).increment();
    }

    public long approximateTotal() {

        return counters.values()
                .stream()
                .mapToLong(LongAdder::sum)
                .sum();
    }

    public static void main(String[] args) {

        var metrics = new RequestMetrics();

        metrics.increment("create");
        metrics.increment("create");
        metrics.increment("read");

        System.out.println(
                metrics.approximateTotal()
        );
    }
}
```

**Output in this quiescent example:**

```
3
```

During concurrent updates, approximateTotal must not be treated as an atomic business snapshot.

## **6. Why the solution works**

### **Inconsistent multi-counter observation**
```mermaid
sequenceDiagram
    participant Reader
    participant Writer
    Reader->>Reader: Read available = 100
    Writer->>Writer: Move 10 units from available to reserved
    Reader->>Reader: Read reserved = 10
    Note over Reader: Mixed versions produce an observed total of 110
```

### **Atomic aggregate replacement**
```mermaid
flowchart LR
    before["Immutable inventory: 100 available, 0 reserved"]
    before -->|Replace one aggregate atomically| after["Immutable inventory: 90 available, 10 reserved"]
    after --> read["Read one inventory version"]
```

Each published state satisfies the inventory invariant.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 AtomicLong contention**

AtomicLong maintains one logical counter location.

Under heavy write contention, multiple processors repeatedly update the same memory location.

Even when the implementation uses a hardware atomic read-modify-write operation rather than an explicit CAS retry loop, cache-coherence traffic can limit scalability.

### **7.2 LongAdder and Striped64**

LongAdder extends the internal Striped64 implementation.

Principal conceptual fields:

```java
volatile long base;

volatile Cell[] cells;

volatile int cellsBusy;
```

| Field     | Responsibility                                |
| --------- | --------------------------------------------- |
| base      | Initial or uncontended accumulation           |
| cells     | Distributed counter locations                 |
| cellsBusy | Coordinates cell initialization and expansion |

### **7.3 Striped accumulation architecture**
```mermaid
flowchart LR
    writes["Counter updates"]
    writes --> base["Base"] & first["Cell 1"] & other["Other cells"]
    base & first & other --> sum["Sum individually observed values"]
```

Conceptually:

\\[ sum=base+\sum\_{i=0}^{C-1}cell_i \\]

The reads occur individually, not as one atomic multi-location operation.

### **7.4 Dynamic cell expansion**

Under contention, Striped64 can initialize cells, change a thread's probe and expand the cell array.

The implementation generally uses power-of-two array lengths and limits expansion using available-processor-related heuristics.

There is no public API guarantee that every thread receives a private cell or that the number of cells equals the number of threads.

### **7.5 False sharing**

False sharing occurs when independent frequently modified variables occupy the same cache line.

Even though the counters are logically independent, writes can trigger coherence traffic involving the shared line.

OpenJDK Striped64 cells use internal contention-padding mechanisms, including `@Contended`, to reduce this effect.

Actual object layout and cache-line behavior depend on JVM configuration and hardware.

### **7.6 Contention probability model**

Assume T writers choose uniformly among C cells.

Expected colliding writer pairs:

\\[ E[C\_{pairs}]=\frac{T(T-1)}{2C} \\]

For 32 writers:

| Counter locations | Expected colliding pairs |
| ----------------- | ------------------------ |
| 1                 | 496                      |
| 8                 | 62                       |
| 16                | 31                       |
| 32                | 15.5                     |
| 64                | 7.75                     |

This explains the potential benefit of distributing updates.

It is not an empirical prediction of LongAdder throughput.

### **7.7 LongAdder.sum is not an atomic snapshot**

A simplified implementation:

```java
public long sum() {

    long result = base;

    Cell[] current = cells;

    if (current != null) {

        for (Cell cell : current) {

            if (cell != null) {

                result += cell.value;
            }
        }
    }

    return result;
}
```

Individual reads can have appropriate visibility guarantees without providing one globally atomic observation.

### **7.8 sumThenReset gotcha**

```java
long intervalCount = adder.sumThenReset();
```

Do not assume this establishes a precise transactional reporting boundary while writers continue updating.

The API explicitly qualifies its behavior under concurrent updates.

For exact interval accounting, coordinate the interval boundary and writer lifecycle.

### **7.9 Complexity and memory trade-offs**

| Property                 | AtomicLong                 | LongAdder                                             |
| ------------------------ | -------------------------- | ----------------------------------------------------- |
| Increment                | O(1) algorithmic operation | Usually constant work, retries and expansion possible |
| Read                     | O(1)                       | O(C)                                                  |
| Atomic individual read   | Yes                        | sum is not an atomic snapshot during updates          |
| Memory                   | One counter object         | Base plus cells and array                             |
| High write contention    | Shared hot location        | Distributed contention                                |
| Strict quota enforcement | Suitable with CAS logic    | Generally unsuitable                                  |

C denotes the allocated cell-array length.

### **7.10 JMM distinction**

The volatile and atomic operations used by LongAdder provide visibility and coordination for individual counter locations.

They do not establish an atomic read across all locations.

An atomic immutable aggregate solves a different problem: it publishes all fields as one logical state transition.

## **8. Production-grade engineering best practices**

### **Appropriate usage**

LongAdder is well suited to high-frequency telemetry where approximate concurrent observations are acceptable.

Examples include request counts, cache hits and diagnostic event frequencies.

It is generally inappropriate as the sole mechanism for enforcing inventory limits, credit balances, strict admission quotas or financial settlement.

### **Spring Boot observability architecture**

In an actual Spring Boot service, prefer Micrometer's supported counter and timer abstractions rather than building an independent metrics subsystem unnecessarily.

Use bounded-cardinality dimensions.

Do not create a permanent LongAdder mapping for every request ID, order ID or arbitrary customer identifier.

### **Exact inventory reservation**

For a distributed inventory service, an authoritative conditional database update may be simpler:

```
UPDATE inventory
SET available = available - :quantity,
    reserved = reserved + :quantity
WHERE product_id = :productId
  AND available >= :quantity;
```

Validate that quantity is positive before executing the statement.

A successful affected-row count establishes the reservation transition at the database boundary.

## **9. Interviewer follow-up questions**

**Q: Is LongAdder always faster than AtomicLong?**

No. LongAdder can outperform a shared counter under high update contention, but it uses more memory and has more expensive aggregate reads. Workload-specific measurement is required.

**Q: Does replacing LongAdder with AtomicLong make a map-wide aggregate atomic?**

No. Multiple atomic reads still do not constitute one atomic snapshot.

**Q: Can LongAdder enforce a maximum number of active requests?**

Not reliably through a sum-then-increment sequence. Use a semaphore, atomic conditional counter or bounded admission mechanism.

## **10. Key takeaway**

**LongAdder optimizes concurrent accumulation, not exact snapshot consistency. Thread-safe counters and thread-safe maps do not automatically preserve multi-counter business invariants.**

# **Q065. Why must synchronized collections be externally synchronized during iteration?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Advanced\
**Interview type:** Monitor Ownership / Iterator Contracts / Happens-before\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

Collections.synchronizedList and related wrappers synchronize individual collection methods using a shared mutex.

Iteration is different because it consists of multiple operations spanning the lifetime of an iterator. The wrapper does not automatically hold its monitor from iterator creation until traversal completes.

Consequently, another thread can modify the collection between hasNext and next, invalidating the iterator or producing inconsistent traversal.

The API requires callers to synchronize manually on the appropriate returned wrapper while traversing its iterator, spliterator or stream.

For synchronized map views, the monitor is the synchronized map itself, not the keySet or entrySet view.

This approach is correct only when all participating threads honor the same locking policy and the backing collection is not independently accessed.

## **2. Gotcha and common misconceptions**

```java
List<String> values =
        Collections.synchronizedList(
                new ArrayList<>()
        );

for (String value : values) {

    process(value);
}
```

The enhanced for loop does not automatically acquire the wrapper's monitor for the complete traversal.

| Operation                   | Wrapper automatically coordinates it? |
| --------------------------- | ------------------------------------- |
| add                         | Yes                                   |
| remove                      | Yes                                   |
| get                         | Yes                                   |
| size                        | Yes                                   |
| Complete iterator traversal | No                                    |
| Complete stream traversal   | No                                    |
| Arbitrary compound sequence | No                                    |

Some bulk methods have synchronized wrapper implementations, but this does not remove the explicit traversal requirements for iterator, spliterator and stream usage.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.ConcurrentModificationException;
import java.util.List;
import java.util.concurrent.CountDownLatch;

public class SynchronizedIterationGotcha {

    public static void main(String[] args)
            throws InterruptedException {

        List<String> values =
                Collections.synchronizedList(
                        new ArrayList<>(
                                List.of("A", "B")
                        )
                );

        var iterator = values.iterator();

        System.out.println(iterator.next());

        var modified = new CountDownLatch(1);

        Thread writer = new Thread(() -> {

            values.add("C");

            modified.countDown();
        });

        writer.start();

        modified.await();

        try {

            System.out.println(iterator.next());

        } catch (ConcurrentModificationException ex) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }

        writer.join();
    }
}
```

## **4. Expected output or behavior**

For the demonstrated OpenJDK ArrayList backing implementation:

```
A
ConcurrentModificationException
```

The latch ensures the structural modification completes before the next iterator operation.

The synchronized wrapper has correctly coordinated its add method, but the traversal did not acquire the required external lock.

## **5. Corrected Java code**

### **Solution A: Synchronize the complete traversal**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.CountDownLatch;

public class SynchronizedIterationSolution {

    public static void main(String[] args)
            throws InterruptedException {

        List<String> values =
                Collections.synchronizedList(
                        new ArrayList<>(
                                List.of("A", "B")
                        )
                );

        var writerReady = new CountDownLatch(1);

        Thread writer = new Thread(() -> {

            writerReady.countDown();

            values.add("C");
        });

        synchronized (values) {

            writer.start();

            writerReady.await();

            for (String value : values) {

                System.out.println(value);
            }
        }

        writer.join();

        System.out.println(values);
    }
}
```

**Output:**

```
A
B
[A, B, C]
```

The writer cannot complete its synchronized add until the reader releases the wrapper's monitor.

### **Solution B: Copy under lock and process outside the lock**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class SnapshotOutsideLock {

    public static void main(String[] args) {

        List<String> values =
                Collections.synchronizedList(
                        new ArrayList<>(
                                List.of("A", "B")
                        )
                );

        List<String> snapshot;

        synchronized (values) {

            snapshot = List.copyOf(values);
        }

        values.add("C");

        snapshot.forEach(System.out::println);

        System.out.println(values);
    }
}
```

**Output:**

```
A
B
[A, B, C]
```

This shortens the lock-holding period when processing each element is expensive.

The example assumes non-null elements because List.copyOf rejects null.

### **Solution C: Synchronize on the map, not its view**

```java
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

public class SynchronizedMapViewSolution {

    public static void main(String[] args) {

        Map<String, Integer> map =
                Collections.synchronizedMap(
                        new HashMap<>()
                );

        map.put("orders", 10);
        map.put("payments", 20);

        int total = 0;

        synchronized (map) {

            for (var entry : map.entrySet()) {

                total += entry.getValue();
            }
        }

        System.out.println(total);
    }
}
```

**Output:**

```
30
```

## **6. Why the solution works**

The complete traversal and structural mutation are mutually exclusive.

The correctness depends on both operations using the same monitor.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 Synchronized wrapper representation**

Conceptually:

```java
class SynchronizedCollection<E> {

    final Collection<E> collection;

    final Object mutex;

    public boolean add(E element) {

        synchronized (mutex) {

            return collection.add(element);
        }
    }

    public Iterator<E> iterator() {

        return collection.iterator();
    }
}
```

The iterator is not a wrapper that automatically acquires the mutex for its entire lifetime.

### **7.2 Monitor identity**

For the public synchronizedList and synchronizedMap factories, the returned root wrapper is the object callers are instructed to synchronize on.

Derived views can share the root wrapper's mutex.

Synchronizing on an independently returned view object is not equivalent to acquiring the root map's mutex.

### **7.3 JMM proof**

The Java Memory Model guarantees:

\\[ unlock(M)\xrightarrow{sw}subsequentLock(M) \\]

where M is the same monitor.

By happens-before transitivity, the reader sees the appropriately ordered writes.

The same lock also prevents concurrent structural modification during traversal.

### **7.4 Backing collection escape**

```java
var backing = new ArrayList<String>();

var wrapper =
        Collections.synchronizedList(backing);

backing.add("Unsafe direct mutation");
```

Direct backing-list access bypasses the wrapper's mutex.

Do not retain and independently expose mutable backing collections.

### **7.5 Lock-holding cost**

For N elements and average processing time \\(t\\):

\\[ T\_{hold}\approx N\times t \\]

Assume:

```
Elements:                  10,000
Processing per element:    20 microseconds
```

Then:

\\[ T\_{hold}\approx200\text{ ms} \\]

This is an illustrative estimate excluding scheduling and other overhead.

Copying references under the lock and processing outside it can substantially reduce the critical-section duration, at the cost of O(N) additional reference storage.

### **7.6 Deadlock risk**

Avoid inconsistent lock acquisition order when operations involve multiple synchronized collections.

### **7.7 Complexity comparison**

| Strategy                    | Traversal cost           | Writer impact                | Extra memory                    |
| --------------------------- | ------------------------ | ---------------------------- | ------------------------------- |
| Locked iteration            | O(N)                     | Blocked throughout traversal | O(1) iterator state             |
| Copy under lock             | O(N) copy plus traversal | Blocked during copy          | O(N)                            |
| CopyOnWriteArrayList        | O(N)                     | Writes copy array            | Historical array retention      |
| Weakly consistent traversal | Implementation-dependent | Concurrent updates allowed   | No mandatory full snapshot copy |

## **8. Production-grade engineering best practices**

Do not execute remote calls while holding a synchronized collection monitor.

Problematic pattern:

```java
synchronized (customers) {

    for (var customer : customers) {

        remoteClient.refresh(customer);
    }
}
```

Network latency becomes lock-holding latency.

Prefer:

```java
List<Customer> snapshot;

synchronized (customers) {

    snapshot = List.copyOf(customers);
}

for (var customer : snapshot) {

    remoteClient.refresh(customer);
}
```

For Spring Boot services, use explicit timeouts and bounded concurrency for the subsequent remote work.

If the operation requires a snapshot of mutable Customer fields rather than merely a snapshot of references, create immutable projections while the relevant state is properly coordinated.

## **9. Interviewer follow-up questions**

**Q: Why is synchronizing on map.keySet incorrect?**

The view and root map can be different objects. The wrapper's synchronization policy uses the map's shared mutex.

**Q: Does synchronizedList make parallelStream safe automatically?**

No. Traversal requires a compatible synchronization policy. Copying a stable snapshot before parallel processing is often simpler and avoids holding the monitor throughout worker execution.

**Q: Can a thread call join while holding the collection lock?**

Only when the joined thread does not need that lock to finish. Otherwise, the caller can create a deadlock.

## **10. Key takeaway**

**Synchronized wrappers protect individual methods. Complete traversal requires coordination on the correct shared monitor, or a snapshot captured under that monitor.**

# **Q066. Why can compound operations on Collections.synchronizedMap still race?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Advanced\
**Interview type:** Compound Actions / Monitor Reentrancy / Linearizability\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

Collections.synchronizedMap synchronizes individual map methods, but a sequence of method calls does not automatically execute under one continuous lock.

For example, containsKey followed by put can race because the first call releases the wrapper's monitor before the second call acquires it. Another thread can observe or modify the mapping in that interval.

The same problem occurs with get followed by arithmetic and put.

The solution is to synchronize the entire compound operation on the returned map wrapper or use an appropriate atomic map method.

Modern synchronizedMap wrappers override operations such as compute, merge and putIfAbsent to coordinate them under their mutex.

However, the wrapper uses coarse-grained synchronization, so expensive mapping functions can block unrelated operations. ConcurrentHashMap is often preferable when independent keys need scalable concurrent updates.

## **2. Gotcha and common misconceptions**

```java
map.put(
        key,
        map.getOrDefault(key, 0) + 1
);
```

Even if map is a synchronizedMap, this is a read-modify-write sequence.

The wrapper protects getOrDefault and put individually, not the arithmetic and the complete transition between them.

## **3. Problematic Java code**

```java
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.CyclicBarrier;

public class SynchronizedMapRace {

    public static void main(String[] args)
            throws InterruptedException {

        Map<String, Integer> map =
                Collections.synchronizedMap(
                        new HashMap<>()
                );

        map.put("orders", 0);

        var bothRead = new CyclicBarrier(2);

        Runnable increment = () -> {

            int previous = map.get("orders");

            await(bothRead);

            map.put("orders", previous + 1);
        };

        Thread first = new Thread(increment);
        Thread second = new Thread(increment);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(map.get("orders"));
    }

    private static void await(CyclicBarrier barrier) {

        try {

            barrier.await();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(ex);

        } catch (
                java.util.concurrent.BrokenBarrierException ex
        ) {

            throw new IllegalStateException(ex);
        }
    }
}
```

## **4. Expected output or behavior**

```
1
```

Expected business result:

```
2
```

Both threads successfully acquire the wrapper's monitor to read zero.

They release it, synchronize at the barrier and independently write one.

There is no unsynchronized access to the backing map through the wrapper in this example.

The failure is a higher-level race condition rather than an internal map data race.

## **5. Corrected Java code**

### **Solution A: Synchronize the complete read-modify-write**

```java
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

public class CompoundLockSolution {

    public static void main(String[] args)
            throws InterruptedException {

        Map<String, Integer> map =
                Collections.synchronizedMap(
                        new HashMap<>()
                );

        map.put("orders", 0);

        Runnable increment = () -> {

            synchronized (map) {

                int previous = map.get("orders");

                map.put(
                        "orders",
                        previous + 1
                );
            }
        };

        Thread first = new Thread(increment);
        Thread second = new Thread(increment);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(map.get("orders"));
    }
}
```

**Output:**

```
2
```

### **Solution B: Use the synchronized wrapper's atomic merge**

```java
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

public class SynchronizedMergeSolution {

    public static void main(String[] args)
            throws InterruptedException {

        Map<String, Integer> map =
                Collections.synchronizedMap(
                        new HashMap<>()
                );

        Runnable increment = () -> {

            for (int i = 0; i < 100_000; i++) {

                map.merge(
                        "orders",
                        1,
                        Integer::sum
                );
            }
        };

        Thread first = new Thread(increment);
        Thread second = new Thread(increment);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(map.get("orders"));
    }
}
```

**Output:**

```
200000
```

### **Solution C: Use ConcurrentHashMap for independent key updates**

```java
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentMergeSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var map =
                new ConcurrentHashMap<String, Integer>();

        Runnable increment = () -> {

            for (int i = 0; i < 100_000; i++) {

                map.merge(
                        "orders",
                        1,
                        Integer::sum
                );
            }
        };

        Thread first = new Thread(increment);
        Thread second = new Thread(increment);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(map.get("orders"));
    }
}
```

**Output:**

```
200000
```

Both merge solutions are correct for the demonstrated single-key invariant.

The performance difference becomes more relevant when many independent keys are updated concurrently.

## **6. Why the solution works**

### **Unsafe compound operation**
```mermaid
sequenceDiagram
    participant First as Thread 1
    participant Map as synchronizedMap
    participant Second as Thread 2
    First->>Map: get(key)
    Map-->>First: 0
    Second->>Map: get(key)
    Map-->>Second: 0
    First->>Map: put(key, 1)
    Second->>Map: put(key, 1)
    Note over Map: Final value is 1
```

### **Correct compound operation**
```mermaid
sequenceDiagram
    participant First as Thread 1
    participant Map as Map under one shared lock
    participant Second as Thread 2
    First->>Map: Increment while holding the lock
    Map-->>First: 1
    Second->>Map: Increment after the lock is released
    Map-->>Second: 2
```

The critical section now covers the entire invariant-preserving transition.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 Modern synchronizedMap overrides**

Conceptually:

```java
public V merge(
        K key,
        V value,
        BiFunction<? super V, ? super V, ? extends V> fn
) {

    synchronized (mutex) {

        return backingMap.merge(
                key,
                value,
                fn
        );
    }
}
```

OpenJDK synchronizedMap implementations coordinate modern Map methods, including compute and merge, under their mutex.

Do not generalize this behavior to every custom Map implementation.

### **7.2 Reentrant monitor semantics**

In Solution A:

```java
synchronized (map) {

    map.get(key);

    map.put(key, value);
}
```

The current thread already owns the wrapper's monitor.

Calling synchronized wrapper methods can reacquire the same monitor because Java monitors are reentrant.

The inner method returning does not release the outer critical section.

### **7.3 Happens-before proof**

Mutual exclusion prevents overlapping read-modify-write transitions.

Happens-before establishes the required visibility between them.

### **7.4 Atomic multi-key operation**

A synchronizedMap can be useful when a small, process-local invariant spans multiple keys.

```java
synchronized (balances) {

    long source = balances.get("A");

    long target = balances.get("B");

    if (source >= 10) {

        long replacement =
                Math.addExact(target, 10);

        balances.put("A", source - 10);

        balances.put("B", replacement);
    }
}
```

All readers requiring a consistent two-key observation must acquire the same monitor.

The code must also validate account existence, currency, amount and relevant business constraints.

It is not a durable financial ledger.

### **7.5 Scalability model**

For a single global monitor and mean critical-section duration \\(S\\):

\\[ \mu\_{max}\leq\frac{1}{S} \\]

If each operation occupies the monitor for 2 milliseconds:

\\[ \mu\_{max}\leq500\text{ operations/second} \\]

This is an idealized upper bound for serialized work.

It excludes queueing, scheduling and lock-management overhead.

### **7.6 Comparison**

| Property                | synchronizedMap                     | ConcurrentHashMap                     |
| ----------------------- | ----------------------------------- | ------------------------------------- |
| Coordination            | Shared mutex                        | CAS and finer-grained mechanisms      |
| Ordinary reads          | Synchronized wrapper methods        | Generally non-locking retrievals      |
| Independent-key writes  | Serialized through mutex            | Can proceed concurrently              |
| Null support            | Depends on backing map              | Rejects null keys and values          |
| Compound multi-key lock | Straightforward under wrapper mutex | Requires separate higher-level policy |
| Iteration               | External synchronization            | Weakly consistent                     |

## **8. Production-grade engineering best practices**

For a small shared in-memory aggregate requiring exact multi-key consistency, a single explicit lock can be a simpler design than several independent concurrent maps.

For high-volume request counters, tenant registries and independent cache entries, ConcurrentHashMap usually provides a more appropriate concurrency model.

For durable business invariants, use transactional storage.

Avoid calling arbitrary application callbacks, remote services or user-provided functions under a global map lock unless their behavior is tightly controlled.

## **9. Interviewer follow-up questions**

**Q: Can a program have a race condition without a Java data race?**

Yes. Individually synchronized operations can be combined incorrectly, violating a business invariant without unsynchronized conflicting field accesses.

**Q: Is synchronizedMap.computeIfAbsent atomic?**

For the standard synchronized wrapper, the computation is coordinated under the wrapper's mutex. It still does not guarantee exactly-once external business execution.

**Q: Why not always use ConcurrentHashMap?**

A small process-local aggregate with multi-key invariants may be easier to reason about under one explicit lock. ConcurrentHashMap is optimized for a different coordination model.

## **10. Key takeaway**

**Thread safety of individual methods does not establish atomicity of compound actions. Protect the complete invariant, not merely its individual collection operations.**

# **Q067. Why can CopyOnWriteArrayList cause excessive allocation and retain old elements?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Advanced\
**Interview type:** Copy-on-Write Internals / Allocation / GC / Snapshot Retention\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

CopyOnWriteArrayList is optimized for workloads where reads and traversals greatly outnumber writes.

Most mutations allocate a replacement backing array, copy existing references, apply the change and publish the new array through a volatile reference.

Readers and iterators can therefore access stable structural snapshots without acquiring the writer's lock.

The trade-off is that individual writes can require O(N) copying and allocation. Repeated writes to a growing list can produce quadratic cumulative copying work.

Furthermore, existing iterators retain their original backing arrays, which can keep removed elements reachable and increase retained heap.

Copy-on-write is appropriate for small listener registries and infrequently changed configuration lists. It is generally unsuitable for high-frequency event accumulation, large mutable datasets or long-lived snapshot iterators without careful memory analysis.

## **2. Gotcha and common misconceptions**

| Misconception                                               | Reality                                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| CopyOnWriteArrayList is always faster for concurrent access | It favors read-heavy workloads                                          |
| Writes are equivalent to ArrayList writes                   | Most writes copy the backing array                                      |
| Removed elements become immediately collectible             | Historical iterators can retain them                                    |
| Snapshot means deeply immutable elements                    | Only the reference-array structure is captured                          |
| Lock-free reads imply no writer contention                  | Writers coordinate through a lock                                       |
| Every set necessarily copies the array                      | Some implementation paths avoid copying when the reference is unchanged |

## **3. Problematic Java code**

```java
import java.util.Iterator;
import java.util.concurrent.CopyOnWriteArrayList;

public class SnapshotRetentionGotcha {

    record Payload(
            String id,
            byte[] content
    ) {}

    public static void main(String[] args) {

        var values =
                new CopyOnWriteArrayList<Payload>();

        values.add(
                new Payload(
                        "payload-1",
                        new byte[1024 * 1024]
                )
        );

        Iterator<Payload> historical =
                values.iterator();

        values.clear();

        System.out.println(
                "Current size: " + values.size()
        );

        System.out.println(
                "Historical element: "
                        + historical.next().id()
        );
    }
}
```

## **4. Expected output or behavior**

```
Current size: 0
Historical element: payload-1
```

The current list no longer contains the payload.

However, the historical iterator still retains the old backing array and can retrieve the removed object.

This demonstrates reachability through the snapshot. It does not measure actual garbage-collection timing or retained heap size.

## **5. Corrected Java code**

### **Solution A: Batch mutations**

```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.stream.IntStream;

public class BatchedCopyOnWrite {

    public static void main(String[] args) {

        var values =
                new CopyOnWriteArrayList<Integer>();

        List<Integer> batch =
                IntStream.range(0, 10_000)
                        .boxed()
                        .toList();

        values.addAll(batch);

        System.out.println(values.size());

        System.out.println(values.get(0));

        System.out.println(
                values.get(values.size() - 1)
        );
    }
}
```

**Output:**

```
10000
0
9999
```

A bulk insertion avoids performing a separate copy-producing mutation for every element.

The exact number of allocations depends on implementation and input collection type.

### **Solution B: Use a locked ArrayList for frequent writes**

```java
import java.util.ArrayList;
import java.util.List;

public class WriteHeavyRegistry {

    private final Object lock = new Object();

    private final List<Integer> values =
            new ArrayList<>();

    public void append(int value) {

        synchronized (lock) {

            values.add(value);
        }
    }

    public List<Integer> snapshot() {

        synchronized (lock) {

            return List.copyOf(values);
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        var registry = new WriteHeavyRegistry();

        Runnable writer = () -> {

            for (int i = 0; i < 10_000; i++) {

                registry.append(i);
            }
        };

        Thread first = new Thread(writer);
        Thread second = new Thread(writer);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(
                registry.snapshot().size()
        );
    }
}
```

**Output:**

```
20000
```

This shifts copying cost from every append to explicit snapshot creation.

### **Solution C: Use CopyOnWriteArrayList for listener registration**

```java
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.Consumer;

public class ListenerRegistry {

    private final CopyOnWriteArrayList<Consumer<String>>
            listeners = new CopyOnWriteArrayList<>();

    public void register(Consumer<String> listener) {

        listeners.addIfAbsent(listener);
    }

    public void unregister(Consumer<String> listener) {

        listeners.remove(listener);
    }

    public void publish(String event) {

        for (var listener : listeners) {

            listener.accept(event);
        }
    }

    public static void main(String[] args) {

        var registry = new ListenerRegistry();

        Consumer<String> listener =
                event -> System.out.println(
                        "Received: " + event
                );

        registry.register(listener);

        registry.publish("ORDER_CREATED");

        registry.unregister(listener);

        registry.publish("ORDER_COMPLETED");
    }
}
```

**Output:**

```
Received: ORDER_CREATED
```

This is an appropriate structural workload when listener registration is rare relative to publication.

A production listener registry must also define callback failure isolation, blocking behavior and whether concurrent publication to a listener is permitted.

## **6. Why the solution works**

### **Historical backing-array retention**
```mermaid
flowchart LR
    iterator["Existing iterator"] --> old["Historical array"]
    old --> retained["Earlier element remains reachable"]
    current["Current list"] --> replacement["Replacement array"]
```

The historical array remains reachable through the iterator.

Its referenced elements can remain reachable even when removed from the current collection.

### **Copy-on-write update lifecycle**
```mermaid
flowchart LR
    writer["Writer obtains the write lock"] --> copy["Copy current array"]
    copy --> change["Apply structural change to copy"]
    change --> publish["Publish new array reference"]
    publish --> later["New readers observe the replacement array"]
    existing["Existing iterator"] --> prior["Continue reading its snapshot"]
```

Readers can continue traversing a previously published array.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 Backing array**

Conceptually:

```java
private transient volatile Object[] array;
```

Mutations coordinate using an internal lock.

An iterator captures the backing-array reference rather than copying the entire array at iterator creation.

### **7.2 Append implementation**

Simplified:

```java
synchronized (lock) {

    Object[] previous = getArray();

    int length = previous.length;

    Object[] replacement =
            java.util.Arrays.copyOf(
                    previous,
                    length + 1
            );

    replacement[length] = element;

    setArray(replacement);
}
```

### **7.3 Happens-before proof**

The volatile publication establishes visibility of the relevant preceding writes.

It does not freeze arbitrary later mutations to objects referenced by the array.

### **7.4 Cumulative copying mathematics**

For N sequential appends starting with an empty list:

\\[ Copies=\sum\_{k=0}^{N-1}k \\]

\\[ Copies=\frac{N(N-1)}{2} \\]

For 100,000 appends:

\\[ Copies=4,999,950,000 \\]

Assuming four-byte references:

\\[ Bytes=4,999,950,000\times4 \\]

\\[ Bytes=19,999,800,000 \\]

Approximately 18.63 GiB of cumulative existing-reference copying.

This is cumulative traffic, not the final list's retained heap.

It excludes array headers, zero-initialization, newly appended references and GC costs.

### **7.5 Steady-state write amplification**

For a list of N elements, W copy-producing writes per second and R bytes per reference:

\\[ CopyTraffic\approx NWR \\]

Assuming four-byte references:

| List size | Writes/second | Approximate reference-copy traffic |
| --------- | ------------- | ---------------------------------- |
| 1,000     | 10            | 40 KB/s                            |
| 10,000    | 100           | 4 MB/s                             |
| 100,000   | 1,000         | 400 MB/s                           |
| 1,000,000 | 100           | 400 MB/s                           |

These are theoretical reference-copy estimates using decimal byte units.

### **7.6 Historical snapshot retention**

If K distinct historical arrays remain reachable and each contains approximately N references:

\\[ RetainedReferenceStorage\approx KNR \\]

For 50 historical arrays, each containing 100,000 four-byte references:

\\[ 50\times100,000\times4 = 20,000,000\text{ bytes} \\]

Approximately 19.1 MiB of reference storage alone.

Referenced objects may account for much more retained heap.

Multiple iterators over the same historical array do not create multiple copies of that array.

### **7.7 Read/write cost model**

For R reads, W writes and list size N:

\\[ Cost\_{COW}\approx O(R+WN) \\]

This simplified model assumes constant-time indexed reads and copy-producing writes.

For a locked ArrayList with S full snapshots:

\\[ Cost\_{locked}\approx O(R+W+SN) \\]

assuming append-oriented writes and ignoring lock contention.

The choice depends on snapshot frequency, critical-section duration, memory bandwidth and allocation pressure.

### **7.8 Complexity table**

| Operation            | CopyOnWriteArrayList |
| -------------------- | -------------------- |
| get                  | O(1)                 |
| Iterator creation    | O(1)                 |
| Full traversal       | O(N)                 |
| Append               | O(N)                 |
| Indexed insertion    | O(N)                 |
| Removal              | O(N)                 |
| addAll of M elements | Generally O(N+M)     |
| Iterator mutation    | Unsupported          |

## **8. Production-grade engineering best practices**

### **Workload suitability**

| Workload                               | Suitability |
| -------------------------------------- | ----------- |
| Small listener registry                | High        |
| Rarely changed feature rules           | High        |
| Read-heavy routing configuration       | Conditional |
| Kafka event accumulation               | Poor        |
| Large frequently updated customer list | Poor        |
| High-frequency task queue              | Poor        |

### **JVM observability**

Monitor allocation rate, young-generation collection frequency, old-generation occupancy, GC pause distribution and retained heap.

Use Java Flight Recorder and allocation profiling to identify backing-array allocation hotspots.

Use heap-dump dominator analysis to investigate whether historical iterators retain obsolete object graphs.

### **Configuration publication architecture**
```mermaid
flowchart LR
    updates["Complete configuration version"]
    updates --> immutable["Build immutable configuration"]
    immutable --> atomic["Publish through AtomicReference"]
    atomic --> read["Request reads one version"]
```

When configuration changes are naturally delivered as complete versions, atomic immutable publication may be simpler than repeated CopyOnWriteArrayList mutations.

## **9. Interviewer follow-up questions**

**Q: Does creating a CopyOnWriteArrayList iterator allocate another complete array?**

No. The iterator normally captures the current backing-array reference.

**Q: Why can a removed object remain reachable?**

An existing iterator can retain an older backing array containing that object's reference.

**Q: Can unregistering a listener guarantee that no further callbacks occur?**

Not with snapshot traversal alone. An already-created iterator may still invoke the removed listener. Stronger lifecycle guarantees require additional coordination.

## **10. Key takeaway**

**Copy-on-write exchanges inexpensive stable reads for expensive mutations and possible historical-object retention. Select it using measured read/write characteristics and snapshot lifetime requirements.**

# **Q068. Why is ConcurrentLinkedQueue.size unsuitable for frequent flow-control decisions?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Advanced\
**Interview type:** Lock-Free Algorithms / Queue Semantics / Backpressure / Admission Control\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

ConcurrentLinkedQueue is an unbounded, thread-safe FIFO queue based on a non-blocking linked-node algorithm.

Unlike ArrayBlockingQueue, it does not maintain a simple exact size counter that makes size a constant-time operation. Its size method traverses the linked structure and may report an inaccurate count while concurrent modifications occur.

Using size followed by offer for admission control therefore introduces both performance overhead and a check-then-act race. Multiple producers can observe the same available capacity and collectively exceed the intended limit.

For bounded buffering, prefer ArrayBlockingQueue, a capacity-configured LinkedBlockingQueue or an explicitly coordinated semaphore-based admission mechanism.

Queue depth is useful as an operational signal, but strict backpressure requires atomic admission, bounded resources and a defined overload policy rather than repeatedly inspecting an unbounded queue.

## **2. Gotcha and common misconceptions**

```java
if (queue.size() < MAX_CAPACITY) {

    queue.offer(event);
}
```

This pattern has two problems:

1. ConcurrentLinkedQueue.size requires traversal.
2. The capacity check and insertion are not atomic.

| Property                              | ConcurrentLinkedQueue |
| ------------------------------------- | --------------------- |
| Thread-safe                           | Yes                   |
| FIFO                                  | Yes                   |
| Bounded capacity                      | No                    |
| Blocking put                          | No                    |
| Constant-time size                    | No                    |
| Exact size during concurrent mutation | Not guaranteed        |
| Built-in backpressure                 | No                    |

## **3. Problematic Java code**

```java
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.atomic.AtomicInteger;

public class QueueAdmissionGotcha {

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ConcurrentLinkedQueue<String>();

        int capacity = 1;

        var bothChecked = new CyclicBarrier(2);

        var accepted = new AtomicInteger();

        Runnable producer = () -> {

            if (queue.size() < capacity) {

                await(bothChecked);

                queue.offer("event");

                accepted.incrementAndGet();
            }
        };

        Thread first = new Thread(producer);
        Thread second = new Thread(producer);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(
                "Accepted: " + accepted.get()
        );

        System.out.println(
                "Queue size: " + queue.size()
        );
    }

    private static void await(CyclicBarrier barrier) {

        try {

            barrier.await();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(ex);

        } catch (
                java.util.concurrent.BrokenBarrierException ex
        ) {

            throw new IllegalStateException(ex);
        }
    }
}
```

## **4. Expected output or behavior**

```
Accepted: 2
Queue size: 2
```

The intended maximum capacity is one.

Both producers observe an empty queue before either performs insertion.

The queue remains structurally correct, but the application's admission-control invariant is violated.

## **5. Corrected Java code**

### **Solution A: Use a bounded BlockingQueue**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

public class BoundedQueueSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ArrayBlockingQueue<String>(1);

        var start = new CountDownLatch(1);

        var accepted = new AtomicInteger();

        var rejected = new AtomicInteger();

        Runnable producer = () -> {

            try {

                start.await();

                if (queue.offer("event")) {

                    accepted.incrementAndGet();

                } else {

                    rejected.incrementAndGet();
                }

            } catch (InterruptedException ex) {

                Thread.currentThread().interrupt();
            }
        };

        Thread first = new Thread(producer);
        Thread second = new Thread(producer);

        first.start();
        second.start();

        start.countDown();

        first.join();
        second.join();

        System.out.println(
                "Accepted: " + accepted.get()
        );

        System.out.println(
                "Rejected: " + rejected.get()
        );

        System.out.println(
                "Queue size: " + queue.size()
        );
    }
}
```

**Output:**

```
Accepted: 1
Rejected: 1
Queue size: 1
```

The winning producer is nondeterministic.

The number of accepted items is deterministic because there is no consumer and capacity is one.

### **Solution B: Coordinate admission with a Semaphore**

```java
import java.util.Objects;
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.Semaphore;

public final class BoundedConcurrentQueue<E> {

    private final ConcurrentLinkedQueue<E> queue =
            new ConcurrentLinkedQueue<>();

    private final Semaphore permits;

    public BoundedConcurrentQueue(int capacity) {

        if (capacity <= 0) {

            throw new IllegalArgumentException();
        }

        permits = new Semaphore(capacity);
    }

    public boolean offer(E value) {

        Objects.requireNonNull(value);

        if (!permits.tryAcquire()) {

            return false;
        }

        boolean inserted = false;

        try {

            inserted = queue.offer(value);

            return inserted;

        } finally {

            if (!inserted) {

                permits.release();
            }
        }
    }

    public E poll() {

        E value = queue.poll();

        if (value != null) {

            permits.release();
        }

        return value;
    }

    public static void main(String[] args) {

        var queue =
                new BoundedConcurrentQueue<String>(1);

        System.out.println(queue.offer("A"));
        System.out.println(queue.offer("B"));

        System.out.println(queue.poll());

        System.out.println(queue.offer("B"));

        System.out.println(queue.poll());
    }
}
```

**Output:**

```
true
false
A
true
B
```

The semaphore represents admission reservations, not an exact instantaneous queue size.

A producer can acquire a permit before completing insertion, and a consumer can remove an item before releasing its permit.

The design intentionally prevents capacity oversubscription while allowing temporary differences between reserved capacity and actual queued items.

Prefer an existing bounded queue unless custom admission semantics are justified.

## **6. Why the solution works**

### **Incorrect size-based admission**
```mermaid
sequenceDiagram
    participant First as Producer 1
    participant Queue as ConcurrentLinkedQueue
    participant Second as Producer 2
    First->>Queue: Check size below limit
    Second->>Queue: Check size below limit
    First->>Queue: Offer item
    Second->>Queue: Offer item
    Note over Queue: Both producers may use the same observed capacity
```

### **Correct bounded admission**
```mermaid
flowchart TD
    offer["Producer calls offer on a bounded queue"]
    offer --> capacity{"Capacity available?"}
    capacity -->|Yes| enqueue["Insert the item"]
    capacity -->|No| reject["Return false"]
```

The bounded queue coordinates capacity checking and insertion as one operation.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 Linked-node architecture**

ConcurrentLinkedQueue is based on a non-blocking queue algorithm derived from the Michael–Scott queue.

Conceptually:

```java
static final class Node<E> {

    volatile E item;

    volatile Node<E> next;
}
```

The queue maintains head and tail references.

The actual head and tail references may lag behind the ideal logical endpoints as an optimization.

### **7.2 CAS-based insertion**

Conceptually:

```java
if (current.next == null) {

    if (casNext(current, null, newNode)) {

        // New node linked successfully.
    }
}
```

The successful link operation establishes insertion in the linked structure.

Updating the tail reference can occur as a separate optimization.

### **7.3 Logical removal**

A dequeue can logically remove an element by atomically replacing a node's item with null.

Physical unlinking or head advancement can occur separately.

This is one reason traversal may encounter nodes that no longer represent live queue elements.

### **7.4 Lock-free versus wait-free**

| Progress property | Meaning                                                                         |
| ----------------- | ------------------------------------------------------------------------------- |
| Blocking          | Progress may depend on a lock holder or condition                               |
| Lock-free         | System-wide progress under the algorithm's assumptions                          |
| Wait-free         | Each participating operation completes within a bounded number of its own steps |

ConcurrentLinkedQueue's non-blocking algorithm does not imply that every individual thread completes an operation within a fixed number of steps.

A particular thread can repeatedly lose CAS races.

### **7.5 Why size is O(N)**

A conceptual size implementation must traverse reachable nodes and count live items.

```java
int count = 0;

for (Node<E> node = first();
     node != null;
     node = successor(node)) {

    if (node.item != null) {

        count++;
    }
}
```

The actual implementation handles concurrent traversal conditions and integer saturation.

The cost depends on the number of traversed nodes, which can include logically removed nodes.

### **7.6 Repeated size-check amplification**

Suppose the average queue depth is N and producers perform P admission checks per second.

Approximate traversal work:

\\[ TraversalWork\approx NP \\]

For:

```
Average queue depth: 50,000
Admission checks/s:  20,000
```

\\[ 50,000\times20,000 = 1,000,000,000 \\]

approximately one billion node visits per second under the simplified stable-depth model.

This is a theoretical operation-count estimate, not a measured JVM capability.

### **7.7 Queue growth under overload**

Let:

- \\(\lambda\\) = average arrival rate.
- \\(\mu\\) = average service rate.

Under sustained overload:

\\[ \lambda>\mu \\]

Approximate backlog growth:

\\[ Q(t)\approx Q(0)+(\lambda-\mu)t \\]

For 12,000 arrivals/s and 10,000 completions/s:

\\[ Growth=2,000\text{ items/s} \\]

| Duration   | Additional backlog |
| ---------- | ------------------ |
| 10 seconds | 20,000             |
| 60 seconds | 120,000            |
| 5 minutes  | 600,000            |
| 10 minutes | 1,200,000          |

An unbounded queue converts overload into memory growth and increasing waiting time.

### **7.8 Little's Law**

For a stable system under appropriate long-run conditions:

\\[ L=\lambda W \\]

For 2,000 admitted requests/s and an average queue waiting time of 50 milliseconds:

\\[ L_q=2,000\times0.05=100 \\]

The average queue occupancy would be 100 under the corresponding steady-state assumptions.

This does not imply that a capacity of 100 guarantees a 50-millisecond latency objective.

Burstiness, service-time variance and tail latency require additional capacity and workload analysis.

### **7.9 JMM guarantee**

ConcurrentLinkedQueue provides memory-consistency guarantees for publication through the queue.

Actions before placing an object into the queue happen-before actions following its access or removal in another thread, as documented by the API.

Post-publication mutation remains a separate synchronization concern.

### **7.10 Queue comparison**

| Property          | ConcurrentLinkedQueue               | ArrayBlockingQueue               | LinkedBlockingQueue   |
| ----------------- | ----------------------------------- | -------------------------------- | --------------------- |
| Capacity          | Unbounded                           | Fixed                            | Configurable          |
| size              | O(N) traversal                      | O(1) algorithmic work under lock | O(1) count access     |
| offer when full   | Not applicable to ordinary capacity | Returns false                    | Returns false         |
| put               | Not supported                       | Blocks when full                 | Blocks when full      |
| poll              | Non-blocking algorithm              | Lock-coordinated                 | Lock-coordinated      |
| Storage           | Linked nodes                        | Array                            | Linked nodes          |
| Admission control | External                            | Built-in                         | Built-in when bounded |

## **8. Production-grade engineering best practices**

### **Spring Boot bounded execution**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public final class WorkerPool {

    public static ThreadPoolExecutor create() {

        return new ThreadPoolExecutor(
                8,
                8,
                0,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(256),
                new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

The values eight workers and 256 queued tasks are illustrative, not universal sizing recommendations.

A real service must derive concurrency and queue capacity from downstream capacity, latency objectives, CPU or I/O characteristics and memory budgets.

### **Overload-management architecture**
```mermaid
flowchart LR
    incoming["Incoming work"] --> admit{"Bounded queue can admit work?"}
    admit -->|Yes| queued["Queued work"] --> pool["Fixed worker pool"]
    admit -->|No| reject["Reject or apply upstream backpressure"]
```

### **Kafka consumer backpressure**

For a Kafka consumer with asynchronous processing, coordinate the number of outstanding records rather than relying on frequent unbounded queue-size checks.

Important considerations include partition ordering, consumer pause/resume, offset commit discipline, rebalance handling, max.poll.interval.ms and recovery of uncompleted work.

Pause/resume must respect the Kafka consumer's threading contract. Offset commits must not acknowledge records whose required processing has not completed.

### **Recommended metrics**

| Metric                    | Purpose                          |
| ------------------------- | -------------------------------- |
| Queue depth               | Backlog visibility               |
| Oldest queued item age    | Waiting-time pressure            |
| Admission rejection count | Overload detection               |
| Active workers            | Concurrency saturation           |
| Processing latency        | Service-time distribution        |
| Completion rate           | Effective service capacity       |
| Consumer lag              | Kafka backlog                    |
| Outstanding work          | Admission and lifecycle tracking |

Avoid using LongAdder.sum as a strict admission limit. It is appropriate for telemetry, not atomic capacity reservation.

## **9. Interviewer follow-up questions**

**Q: Would an AtomicInteger size counter solve admission control?**

Only if capacity reservation and queue lifecycle are correctly coordinated. A separate get followed by increment still races. A CAS reservation or semaphore can establish a bound.

**Q: Is ConcurrentLinkedQueue.offer guaranteed to complete in O(1) time?**

No fixed worst-case execution time is guaranteed. Traversal and CAS retries can occur under contention.

**Q: Why not use remainingCapacity followed by offer on BlockingQueue?**

remainingCapacity is an observation, not a reservation. The offer result is the authoritative admission outcome.

## **10. Key takeaway**

**Queue size is an observation, not an admission permit. Use bounded queues or atomic reservations for flow control, and treat queue-depth measurements as operational telemetry.**

# **Q069. Why can BlockingQueue consumers observe inconsistent state when objects are mutated after publication?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Expert\
**Interview type:** Safe Publication / Ownership Transfer / Java Memory Model / Message Immutability\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

BlockingQueue provides a documented happens-before relationship between actions performed before an object is placed into the queue and actions following its access or removal by another thread.

This guarantees safe publication of the object's relevant pre-enqueue state.

However, the queue transfers an object reference, not an immutable copy. If the producer continues mutating the object after enqueueing it, those later writes are not automatically ordered with the consumer's reads.

The consumer can therefore observe later values, stale values or inconsistent combinations of fields when no additional synchronization exists.

The preferred design is to publish immutable messages or transfer exclusive ownership to the consumer. Mutable shared objects require their own synchronization policy.

Queue thread safety protects queue operations; it does not automatically protect the complete object graph carried by the queue.

## **2. Gotcha and common misconceptions**

```java
OrderEvent event = new OrderEvent();

event.status = "CREATED";

queue.put(event);

event.status = "CANCELLED";
```

The queue contains a reference to event.

It does not contain an automatic snapshot of the event at the time put was called.

| Guarantee                                       | BlockingQueue provides it? |
| ----------------------------------------------- | -------------------------- |
| Thread-safe queue operations                    | Yes                        |
| Safe publication of pre-enqueue writes          | Yes                        |
| Deep copy of enqueued object                    | No                         |
| Automatic object immutability                   | No                         |
| Synchronization of arbitrary later field writes | No                         |
| Exactly-once distributed delivery               | No                         |

## **3. Problematic Java code**

The following example deterministically demonstrates an inconsistent observation of a mutable message.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CountDownLatch;

public class MutableMessageGotcha {

    static final class OrderEvent {

        int quantity;

        int total;
    }

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ArrayBlockingQueue<OrderEvent>(1);

        var quantityRead = new CountDownLatch(1);

        var mutationComplete = new CountDownLatch(1);

        OrderEvent event = new OrderEvent();

        event.quantity = 1;
        event.total = 100;

        queue.put(event);

        Thread consumer = new Thread(() -> {

            try {

                OrderEvent received = queue.take();

                int observedQuantity =
                        received.quantity;

                quantityRead.countDown();

                mutationComplete.await();

                int observedTotal =
                        received.total;

                System.out.println(
                        "Quantity: " + observedQuantity
                );

                System.out.println(
                        "Total: " + observedTotal
                );

            } catch (InterruptedException ex) {

                Thread.currentThread().interrupt();
            }
        });

        consumer.start();

        quantityRead.await();

        event.quantity = 2;
        event.total = 200;

        mutationComplete.countDown();

        consumer.join();
    }
}
```

## **4. Expected output or behavior**

```
Quantity: 1
Total: 200
```

The consumer combines the quantity from the original state with the total from the updated state.

The business invariant is:

\\[ total=quantity\times100 \\]

The observed pair violates that invariant:

\\[ 200\ne1\times100 \\]

The latches deliberately establish ordering for the demonstration.

This particular execution is not an example of unordered field accesses. It demonstrates that even individually ordered reads can combine different versions of a mutable object.

Without additional coordination, post-publication producer mutation can also introduce actual data races and nondeterministic visibility.

## **5. Corrected Java code**

### **Solution A: Publish immutable messages**

```java
import java.util.concurrent.ArrayBlockingQueue;

public class ImmutableMessageSolution {

    record OrderEvent(
            String orderId,
            int quantity,
            long unitPriceCents
    ) {

        OrderEvent {

            if (quantity <= 0 || unitPriceCents < 0) {

                throw new IllegalArgumentException();
            }
        }

        long totalCents() {

            return Math.multiplyExact(
                    quantity,
                    unitPriceCents
            );
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ArrayBlockingQueue<OrderEvent>(2);

        OrderEvent original =
                new OrderEvent(
                        "order-101",
                        1,
                        100
                );

        queue.put(original);

        OrderEvent replacement =
                new OrderEvent(
                        original.orderId(),
                        2,
                        100
                );

        queue.put(replacement);

        Thread consumer = new Thread(() -> {

            try {

                for (int i = 0; i < 2; i++) {

                    OrderEvent event = queue.take();

                    System.out.println(
                            event.quantity()
                                    + ":"
                                    + event.totalCents()
                    );
                }

            } catch (InterruptedException ex) {

                Thread.currentThread().interrupt();
            }
        });

        consumer.start();

        consumer.join();
    }
}
```

**Output:**

```
1:100
2:200
```

Each event is an independent immutable value.

The total is derived from its immutable components rather than maintained as an independently mutable field.

### **Solution B: Defensively copy mutable components**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;

public class DefensiveMessageCopy {

    record OrderLine(
            String productId,
            int quantity
    ) {}

    record OrderEvent(
            String orderId,
            List<OrderLine> lines
    ) {

        OrderEvent {

            lines = List.copyOf(lines);
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ArrayBlockingQueue<OrderEvent>(1);

        var mutableLines =
                new ArrayList<OrderLine>();

        mutableLines.add(
                new OrderLine("product-1", 1)
        );

        queue.put(
                new OrderEvent(
                        "order-101",
                        mutableLines
                )
        );

        mutableLines.add(
                new OrderLine("product-2", 2)
        );

        OrderEvent received = queue.take();

        System.out.println(
                received.lines().size()
        );

        System.out.println(
                mutableLines.size()
        );
    }
}
```

**Output:**

```
1
2
```

The list structure is copied, and the elements are immutable records containing immutable components.

If OrderLine itself contained mutable fields, additional defensive copying or ownership constraints would be necessary.

### **Solution C: Explicit ownership transfer**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;

public class OwnershipTransferSolution {

    static final class Batch {

        private final List<String> records =
                new ArrayList<>();

        void add(String record) {

            records.add(record);
        }

        int size() {

            return records.size();
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ArrayBlockingQueue<Batch>(1);

        Batch batch = new Batch();

        batch.add("A");
        batch.add("B");

        queue.put(batch);

        // Producer relinquishes ownership.
        batch = null;

        Thread consumer = new Thread(() -> {

            try {

                Batch owned = queue.take();

                owned.add("C");

                System.out.println(owned.size());

            } catch (InterruptedException ex) {

                Thread.currentThread().interrupt();
            }
        });

        consumer.start();

        consumer.join();
    }
}
```

**Output:**

```
3
```

Ownership transfer is a design protocol, not an ownership type system enforced by Java.

Setting one variable to null does not prove that other aliases do not exist. Correctness requires that no producer-side aliases continue accessing the transferred object incompatibly.

## **6. Why the solution works**

### **Unsafe mutable message sharing**
```mermaid
sequenceDiagram
    participant Producer
    participant Queue as BlockingQueue
    participant Consumer
    Producer->>Producer: Initialize mutable event
    Producer->>Queue: Enqueue reference
    Queue-->>Consumer: Return the same reference
    Producer->>Producer: Mutate fields after enqueue
    Consumer->>Consumer: Read the event fields
    Note over Producer,Consumer: Post-publication mutation can race with reads
```

### **Immutable message publication**
```mermaid
flowchart LR
    build["Build stable message state"]
    build --> create["Construct an immutable message"]
    create --> enqueue["Put message into BlockingQueue"]
    enqueue --> take["Consumer takes message"]
    take --> use["Read initialized message state"]
```

### **Ownership-transfer state machine**
```mermaid
stateDiagram-v2
    [*] --> ProducerOwned
    ProducerOwned --> ProducerOwned: Enqueue attempt fails
    ProducerOwned --> InTransit: Enqueue succeeds
    InTransit --> ConsumerOwned: Consumer takes the message
```

Once successfully enqueued, the producer must stop mutating the object unless a separate shared-access protocol exists.

## **7. OpenJDK internals, complexity and Java Memory Model**

### **7.1 BlockingQueue memory-consistency contract**

Let:

- A = producer initializes object fields.
- B = producer places the object into the queue.
- C = consumer removes or accesses the object.
- D = consumer reads the fields.

The queue contract establishes the relevant publication ordering:

\\[ A\xrightarrow{hb}D \\]

The consumer does not require an additional volatile field merely to observe the correctly published pre-enqueue state.

### **7.2 Post-publication mutation is not covered**

The producer's later write and the consumer's read require independent ordering.

### **7.3 Final-field semantics**

Java records have final component fields.

Final-field semantics provide additional initialization guarantees when construction is correct and the object does not improperly escape during construction.

However:

```java
record Message(byte[] payload) {}
```

is not deeply immutable.

The payload array remains mutable.

A defensive implementation can copy the array both when constructing and when exposing it:

```java
record Message(byte[] payload) {

    Message {

        payload = payload.clone();
    }

    @Override
    public byte[] payload() {

        return payload.clone();
    }
}
```

The copying cost is O(N) in payload length.

### **7.4 ArrayBlockingQueue internals**

OpenJDK ArrayBlockingQueue uses a bounded circular array with lock-based coordination.

Principal conceptual fields:

```java
final Object[] items;

int takeIndex;

int putIndex;

int count;

final ReentrantLock lock;

private final Condition notEmpty;

private final Condition notFull;
```

A producer inserting into an empty queue can signal notEmpty.

A consumer removing from a full queue can signal notFull.

Condition waiting and lock acquisition follow the relevant Lock and Condition contracts.

### **7.5 LinkedBlockingQueue internals**

OpenJDK LinkedBlockingQueue uses linked nodes, separate put and take locks, and an atomic count.

The separate locks can allow producer and consumer operations to overlap under suitable conditions.

Some operations require additional coordination across both ends.

### **7.6 Why volatile fields alone may not solve the problem**

Consider:

```java
volatile int quantity;

volatile int total;
```

Each field has its own visibility semantics.

But the reader can still observe quantity from one update and total from another.

To preserve the pair's invariant, publish one immutable aggregate through an atomic reference or coordinate both fields with a shared lock.

### **7.7 Copying and ownership trade-offs**

| Strategy               | Publication cost                           | Read consistency                 | Main risk                 |
| ---------------------- | ------------------------------------------ | -------------------------------- | ------------------------- |
| Immutable message      | O(1) reference transfer after construction | Stable state                     | Mutable nested components |
| Defensive copy         | O(N) copying                               | Stable copied state              | Allocation overhead       |
| Ownership transfer     | O(1) reference transfer                    | Stable under exclusive ownership | Aliasing violations       |
| Shared locked object   | Lock coordination                          | Consistent under policy          | Contention                |
| Shared volatile fields | Individual field access                    | Not an aggregate snapshot        | Mixed versions            |

### **7.8 Payload memory model**

For Q queued messages of average retained payload size S:

\\[ PayloadMemory\approx Q\times S \\]

For 10,000 messages averaging 32 KiB:

\\[ 10,000\times32,768 = 327,680,000\text{ bytes} \\]

Approximately 312.5 MiB of payload memory.

This excludes queue nodes, object headers, referenced object graphs and in-flight work.

Bound queue capacity by memory consumption as well as item count when payload sizes vary significantly.

## **8. Production-grade engineering best practices**

### **Immutable domain event design**

```java
import java.time.Instant;
import java.util.UUID;

public record OrderCreated(
        UUID eventId,
        String orderId,
        String tenantId,
        long aggregateVersion,
        long amountCents,
        Instant occurredAt
) {}
```

This event contains immutable component types.

A complete production event contract also needs validation, schema evolution rules, event identity, ordering semantics and compatibility policies.

### **Spring Boot and Kafka processing architecture**
```mermaid
flowchart LR
    event["Stable event representation"]
    event --> serialize["Serialize in the producing service"]
    serialize --> kafka["Publish to Kafka"]
    kafka --> deserialize["Deserialize in the consuming service"]
    deserialize --> process["Process the event"]
```

Kafka serializes event data across the process boundary, unlike an in-memory queue that transfers a Java object reference.

Serialization does not automatically solve mutation races occurring before or during serialization. Producers should still establish a stable message representation.

### **Object-pooling gotcha**

A producer must not return a mutable buffer to an object pool while a queued consumer still references it.

This can lead to use-after-recycle-style logical corruption.

For pooled or reference-counted buffers, define explicit ownership and release responsibilities.

### **Production recommendations**

Prefer immutable messages for ordinary domain-event processing.

Use ownership transfer for performance-sensitive buffers only when profiling justifies the additional lifecycle complexity.

Use bounded queues, cancellation policies and appropriate shutdown handling.

For Kafka, acknowledge offsets according to completed processing rather than merely successful insertion into an in-memory worker queue.

## **9. Interviewer follow-up questions**

**Q: Does BlockingQueue.put clone the object?**

No. Ordinary Java BlockingQueue implementations enqueue an object reference.

**Q: Does a record automatically make a message deeply immutable?**

No. Mutable component objects can still be changed unless they are defensively copied or otherwise protected.

**Q: Does Thread.start make post-start mutations visible?**

Thread.start establishes happens-before ordering for actions preceding the start and actions in the started thread. It does not automatically order arbitrary later producer mutations with consumer reads.

## **10. Key takeaway**

**Safe publication establishes visibility of pre-publication state, not permanent thread safety. Publish immutable messages or explicitly transfer ownership of mutable objects.**

# **Q070. Why is ConcurrentSkipListMap not a drop-in replacement for ConcurrentHashMap in every workload?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Expert\
**Interview type:** Probabilistic Data Structures / Ordered Concurrency / Complexity / Range Queries\
**Java version:** Java 17/21

## **1. Interview-style answer — 60 seconds**

ConcurrentSkipListMap is a concurrent navigable map that maintains keys in natural or comparator-defined order.

It uses a probabilistic skip-list structure, providing expected logarithmic lookup, insertion and removal while supporting efficient ordered traversal and range queries.

ConcurrentHashMap instead uses hashing and generally provides expected constant-time point lookups under suitable hash distribution.

Replacing ConcurrentHashMap with ConcurrentSkipListMap therefore changes performance, memory layout, key requirements and equality semantics.

In particular, a skip-list map treats keys as equivalent when their comparison returns zero, even if equals returns false. It also requires keys to be mutually comparable or supported by a comparator.

Choose ConcurrentSkipListMap when ordered navigation, floor and ceiling lookups or range queries are genuine requirements. For ordinary unordered concurrent point lookups, ConcurrentHashMap is generally the simpler choice.

## **2. Gotcha and common misconceptions**

| Misconception                                          | Reality                                                          |
| ------------------------------------------------------ | ---------------------------------------------------------------- |
| Both implement ConcurrentMap, so behavior is identical | Ordering and equivalence semantics differ                        |
| Skip-list lookup is always O(log N)                    | The bound is expected, not an unconditional worst-case guarantee |
| Sorted traversal is an atomic snapshot                 | Iterators are weakly consistent                                  |
| Every object can be used as a key                      | Keys must support the configured ordering                        |
| ConcurrentSkipListMap is a bounded cache               | It has no built-in eviction policy                               |
| size is a reliable concurrent admission check          | Concurrent size observations do not establish reservations       |

## **3. Problematic Java code**

### **Example A: Changing key equivalence accidentally**

```java
import java.math.BigDecimal;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentSkipListMap;

public class SkipListEqualityGotcha {

    public static void main(String[] args) {

        BigDecimal first =
                new BigDecimal("1.0");

        BigDecimal second =
                new BigDecimal("1.00");

        var hashMap =
                new ConcurrentHashMap<BigDecimal, String>();

        var sortedMap =
                new ConcurrentSkipListMap<BigDecimal, String>();

        hashMap.put(first, "A");
        hashMap.put(second, "B");

        sortedMap.put(first, "A");
        sortedMap.put(second, "B");

        System.out.println(
                "Hash map size: " + hashMap.size()
        );

        System.out.println(
                "Sorted map size: " + sortedMap.size()
        );

        System.out.println(
                "Sorted map value: "
                        + sortedMap.get(first)
        );
    }
}
```

### **Example B: Non-comparable domain keys**

```java
import java.util.concurrent.ConcurrentSkipListMap;

public class NonComparableKeyGotcha {

    record CustomerId(String value) {}

    public static void main(String[] args) {

        var map =
                new ConcurrentSkipListMap<
                        CustomerId,
                        String
                        >();

        try {

            map.put(
                    new CustomerId("customer-1"),
                    "Alice"
            );

        } catch (ClassCastException ex) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }
    }
}
```

## **4. Expected output or behavior**

**Example A:**

```
Hash map size: 2
Sorted map size: 1
Sorted map value: B
```

BigDecimal.equals distinguishes scale.

BigDecimal.compareTo compares numerical value.

The sorted map therefore treats 1.0 and 1.00 as equivalent keys.

**Example B:**

```
ClassCastException
```

CustomerId does not implement Comparable and no comparator has been supplied.

## **5. Corrected Java code**

### **Solution A: Retain ConcurrentHashMap when equals-based point lookup is required**

```java
import java.math.BigDecimal;
import java.util.concurrent.ConcurrentHashMap;

public class PointLookupSolution {

    public static void main(String[] args) {

        var map =
                new ConcurrentHashMap<BigDecimal, String>();

        map.put(
                new BigDecimal("1.0"),
                "A"
        );

        map.put(
                new BigDecimal("1.00"),
                "B"
        );

        System.out.println(map.size());

        System.out.println(
                map.get(new BigDecimal("1.0"))
        );

        System.out.println(
                map.get(new BigDecimal("1.00"))
        );
    }
}
```

**Output:**

```
2
A
B
```

### **Solution B: Use an equality-compatible comparator**

```java
import java.math.BigDecimal;
import java.util.Comparator;
import java.util.concurrent.ConcurrentSkipListMap;

public class CompatibleComparatorSolution {

    public static void main(String[] args) {

        Comparator<BigDecimal> comparator =
                Comparator
                        .<BigDecimal>naturalOrder()
                        .thenComparingInt(
                                BigDecimal::scale
                        );

        var map =
                new ConcurrentSkipListMap<
                        BigDecimal,
                        String
                        >(comparator);

        map.put(
                new BigDecimal("1.0"),
                "A"
        );

        map.put(
                new BigDecimal("1.00"),
                "B"
        );

        System.out.println(map.size());

        System.out.println(map.values());
    }
}
```

**Output:**

```
2
[A, B]
```

Numerically equal BigDecimal values with different scales now receive distinct positions in the ordering.

### **Solution C: Use a comparator for domain keys**

```java
import java.util.Comparator;
import java.util.concurrent.ConcurrentSkipListMap;

public class DomainKeyOrderingSolution {

    record CustomerId(String value) {}

    public static void main(String[] args) {

        var map =
                new ConcurrentSkipListMap<
                        CustomerId,
                        String
                        >(
                        Comparator.comparing(
                                CustomerId::value
                        )
                );

        map.put(
                new CustomerId("customer-2"),
                "Bob"
        );

        map.put(
                new CustomerId("customer-1"),
                "Alice"
        );

        System.out.println(map.values());
    }
}
```

**Output:**

```
[Alice, Bob]
```

This comparator is compatible with the record's equality for non-null value components.

### **Solution D: Use ConcurrentSkipListMap for time-range queries**

```java
import java.util.concurrent.ConcurrentSkipListMap;

public class TimeRangeIndex {

    public static void main(String[] args) {

        var events =
                new ConcurrentSkipListMap<Long, String>();

        events.put(1000L, "A");
        events.put(2000L, "B");
        events.put(3000L, "C");
        events.put(4000L, "D");

        System.out.println(
                events.subMap(
                        1500L,
                        true,
                        3500L,
                        false
                )
        );

        System.out.println(
                events.floorEntry(2500L)
        );

        System.out.println(
                events.ceilingEntry(2500L)
        );
    }
}
```

**Output:**

```
{2000=B, 3000=C}
2000=B
3000=C
```

These operations express genuine ordered-index requirements that ConcurrentHashMap does not directly support.

## **6. Why the solution works**

### **ConcurrentHashMap point lookup**
```mermaid
flowchart LR
    key["Lookup key"] --> hash["Spread hash and select bin"]
    hash --> match["Match key within the bin"]
    match --> result["Return associated value if present"]
```

### **ConcurrentSkipListMap ordered lookup**
```mermaid
flowchart TD
    find["Seek the first qualifying key"]
    find --> index["Use sparse ordered index levels"]
    index --> base["Locate starting node in the base list"]
    base --> traverse["Traverse consecutive mappings in key order"]
```

Higher levels provide shortcuts over the ordered base-level list.

The structure supports efficient navigation to a search key and subsequent ordered traversal.

## **7. OpenJDK internals, probability mathematics and Java Memory Model**

### **7.1 Skip-list representation**

A skip list consists of:

- An ordered base-level linked structure containing mappings.
- Additional index levels containing selected nodes.
- Horizontal index links for skipping ranges.
- Vertical links for descending toward the base level.

Modern OpenJDK ConcurrentSkipListMap uses internal node and index structures with atomic coordination of relevant links and values.

### **7.2 Probabilistic promotion model**

For a textbook skip list, assume each node is independently promoted to the next level with probability \\(p\\).

The probability that a node reaches at least level \\(k\\) is:

\\[ P(H\geq k)=p^k \\]

assuming the base level is zero.

For N base-level nodes:

\\[ E[N_k]=Np^k \\]

With \\(p=0.5\\) and N = 1,024:

| Level | Expected nodes |
| ----- | -------------- |
| 0     | 1,024          |
| 1     | 512            |
| 2     | 256            |
| 3     | 128            |
| 4     | 64             |
| 5     | 32             |
| 6     | 16             |
| 7     | 8              |
| 8     | 4              |
| 9     | 2              |
| 10    | 1              |

### **7.3 Expected height**

The approximate level where the expected number of nodes reaches one satisfies:

\\[ Np^h=1 \\]

Therefore:

\\[ h=\log\_{1/p}N \\]

For \\(p=0.5\\):

\\[ h=\log_2N \\]

For approximately one million entries:

\\[ \log_2(1,000,000)\approx19.93 \\]

This explains why the expected search depth grows logarithmically.

### **7.4 Expected index storage**

The expected number of levels occupied by a node, including the base level, is:

\\[ E[Levels] = 1+p+p^2+\cdots \\]

For \\(0\<p<1\\):

\\[ E[Levels]=\frac{1}{1-p} \\]

For \\(p=0.5\\):

\\[ E[Levels]=2 \\]

The expected additional index-level memberships per base node are:

\\[ \frac{p}{1-p} \\]

These formulas describe a textbook geometric-promotion model.

OpenJDK's actual index-selection strategy and implementation-specific constants should not be inferred directly from this simplified model.

### **7.5 Search complexity**

For fixed promotion probability, the expected search complexity is:

\\[ O(\log N) \\]

A more descriptive textbook bound is proportional to:

\\[ \frac{1}{p}\log\_{1/p}N \\]

The worst case can approach linear traversal if the index structure is unfavorable.

Concurrent modifications and retry behavior can add further execution cost.

### **7.6 Range-query mathematics**

Suppose:

- N = total mappings.
- K = mappings in the requested range.

For an unordered hash map without a secondary index:

\\[ T\_{hashRange}=O(N) \\]

If the results must also be sorted:

\\[ T\_{hashSortedRange} = O(N+K\log K) \\]

For a skip-list map, expected range traversal cost is approximately:

\\[ T\_{skipRange} = O(\log N+K) \\]

assuming constant-time comparisons and ordinary traversal conditions.

For N = 1,000,000 and K = 100:

| Strategy               | Simplified work                                 |
| ---------------------- | ----------------------------------------------- |
| Hash map scan          | Inspect up to one million mappings              |
| Hash map scan and sort | Scan plus sorting matching entries              |
| Skip-list range        | Logarithmic positioning plus matching traversal |

This is why ordered-index requirements can justify the higher point-lookup cost.

### **7.7 CAS and logical deletion**

Modern skip-list implementations coordinate insertion and removal through atomic changes to relevant node values and links.

Conceptually:

Removal can logically invalidate a mapping before all associated index links are physically cleaned up.

The exact algorithms and special node representations are version-specific OpenJDK details.

### **7.8 JMM guarantees**

ConcurrentSkipListMap implements ConcurrentMap and provides the relevant concurrent collection memory-consistency guarantees.

A successfully published value can be safely retrieved according to those contracts.

As with ConcurrentHashMap, subsequent mutation of the stored value requires its own synchronization.

### **7.9 Weakly consistent range views**

```java
var range = map.subMap(
        from,
        true,
        to,
        false
);
```

This is a backed range view, not an independent immutable snapshot.

Concurrent changes within the range can be reflected according to the documented consistency behavior.

Do not interpret ordered iteration as transactional snapshot isolation.

### **7.10 Ascending versus descending traversal**

The ConcurrentSkipListMap API notes that ascending ordered views and iterators are generally faster than descending ones.

The linked structure naturally supports forward traversal.

Descending navigation can require additional searching.

### **7.11 size implementation version caution**

Historical ConcurrentSkipListMap implementations and modern OpenJDK releases differ in their counting mechanisms.

Modern OpenJDK 17/21 uses a distributed counting mechanism involving LongAdder rather than requiring a complete base-list traversal for every size call.

Do not apply ConcurrentLinkedQueue's O(N) size implementation directly to modern ConcurrentSkipListMap.

Nevertheless, size remains an unsuitable basis for atomic capacity admission during concurrent updates.

### **7.12 Complexity comparison**

| Operation               | ConcurrentHashMap         | ConcurrentSkipListMap    |
| ----------------------- | ------------------------- | ------------------------ |
| get                     | Expected O(1)             | Expected O(log N)        |
| put                     | Expected amortized O(1)   | Expected O(log N)        |
| remove                  | Expected O(1)             | Expected O(log N)        |
| containsKey             | Expected O(1)             | Expected O(log N)        |
| floorEntry              | No direct operation       | Expected O(log N)        |
| ceilingEntry            | No direct operation       | Expected O(log N)        |
| Ordered range traversal | Scan and optionally sort  | Expected O(log N+K)      |
| Iteration ordering      | No sorted-order guarantee | Comparator-defined order |
| Key equivalence         | equals and hashCode       | Comparison returns zero  |
| Null keys or values     | Rejected                  | Rejected                 |
| Iteration consistency   | Weakly consistent         | Weakly consistent        |

## **8. Production-grade engineering best practices**

### **8.1 Appropriate workload: Concurrent time-indexed scheduler**

```java
import java.util.Objects;
import java.util.concurrent.ConcurrentSkipListMap;

public final class ScheduledTaskIndex {

    record TaskKey(
            long deadlineMillis,
            long sequence
    ) implements Comparable<TaskKey> {

        @Override
        public int compareTo(TaskKey other) {

            int byDeadline =
                    Long.compare(
                            deadlineMillis,
                            other.deadlineMillis
                    );

            return byDeadline != 0
                    ? byDeadline
                    : Long.compare(
                            sequence,
                            other.sequence
                    );
        }
    }

    record Task(String id) {}

    private final ConcurrentSkipListMap<TaskKey, Task>
            tasks = new ConcurrentSkipListMap<>();

    public boolean schedule(
            TaskKey key,
            Task task
    ) {

        Objects.requireNonNull(key);
        Objects.requireNonNull(task);

        return tasks.putIfAbsent(key, task) == null;
    }

    public Task pollDue(long nowMillis) {

        while (true) {

            var first = tasks.firstEntry();

            if (first == null
                    || first.getKey().deadlineMillis()
                            > nowMillis) {

                return null;
            }

            if (tasks.remove(
                    first.getKey(),
                    first.getValue()
            )) {

                return first.getValue();
            }
        }
    }

    public static void main(String[] args) {

        var scheduler = new ScheduledTaskIndex();

        scheduler.schedule(
                new TaskKey(1000, 1),
                new Task("A")
        );

        scheduler.schedule(
                new TaskKey(1000, 2),
                new Task("B")
        );

        scheduler.schedule(
                new TaskKey(2000, 3),
                new Task("C")
        );

        System.out.println(
                scheduler.pollDue(1000)
        );

        System.out.println(
                scheduler.pollDue(1000)
        );

        System.out.println(
                scheduler.pollDue(1000)
        );

        System.out.println(
                scheduler.pollDue(2000)
        );
    }
}
```

**Output:**

```
Task[id=A]
Task[id=B]
null
Task[id=C]
```

The composite key prevents tasks with identical deadlines from overwriting one another.

The sequence must be unique within the relevant key scope.

Conditional removal prevents two consumers from successfully removing the same unchanged mapping.

**Limitations:** This is an in-memory ordered task index, not a complete scheduler. Concurrent insertion of an earlier task can affect strict earliest-task processing, and key reuse with equal values can introduce an ABA-style lifecycle problem. A real scheduler needs wake-up coordination, cancellation, recovery, clock semantics and durable task ownership when required.

For ordinary delayed execution, consider DelayQueue or ScheduledThreadPoolExecutor before building a custom scheduler.

### **8.2 Ordered query architecture**
```mermaid
flowchart LR
    events["Time-indexed events"] --> ordered["ConcurrentSkipListMap"]
    query["Time-range query"] --> view["Request a subMap range view"]
    ordered --> view --> rows["Traverse matching entries in key order"]
```

For large durable time-series datasets, use an appropriate database or search engine rather than treating an unbounded in-memory skip list as permanent storage.

### **8.3 Collection selection**

| Workload                         | Preferred structure                                     |
| -------------------------------- | ------------------------------------------------------- |
| Session lookup by identifier     | ConcurrentHashMap                                       |
| Customer cache by exact key      | ConcurrentHashMap or bounded cache                      |
| Concurrent timestamp range index | ConcurrentSkipListMap                                   |
| Ordered price levels             | ConcurrentSkipListMap with domain-specific coordination |
| Immutable sorted configuration   | Immutable snapshot of sorted data                       |
| Persistent time-series queries   | Appropriate database index                              |

For financial order books, a concurrent sorted map alone does not establish matching-engine invariants, deterministic execution order or transaction correctness.

## **9. Interviewer follow-up questions**

**Q: Is ConcurrentSkipListMap always slower than ConcurrentHashMap?**

No. Point lookups generally favor hashing, but ordered range queries can strongly favor the skip-list structure. Actual performance depends on the workload and key characteristics.

**Q: Can a comparator inconsistent with equals cause data loss?**

It can cause logically distinct keys to occupy the same mapping position when compare returns zero. The later put can replace the earlier value.

**Q: Does a sorted concurrent map provide a consistent global snapshot?**

No. Ordered traversal and snapshot consistency are independent properties.

**Q: Why not maintain both a ConcurrentHashMap and a ConcurrentSkipListMap index?**

A secondary index can improve mixed query workloads, but maintaining two independent structures introduces a cross-index consistency problem. It requires explicit atomicity, recovery or eventual-consistency design.

## **10. Key takeaway**

**ConcurrentSkipListMap is an ordered concurrent index, not merely a slower ConcurrentHashMap. Choose it for genuine navigation and range-query requirements while accounting for comparison semantics, expected complexity and weak consistency.**

# **Batch 7 — Consolidated Principal Engineer Revision Guide**

## **1. Rapid-fire interview answers**

| ID   | Topic                       | One-line interview answer                                                                                                                       |
| ---- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Q061 | ConcurrentHashMap internals | Modern ConcurrentHashMap combines CAS, bin-level synchronization, volatile publication and cooperative resizing instead of fixed segment locks. |
| Q062 | computeIfAbsent             | Atomic local initialization does not guarantee exactly-once external business execution.                                                        |
| Q063 | Nested mutable values       | A concurrent map protects its mappings, not arbitrary mutable objects stored inside it.                                                         |
| Q064 | LongAdder                   | Striped counters improve update scalability but do not provide atomic aggregate snapshots.                                                      |
| Q065 | Synchronized iteration      | Complete traversal requires synchronization on the correct shared wrapper monitor.                                                              |
| Q066 | Compound operations         | Individually synchronized methods do not automatically compose into atomic workflows.                                                           |
| Q067 | CopyOnWriteArrayList        | Copy-producing mutations incur O(N) work, while historical iterators can retain obsolete arrays and objects.                                    |
| Q068 | ConcurrentLinkedQueue.size  | Linear traversal and non-atomic size checks make it unsuitable for strict admission control.                                                    |
| Q069 | BlockingQueue publication   | Pre-enqueue writes are safely published, but subsequent object mutations require separate coordination.                                         |
| Q070 | ConcurrentSkipListMap       | Ordered concurrent navigation trades expected constant-time hashing for expected logarithmic search and range-query support.                    |

## **2. Concurrent collection complexity cheat sheet**

The following table summarizes typical algorithmic costs for Java 17/21 implementations, excluding arbitrary callback costs, lock waiting, allocation latency and pathological workloads.

| Collection             | Read/search       | Insert                  | Remove               | Size                                  | Traversal                               |
| ---------------------- | ----------------- | ----------------------- | -------------------- | ------------------------------------- | --------------------------------------- |
| ConcurrentHashMap      | Expected O(1)     | Expected amortized O(1) | Expected O(1)        | Counter aggregation                   | O(N+B) under ordinary stable conditions |
| ConcurrentSkipListMap  | Expected O(log N) | Expected O(log N)       | Expected O(log N)    | Counter aggregation in modern OpenJDK | O(N) ordinary base traversal            |
| CopyOnWriteArrayList   | O(1) indexed      | O(N)                    | O(N)                 | O(1)                                  | O(N)                                    |
| ConcurrentLinkedQueue  | O(1) typical peek | Typically O(1)          | Typically O(1) poll  | O(N) traversal                        | O(N) under ordinary stable conditions   |
| ArrayBlockingQueue     | O(1) peek         | O(1) offer              | O(1) poll            | O(1) under lock                       | O(N)                                    |
| LinkedBlockingQueue    | O(1) peek         | O(1) offer              | O(1) poll            | O(1)                                  | O(N)                                    |
| Synchronized HashMap   | Expected O(1)     | Expected amortized O(1) | Expected O(1)        | O(1)                                  | O(N+B)                                  |
| Synchronized ArrayList | O(1) indexed      | Amortized O(1) append   | O(N) indexed removal | O(1)                                  | O(N)                                    |

Where N is the number of elements or mappings and B is the hash-table capacity.

For non-blocking structures, typical constant-time operations do not establish a fixed worst-case bound on retries or elapsed execution time.

## **3. Concurrent collection selection matrix**

| Requirement                           | Recommended structure                          | Important trade-off                   |
| ------------------------------------- | ---------------------------------------------- | ------------------------------------- |
| High-concurrency unordered key lookup | ConcurrentHashMap                              | No atomic multi-key snapshot          |
| Concurrent sorted key lookup          | ConcurrentSkipListMap                          | Expected logarithmic search           |
| Ordered range queries                 | ConcurrentSkipListMap                          | Comparator semantics                  |
| Read-heavy listener registry          | CopyOnWriteArrayList                           | O(N) copy-producing writes            |
| High-frequency FIFO handoff           | ConcurrentLinkedQueue                          | Unbounded capacity                    |
| Strict bounded buffering              | ArrayBlockingQueue                             | Lock coordination                     |
| Bounded producer-consumer pipeline    | LinkedBlockingQueue with explicit capacity     | Per-element node allocation           |
| High-contention telemetry counters    | LongAdder                                      | Non-atomic concurrent sum             |
| Exact individual counter              | AtomicLong                                     | Shared-location contention            |
| Exact multi-field state               | AtomicReference with immutable aggregate       | Allocation and CAS retries            |
| Small multi-key local invariant       | Explicit lock                                  | Serialized critical section           |
| Bounded local cache                   | Caffeine or equivalent                         | Cache consistency and eviction policy |
| Durable distributed uniqueness        | Database unique constraint                     | Transaction and recovery design       |
| Distributed business idempotency      | Durable state machine and external idempotency | Operational complexity                |

### **Collection selection decision tree**
```mermaid
flowchart TD
    start["Select a concurrent data structure"] --> need{"Primary requirement"}
    need -->|Unordered key lookup| hash["ConcurrentHashMap"]
    need -->|Ordered keys or range queries| sorted["ConcurrentSkipListMap"]
    need -->|Read-heavy listener snapshot| listeners["CopyOnWriteArrayList"]
    need -->|FIFO handoff| fifo{"Bounded capacity required?"}
    fifo -->|Yes| bounded["ArrayBlockingQueue or bounded LinkedBlockingQueue"]
    fifo -->|No| unbounded["ConcurrentLinkedQueue"]
    need -->|Counter| counter{"Exact concurrent total required?"}
    counter -->|Yes| exact["AtomicLong for an individual counter"]
    counter -->|No| metrics["LongAdder for telemetry"]
    need -->|Exact multi-field state| state["Immutable aggregate or shared lock"]
    need -->|Distributed uniqueness| durable["Durable storage with a unique constraint"]
```

## **4. Atomicity and consistency guarantee matrix**

| Mechanism                          | Individual atomic update           | Aggregate snapshot           | Safe publication                    | Durable                             |
| ---------------------------------- | ---------------------------------- | ---------------------------- | ----------------------------------- | ----------------------------------- |
| ConcurrentHashMap.putIfAbsent      | Yes                                | No                           | Yes                                 | No                                  |
| ConcurrentHashMap.compute          | Per mapping                        | No                           | Yes                                 | No                                  |
| AtomicLong                         | Yes                                | Single counter only          | Appropriate atomic memory effects   | No                                  |
| LongAdder                          | Coordinated accumulation           | No during concurrent updates | Appropriate internal memory effects | No                                  |
| AtomicReference of immutable state | Yes                                | Yes, for captured aggregate  | Yes                                 | No                                  |
| Shared monitor                     | Within critical section            | Yes, under common policy     | Yes                                 | No                                  |
| CopyOnWriteArrayList               | Coordinated mutation               | Structural snapshot          | Yes                                 | No                                  |
| BlockingQueue                      | Queue operation                    | No deep message snapshot     | Yes, for pre-publication state      | No                                  |
| Database transaction               | According to transaction semantics | Isolation-dependent          | Database consistency boundary       | Subject to durability configuration |

### **Core architectural distinction**

A mechanism providing atomicity at one boundary does not automatically extend that guarantee to a larger boundary.

Each layer requires its own correctness argument.

## **5. Java Memory Model — consolidated summary**

### **Happens-before guarantees**

| Mechanism                          | Memory-model relationship                                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------ |
| Program order                      | Actions within a thread are ordered according to program-order rules                 |
| Monitor unlock and subsequent lock | Synchronizes-with on the same monitor                                                |
| Volatile write and subsequent read | Synchronizes-with on the same volatile field                                         |
| Thread.start                       | Pre-start actions happen-before actions in the started thread                        |
| Thread.join                        | Thread actions happen-before successful return from join                             |
| CountDownLatch                     | Pre-countDown actions happen-before actions following successful corresponding await |
| CyclicBarrier                      | Documented ordering through successful barrier synchronization                       |
| ConcurrentMap                      | Relevant pre-publication actions happen-before subsequent access or removal          |
| BlockingQueue                      | Pre-enqueue actions happen-before subsequent access or removal                       |
| AtomicReference                    | Atomic and ordered memory effects according to the selected operation                |
| Future.get                         | Computation actions happen-before actions following corresponding result retrieval   |

### **What happens-before does not guarantee**

| Incorrect inference                                    | Correct interpretation                                                      |
| ------------------------------------------------------ | --------------------------------------------------------------------------- |
| Safely published object is immutable                   | Publication and immutability are different properties                       |
| Volatile fields make compound operations atomic        | Volatile provides ordering and visibility, not arbitrary compound atomicity |
| Concurrent collection protects nested objects          | Nested values need their own synchronization or ownership policy            |
| Atomic individual reads produce a consistent aggregate | Multi-location observations require an aggregate consistency mechanism      |
| Thread-safe operation guarantees durable execution     | Durability requires persistence                                             |
| Local atomic claim guarantees distributed uniqueness   | Distributed uniqueness requires an authoritative shared boundary            |

### **JMM reasoning template**

By transitivity:

\\[ A\xrightarrow{hb}D \\]

For every concurrency design, identify the publication action, corresponding observation action, protected state and subsequent mutation policy.

## **6. Mathematical performance and complexity formulas**

| Formula                                     | Engineering application                                     |
| ------------------------------------------- | ----------------------------------------------------------- |
| \\(index=hash\mathbin{\&}(n-1)\\)           | Hash-table bucket selection                                 |
| \\(newIndex=oldIndex\\) or \\(oldIndex+n\\) | Power-of-two table resize partitioning                      |
| \\(T(T-1)/(2B)\\)                           | Expected colliding writer pairs under uniform bin selection |
| \\(T(T-1)/(2C)\\)                           | Illustrative striped-counter collision model                |
| \\(1/S\\)                                   | Idealized serialized-region throughput bound                |
| \\(N(N-1)/2\\)                              | Cumulative copying for repeated copy-on-write append        |
| \\(NWR\\)                                   | Approximate steady-state reference-copy traffic             |
| \\(KNR\\)                                   | Historical snapshot reference retention                     |
| \\(NP\\)                                    | Repeated queue-size traversal work                          |
| \\(Q(0)+(\lambda-\mu)t\\)                   | Simplified sustained-overload backlog growth                |
| \\(L=\lambda W\\)                           | Little's Law under steady-state assumptions                 |
| \\(QS\\)                                    | Approximate queued payload memory                           |
| \\(Np^k\\)                                  | Expected skip-list nodes at level k                         |
| \\(\log\_{1/p}N\\)                          | Approximate skip-list height                                |
| \\(1/(1-p)\\)                               | Expected textbook skip-list level memberships               |
| \\(O(\log N+K)\\)                           | Expected ordered range traversal cost                       |

These formulas are useful for architectural reasoning, capacity planning and identifying potential bottlenecks. They are not substitutes for production measurements.

## **7. Production failure-mode matrix**

| Failure mode                   | Root cause                                     | Business impact               | Recommended mitigation                         |
| ------------------------------ | ---------------------------------------------- | ----------------------------- | ---------------------------------------------- |
| Global map serialization       | Unnecessary external monitor                   | Throughput degradation        | Atomic per-key operations                      |
| Hot-bin contention             | Hash collisions or skew                        | Tail-latency increase         | Improve key distribution and workload design   |
| Slow computeIfAbsent           | Blocking work inside computation               | Competing update delays       | Single-flight coordination outside computation |
| Recursive map computation      | Invalid update dependency                      | Exception or progress failure | Keep mapping functions isolated                |
| Duplicate payment execution    | External side effect before local failure      | Financial inconsistency       | Durable idempotency and reconciliation         |
| Nested ArrayList race          | Mutable value shared across threads            | Lost or inconsistent updates  | Immutable replacement or explicit ownership    |
| Detached queue update          | Mapping removed while value remains referenced | Lost business event           | Coordinate mapping lifecycle                   |
| Inconsistent aggregate         | Independent counter observations               | Invalid totals                | Atomic aggregate or transaction                |
| LongAdder quota race           | Approximate count used for admission           | Capacity oversubscription     | Semaphore or atomic reservation                |
| Synchronized iterator failure  | Missing external monitor                       | Traversal exception           | Lock complete traversal or snapshot            |
| Incorrect view monitor         | Synchronizing on map view                      | Unprotected traversal         | Lock root synchronized wrapper                 |
| Compound synchronized-map race | Lock released between operations               | Lost updates                  | Lock complete invariant                        |
| Lock-order deadlock            | Inconsistent monitor acquisition               | Request or worker stall       | Consistent lock ordering                       |
| Copy-on-write amplification    | High-frequency list mutations                  | Allocation and GC pressure    | Batch writes or alternative structure          |
| Historical array retention     | Long-lived snapshot iterators                  | Increased retained heap       | Limit snapshot lifetime                        |
| Queue size polling             | Repeated linked-node traversal                 | Excessive CPU consumption     | Event-driven admission and bounded queues      |
| Unbounded backlog              | Arrival rate exceeds service rate              | OOM and latency growth        | Backpressure and load shedding                 |
| Post-publication mutation      | Shared mutable messages                        | Inconsistent processing       | Immutable messages or ownership transfer       |
| Pooled-buffer reuse            | Premature release                              | Data corruption               | Explicit buffer lifecycle                      |
| Skip-list key collision        | Comparator returns zero                        | Mapping replacement           | Equality-compatible comparator                 |
| Inconsistent secondary index   | Independent updates across structures          | Incorrect query results       | Atomic or recoverable index maintenance        |

## **8. Production architecture — concurrent processing pipeline**

The following reference architecture combines the lessons from Q061–Q070.
```mermaid
flowchart TD
    request["Incoming request"] --> admission["Admission control"]
    admission --> state["Process-local per-key state"] --> immutable["Build immutable message"]
    immutable --> handing["Bounded BlockingQueue"]
    handing --> workers["Worker pool"]
    workers --> metrics["Record operational metrics"]
    workers --> database["Persist authoritative state and outbox event"]
    database --> kafka["Publish outbox event to Kafka"]
    kafka --> consumer["Idempotent consumer"]
    workers --> reconciliation["Reconcile ambiguous external outcomes"]
```

### **Architectural responsibilities**

| Component               | Responsibility                                     |
| ----------------------- | -------------------------------------------------- |
| Admission control       | Preserve bounded resource usage                    |
| ConcurrentHashMap       | Process-local independent key state                |
| Immutable messages      | Stable cross-thread data representation            |
| BlockingQueue           | Coordinated bounded handoff                        |
| Worker pool             | Controlled execution concurrency                   |
| LongAdder or Micrometer | Operational metrics                                |
| Database                | Authoritative durable invariants                   |
| Outbox                  | Reliable event-publication boundary                |
| Kafka                   | Durable event transport according to configuration |
| Idempotent consumer     | Safe handling of duplicate delivery                |
| Reconciliation          | Recovery from ambiguous external outcomes          |

### **AWS Well-Architected considerations**

| Pillar                 | Relevant design concern                                               |
| ---------------------- | --------------------------------------------------------------------- |
| Operational excellence | Queue age, contention, allocation and recovery metrics                |
| Security               | Tenant-aware keys, authorization and protection of cached data        |
| Reliability            | Bounded resources, idempotency and recoverable state                  |
| Performance efficiency | Appropriate concurrency primitives and data structures                |
| Cost optimization      | Avoid excessive copying, memory retention and overprovisioning        |
| Sustainability         | Reduce unnecessary allocation, traversal and repeated downstream work |

# **Authoritative technical references**

## **1. Java SE 17/21 API documentation**

These are official reference destinations for the contracts discussed in this batch.

| API                   | Java 17                                                                                                                                         | Java 21                                                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| ConcurrentHashMap     | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)      | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)      |
| ConcurrentMap         | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentMap.html?utm_source=chatgpt.com)          | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentMap.html?utm_source=chatgpt.com)          |
| ConcurrentSkipListMap | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentSkipListMap.html?utm_source=chatgpt.com)  | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentSkipListMap.html?utm_source=chatgpt.com)  |
| CopyOnWriteArrayList  | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html?utm_source=chatgpt.com)   | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html?utm_source=chatgpt.com)   |
| ConcurrentLinkedQueue | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html?utm_source=chatgpt.com)  | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html?utm_source=chatgpt.com)  |
| BlockingQueue         | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)          | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)          |
| ArrayBlockingQueue    | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html?utm_source=chatgpt.com)     | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html?utm_source=chatgpt.com)     |
| LinkedBlockingQueue   | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html?utm_source=chatgpt.com)    | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html?utm_source=chatgpt.com)    |
| LongAdder             | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)       | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)       |
| AtomicLong            | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html?utm_source=chatgpt.com)      | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html?utm_source=chatgpt.com)      |
| AtomicReference       | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com) | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com) |
| Collections           | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collections.html?utm_source=chatgpt.com)                       | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html?utm_source=chatgpt.com)                       |
| Semaphore             | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Semaphore.html?utm_source=chatgpt.com)              | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html?utm_source=chatgpt.com)              |
| CompletableFuture     | [Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CompletableFuture.html?utm_source=chatgpt.com)      | [Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html?utm_source=chatgpt.com)      |

## **2. OpenJDK implementation source**

The following links target release-specific source trees rather than the moving main development branch.

| Source                     | Java 17                                                                                                                                                     | Java 21                                                                                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ConcurrentHashMap.java     | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com)     | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com)     |
| ConcurrentSkipListMap.java | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentSkipListMap.java?utm_source=chatgpt.com) | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentSkipListMap.java?utm_source=chatgpt.com) |
| ConcurrentLinkedQueue.java | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentLinkedQueue.java?utm_source=chatgpt.com) | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentLinkedQueue.java?utm_source=chatgpt.com) |
| CopyOnWriteArrayList.java  | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java?utm_source=chatgpt.com)  | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java?utm_source=chatgpt.com)  |
| LongAdder.java             | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/atomic/LongAdder.java?utm_source=chatgpt.com)      | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/atomic/LongAdder.java?utm_source=chatgpt.com)      |
| Striped64.java             | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/atomic/Striped64.java?utm_source=chatgpt.com)      | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/atomic/Striped64.java?utm_source=chatgpt.com)      |
| Collections.java           | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/Collections.java?utm_source=chatgpt.com)                      | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/Collections.java?utm_source=chatgpt.com)                      |
| ArrayBlockingQueue.java    | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java?utm_source=chatgpt.com)    | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java?utm_source=chatgpt.com)    |
| LinkedBlockingQueue.java   | [17 GA](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java?utm_source=chatgpt.com)   | [21 GA](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java?utm_source=chatgpt.com)   |

Historical comparison: [OpenJDK 7 ConcurrentHashMap source](https://github.com/openjdk/jdk7u/blob/master/jdk/src/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com).

## **3. JLS and JEP references**

| Reference                                                                                                          | Technical subject                    |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| [JLS 17 §17.4.5](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5) | Happens-before ordering              |
| [JLS 21 §17.4.5](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5) | Happens-before ordering              |
| [JLS 21 §17.5](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)     | Final-field semantics                |
| [JLS 21 §17.1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)     | Synchronization                      |
| [JLS 21 §14.19](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html?utm_source=chatgpt.com#jls-14.19)   | Synchronized statement               |
| [JEP 193 — Variable Handles](https://openjdk.org/jeps/193?utm_source=chatgpt.com)                                  | Atomic and ordered memory operations |
| [JEP 395 — Records](https://openjdk.org/jeps/395?utm_source=chatgpt.com)                                           | Immutable-style data carriers        |
| [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444?utm_source=chatgpt.com)                                   | Java 21 concurrency scalability      |

Virtual threads can reduce the cost of blocking threads in suitable workloads, but they do not eliminate the need for bounded resources, synchronization, backpressure or application invariants.

## **4. Research papers and engineering references**

| Reference                                                                                                                                                             | Relevance                                        |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| [Michael and Scott — Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms](https://doi.org/10.1145/248052.248106?utm_source=chatgpt.com) | Non-blocking queue algorithms                    |
| [William Pugh — Skip Lists: A Probabilistic Alternative to Balanced Trees](https://doi.org/10.1145/78973.78977?utm_source=chatgpt.com)                                | Skip-list probability and complexity             |
| [Herlihy and Wing — Linearizability](https://doi.org/10.1145/78969.78972?utm_source=chatgpt.com)                                                                      | Concurrent-object correctness                    |
| [Java Concurrency in Practice](https://jcip.net/?utm_source=chatgpt.com)                                                                                              | Publication, confinement and compound operations |
| [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)                                                                                                  | JVM microbenchmarking                            |
| [OpenJDK JCStress](https://github.com/openjdk/jcstress?utm_source=chatgpt.com)                                                                                        | Concurrency correctness stress testing           |
| [Spring Framework Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html?utm_source=chatgpt.com)                      | Transaction boundaries                           |
| [Spring Boot Actuator Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html?utm_source=chatgpt.com)                                             | Application observability                        |
| [Apache Kafka Documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com)                                                                          | Consumer coordination and processing semantics   |
| [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)                                               | Transactional consistency                        |
| [Caffeine](https://github.com/ben-manes/caffeine?utm_source=chatgpt.com)                                                                                              | Bounded local caching                            |
| [AWS — Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/?utm_source=chatgpt.com)            | Distributed idempotency                          |
| [Google SRE — Handling Overload](https://sre.google/sre-book/handling-overload/?utm_source=chatgpt.com)                                                               | Backpressure and overload management             |
| [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html?utm_source=chatgpt.com)                                    | Enterprise architecture trade-offs               |

# **Recommended verification strategy**

## **JMH performance testing matrix**

Performance claims should be validated against representative workloads rather than inferred solely from Big-O complexity.

| Benchmark                                         | Independent variables               | Measurements                     |
| ------------------------------------------------- | ----------------------------------- | -------------------------------- |
| ConcurrentHashMap versus synchronizedMap          | Thread count, key cardinality, skew | Throughput, latency              |
| AtomicLong versus LongAdder                       | Writers, readers, CPU count         | Updates/s, read cost             |
| CopyOnWriteArrayList versus locked ArrayList      | List size, write ratio              | Allocation, throughput, GC       |
| ConcurrentLinkedQueue versus ArrayBlockingQueue   | Producers, consumers, capacity      | Throughput, latency, memory      |
| ConcurrentHashMap versus ConcurrentSkipListMap    | Point/range ratio, cardinality      | Query latency, allocation        |
| Immutable replacement versus mutable locked value | Aggregate size, update rate         | CAS retries, allocation, latency |

### **Illustrative JMH counter benchmark**

This example requires JMH dependencies and annotation processing.

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import
```