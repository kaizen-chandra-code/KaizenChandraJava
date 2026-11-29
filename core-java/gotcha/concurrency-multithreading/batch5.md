# **Java Multithreading & Concurrency — Top 150 Interview Gotcha Questions**

## **Batch 5 of 15 — volatile, Safe Publication and Explicit Locks**

**Question range:** Q041–Q050\
**Target audience:** Senior, Staff and Principal Engineers, Solution Architects\
**Java baseline:** Java 17/21\
**Primary focus:** Volatile semantics, atomicity, safe publication, double-checked locking, class initialization, cooperative cancellation, immutable snapshots and explicit lock management.

**Curriculum progress:** 40/150 completed before this batch — 26.67%.

## **Batch 5 — Master question index**

| ID   | Interview topic                             | Difficulty | Priority  |
| ---- | ------------------------------------------- | ---------- | --------- |
| Q041 | Volatile increment and atomicity            | Advanced   | Critical  |
| Q042 | Volatile references and mutable objects     | Expert     | Critical  |
| Q043 | Double-checked locking                      | Expert     | Critical  |
| Q044 | Initialization-on-demand holder idiom       | Advanced   | Very High |
| Q045 | Volatile arrays and element visibility      | Advanced   | Very High |
| Q046 | Shutdown flags and cooperative cancellation | Expert     | Critical  |
| Q047 | Immutable configuration snapshots           | Expert     | Critical  |
| Q048 | Safe-publication mechanisms                 | Expert     | Critical  |
| Q049 | ReentrantLock and exception safety          | Advanced   | Critical  |
| Q050 | Read-to-write lock upgrading                | Expert     | Critical  |

## **Foundational model — Java volatile semantics**

Before examining individual gotchas, distinguish the three fundamental concurrency properties.

| Property                | Meaning                                                  | Does volatile provide it?                  |
| ----------------------- | -------------------------------------------------------- | ------------------------------------------ |
| Visibility              | Establishes visibility guarantees between threads        | Yes, through its synchronization semantics |
| Ordering                | Constrains observable memory-operation ordering          | Yes                                        |
| Atomic access           | Individual reads and writes are indivisible              | Yes                                        |
| Compound atomicity      | Multiple operations execute as one indivisible operation | No                                         |
| Mutual exclusion        | Only one thread executes a critical section              | No                                         |
| Multi-field consistency | Multiple fields change as one logical state              | Not automatically                          |
| Safe publication        | Previously initialized state becomes safely accessible   | Yes, when used correctly                   |

### **Volatile release/acquire model**

```mermaid
sequenceDiagram
    participant W as Writer Thread
    participant D as Ordinary Shared Data
    participant V as Volatile Variable
    participant R as Reader Thread
    W->>D: Initialize shared data
    W->>V: Volatile write - release
    R->>V: Subsequent volatile read - acquire
    R->>D: Read initialized data
    Note over W,R: Happens-before established through volatile synchronization
```

The Java Memory Model guarantees:

\\[ Write(data) \xrightarrow{po} Write\_{volatile}(flag) \xrightarrow{sw} Read\_{volatile}(flag) \xrightarrow{po} Read(data) \\]

By transitivity:

\\[ Write(data)\xrightarrow{hb}Read(data) \\]

Where:

- \\(po\\): Program order.
- \\(sw\\): Synchronizes-with.
- \\(hb\\): Happens-before.

**Important distinction:** Describing volatile writes as release operations and volatile reads as acquire operations is useful, but Java volatile accesses also participate in the JMM's total synchronization order. They must not be treated as identical to the weaker VarHandle `setRelease()` and `getAcquire()` access modes in every concurrency algorithm.

The JLS specifies observable memory semantics. HotSpot determines how to implement those semantics using compiler barriers, machine instructions and architecture-specific memory-ordering mechanisms.

# **Q041. Why doesn't volatile make increment operations atomic?**

| Attribute          | Details                                       |
| ------------------ | --------------------------------------------- |
| Topic              | Volatile visibility versus compound atomicity |
| Difficulty         | Advanced                                      |
| Interview level    | Senior / Staff                                |
| Question type      | Gotcha / Predict Output / Code Review         |
| Java version       | Java 17/21                                    |
| Interview priority | Critical                                      |

## **1. Interview Answer — 60 Seconds**

Declaring a variable volatile guarantees the required visibility and ordering semantics for individual reads and writes, but it does not make a compound read-modify-write operation atomic.

An increment such as count++ logically consists of reading the current value, calculating the next value and writing the result. Two threads can read the same value before either performs its write, causing one increment to overwrite the other.

The volatile accesses themselves remain atomic, but the complete increment operation is not.

For an independent shared counter, I normally use AtomicInteger or AtomicLong. For high-contention statistical metrics, LongAdder may offer better scalability. When the counter participates in a larger business invariant, I protect the entire state transition with a common lock or an atomic aggregate.

## **2. The Gotcha**

```java
private volatile int count;

public void increment() {
    count++;
}
```

Developers sometimes interpret volatile as:

```
volatile = thread-safe variable
```

The correct interpretation is:

```
volatile = synchronization semantics for individual accesses
```

The increment operation is logically equivalent to:

```java
int current = count;       // Volatile read
int next = current + 1;    // Local computation
count = next;              // Volatile write
```

There is no mutual exclusion between the read and write.

The JVM may generate different machine instructions, but the Java specification does not guarantee atomicity for this compound expression.

## **3. Problematic Java Code**

```java
public final class VolatileCounterProblem {

    private volatile int count;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }

    public static void main(String[] args)
            throws InterruptedException {

        VolatileCounterProblem counter =
                new VolatileCounterProblem();

        Runnable task = () -> {

            for (int i = 0; i < 100_000; i++) {
                counter.increment();
            }
        };

        Thread first = new Thread(task);
        Thread second = new Thread(task);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println("Expected: 200000");

        System.out.println(
                "Actual: " + counter.getCount()
        );
    }
}
```

The join operations ensure both workers have terminated before the final observation.

They do not repair lost updates that occurred during concurrent execution.

## **4. Possible Output or Failure Scenario**

Illustrative output:

```
Expected: 200000
Actual: 163492
```

The exact value is nondeterministic. The expected result is also possible.

### **Representative interleaving**

| Step | Thread A        | Thread B        | Shared count |
| ---- | --------------- | --------------- | ------------ |
| 1    | Read count = 10 | —               | 10           |
| 2    | —               | Read count = 10 | 10           |
| 3    | Calculate 11    | —               | 10           |
| 4    | —               | Calculate 11    | 10           |
| 5    | Write 11        | —               | 11           |
| 6    | —               | Write 11        | 11           |

Expected result: 12.\
Actual result: 11.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant C as Volatile Counter
    participant B as Thread B
    A->>C: Volatile read
    C-->>A: 10
    B->>C: Volatile read
    C-->>B: 10
    Note over A: Calculate 11
    Note over B: Calculate 11
    A->>C: Volatile write 11
    B->>C: Volatile write 11
    Note over A,B: One increment is lost
```

Every volatile access can satisfy the JMM while the overall algorithm remains incorrect.

## **5. Corrected Java Code**

### **Solution A — AtomicLong**

```java
import java.util.concurrent.atomic.AtomicLong;

public final class AtomicCounter {

    private final AtomicLong count =
            new AtomicLong();

    public long increment() {
        return count.incrementAndGet();
    }

    public long getCount() {
        return count.get();
    }

    public static void main(String[] args)
            throws InterruptedException {

        AtomicCounter counter =
                new AtomicCounter();

        Runnable task = () -> {

            for (int i = 0; i < 100_000; i++) {
                counter.increment();
            }
        };

        Thread first = new Thread(task);
        Thread second = new Thread(task);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(counter.getCount());
    }
}
```

Expected output under normal completion:

```
200000
```

### **Solution B — Synchronized compound operation**

```java
public final class SynchronizedCounter {

    private long count;

    public synchronized long increment() {
        return ++count;
    }

    public synchronized long getCount() {
        return count;
    }
}
```

### **Solution C — LongAdder for statistical metrics**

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

LongAdder's `sum()` is not an atomic snapshot with respect to concurrent updates. It should not be used for strict admission-control decisions or sequence generation.

## **6. Why the Solution Works — JMM and Linearizability Proof**

### **Volatile does not eliminate the problematic interleaving**

The following synchronization order is legal:

\\[ R_A(10)\<R_B(10)\<W_A(11)\<W_B(11) \\]

Both threads read the value before either increment becomes visible through its write.

No volatile synchronization rule is violated.

### **AtomicLong provides an atomic read-modify-write operation**

The API guarantees that `incrementAndGet()` atomically increments the value and returns the updated result.

A conceptual CAS implementation is:

```java
long increment() {

    long current;
    long next;

    do {

        current = count.get();
        next = current + 1;

    } while (!count.compareAndSet(current, next));

    return next;
}
```

```mermaid
flowchart TD
    read["Read current value"] --> calculate["Calculate next value"]
    calculate --> cas{"Atomic compare-and-set succeeds?"}
    cas -->|Yes| result["Return updated value"]
    cas -->|No| retry["Concurrent update detected"]
    retry --> read
```

Only one competing CAS operation can successfully replace a particular current value with its next value.

The successful atomic update is the linearization point.

This CAS loop explains one valid implementation strategy. AtomicLong is not required to implement `incrementAndGet()` using that exact loop; HotSpot may use an atomic fetch-and-add intrinsic.

## **7. Production Considerations and Trade-offs**

### **Counter selection matrix**

| Mechanism         | Atomic increment          | Exact individual read            | High-contention suitability       |
| ----------------- | ------------------------- | -------------------------------- | --------------------------------- |
| volatile long     | No                        | Yes                              | Poor for increments               |
| synchronized      | Yes                       | Yes                              | Workload-dependent                |
| AtomicLong        | Yes                       | Yes                              | Good for independent values       |
| LongAdder         | Concurrent-safe additions | Not an atomic aggregate snapshot | Often excellent for metrics       |
| Database sequence | Database-managed          | Database-dependent               | Distributed identifier allocation |

### **Spring Boot metrics example**

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

@Service
public final class OrderMetrics {

    private final Counter acceptedOrders;

    public OrderMetrics(MeterRegistry registry) {

        this.acceptedOrders = Counter.builder(
                        "orders.accepted"
                )
                .description("Accepted order requests")
                .register(registry);
    }

    public void recordAcceptedOrder() {
        acceptedOrders.increment();
    }
}
```

For application telemetry, prefer Micrometer's supported metrics abstractions rather than implementing a custom metrics subsystem.

For durable business counts, such as the number of financially settled transactions, use the authoritative database or ledger. A JVM-local counter cannot provide cross-replica durability or global consistency.

## **8. Follow-up Interview Question**

**Question:** If all reads and writes of an int are atomic, why is count++ still unsafe without synchronization?

**Answer:** Atomic individual accesses do not make the sequence of read, calculation and write atomic. Another thread can modify the value between the read and write, causing a lost update.

## **9. Key Takeaway**

**Volatile makes individual accesses atomic and provides memory synchronization; it does not make compound state transitions atomic.**

## **10. Authoritative References**

- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JLS §17.7 — Non-Atomic Treatment of double and long](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.7)
- [AtomicLong API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html?utm_source=chatgpt.com)
- [LongAdder API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)
- [Micrometer Counters](https://docs.micrometer.io/micrometer/reference/concepts/counters.html?utm_source=chatgpt.com)

# **Q042. Does a volatile object reference make subsequent mutations of that object thread-safe?**

| Attribute          | Details                                                  |
| ------------------ | -------------------------------------------------------- |
| Topic              | Reference visibility versus object-state synchronization |
| Difficulty         | Expert                                                   |
| Interview level    | Staff / Principal                                        |
| Question type      | Gotcha / JMM / Architecture                              |
| Java version       | Java 17/21                                               |
| Interview priority | Critical                                                 |

## **1. Interview Answer — 60 Seconds**

No. Declaring an object reference volatile provides synchronization semantics for accesses to the reference, not automatic synchronization for every field inside the referenced object.

A volatile write can safely publish an object and the initialization writes that precede publication. However, subsequent mutations of ordinary fields are not automatically ordered with readers merely because those readers obtain the object through a volatile reference.

This distinction is especially important for mutable collections, configuration objects and shared Spring singleton state.

I prefer immutable objects published through a volatile reference when the workload is read-heavy. If the object must remain mutable, its internal state requires an explicit synchronization policy, such as a common monitor, atomic fields or a concurrent collection. The synchronization mechanism must protect the actual invariant.

## **2. The Gotcha**

```java
private volatile Configuration config;
```

This declaration does not imply:

```java
class Configuration {

    volatile String endpoint;
    volatile int timeout;
}
```

Nor would making every field volatile necessarily preserve a multi-field invariant.

Volatile reference publication and mutable-object synchronization are separate concerns.

```mermaid
flowchart TD
    reference["Volatile reference"] -->|Reference access synchronization| object["Referenced mutable object"]
    object --> fieldA["Ordinary field A"]
    object --> fieldB["Ordinary field B"]
    object --> collection["Mutable collection"]
    collection --> policy["Requires its own mutation policy"]
```

## **3. Problematic Java Code**

```java
public final class VolatileReferenceProblem {

    private volatile Configuration config =
            new Configuration(
                    "https://service-v1.example",
                    1000
            );

    public void reload() {

        Configuration current = config;

        current.endpoint =
                "https://service-v2.example";

        current.timeoutMillis = 5000;
    }

    public String describe() {

        Configuration current = config;

        return current.endpoint
                + " / "
                + current.timeoutMillis;
    }

    private static final class Configuration {

        private String endpoint;

        private int timeoutMillis;

        private Configuration(
                String endpoint,
                int timeoutMillis) {

            this.endpoint = endpoint;
            this.timeoutMillis = timeoutMillis;
        }
    }
}
```

The initial object can be safely published through the volatile field. The later ordinary field mutations are not protected by that original publication.

## **4. Possible Output or Failure Scenario**

Expected coherent configurations:

```
https://service-v1.example / 1000
https://service-v2.example / 5000
```

Possible inconsistent configurations:

```
https://service-v2.example / 1000
https://service-v1.example / 5000
```

```mermaid
sequenceDiagram
    participant W as Configuration Writer
    participant C as Shared Mutable Configuration
    participant R as Request Thread
    W->>C: Set endpoint to v2
    R->>C: Read endpoint
    C-->>R: v2
    R->>C: Read timeout
    C-->>R: 1000
    W->>C: Set timeout to 5000
    Note over R,C: Mixed configuration version
```

The first mixed outcome is possible even under straightforward sequentially consistent interleaving. The underlying data race also permits additional visibility anomalies under the JMM.

## **5. Corrected Java Code**

### **Solution A — Immutable configuration replacement**

```java
import java.net.URI;
import java.util.Objects;

public final class ConfigurationRegistry {

    public record Configuration(
            URI endpoint,
            int timeoutMillis
    ) {

        public Configuration {

            Objects.requireNonNull(endpoint);

            if (timeoutMillis <= 0) {
                throw new IllegalArgumentException(
                        "Timeout must be positive"
                );
            }
        }
    }

    private volatile Configuration config =
            new Configuration(
                    URI.create(
                            "https://service-v1.example"
                    ),
                    1000
            );

    public void reload(
            URI endpoint,
            int timeoutMillis) {

        Configuration next =
                new Configuration(
                        endpoint,
                        timeoutMillis
                );

        // Publish a complete immutable object.
        config = next;
    }

    public Configuration snapshot() {
        return config;
    }

    public String describe() {

        // Capture exactly one configuration version.
        Configuration current = config;

        return current.endpoint()
                + " / "
                + current.timeoutMillis();
    }
}
```

### **Solution B — Protect mutable state with a common lock**

```java
public final class MutableConfiguration {

    private final Object lock = new Object();

    private String endpoint = "service-v1";

    private int timeoutMillis = 1000;

    public void reload(
            String endpoint,
            int timeoutMillis) {

        if (endpoint == null || timeoutMillis <= 0) {
            throw new IllegalArgumentException();
        }

        synchronized (lock) {

            this.endpoint = endpoint;

            this.timeoutMillis = timeoutMillis;
        }
    }

    public Snapshot snapshot() {

        synchronized (lock) {

            return new Snapshot(
                    endpoint,
                    timeoutMillis
            );
        }
    }

    public record Snapshot(
            String endpoint,
            int timeoutMillis
    ) {}
}
```

## **6. Why the Solution Works — Safe-Publication Proof**

For immutable replacement:

\\[ Initialize(C\_{new}) \xrightarrow{po} Write\_{volatile}(config=C\_{new}) \\]

A subsequent reader obtains the published object:

\\[ Write\_{volatile}(config) \xrightarrow{sw} Read\_{volatile}(config) \\]

Therefore:

\\[ Initialize(C\_{new}) \xrightarrow{hb} ReadFields(C\_{new}) \\]

```mermaid
sequenceDiagram
    participant W as Writer
    participant C as New Immutable Configuration
    participant V as Volatile Reference
    participant R as Reader
    W->>C: Construct complete configuration
    W->>C: Validate all fields
    W->>V: Publish reference
    R->>V: Capture reference
    V-->>R: Configuration version
    R->>C: Read endpoint and timeout
    Note over C,R: Both values belong to one immutable version
```

Because the object is immutable, there are no subsequent unsynchronized field mutations.

### **Why the original implementation fails**

The original publication establishes ordering for writes preceding that publication.

It does not automatically establish:

\\[ LaterMutation \xrightarrow{hb} LaterReader \\]

A later volatile write could publish preceding mutations, but continuing to mutate an already shared object would still require a protocol preventing inconsistent concurrent observations.

## **7. Production Considerations and Trade-offs**

| Design                             | Reader cost      | Multi-field consistency    | Writer considerations       |
| ---------------------------------- | ---------------- | -------------------------- | --------------------------- |
| Volatile mutable reference         | Low              | Not guaranteed             | Unsafe mutations            |
| Individually volatile fields       | Low              | Not guaranteed             | Independent updates only    |
| Volatile immutable snapshot        | Low              | Yes, per captured snapshot | Allocation and replacement  |
| Synchronized mutable object        | Lock acquisition | Yes                        | Serialized access           |
| AtomicReference of immutable state | Low              | Yes                        | CAS for conditional updates |

### **Spring Boot singleton gotcha**

```java
@Service
public class RoutingService {

    private volatile Map<String, String> routes =
            new HashMap<>();
}
```

This is not a thread-safe mutable routing table.

Calling:

```java
routes.put("orders", "service-v2");
```

does not become safe because the reference is volatile.

A better read-heavy design is:

```java
private volatile Map<String, String> routes =
        Map.of();

public void reload(Map<String, String> updated) {
    routes = Map.copyOf(updated);
}
```

The input map must be stable while being copied. `Map.copyOf()` also provides shallow rather than deep immutability; the String keys and values in this example are immutable.

## **8. Follow-up Interview Question**

**Question:** If an object has ten mutable fields and its reference is volatile, can another thread safely read those fields after publication?

**Answer:** It can safely observe initialization writes preceding the relevant publication. It cannot assume later unsynchronized mutations are safe. Subsequent updates require their own happens-before relationships and consistency protocol.

## **9. Key Takeaway**

**Volatile protects publication and access to a reference; it does not recursively make the referenced object thread-safe.**

## **10. Authoritative References**

- [JLS §8.3.1.4 — volatile Fields](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.3.1.4)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JLS §17.5 — final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [Map API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 3 — Sharing Objects.

# **Q043. Why is double-checked locking broken without volatile?**

| Attribute          | Details                                  |
| ------------------ | ---------------------------------------- |
| Topic              | Lazy initialization and safe publication |
| Difficulty         | Expert                                   |
| Interview level    | Staff / Principal                        |
| Question type      | JMM / Gotcha / Design Pattern            |
| Java version       | Java 17/21                               |
| Interview priority | Critical                                 |

## **1. Interview Answer — 60 Seconds**

Double-checked locking attempts to avoid synchronization after a singleton has been initialized by checking its reference before acquiring a lock and checking it again inside the critical section.

Without volatile, the outer reference read races with the initializing thread's reference write. Although synchronization prevents multiple initializations inside the critical section, it does not safely publish the object to readers that bypass the lock.

Those readers may observe a non-null reference without the required visibility of ordinary constructor-initialized fields.

Since Java 5, declaring the singleton reference volatile makes the standard double-checked locking pattern valid under the revised Java Memory Model. Nevertheless, I prefer eager initialization, the initialization-on-demand holder idiom or dependency injection unless explicit lazy initialization provides a meaningful benefit.

## **2. The Gotcha**

The incorrect assumption is:

> If the object is constructed inside a synchronized block, every thread reading its reference must observe a completely initialized object.

This is false because the fast-path reader does not acquire the monitor.

Conceptually, object creation involves:

1. Allocating storage with default field values.
2. Executing initialization and constructor logic.
3. Publishing the reference.

Without a suitable happens-before relationship, another thread is not guaranteed to observe the ordinary initialization writes when it observes the published reference.

The frequently used explanation that allocation, initialization and reference publication are physically reordered is a simplified illustration. The fundamental defect is **unsafe publication**, regardless of whether a particular JVM literally performs those operations in that order.

## **3. Problematic Java Code**

```java
public final class BrokenSingleton {

    // Incorrect: ordinary shared reference.
    private static BrokenSingleton instance;

    private int timeoutMillis;

    private String endpoint;

    private BrokenSingleton() {

        timeoutMillis = 5000;

        endpoint = "https://service.example";
    }

    public static BrokenSingleton getInstance() {

        if (instance == null) {

            synchronized (BrokenSingleton.class) {

                if (instance == null) {

                    instance = new BrokenSingleton();
                }
            }
        }

        return instance;
    }

    public int timeoutMillis() {
        return timeoutMillis;
    }

    public String endpoint() {
        return endpoint;
    }
}
```

The second null check prevents competing initializing threads from constructing multiple successfully published instances through this path.

However, the first null check and final reference read are not synchronized.

## **4. Possible Output or Failure Scenario**

An initializing thread expects:

```
timeoutMillis = 5000
endpoint = https://service.example
```

A fast-path reader is not guaranteed to observe those ordinary initialization writes.

A permitted unsafe-publication outcome is:

```
timeoutMillis = 0
endpoint = null
```

This is a specification-level possibility, not a claim that it will reliably reproduce on a particular Java 17 or Java 21 HotSpot build.

```mermaid
sequenceDiagram
    participant W as Initializing Thread
    participant M as Class Monitor
    participant S as Singleton Reference
    participant R as Fast-Path Reader
    W->>M: Acquire monitor
    Note over W: Construct singleton
    W->>S: Ordinary reference write
    W->>M: Release monitor
    R->>S: Ordinary reference read
    S-->>R: Non-null reference
    R->>S: Read ordinary object fields
    Note over M,R: No matching monitor acquisition
    Note over W,R: No required publication happens-before edge
```

Even if the constructor physically completed before the reader accessed the object, wall-clock ordering alone is not a JMM synchronization guarantee.

## **5. Corrected Java Code**

### **Solution A — Correct double-checked locking**

```java
public final class SafeSingleton {

    private static volatile SafeSingleton instance;

    private final int timeoutMillis;

    private final String endpoint;

    private SafeSingleton() {

        timeoutMillis = 5000;

        endpoint = "https://service.example";
    }

    public static SafeSingleton getInstance() {

        SafeSingleton local = instance;

        if (local == null) {

            synchronized (SafeSingleton.class) {

                local = instance;

                if (local == null) {

                    local = new SafeSingleton();

                    instance = local;
                }
            }
        }

        return local;
    }

    public int timeoutMillis() {
        return timeoutMillis;
    }

    public String endpoint() {
        return endpoint;
    }
}
```

The local variable avoids repeatedly reading the volatile field on the initialized fast path.

### **Solution B — Eager initialization**

```java
public final class EagerSingleton {

    private static final EagerSingleton INSTANCE =
            new EagerSingleton();

    private EagerSingleton() {}

    public static EagerSingleton getInstance() {
        return INSTANCE;
    }
}
```

This is simpler when initialization cost is acceptable and initialization does not require runtime parameters.

## **6. Why the Solution Works — Formal JMM Proof**

Define:

- \\(C\\): Constructor initialization writes.
- \\(V_W\\): Volatile singleton reference write.
- \\(V_R\\): Subsequent volatile singleton reference read.
- \\(F_R\\): Reader accesses initialized fields.

Then:

\\[ C\xrightarrow{po}V_W \\]

\\[ V_W\xrightarrow{sw}V_R \\]

\\[ V_R\xrightarrow{po}F_R \\]

By transitivity:

\\[ C\xrightarrow{hb}F_R \\]

```mermaid
flowchart LR
    constructorWrites["Constructor writes"] -->|Program order| publish["Volatile reference write"]
    publish -->|Synchronizes-with| read["Subsequent volatile reference read"]
    read -->|Program order| fields["Read initialized fields"]
```

The monitor and volatile reference serve different purposes.

| Mechanism                | Responsibility                                                |
| ------------------------ | ------------------------------------------------------------- |
| Inner synchronized block | Serialize competing initializers                              |
| Second null check        | Avoid duplicate initialization after acquiring the monitor    |
| Volatile reference       | Safely publish to fast-path readers                           |
| Local reference          | Avoid unnecessary repeated volatile reads                     |
| final fields             | Strengthen immutable object design and final-field guarantees |

The final fields are beneficial but are not a substitute for the complete publication protocol when arbitrary ordinary mutable state must be safely published.

## **7. Production Considerations and Trade-offs**

### **Singleton initialization alternatives**

| Approach                             | Lazy                    | Thread-safe initialization    | Complexity                 |
| ------------------------------------ | ----------------------- | ----------------------------- | -------------------------- |
| Unsynchronized null check            | Yes                     | No                            | Low                        |
| Synchronized accessor                | Yes                     | Yes                           | Low                        |
| Double-checked locking with volatile | Yes                     | Yes                           | Medium                     |
| Initialization-on-demand holder      | Yes                     | Yes                           | Low                        |
| Static final eager initialization    | At class initialization | Yes                           | Low                        |
| Enum singleton                       | At enum initialization  | Yes                           | Low                        |
| Spring singleton bean                | Container-managed       | Container-managed publication | Low application complexity |

### **Spring Boot recommendation**

Avoid implementing a manual static singleton for an ordinary managed service.

```java
import org.springframework.stereotype.Service;

@Service
public final class PricingService {

    private final PricingRepository repository;

    public PricingService(
            PricingRepository repository) {

        this.repository = repository;
    }

    public long findPrice(String productId) {

        return repository.findPrice(productId);
    }
}
```

Here, `PricingRepository` represents an application-defined dependency.

Spring manages bean creation and publication. The service still needs to be thread-safe when accessed concurrently, and its dependencies must support their intended concurrency model.

A Spring singleton is normally scoped to its bean definition and container, not globally across JVMs.

### **Specification versus JVM implementation**

The correctness of double-checked locking with volatile comes from the JMM, not from:

- x86 cache-coherence behavior.
- ARM memory-ordering behavior.
- A particular HotSpot compiler.
- The presence or absence of a specific CPU fence instruction.
- Successful repeated testing on one machine.

## **8. Follow-up Interview Question**

**Question:** Why are two null checks required in double-checked locking?

**Answer:** The first check avoids synchronization after initialization. The second check is necessary because another thread may initialize the singleton while the current thread is waiting to acquire the monitor.

## **9. Key Takeaway**

**Double-checked locking needs both mutual exclusion for initialization and volatile publication for readers that bypass the lock.**

## **10. Authoritative References**

- [JLS §17.4 — Memory Model](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JLS §17.5 — final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [Spring Framework — Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html?utm_source=chatgpt.com)
- *Effective Java*, Third Edition, Item 83 — Use lazy initialization judiciously.

# **Q044. Why is the initialization-on-demand holder idiom thread-safe without explicit locking?**

| Attribute          | Details                                      |
| ------------------ | -------------------------------------------- |
| Topic              | JVM class initialization and lazy singletons |
| Difficulty         | Advanced                                     |
| Interview level    | Senior / Staff                               |
| Question type      | JVM Internals / Design Pattern               |
| Java version       | Java 17/21                                   |
| Interview priority | Very High                                    |

## **1. Interview Answer — 60 Seconds**

The initialization-on-demand holder idiom relies on Java's class initialization guarantees rather than application-managed synchronization.

A private nested static class contains the singleton instance in a static final field. The nested class is initialized when its instance field is first actively used. Java coordinates class initialization so competing threads cannot independently execute the same class initialization procedure.

Successful initialization also establishes the required visibility guarantees for subsequent users of the initialized class.

This provides lazy, thread-safe initialization without a volatile field or explicit synchronized accessor. I prefer the holder idiom for parameterless, class-scoped lazy initialization. Its main limitations are class-loader scope, inflexible initialization parameters and failure semantics: a failed class initializer can leave the class erroneous for the remainder of that class's lifetime.

## **2. The Gotcha**

Developers sometimes confuse:

```
Class loading = Class initialization
```

These are distinct JVM lifecycle activities.

```mermaid
flowchart TD
    loading["Class loading"] --> linking["Linking"]
    linking --> verification["Verification"]
    linking --> preparation["Preparation"]
    linking --> resolution["Resolution - may be deferred"]
    linking --> initialization["Class initialization"]
    initialization --> initialized["Initialized static state"]
```

Loading or referencing an enclosing class does not automatically require initialization of every nested class.

The holder idiom exploits this separation.

## **3. Problematic Java Code**

```java
public final class UnsafeLazyService {

    private static UnsafeLazyService instance;

    private final int timeoutMillis;

    private UnsafeLazyService() {
        timeoutMillis = 5000;
    }

    public static UnsafeLazyService getInstance() {

        if (instance == null) {

            instance = new UnsafeLazyService();
        }

        return instance;
    }

    public int timeoutMillis() {
        return timeoutMillis;
    }
}
```

Two threads can concurrently observe a null reference and construct different instances.

The final field receives the applicable final-field guarantees for a properly constructed object, but those guarantees do not prevent duplicate initialization.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant A as Thread A
    participant I as Static Instance Field
    participant B as Thread B
    A->>I: Read instance
    I-->>A: null
    B->>I: Read instance
    I-->>B: null
    Note over A: Construct instance A
    A->>I: Publish instance A
    Note over A: Return instance A
    Note over B: Construct instance B
    B->>I: Publish instance B
    Note over B: Return instance B
    Note over A,B: Two different instances returned
```

Possible consequences:

- Duplicate connection pools.
- Duplicate resource initialization.
- Multiple scheduler registrations.
- Repeated initialization side effects.
- Violation of singleton identity assumptions.

## **5. Corrected Java Code**

```java
public final class HolderSingleton {

    private final int timeoutMillis;

    private HolderSingleton() {

        timeoutMillis = 5000;

        System.out.println("Singleton initialized");
    }

    private static final class Holder {

        private static final HolderSingleton INSTANCE =
                new HolderSingleton();
    }

    public static HolderSingleton getInstance() {

        return Holder.INSTANCE;
    }

    public int timeoutMillis() {
        return timeoutMillis;
    }

    public static void main(String[] args) {

        System.out.println("Before first access");

        HolderSingleton first = getInstance();

        HolderSingleton second = getInstance();

        System.out.println(first == second);
    }
}
```

Expected output:

```
Before first access
Singleton initialized
true
```

### **Enum alternative**

```java
public enum ServiceRegistry {

    INSTANCE;

    public String serviceName() {
        return "order-service";
    }
}
```

An enum is another straightforward choice for a class-scoped singleton, particularly when its serialization and identity semantics are desirable.

## **6. Why the Solution Works — Class Initialization Proof**

JLS §12.4.2 defines a detailed initialization procedure associated with each class or interface.

Conceptually:

```mermaid
sequenceDiagram
    participant A as Thread A
    participant H as Holder Class Initialization
    participant B as Thread B
    A->>H: First active use
    Note over H: Mark initialization in progress
    Note over H: Construct singleton
    B->>H: Concurrent active use
    Note over B: Wait for initialization completion
    Note over H: Publish static final instance
    Note over H: Mark initialization successful
    H-->>A: Return initialized instance
    H-->>B: Return same initialized instance
```

The initialization protocol ensures that competing threads observe the successful initialization before proceeding with ordinary active use.

The specification permits JVM implementations to optimize away initialization-lock acquisition after initialization, provided the required happens-before relationships are preserved.

### **Important nuance**

The initialization lock described by the JLS is not required to be the same monitor acquired by:

```java
synchronized (Holder.class) {
    // Application synchronization
}
```

The mapping of initialization locks is implementation-defined.

Recursive initialization by the initializing thread is also handled specially. Cyclic initialization dependencies can expose default values or cause initialization-related deadlocks, so the holder initializer should remain straightforward.

## **7. Production Considerations and Trade-offs**

### **Class initialization failure**

```java
public final class FailingHolder {

    private static final class Holder {

        private static final String VALUE =
                initialize();

        private static String initialize() {

            throw new IllegalStateException(
                    "Initialization failed"
            );
        }
    }

    public static String get() {
        return Holder.VALUE;
    }
}
```

For this example:

| Invocation            | Expected failure            |
| --------------------- | --------------------------- |
| First active use      | ExceptionInInitializerError |
| Subsequent active use | NoClassDefFoundError        |

A class initializer that fails does not normally become a retryable initialization operation.

If initialization throws an Error, the initial exception handling differs from the wrapping of ordinary exceptions.

### **Appropriate use cases**

| Requirement                     | Holder idiom suitability   |
| ------------------------------- | -------------------------- |
| Immutable utility registry      | Excellent                  |
| Parameterless lazy singleton    | Excellent                  |
| Runtime configuration reload    | Poor                       |
| Retryable remote initialization | Poor                       |
| Managed connection pool         | Prefer container lifecycle |
| Tenant-specific resources       | Prefer scoped registry     |
| Distributed singleton           | Not sufficient             |

Avoid performing unpredictable remote calls inside static initializers. Class initialization can block every thread attempting to use that class.

In Spring Boot, use dependency injection and managed lifecycle mechanisms for components requiring configuration, shutdown, retries or observability.

## **8. Follow-up Interview Question**

**Question:** Does the holder idiom guarantee exactly one singleton across an entire JVM?

**Answer:** Not necessarily. Class identity includes the defining class loader. Distinct class loaders can define separate copies of the holder and singleton classes, resulting in independent singleton instances.

## **9. Key Takeaway**

**The holder idiom delegates lazy initialization and safe publication to Java's class initialization protocol.**

## **10. Authoritative References**

- [JLS §12.2 — Loading of Classes and Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html?utm_source=chatgpt.com#jls-12.2)
- [JLS §12.4.1 — When Initialization Occurs](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html?utm_source=chatgpt.com#jls-12.4.1)
- [JLS §12.4.2 — Detailed Initialization Procedure](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html?utm_source=chatgpt.com#jls-12.4.2)
- [JVMS §5.5 — Initialization](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html?utm_source=chatgpt.com#jvms-5.5)
- *Effective Java*, Third Edition, Item 83.

# **Q045. Does declaring an array reference volatile make every array element volatile?**

| Attribute          | Details                                            |
| ------------------ | -------------------------------------------------- |
| Topic              | Array references, element visibility and VarHandle |
| Difficulty         | Advanced                                           |
| Interview level    | Senior / Staff                                     |
| Question type      | Gotcha / JMM / Code Review                         |
| Java version       | Java 17/21                                         |
| Interview priority | Very High                                          |

## **1. Interview Answer — 60 Seconds**

No. Declaring an array reference volatile makes accesses to that reference volatile. The individual array elements remain ordinary variables unless they are accessed through a mechanism that provides stronger memory semantics.

A volatile array reference can safely publish a fully initialized array, but later element mutations are not automatically synchronized. This can produce stale observations, lost updates and inconsistent multi-element snapshots.

For independently mutable integer elements, I use AtomicIntegerArray or a suitable VarHandle. For read-heavy configuration arrays, I prefer immutable copy-on-write replacement through a volatile reference. If several elements participate in one invariant, I protect the entire update with a lock or publish a complete immutable snapshot rather than relying on independent element-level atomicity.

## **2. The Gotcha**

```java
private volatile int[] values = new int[10];
```

The volatile variable is `values`, not `values[0]`, `values[1]` or the remaining elements.

```mermaid
flowchart TD
    reference["Volatile array reference"] --> array["Array object"]
    array --> first["Element 0 - ordinary variable"]
    array --> second["Element 1 - ordinary variable"]
    array --> last["Element N - ordinary variable"]
```

Java does not provide a declaration syntax that makes every primitive array element volatile.

## **3. Problematic Java Code**

```java
public final class VolatileArrayProblem {

    private volatile int[] counters =
            new int[4];

    public void increment(int index) {

        // Ordinary array element read-modify-write.
        counters[index]++;
    }

    public int get(int index) {

        // Volatile reference read, ordinary element read.
        return counters[index];
    }

    public void set(int index, int value) {

        // Ordinary array element write.
        counters[index] = value;
    }

    public static void main(String[] args)
            throws InterruptedException {

        VolatileArrayProblem state =
                new VolatileArrayProblem();

        Runnable task = () -> {

            for (int i = 0; i < 100_000; i++) {

                state.increment(0);
            }
        };

        Thread first = new Thread(task);
        Thread second = new Thread(task);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(state.get(0));
    }
}
```

## **4. Possible Output or Failure Scenario**

Expected:

```
200000
```

Illustrative possible result:

```
148721
```

The element increment remains a non-atomic read-modify-write operation.

### **Element visibility failure**

Consider:

```java
// Writer
values[0] = 42;

// Reader
int result = values[0];
```

Both threads may perform volatile reads of the same array reference.

However, volatile read-to-read operations do not establish the required synchronizes-with edge for the intervening ordinary element mutation.

```mermaid
sequenceDiagram
    participant W as Writer
    participant V as Volatile Array Reference
    participant E as Array Element
    participant R as Reader
    W->>V: Read reference
    W->>E: Ordinary write 42
    R->>V: Read reference
    R->>E: Ordinary read
    Note over W,R: No volatile publication of the later element write
```

## **5. Corrected Java Code**

### **Solution A — AtomicIntegerArray**

```java
import java.util.concurrent.atomic.AtomicIntegerArray;

public final class AtomicArrayCounters {

    private final AtomicIntegerArray counters =
            new AtomicIntegerArray(4);

    public int increment(int index) {

        return counters.incrementAndGet(index);
    }

    public int get(int index) {

        return counters.get(index);
    }

    public void set(int index, int value) {

        counters.set(index, value);
    }
}
```

### **Solution B — VarHandle array element access**

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public final class VarHandleCounters {

    private static final VarHandle ELEMENT =
            MethodHandles.arrayElementVarHandle(
                    int[].class
            );

    private final int[] counters =
            new int[4];

    public int increment(int index) {

        int previous = (int) ELEMENT.getAndAdd(
                counters,
                index,
                1
        );

        return previous + 1;
    }

    public int get(int index) {

        return (int) ELEMENT.getVolatile(
                counters,
                index
        );
    }

    public void set(int index, int value) {

        ELEMENT.setVolatile(
                counters,
                index,
                value
        );
    }
}
```

VarHandle has been available since Java 9 and is supported by Java 17 and Java 21.

### **Solution C — Copy-on-write immutable snapshots**

```java
import java.util.Objects;

public final class ThresholdRegistry {

    private volatile int[] thresholds =
            {100, 200, 300};

    public void replace(int[] updated) {

        Objects.requireNonNull(updated);

        // Caller must not mutate updated during copying.
        int[] next = updated.clone();

        thresholds = next;
    }

    public int get(int index) {

        return thresholds[index];
    }

    public int[] snapshot() {

        int[] current = thresholds;

        // Prevent callers from mutating internal state.
        return current.clone();
    }
}
```

The published array is treated as immutable by convention and encapsulation. It is never modified after publication or directly exposed.

## **6. Why the Solution Works — Element-Level Memory Semantics**

AtomicIntegerArray provides documented atomic operations and memory effects for individual elements.

For a particular element \\(A_i\\):

\\[ Write\_{volatile}(A_i) \xrightarrow{sw} Read\_{volatile}(A_i) \\]

The atomic increment additionally provides indivisible read-modify-write semantics.

### **VarHandle access modes**

| Access mode                 | Main semantics                                           |
| --------------------------- | -------------------------------------------------------- |
| get()/set()                 | Plain access                                             |
| getOpaque()/setOpaque()     | Coherent access with limited ordering                    |
| getAcquire()                | Acquire ordering                                         |
| setRelease()                | Release ordering                                         |
| getVolatile()/setVolatile() | Volatile access semantics                                |
| compareAndSet()             | Atomic conditional update with documented memory effects |
| getAndAdd()                 | Atomic numeric read-modify-write                         |

These modes are not interchangeable.

### **Release/acquire array publication example**

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public final class ArrayPublication {

    private static final VarHandle ELEMENT =
            MethodHandles.arrayElementVarHandle(
                    int[].class
            );

    private final int[] ready = new int[1];

    private int payload;

    public void publish() {

        payload = 42;

        ELEMENT.setRelease(ready, 0, 1);
    }

    public int readIfReady() {

        int flag = (int) ELEMENT.getAcquire(
                ready,
                0
        );

        if (flag == 1) {
            return payload;
        }

        return -1;
    }
}
```

For this one-shot publication protocol, when the acquire read observes the release-written flag, the preceding payload initialization is ordered before the subsequent payload read.

This example assumes one publication and no later unsynchronized mutation of `payload`.

## **7. Production Considerations and Trade-offs**

| Requirement                               | Recommended mechanism              |
| ----------------------------------------- | ---------------------------------- |
| Independent integer counters              | AtomicIntegerArray                 |
| Independent long counters                 | AtomicLongArray                    |
| Independently replaceable object elements | AtomicReferenceArray               |
| Custom memory-ordering algorithm          | VarHandle                          |
| Read-heavy array configuration            | Volatile snapshot replacement      |
| Multi-element invariant                   | Common lock or immutable aggregate |
| High-contention statistical counters      | Consider partitioned adders        |

### **Multi-element atomicity gotcha**

```java
AtomicIntegerArray balances =
        new AtomicIntegerArray(
                new int[]{100, 100}
        );

balances.addAndGet(0, -50);
balances.addAndGet(1, 50);
```

Each update is atomic, but a concurrent reader may observe:

```
Balance A: 50
Balance B: 100
Total: 150
```

The intended total of 200 is temporarily violated from the reader's perspective.

Element-level atomicity does not provide aggregate-level consistency.

### **False sharing**

Independent atomic array elements may occupy the same hardware cache line.

Frequent writes to adjacent elements can therefore create cache-coherence contention even when no logical data race exists.

This is a performance consideration dependent on JVM layout, hardware and workload. It is not a Java language guarantee.

## **8. Follow-up Interview Question**

**Question:** If an AtomicIntegerArray contains ten elements, does iterating over those elements produce an atomic snapshot?

**Answer:** No. Each element read has its documented atomicity and memory semantics, but the entire iteration is not one atomic operation. Concurrent writers can cause the result to combine values from different logical versions.

## **9. Key Takeaway**

**A volatile array reference does not confer volatile or atomic semantics on its individual elements.**

## **10. Authoritative References**

- [JLS §17.4.1 — Shared Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.1)
- [AtomicIntegerArray API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicIntegerArray.html?utm_source=chatgpt.com)
- [VarHandle API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/VarHandle.html?utm_source=chatgpt.com)
- [MethodHandles API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/MethodHandles.html?utm_source=chatgpt.com)
- [JEP 193 — Variable Handles](https://openjdk.org/jeps/193?utm_source=chatgpt.com)

# **Q046. When is a volatile shutdown flag insufficient for stopping a worker thread?**

| Attribute          | Details                                       |
| ------------------ | --------------------------------------------- |
| Topic              | Cooperative cancellation and worker lifecycle |
| Difficulty         | Expert                                        |
| Interview level    | Staff / Principal                             |
| Question type      | Debugging / Production Architecture           |
| Java version       | Java 17/21                                    |
| Interview priority | Critical                                      |

## **1. Interview Answer — 60 Seconds**

A volatile shutdown flag is sufficient only when a worker periodically checks the flag and can return from its current operation within an acceptable time.

If the worker is blocked in BlockingQueue.take(), a socket operation, a database call or contended monitor acquisition, changing the flag does not automatically wake or interrupt it.

Volatile solves visibility, not cancellation responsiveness.

For interruptible blocking operations, I use thread interruption or executor cancellation, preserving interrupt status where appropriate. For external I/O, I additionally configure operation-specific deadlines and resource cancellation mechanisms. Production shutdown must distinguish immediate cancellation from graceful draining, stop accepting new work, bound termination time and account for unfinished tasks. No Java cancellation mechanism can universally force arbitrary uncooperative code to terminate safely.

## **2. The Gotcha**

```java
private volatile boolean running = true;

public void stop() {
    running = false;
}
```

The worker must actually execute another read of `running`.

If it remains blocked indefinitely, the flag change has no effect on its immediate execution.

| Worker operation                         | Is changing a volatile flag sufficient? |
| ---------------------------------------- | --------------------------------------- |
| CPU loop checking the flag               | Usually                                 |
| BlockingQueue.take()                     | No                                      |
| Thread.sleep()                           | No, not until sleep returns             |
| Object.wait()                            | No                                      |
| Future.get()                             | No                                      |
| Contended synchronized entry             | No                                      |
| Blocking network I/O                     | Depends on operation returning          |
| Long-running computation without polling | No                                      |

## **3. Problematic Java Code**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public final class FlagOnlyWorker implements Runnable {

    private final BlockingQueue<String> queue =
            new ArrayBlockingQueue<>(100);

    private volatile boolean running = true;

    @Override
    public void run() {

        try {

            while (running) {

                // Can block indefinitely.
                String task = queue.take();

                process(task);
            }

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();
        }
    }

    public void stop() {

        running = false;
    }

    private void process(String task) {

        System.out.println(task);
    }
}
```

When the queue is empty, the worker waits inside `take()`.

The stop method does not interrupt the worker or change the queue condition.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant W as Worker Thread
    participant Q as BlockingQueue
    participant S as Shutdown Thread
    participant F as Volatile Running Flag
    W->>F: Read true
    W->>Q: take()
    Note over W,Q: Queue empty, worker waits
    S->>F: Write false
    Note over W,Q: Worker remains blocked
    Note over W,S: Shutdown requested but not completed
```

Representative thread dump:

```
"worker-1"
   java.lang.Thread.State: WAITING
   at jdk.internal.misc.Unsafe.park(...)
   at java.util.concurrent.locks.LockSupport.park(...)
   at java.util.concurrent.ArrayBlockingQueue.take(...)
```

Possible production consequences:

- Executor termination timeout.
- Spring application shutdown delay.
- Kubernetes pod termination deadline exceeded.
- Abrupt process termination.
- Unprocessed or partially processed work.

## **5. Corrected Java Code**

### **Solution A — Interruptible worker cancellation**

```java
import java.util.Objects;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;

public final class InterruptibleWorker {

    private final BlockingQueue<String> queue;

    private final Thread worker;

    public InterruptibleWorker(
            BlockingQueue<String> queue) {

        this.queue = Objects.requireNonNull(queue);

        this.worker = new Thread(
                this::run,
                "interruptible-worker"
        );
    }

    public void start() {

        worker.start();
    }

    private void run() {

        try {

            while (!Thread.currentThread()
                    .isInterrupted()) {

                String task = queue.take();

                process(task);
            }

        } catch (InterruptedException e) {

            // Restore cancellation status at the boundary.
            Thread.currentThread().interrupt();

        } finally {

            releaseResources();
        }
    }

    public boolean stop(
            long timeout,
            TimeUnit unit)
            throws InterruptedException {

        Objects.requireNonNull(unit);

        if (timeout <= 0) {
            throw new IllegalArgumentException();
        }

        worker.interrupt();

        unit.timedJoin(worker, timeout);

        return !worker.isAlive();
    }

    private void process(String task)
            throws InterruptedException {

        if (Thread.currentThread().isInterrupted()) {

            throw new InterruptedException();
        }

        System.out.println(task);
    }

    private void releaseResources() {

        // Close worker-owned resources.
    }
}
```

This is a single-start worker. Its lifecycle owner must coordinate `start()` and `stop()` and must not call `stop()` from the worker itself.

It provides cooperative cancellation, not guaranteed completion of accepted work.

### **Solution B — Bounded executor shutdown**

```java
import java.util.List;
import java.util.concurrent.*;

public final class ManagedExecutor {

    private final ThreadPoolExecutor executor =
            new ThreadPoolExecutor(
                    4,
                    4,
                    0L,
                    TimeUnit.MILLISECONDS,
                    new ArrayBlockingQueue<>(256),
                    new ThreadPoolExecutor.AbortPolicy()
            );

    public Future<?> submit(Runnable task) {

        return executor.submit(task);
    }

    public ShutdownResult shutdown()
            throws InterruptedException {

        // Stop accepting new tasks.
        executor.shutdown();

        try {

            if (executor.awaitTermination(
                    10, TimeUnit.SECONDS)) {

                return new ShutdownResult(
                        true,
                        List.of()
                );
            }

            // Request cancellation of active tasks.
            List<Runnable> neverStarted =
                    executor.shutdownNow();

            // Cancel queued FutureTask wrappers so
            // waiting callers are not stranded.
            for (Runnable task : neverStarted) {

                if (task instanceof Future<?> future) {

                    future.cancel(false);
                }
            }

            boolean terminated =
                    executor.awaitTermination(
                            5,
                            TimeUnit.SECONDS
                    );

            return new ShutdownResult(
                    terminated,
                    List.copyOf(neverStarted)
            );

        } catch (InterruptedException e) {

            List<Runnable> neverStarted =
                    executor.shutdownNow();

            for (Runnable task : neverStarted) {

                if (task instanceof Future<?> future) {

                    future.cancel(false);
                }
            }

            throw e;
        }
    }

    public record ShutdownResult(
            boolean terminated,
            List<Runnable> neverStarted
    ) {}
}
```

The lifecycle owner must handle rejected submissions, unfinished active tasks and tasks returned by `shutdownNow()`.

For business-critical tasks, the durable source of truth should retain recoverable work identifiers rather than relying on an in-memory Runnable list.

## **6. Why the Solution Works — Interruption and JMM Proof**

Java interruption has its own synchronization guarantee.

An invocation of `Thread.interrupt()` synchronizes-with a point where another thread determines that the target thread has been interrupted.

Conceptually:

\\[ ShutdownStateWrites \xrightarrow{po} Interrupt(T) \xrightarrow{sw} InterruptDetection(T) \\]

For interruptible blocking APIs:

```mermaid
sequenceDiagram
    participant S as Shutdown Coordinator
    participant W as Worker
    participant Q as BlockingQueue
    W->>Q: take()
    Note over W,Q: Worker waiting
    S->>W: interrupt()
    Q-->>W: InterruptedException
    Note over W: Restore interrupt status
    Note over W: Release owned resources
    S->>W: Bounded join
    Note over W: Terminate
    W-->>S: Termination observed
```

### **Interrupt status distinction**

```java
Thread.currentThread().isInterrupted();
```

Checks status without clearing it.

```java
Thread.interrupted();
```

Checks and clears the current thread's interrupt status.

Many interruptible blocking APIs clear the status when throwing InterruptedException.

Correct handling depends on the method's contract:

```java
catch (InterruptedException e) {

    Thread.currentThread().interrupt();

    return;
}
```

Or propagate the checked exception directly:

```java
public void execute()
        throws InterruptedException {

    queue.take();
}
```

Do not silently swallow interruption and resume normal work.

## **7. Production Considerations and Trade-offs**

### **Cancellation mechanism matrix**

| Operation                 | Preferred cancellation                          |
| ------------------------- | ----------------------------------------------- |
| BlockingQueue.take()      | Interrupt                                       |
| Thread.sleep()            | Interrupt                                       |
| Object.wait()             | Interrupt or condition notification             |
| Future.get()              | Interrupt or timed get                          |
| ReentrantLock acquisition | lockInterruptibly() or timed tryLock()          |
| synchronized acquisition  | Refactor if cancellable acquisition is required |
| JDBC query                | Driver-supported cancellation and query timeout |
| HTTP request              | Client-specific cancellation and deadline       |
| KafkaConsumer.poll()      | KafkaConsumer.wakeup() and owner-thread cleanup |
| CPU-intensive algorithm   | Periodic interruption or cancellation checks    |

### **Spring Boot graceful shutdown architecture**

```mermaid
flowchart TD
    start["Application shutdown initiated"] --> readiness["Mark application not ready"]
    readiness --> stop["Stop accepting new work"]
    stop --> pause["Pause or stop message intake"]
    pause --> drain["Drain accepted work within deadline"]
    drain --> completed{"All work completed?"}
    completed -->|Yes| commit["Commit completed work and close resources"]
    completed -->|No| cancel["Request cancellation"]
    cancel --> recover["Record or recover unfinished work"]
    commit --> terminate["Terminate managed executors"]
    recover --> terminate
    terminate --> stopped["Application stops"]
```

### **Spring-managed executor example**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.ThreadPoolExecutor;

@Configuration
public class WorkerConfiguration {

    @Bean("orderExecutor")
    public ThreadPoolTaskExecutor orderExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(8);

        executor.setMaxPoolSize(16);

        executor.setQueueCapacity(256);

        executor.setThreadNamePrefix("order-worker-");

        executor.setRejectedExecutionHandler(
                new ThreadPoolExecutor.AbortPolicy()
        );

        executor.setWaitForTasksToCompleteOnShutdown(
                true
        );

        executor.setAwaitTerminationSeconds(20);

        return executor;
    }
}
```

The pool sizes and timeout are illustrative defaults, not workload-derived recommendations.

Spring lifecycle coordination must ensure that producers stop submitting work and that downstream dependencies remain available while accepted tasks drain.

The await-termination setting bounds how long the container waits; it does not guarantee that every task terminates within that time.

### **Kubernetes operational requirements**

Ensure the termination grace period accounts for:

- Readiness and traffic-removal propagation.
- Consumer shutdown.
- In-flight request completion.
- Executor draining.
- Database and network resource cleanup.
- A safety margin before forced process termination.

For Kafka-backed processing, coordinate offset commits with completed processing and make redelivery safe through idempotency.

## **8. Follow-up Interview Question**

**Question:** Can Future.cancel(true) guarantee that a running task immediately stops?

**Answer:** No. It requests interruption when applicable. The task must cooperate, and its blocking operations must support interruption or another cancellation mechanism. Some Future implementations, notably CompletableFuture, do not use interruption to control their underlying computation.

## **9. Key Takeaway**

**Visibility of a shutdown request is not the same as the ability to unblock, cancel and terminate a worker.**

## **10. Authoritative References**

- [JLS §17.4.4 — Synchronization Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.4)
- [Thread API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html?utm_source=chatgpt.com)
- [ExecutorService API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html?utm_source=chatgpt.com)
- [Future API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html?utm_source=chatgpt.com)
- [Spring ThreadPoolTaskExecutor API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.html?utm_source=chatgpt.com)
- [Kubernetes Pod Termination Flow](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/?utm_source=chatgpt.com#pod-termination-flow)

# **Q047. How can immutable snapshots and volatile references implement lock-free configuration reads?**

| Attribute          | Details                                                          |
| ------------------ | ---------------------------------------------------------------- |
| Topic              | Immutable state, atomic publication and read-heavy architectures |
| Difficulty         | Expert                                                           |
| Interview level    | Staff / Principal / Solution Architect                           |
| Question type      | Architecture / JMM / System Design                               |
| Java version       | Java 17/21                                                       |
| Interview priority | Critical                                                         |

## **1. Interview Answer — 60 Seconds**

Immutable snapshots combined with a volatile reference provide a simple approach to concurrent read-heavy state management.

Writers construct and validate a complete new configuration without modifying the currently published object. Once construction succeeds, a volatile reference assignment atomically publishes the new version. Readers capture the reference once and operate entirely on that immutable snapshot.

The volatile publication establishes the required happens-before relationship, while immutability prevents later state changes from invalidating a reader's view.

This removes reader-side lock acquisition and avoids inconsistent multi-field observations. It is particularly effective for routing tables, feature flags and policy configurations. The main trade-offs are allocation cost, retention of older snapshots and concurrent-writer coordination. For version-dependent updates, I use AtomicReference compare-and-set or serialize writers.

## **2. The Gotcha**

Even individually volatile fields cannot guarantee that related configuration values belong to the same version.

```java
private volatile String endpoint;

private volatile int timeoutMillis;

private volatile int maxRetries;
```

A request thread can observe:

```
Endpoint: Version 2
Timeout: Version 1
Retries: Version 2
```

Each access may be individually correct while the aggregate configuration is inconsistent.

## **3. Problematic Java Code**

```java
public final class SplitConfigurationProblem {

    private volatile String endpoint = "service-v1";

    private volatile int timeoutMillis = 1000;

    private volatile int maxRetries = 1;

    public void reload() {

        endpoint = "service-v2";

        timeoutMillis = 5000;

        maxRetries = 3;
    }

    public RequestPolicy currentPolicy() {

        return new RequestPolicy(
                endpoint,
                timeoutMillis,
                maxRetries
        );
    }

    public record RequestPolicy(
            String endpoint,
            int timeoutMillis,
            int maxRetries
    ) {}
}
```

All three fields are volatile.

The complete policy read and reload are still not atomic.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant W as Configuration Writer
    participant C as Shared Configuration
    participant R as Request Thread
    W->>C: Set endpoint to v2
    R->>C: Read endpoint
    C-->>R: v2
    R->>C: Read timeout
    C-->>R: 1000
    W->>C: Set timeout to 5000
    W->>C: Set retries to 3
    R->>C: Read retries
    C-->>R: 3
    Note over C,R: Mixed configuration version
```

This is possible without any unusual compiler optimization.

## **5. Corrected Java Code**

### **Solution A — Immutable snapshot with volatile publication**

```java
import java.net.URI;
import java.time.Duration;
import java.util.Map;
import java.util.Objects;

public final class RoutingConfiguration {

    public record Snapshot(
            long version,
            URI endpoint,
            Duration timeout,
            int maxRetries,
            Map<String, URI> routes
    ) {

        public Snapshot {

            Objects.requireNonNull(endpoint);

            Objects.requireNonNull(timeout);

            Objects.requireNonNull(routes);

            if (version < 0
                    || timeout.isNegative()
                    || timeout.isZero()
                    || maxRetries < 0) {

                throw new IllegalArgumentException(
                        "Invalid routing configuration"
                );
            }

            routes = Map.copyOf(routes);
        }
    }

    private volatile Snapshot current =
            new Snapshot(
                    0,
                    URI.create("https://service-v1.example"),
                    Duration.ofSeconds(1),
                    1,
                    Map.of()
            );

    public Snapshot snapshot() {

        return current;
    }

    public synchronized boolean reload(Snapshot next) {

        Objects.requireNonNull(next);

        // Prevent stale updates from replacing newer ones.
        if (next.version() <= current.version()) {

            return false;
        }

        current = next;

        return true;
    }
}
```

This design uses:

- Immutable snapshots.
- Volatile publication.
- Serialized, version-aware writers.
- Reader-side access without monitor acquisition.
- Defensive collection copying.

URI, Duration and String are immutable, making the collection's shallow immutable copy sufficient for the represented data.

### **Solution B — AtomicReference for concurrent writers**

```java
import java.time.Duration;
import java.util.Objects;
import java.util.concurrent.atomic.AtomicReference;

public final class PolicyRegistry {

    public record Policy(
            long version,
            Duration timeout,
            int maxRetries
    ) {

        public Policy {

            Objects.requireNonNull(timeout);

            if (version < 0
                    || timeout.isNegative()
                    || timeout.isZero()
                    || maxRetries < 0) {

                throw new IllegalArgumentException();
            }
        }
    }

    private final AtomicReference<Policy> current =
            new AtomicReference<>(
                    new Policy(
                            0,
                            Duration.ofSeconds(1),
                            1
                    )
            );

    public Policy snapshot() {

        return current.get();
    }

    public boolean publish(Policy next) {

        Objects.requireNonNull(next);

        while (true) {

            Policy previous = current.get();

            if (next.version() <= previous.version()) {

                return false;
            }

            if (current.compareAndSet(previous, next)) {

                return true;
            }
        }
    }
}
```

The CAS loop is appropriate when writer contention is limited and updates are side-effect-free.

It does not provide a bounded number of retries for every individual writer.

## **6. Why the Solution Works — Snapshot Consistency Proof**

Define an immutable configuration:

\\[ C_v=(endpoint_v,timeout_v,retries_v,routes_v) \\]

A writer constructs \\(C\_{v+1}\\) and atomically replaces the published reference.

A reader captures:

\\[ R=Read\_{volatile}(current) \\]

Every subsequent field read is taken from the same object \\(R\\).

Therefore, the reader observes one coherent configuration version rather than combining fields from multiple versions.

```mermaid
sequenceDiagram
    participant E as Existing Request
    participant P as Published Reference
    participant W as Configuration Writer
    participant N as New Request
    E->>P: Capture version 10
    P-->>E: Immutable snapshot 10
    Note over W: Construct version 11
    Note over W: Validate complete snapshot
    W->>P: Publish version 11
    N->>P: Capture version 11
    P-->>N: Immutable snapshot 11
    Note over E: Continue using version 10
    Note over N: Continue using version 11
```

The volatile write is the publication linearization point.

### **Critical reader-side gotcha**

Incorrect:

```java
URI endpoint = registry.snapshot().endpoint();

Duration timeout = registry.snapshot().timeout();
```

A reload between the two calls can still mix versions.

Correct:

```java
RoutingConfiguration.Snapshot snapshot =
        registry.snapshot();

URI endpoint = snapshot.endpoint();

Duration timeout = snapshot.timeout();
```

**Capture once per logical operation.**

The term lock-free configuration reads here means that application readers do not acquire a mutual-exclusion lock. It should not be interpreted as a universal specification-level guarantee about bounded JVM execution time.

## **7. Production Considerations and Trade-offs**

### **Spring Boot configuration registry**

```java
import org.springframework.stereotype.Service;

import java.net.URI;
import java.time.Duration;

@Service
public final class RequestPolicyService {

    private final RoutingConfiguration configuration =
            new RoutingConfiguration();

    public EffectivePolicy resolve(String route) {

        RoutingConfiguration.Snapshot snapshot =
                configuration.snapshot();

        URI target = snapshot.routes()
                .getOrDefault(
                        route,
                        snapshot.endpoint()
                );

        return new EffectivePolicy(
                snapshot.version(),
                target,
                snapshot.timeout(),
                snapshot.maxRetries()
        );
    }

    public boolean reload(
            RoutingConfiguration.Snapshot updated) {

        return configuration.reload(updated);
    }

    public record EffectivePolicy(
            long version,
            URI endpoint,
            Duration timeout,
            int maxRetries
    ) {}
}
```

Each request receives a coherent effective policy.

### **Distributed configuration architecture**

```mermaid
flowchart TD
    store["Authoritative configuration store"] --> event["Versioned configuration event"]
    event --> replica1["Spring Boot replica 1"]
    event --> replica2["Spring Boot replica 2"]
    event --> replica3["Spring Boot replica 3"]
    replica1 --> snapshot1["Validate and publish local snapshot"] --> readers1["Concurrent request readers"]
    replica2 --> snapshot2["Validate and publish local snapshot"] --> readers2["Concurrent request readers"]
    replica3 --> snapshot3["Validate and publish local snapshot"] --> readers3["Concurrent request readers"]
```

Local volatile publication does not provide simultaneous configuration rollout across replicas.

The distributed protocol must separately address:

| Concern                 | Recommended approach                           |
| ----------------------- | ---------------------------------------------- |
| Out-of-order updates    | Monotonic authoritative versions               |
| Duplicate events        | Idempotent version checks                      |
| Missed events           | Periodic reconciliation                        |
| Invalid configuration   | Validate before publication                    |
| Rollback                | Publish previous content under a new version   |
| Replica convergence     | Track active version per replica               |
| Sensitive configuration | Avoid exposing secrets through logs or metrics |
| Large configuration     | Measure allocation and GC pressure             |

### **Trade-offs**

Immutable snapshot replacement is particularly suitable when:

- Reads greatly outnumber writes.
- Configuration must be internally consistent.
- Updates can construct a complete replacement.
- Temporary coexistence of old and new versions is acceptable.

It is less suitable when snapshots are extremely large, mutations are highly frequent or strict simultaneous cross-replica cutover is required.

Older snapshots remain reachable while requests use them, increasing temporary memory retention.

## **8. Follow-up Interview Question**

**Question:** Can volatile snapshot replacement lose updates when multiple writers modify different configuration properties?

**Answer:** Yes. If both writers derive new snapshots from the same previous version and unconditionally replace the reference, the last publication can overwrite the other's changes. Use serialized writers, CAS-based updates or an authoritative versioned replacement protocol.

## **9. Key Takeaway**

**Construct completely, publish atomically, capture once and never mutate the published snapshot.**

## **10. Authoritative References**

- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JLS §17.5 — final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [Map API — Unmodifiable Maps](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapters 3 and 16.

# **Q048. Which safe-publication mechanisms should be used when sharing objects across threads?**

| Attribute          | Details                               |
| ------------------ | ------------------------------------- |
| Topic              | Safe publication and object ownership |
| Difficulty         | Expert                                |
| Interview level    | Staff / Principal                     |
| Question type      | Architecture / JMM / Code Review      |
| Java version       | Java 17/21                            |
| Interview priority | Critical                              |

## **1. Interview Answer — 60 Seconds**

Safe publication ensures that a thread obtaining a shared object reference can observe the initialization writes that must precede its use.

Java provides several publication mechanisms, including volatile reference assignment, monitor-protected publication, static class initialization, atomic references, concurrent collections, executor task submission and thread-start synchronization.

Properly constructed final fields also receive special initialization guarantees, although those guarantees are narrower than general safe publication of arbitrary mutable state.

I choose the mechanism according to the ownership model. Immutable configuration fits volatile snapshots, shared registries fit concurrent collections, and task handoff fits executors or blocking queues. Safe publication does not automatically make later object mutations thread-safe. After publication, the object must remain immutable, transfer exclusive ownership or follow an explicit synchronization policy.

## **2. The Gotcha**

```java
private Service service;

public void initialize() {

    service = new Service();
}
```

A successfully completed constructor does not automatically establish a happens-before relationship with every thread that later reads the reference.

Three distinct concepts must be separated:

| Concept                        | Responsibility                                          |
| ------------------------------ | ------------------------------------------------------- |
| Construction safety            | Prevent exposure of invalid partially constructed state |
| Safe publication               | Make initialization writes safely observable            |
| Post-publication thread safety | Protect subsequent shared mutations                     |

## **3. Problematic Java Code**

```java
public final class UnsafeServiceRegistry {

    private Service service;

    public void initialize() {

        service = new Service(
                "order-service",
                5000
        );
    }

    public Service getService() {

        return service;
    }

    public static final class Service {

        private String name;

        private int timeoutMillis;

        public Service(
                String name,
                int timeoutMillis) {

            this.name = name;

            this.timeoutMillis = timeoutMillis;
        }

        public String name() {
            return name;
        }

        public int timeoutMillis() {
            return timeoutMillis;
        }
    }
}
```

The registry reference is published using an ordinary unsynchronized write.

## **4. Possible Output or Failure Scenario**

A concurrent reader may observe:

```java
service == null
```

Or it may observe a non-null reference without the required visibility guarantees for ordinary constructor-initialized fields.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant O as Constructed Object
    participant S as Shared Reference
    participant R as Reader
    P->>O: Initialize fields
    P->>S: Ordinary reference assignment
    R->>S: Ordinary reference read
    S-->>R: Object reference
    R->>O: Read fields
    Note over P,R: Required happens-before relationship absent
```

The absence of safe publication does not guarantee a visible failure on every execution. It means the algorithm lacks the required portable correctness guarantee.

## **5. Corrected Java Code**

### **Solution A — Volatile publication**

```java
import java.util.Objects;

public final class SafeServiceRegistry {

    public record Service(
            String name,
            int timeoutMillis
    ) {

        public Service {

            Objects.requireNonNull(name);

            if (timeoutMillis <= 0) {

                throw new IllegalArgumentException();
            }
        }
    }

    private volatile Service service;

    public void initialize() {

        service = new Service(
                "order-service",
                5000
        );
    }

    public Service getService() {

        Service current = service;

        if (current == null) {

            throw new IllegalStateException(
                    "Service not initialized"
            );
        }

        return current;
    }
}
```

Safe publication does not imply readiness. The accessor explicitly handles the uninitialized state.

### **Solution B — ConcurrentHashMap publication**

```java
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public final class EndpointRegistry {

    public record Endpoint(
            String host,
            int port
    ) {}

    private final ConcurrentHashMap<String, Endpoint>
            endpoints = new ConcurrentHashMap<>();

    public void register(
            String service,
            Endpoint endpoint) {

        endpoints.put(
                Objects.requireNonNull(service),
                Objects.requireNonNull(endpoint)
        );
    }

    public Endpoint find(String service) {

        return endpoints.get(service);
    }
}
```

A successful retrieval observing a mapping has the documented memory-consistency relationship with its associated insertion or update.

### **Solution C — BlockingQueue handoff**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public final class TaskHandoff {

    public record WorkItem(
            String orderId,
            long amount
    ) {}

    private final BlockingQueue<WorkItem> queue =
            new ArrayBlockingQueue<>(256);

    public void publish(
            String orderId,
            long amount)
            throws InterruptedException {

        WorkItem item =
                new WorkItem(orderId, amount);

        queue.put(item);
    }

    public WorkItem consume()
            throws InterruptedException {

        return queue.take();
    }
}
```

The BlockingQueue provides the required memory-consistency guarantee for transferring the object between threads.

### **Solution D — Executor submission**

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Future;

public final class TaskPublisher {

    public record Request(
            String orderId,
            long amount
    ) {}

    public Future<Long> submit(
            ExecutorService executor,
            String orderId,
            long amount) {

        Request request =
                new Request(orderId, amount);

        return executor.submit(
                () -> process(request)
        );
    }

    private long process(Request request) {

        return request.amount();
    }
}
```

The executor lifecycle remains the caller's responsibility.

Actions preceding task submission happen-before the task's actions. Task actions also happen-before successful result retrieval through Future.get(), as documented.

## **6. Why the Solution Works — Publication Proof Matrix**

| Mechanism             | Publication action            | Observation action                     |
| --------------------- | ----------------------------- | -------------------------------------- |
| volatile              | Write reference               | Subsequent volatile read               |
| synchronized          | Release monitor               | Subsequent acquisition of same monitor |
| AtomicReference       | set()/successful CAS          | Corresponding atomic read              |
| Static initialization | Complete class initialization | Subsequent active use                  |
| Thread.start()        | Actions before start          | Actions in started thread              |
| Thread.join()         | Actions in terminating thread | Successful termination detection       |
| BlockingQueue         | Insert object                 | Subsequent access/removal              |
| ConcurrentHashMap     | Insert/update mapping         | Retrieval observing that mapping       |
| ExecutorService       | Submit task                   | Task execution                         |
| Future.get()          | Task computation              | Successful result retrieval            |
| CountDownLatch        | Actions before countDown()    | Actions after successful await()       |

### **Queue publication proof**

\\[ Initialize(Object) \xrightarrow{hb} QueuePut(Object) \xrightarrow{hb} QueueTake(Object) \xrightarrow{hb} ReadFields(Object) \\]

```mermaid
flowchart LR
    construct["Construct object"] --> publish["Publish through concurrent queue"]
    publish -->|Documented memory consistency| retrieve["Consumer retrieves object"]
    retrieve --> read["Read initialized fields"]
```

### **Special case — final-field semantics**

```java
public final class FinalFieldExample {

    private final int immutableValue;

    private int ordinaryValue;

    public FinalFieldExample() {

        immutableValue = 42;

        ordinaryValue = 42;
    }

    public int immutableValue() {
        return immutableValue;
    }

    public int ordinaryValue() {
        return ordinaryValue;
    }
}
```

If the object is properly constructed without premature escape, the JMM provides special guarantees for its final field.

The ordinary field does not automatically receive the same guarantee through an unsafe reference-publication mechanism.

Final-field semantics also cover certain initialization-time state reachable through final references, subject to the detailed JLS rules.

Do not generalize those guarantees to arbitrary later mutations.

## **7. Production Considerations and Trade-offs**

### **Safe-publication decision matrix**

| Use case                           | Recommended mechanism                            |
| ---------------------------------- | ------------------------------------------------ |
| Read-heavy immutable configuration | Volatile reference                               |
| Conditional state replacement      | AtomicReference                                  |
| Lazy parameterless singleton       | Holder idiom                                     |
| Mutable shared aggregate           | Common lock                                      |
| Concurrent service registry        | ConcurrentHashMap                                |
| Producer-consumer transfer         | BlockingQueue                                    |
| Asynchronous task handoff          | ExecutorService                                  |
| One-time startup coordination      | CountDownLatch                                   |
| Managed application component      | Dependency injection                             |
| Cross-process event transfer       | Serialization and distributed messaging protocol |

### **Ownership transfer versus shared mutation**

```mermaid
flowchart TD
    object["Object created"] --> use{"How will object be used?"}
    use -->|Read-only| immutable["Immutable shared object"] --> publish["Safe publication"]
    use -->|Single consumer owner| transfer["Exclusive ownership transfer"] --> handoff["Queue or executor handoff"]
    use -->|Concurrent mutations| mutable["Shared mutable object"] --> synchronize["Explicit synchronization policy"]
```

A mutable object can safely be handed to another thread if ownership is genuinely transferred and the producer stops accessing it.

This often avoids unnecessary locking.

### **Spring Boot constructor escape gotcha**

```java
@Service
public class UnsafeWorkerService {

    public UnsafeWorkerService() {

        new Thread(this::process).start();
    }

    private void process() {

        // May run before construction or container
        // lifecycle initialization is complete.
    }
}
```

Although Thread.start() publishes preceding actions, starting a thread from a constructor can expose the object before subsequent construction and container lifecycle operations complete.

Prefer managed executors and explicit lifecycle coordination, such as SmartLifecycle where appropriate.

## **8. Follow-up Interview Question**

**Question:** Does inserting a mutable object into ConcurrentHashMap make every subsequent mutation of that object thread-safe?

**Answer:** No. The map safely publishes the object through its documented memory-consistency guarantees. Later mutations of the stored object require their own synchronization or ownership policy.

## **9. Key Takeaway**

**Safe publication establishes visibility of initialized state; immutability, ownership or synchronization protects what happens afterward.**

## **10. Authoritative References**

- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [JLS §17.5 — final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [java.util.concurrent Package — Memory Consistency Properties](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html?utm_source=chatgpt.com)
- [BlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)
- [ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)
- [ExecutorService API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html?utm_source=chatgpt.com)

# **Q049. Why must ReentrantLock.unlock() normally be called inside finally?**

| Attribute          | Details                                          |
| ------------------ | ------------------------------------------------ |
| Topic              | Explicit locking, ownership and exception safety |
| Difficulty         | Advanced                                         |
| Interview level    | Senior / Staff                                   |
| Question type      | Code Review / Debugging                          |
| Java version       | Java 17/21                                       |
| Interview priority | Critical                                         |

## **1. Interview Answer — 60 Seconds**

Unlike intrinsic synchronization, ReentrantLock does not automatically release ownership when execution leaves a method or block.

If protected code throws an exception before unlock is called, the lock can remain owned indefinitely, preventing other threads from acquiring it. Therefore, the standard pattern acquires the lock before entering a try block and releases it in finally.

The acquisition must be successful before the cleanup path assumes ownership. This is particularly important with tryLock and lockInterruptibly, where acquisition can fail or throw.

I prefer synchronized for simple critical sections because its cleanup is automatic. ReentrantLock is justified when timed acquisition, interruptible acquisition, fairness configuration or multiple condition queues are required. Neither mechanism automatically rolls back partially completed business mutations.

## **2. The Gotcha**

Incorrect:

```java
lock.lock();

performOperation();

lock.unlock();
```

If `performOperation()` throws, the unlock statement is skipped.

Unlike synchronized, ReentrantLock is an explicit ownership protocol.

## **3. Problematic Java Code**

```java
import java.util.concurrent.locks.ReentrantLock;

public final class LockLeakProblem {

    private final ReentrantLock lock =
            new ReentrantLock();

    private long balance = 100;

    public void withdraw(long amount) {

        lock.lock();

        if (amount <= 0 || amount > balance) {

            // Lock remains owned after this exception.
            throw new IllegalArgumentException(
                    "Invalid withdrawal"
            );
        }

        balance -= amount;

        lock.unlock();
    }

    public long balance() {

        lock.lock();

        long result = balance;

        lock.unlock();

        return result;
    }
}
```

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant A as Request Thread 1
    participant L as ReentrantLock
    participant B as Request Thread 2
    A->>L: lock()
    L-->>A: Ownership granted
    Note over A: Invalid withdrawal
    Note over A: Throw exception
    Note over A,L: Lock remains owned by T1
    B->>L: lock()
    Note over L,B: Thread 2 waits indefinitely
```

Representative application behavior:

```
Request 1: IllegalArgumentException
Request 2: Request timeout
Request 3: Request timeout
Request 4: Request timeout
```

The lock may remain unavailable even if its owning thread terminates. ReentrantLock does not provide automatic owner-death recovery.

If the same owning thread later reacquires the lock, reentrancy can hide the original leak by increasing the hold count.

## **5. Corrected Java Code**

### **Solution A — Standard try/finally pattern**

```java
import java.util.concurrent.locks.ReentrantLock;

public final class SafeAccount {

    private final ReentrantLock lock =
            new ReentrantLock();

    private long balance = 100;

    public void withdraw(long amount) {

        if (amount <= 0) {

            throw new IllegalArgumentException();
        }

        lock.lock();

        try {

            if (amount > balance) {

                throw new IllegalStateException(
                        "Insufficient balance"
                );
            }

            balance -= amount;

        } finally {

            lock.unlock();
        }
    }

    public long balance() {

        lock.lock();

        try {

            return balance;

        } finally {

            lock.unlock();
        }
    }
}
```

### **Solution B — Timed lock acquisition**

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public final class TimedAccount {

    private final ReentrantLock lock =
            new ReentrantLock();

    private long balance = 100;

    public WithdrawalResult withdraw(
            long amount,
            long timeout,
            TimeUnit unit)
            throws InterruptedException {

        if (amount <= 0 || timeout < 0) {

            throw new IllegalArgumentException();
        }

        if (!lock.tryLock(timeout, unit)) {

            return WithdrawalResult.BUSY;
        }

        try {

            if (amount > balance) {

                return WithdrawalResult
                        .INSUFFICIENT_FUNDS;
            }

            balance -= amount;

            return WithdrawalResult.SUCCESS;

        } finally {

            lock.unlock();
        }
    }

    public enum WithdrawalResult {

        SUCCESS,

        INSUFFICIENT_FUNDS,

        BUSY
    }
}
```

A failed acquisition must not be followed by an unlock.

### **Solution C — Interruptible acquisition**

```java
import java.util.concurrent.locks.ReentrantLock;

public final class InterruptibleCounter {

    private final ReentrantLock lock =
            new ReentrantLock();

    private long count;

    public long increment()
            throws InterruptedException {

        lock.lockInterruptibly();

        try {

            return ++count;

        } finally {

            lock.unlock();
        }
    }
}
```

Notice that `lockInterruptibly()` is outside the try block. If acquisition throws InterruptedException, the finally block is not entered.

## **6. Why the Solution Works — Ownership and JMM Proof**

```mermaid
flowchart TD
    attempt["Attempt lock acquisition"] --> acquired{"Acquisition successful?"}
    acquired -->|No| fail["Return failure or propagate interruption"]
    acquired -->|Yes| enter["Enter try block"] --> operation["Execute protected operation"]
    operation --> completed{"Normal completion?"}
    completed -->|Yes| releaseSuccess["Finally releases lock"] --> result["Return result"]
    completed -->|No| releaseFailure["Finally releases lock"] --> propagate["Propagate exception"]
```

For successful lock and unlock operations, the Lock API requires the relevant memory synchronization semantics associated with intrinsic monitor operations.

\\[ ProtectedWrites \xrightarrow{hb} Unlock(L) \xrightarrow{hb} SubsequentLock(L) \xrightarrow{hb} ProtectedReads \\]

Unsuccessful acquisition attempts are not required to provide those memory synchronization effects.

### **Incorrect acquisition placement**

```java
try {

    lock.lockInterruptibly();

    performOperation();

} finally {

    lock.unlock();
}
```

If acquisition throws before ownership is obtained, the finally block may throw IllegalMonitorStateException.

If the thread already owned the lock reentrantly, an unmatched unlock could instead release an existing acquisition incorrectly.

The safe pattern matches each successful acquisition with exactly one release.

## **7. Production Considerations and Trade-offs**

### **synchronized versus ReentrantLock**

| Capability                                | synchronized | ReentrantLock                    |
| ----------------------------------------- | ------------ | -------------------------------- |
| Reentrancy                                | Yes          | Yes                              |
| Automatic cleanup                         | Yes          | No                               |
| Timed acquisition                         | No           | Yes                              |
| Interruptible acquisition                 | No           | Yes                              |
| Non-blocking acquisition attempt          | No           | Yes                              |
| Configurable fairness                     | No           | Yes                              |
| Multiple Conditions                       | No           | Yes                              |
| Queue diagnostics                         | JVM tools    | JVM tools and lock APIs          |
| Java 21 intrinsic-monitor pinning concern | Applicable   | Avoids that particular mechanism |

### **Spring Boot local admission example**

```java
import org.springframework.stereotype.Service;

import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

@Service
public final class LocalRefreshCoordinator {

    private final ReentrantLock lock =
            new ReentrantLock();

    private long version;

    public boolean refreshLocalState()
            throws InterruptedException {

        if (!lock.tryLock(
                100,
                TimeUnit.MILLISECONDS)) {

            return false;
        }

        try {

            version = Math.incrementExact(version);

            return true;

        } finally {

            lock.unlock();
        }
    }
}
```

The example protects a local state transition.

It does not coordinate refreshes across Spring Boot replicas.

### **Fairness gotcha**

```java
ReentrantLock lock =
        new ReentrantLock(true);
```

A fair lock favors longer-waiting threads under contention according to its documented policy.

It does not guarantee fair operating-system scheduling or absolute starvation freedom.

The untimed `tryLock()` method does not honor the fairness setting.

### **Observability**

Useful measurements include:

- Lock acquisition wait duration.
- Lock-hold duration.
- Timed acquisition failures.
- Interrupted acquisitions.
- Protected operation failures.
- Estimated queue length.

ReentrantLock inspection methods such as `getQueueLength()` are intended for monitoring and estimation, not correctness decisions.

## **8. Follow-up Interview Question**

**Question:** If a thread acquires a ReentrantLock twice and invokes unlock once, can another thread acquire the lock?

**Answer:** No. The lock's hold count is decremented by one. Ownership is released only when the owning thread's hold count reaches zero.

## **9. Key Takeaway**

**Every successful explicit lock acquisition must have a matching release, including exceptional completion paths.**

## **10. Authoritative References**

- [Lock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Lock.html?utm_source=chatgpt.com)
- [ReentrantLock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html?utm_source=chatgpt.com)
- [JLS §14.20.2 — Execution of try-finally](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html?utm_source=chatgpt.com#jls-14.20.2)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 13 — Explicit Locks.

# **Q050. Can ReentrantReadWriteLock safely upgrade a read lock to a write lock?**

| Attribute          | Details                                               |
| ------------------ | ----------------------------------------------------- |
| Topic              | Read-write locking, upgrade deadlocks and downgrading |
| Difficulty         | Expert                                                |
| Interview level    | Staff / Principal                                     |
| Question type      | Gotcha / Deadlock / Architecture                      |
| Java version       | Java 17/21                                            |
| Interview priority | Critical                                              |

## **1. Interview Answer — 60 Seconds**

ReentrantReadWriteLock supports reentrant acquisition and write-to-read lock downgrading, but it does not support directly upgrading a read lock to a write lock.

A thread holding a read lock that attempts to acquire the write lock can block indefinitely because write acquisition requires the absence of incompatible readers, including its own read ownership.

The correct upgrade-like workflow releases the read lock, acquires the write lock and rechecks the condition because another thread may have modified the state during the acquisition gap.

Downgrading is supported by acquiring the read lock while holding the write lock, then releasing the write lock. I use read-write locks only when measurements justify their additional complexity, and consider immutable snapshots for read-heavy state.

## **2. The Gotcha**

Incorrect:

```java
readLock.lock();

try {

    if (needsUpdate()) {

        writeLock.lock();

        try {

            update();

        } finally {

            writeLock.unlock();
        }
    }

} finally {

    readLock.unlock();
}
```

The current thread waits for exclusive write ownership while continuing to hold a read lock that prevents that ownership.

Reentrancy does not imply arbitrary lock-mode conversion.

### **Acquisition compatibility**

| Existing ownership | Requested ownership | Supported?        |
| ------------------ | ------------------- | ----------------- |
| Read               | Read                | Yes               |
| Write              | Write               | Yes               |
| Write              | Read                | Yes               |
| Read only          | Write               | No direct upgrade |

## **3. Problematic Java Code**

```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

public final class UpgradeProblem {

    private final ReentrantReadWriteLock lock =
            new ReentrantReadWriteLock();

    private String cachedValue;

    public String getOrLoad() {

        lock.readLock().lock();

        try {

            if (cachedValue != null) {

                return cachedValue;
            }

            // Incorrect: attempts read-to-write upgrade.
            lock.writeLock().lock();

            try {

                cachedValue = "initialized";

                return cachedValue;

            } finally {

                lock.writeLock().unlock();
            }

        } finally {

            lock.readLock().unlock();
        }
    }
}
```

Even one thread can become stuck in this method when the cache is initially empty.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant R as Request Thread
    participant RL as Read Lock
    participant WL as Write Lock
    R->>RL: Acquire read lock
    RL-->>R: Read ownership granted
    Note over R: Cache is empty
    R->>WL: Attempt write acquisition
    Note over RL,WL: Existing read ownership prevents write
    Note over R,WL: Cannot release read lock until write acquisition returns
```

The dependency cycle is:

```mermaid
flowchart TD
    held["Thread holds read lock"] --> waits["Thread waits for write lock"]
    waits --> readers["Write lock requires readers to release"]
    readers --> unlock["Thread cannot reach read unlock"]
    unlock --> held
```

This is a self-blocking lock-upgrade defect.

It may not appear as a classic multi-thread monitor deadlock in diagnostic tools.

## **5. Corrected Java Code**

### **Solution A — Release, acquire and revalidate**

```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

public final class SafeCache {

    private final ReentrantReadWriteLock lock =
            new ReentrantReadWriteLock();

    private String cachedValue;

    public String getOrLoad() {

        lock.readLock().lock();

        try {

            if (cachedValue != null) {

                return cachedValue;
            }

        } finally {

            lock.readLock().unlock();
        }

        // No read lock is held here.
        lock.writeLock().lock();

        try {

            // Mandatory revalidation.
            if (cachedValue == null) {

                cachedValue = loadValue();
            }

            return cachedValue;

        } finally {

            lock.writeLock().unlock();
        }
    }

    private String loadValue() {

        return "initialized";
    }
}
```

The load is intentionally inexpensive and local. A slow remote load under the write lock would introduce the contention problem discussed in Q040.

### **Solution B — Correct write-to-read lock downgrading**

```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

public final class DowngradableCache {

    private final ReentrantReadWriteLock lock =
            new ReentrantReadWriteLock();

    private String value;

    private boolean valid;

    public String get() {

        lock.readLock().lock();

        try {

            if (valid) {

                return value;
            }

        } finally {

            lock.readLock().unlock();
        }

        lock.writeLock().lock();

        try {

            if (!valid) {

                value = loadValue();

                valid = true;
            }

            // Supported downgrade sequence:
            // acquire read while holding write.
            lock.readLock().lock();

        } finally {

            // Read ownership remains.
            lock.writeLock().unlock();
        }

        try {

            return value;

        } finally {

            lock.readLock().unlock();
        }
    }

    public void invalidate() {

        lock.writeLock().lock();

        try {

            valid = false;

        } finally {

            lock.writeLock().unlock();
        }
    }

    private String loadValue() {

        return "loaded";
    }
}
```

For an immutable String return value, the downgrade is not necessary; this example demonstrates the protocol. Downgrading becomes useful when the thread needs to continue a read-protected operation after completing an exclusive update.

### **Solution C — StampedLock conditional conversion**

```java
import java.util.concurrent.locks.StampedLock;

public final class ConditionalConversionCache {

    private final StampedLock lock =
            new StampedLock();

    private String value;

    public String getOrLoad() {

        long stamp = lock.readLock();

        try {

            while (value == null) {

                long converted =
                        lock.tryConvertToWriteLock(
                                stamp
                        );

                if (converted != 0L) {

                    stamp = converted;

                    value = loadValue();

                    break;
                }

                // Conversion failed.
                lock.unlockRead(stamp);

                stamp = 0L;

                // Acquire exclusive ownership.
                stamp = lock.writeLock();

                // Loop rechecks state before updating.
            }

            return value;

        } finally {

            if (stamp != 0L) {

                lock.unlock(stamp);
            }
        }
    }

    private String loadValue() {

        return "initialized";
    }
}
```

StampedLock supports conditional lock-mode conversion, but conversion can fail.

It is not reentrant and requires careful stamp management.

For this simple cache, synchronized or volatile immutable publication would generally be easier to maintain.

## **6. Why the Solution Works — Ownership and Revalidation Proof**

### **Release-and-reacquire is not atomic upgrading**

```mermaid
sequenceDiagram
    participant A as Thread A
    participant L as ReadWriteLock
    participant B as Thread B
    A->>L: Acquire read lock
    Note over A: Observe missing value
    A->>L: Release read lock
    B->>L: Acquire write lock
    Note over B: Initialize value
    B->>L: Release write lock
    A->>L: Acquire write lock
    Note over A: Recheck value
    Note over A: Already initialized, skip duplicate update
    A->>L: Release write lock
```

The read-to-write acquisition gap creates a TOCTOU window.

The original observation is no longer sufficient to authorize an update.

The corrected algorithm establishes:

\\[ CheckCondition \xrightarrow{po} UpdateState \\]

with both operations inside the same exclusive write-lock ownership interval.

### **Downgrade preserves continuous protection**

```mermaid
sequenceDiagram
    participant U as Updating Thread
    participant W as Write Lock
    participant R as Read Lock
    participant C as Competing Writer
    U->>W: Acquire write lock
    Note over U: Update protected state
    U->>R: Acquire read lock
    U->>W: Release write lock
    C->>W: Attempt write acquisition
    Note over R,C: Waits for remaining read ownership
    Note over U: Continue protected read
    U->>R: Release read lock
    W-->>C: Acquire write lock
```

The updating thread maintains uninterrupted protection while changing from exclusive to shared ownership.

Another writer cannot modify the protected state between the write-lock release and the ongoing read-protected operation.

### **Memory consistency**

The ReadWriteLock contract ensures that a thread successfully acquiring the read lock sees the updates made before a previous release of the associated write lock.

Conceptually:

\\[ ProtectedWrites \xrightarrow{hb} WriteUnlock \xrightarrow{hb} SubsequentReadLock \xrightarrow{hb} ProtectedReads \\]

## **7. Production Considerations and Trade-offs**

### **Read-write lock suitability**

| Workload characteristic                     | Assessment                             |
| ------------------------------------------- | -------------------------------------- |
| Long read operations with infrequent writes | Potentially beneficial                 |
| Very short read operations                  | Lock bookkeeping may outweigh benefits |
| Frequent writes                             | Often limited advantage                |
| Read-heavy immutable configuration          | Prefer volatile snapshots              |
| Need optimistic reads                       | Consider StampedLock                   |
| Multiple related mutable fields             | Read-write lock may be appropriate     |
| Distributed shared state                    | JVM-local read-write lock insufficient |

### **Read-write lock versus immutable snapshots**

| Property                         | ReentrantReadWriteLock     | Volatile immutable snapshot             |
| -------------------------------- | -------------------------- | --------------------------------------- |
| Concurrent readers               | Yes                        | Yes                                     |
| Reader lock acquisition          | Required                   | Not required                            |
| Writers wait for readers         | Generally yes              | No, for reference replacement           |
| Reader sees consistent aggregate | Yes, under lock            | Yes, per captured snapshot              |
| In-place mutation                | Supported under write lock | Not permitted                           |
| Allocation per update            | Not necessarily            | Typically required                      |
| Lock upgrade complexity          | Present                    | Absent                                  |
| Old-version retention            | Usually limited            | Possible while readers retain snapshots |

### **Spring Boot read-heavy policy registry**

```java
import org.springframework.stereotype.Service;

import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.ReentrantReadWriteLock;

@Service
public final class MutablePolicyRegistry {

    private final ReentrantReadWriteLock lock =
            new ReentrantReadWriteLock();

    private final Map<String, Integer> policies =
            new HashMap<>();

    public Integer find(String tenantId) {

        lock.readLock().lock();

        try {

            return policies.get(tenantId);

        } finally {

            lock.readLock().unlock();
        }
    }

    public void replaceAll(
            Map<String, Integer> updated) {

        // Input must remain stable during copying.
        Map<String, Integer> validated =
                Map.copyOf(updated);

        lock.writeLock().lock();

        try {

            policies.clear();

            policies.putAll(validated);

        } finally {

            lock.writeLock().unlock();
        }
    }

    public Map<String, Integer> snapshot() {

        lock.readLock().lock();

        try {

            return Map.copyOf(policies);

        } finally {

            lock.readLock().unlock();
        }
    }
}
```

This protects ordinary reads and writes through a consistent locking policy.

For this particular replacement-oriented workload, an immutable volatile map would likely be simpler and would avoid copying the map on every snapshot request.

The example is useful for demonstrating read-write locking, not as a claim that it is the optimal policy-registry architecture.

### **Fairness and starvation**

ReentrantReadWriteLock supports fair and nonfair modes.

Under sustained contention, nonfair mode may indefinitely postpone one or more reader or writer threads. Fair mode uses an approximately arrival-order policy, but it does not guarantee fair scheduling or bounded latency.

Measure:

- Reader and writer acquisition latency separately.
- Write-lock hold duration.
- Reader concurrency.
- Writer starvation indicators.
- p95/p99 request latency.
- Read-to-write operation ratio.

## **8. Follow-up Interview Question**

**Question:** Why is write-to-read downgrading safe while read-to-write upgrading is unsupported?

**Answer:** A write-lock owner already has exclusive access and can acquire compatible read ownership before relinquishing exclusivity. A read-lock owner does not have exclusive access, and its own read ownership prevents ordinary write acquisition. Direct upgrading therefore requires a different conversion protocol.

## **9. Key Takeaway**

**Release and revalidate when moving from read to write; acquire read before releasing write when downgrading.**

## **10. Authoritative References**

- [ReentrantReadWriteLock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html?utm_source=chatgpt.com)
- [ReadWriteLock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReadWriteLock.html?utm_source=chatgpt.com)
- [StampedLock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/StampedLock.html?utm_source=chatgpt.com)
- [Lock API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Lock.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 13 — Explicit Locks.

# **Batch 5 — Consolidated Revision Material**

## **1. Top 10 interview gotchas**

| ID   | Incorrect assumption                                     | Correct engineering principle                    |
| ---- | -------------------------------------------------------- | ------------------------------------------------ |
| Q041 | volatile makes count++ atomic                            | Use an atomic read-modify-write operation        |
| Q042 | Volatile references make objects thread-safe             | Protect subsequent object mutations separately   |
| Q043 | Synchronizing singleton creation is sufficient           | Fast-path readers require safe publication       |
| Q044 | Lazy initialization requires explicit locking            | Class initialization can provide synchronization |
| Q045 | Volatile arrays have volatile elements                   | Use element-level atomic APIs or VarHandle       |
| Q046 | Shutdown flags unblock workers                           | Use cooperative cancellation and deadlines       |
| Q047 | Multiple volatile fields form a consistent configuration | Publish one immutable aggregate                  |
| Q048 | Constructor completion guarantees visibility             | Establish an appropriate publication mechanism   |
| Q049 | Explicit locks release on exceptions                     | Match acquisitions with finally-based cleanup    |
| Q050 | Reentrant read locks can upgrade to write locks          | Release, acquire and revalidate                  |

## **2. volatile versus synchronized versus Lock versus Atomic**

| Capability                | volatile              | synchronized             | ReentrantLock         | AtomicReference                 |
| ------------------------- | --------------------- | ------------------------ | --------------------- | ------------------------------- |
| Visibility guarantees     | Yes                   | Yes                      | Yes                   | Yes                             |
| Memory ordering           | Yes                   | Yes                      | Yes                   | Yes                             |
| Mutual exclusion          | No                    | Yes                      | Yes                   | No                              |
| Individual atomic access  | Yes                   | Under lock               | Under lock            | Yes                             |
| Compound atomic update    | No                    | Yes                      | Yes                   | CAS-based aggregate replacement |
| Multi-field invariant     | Snapshot replacement  | Yes                      | Yes                   | Immutable aggregate             |
| Timed acquisition         | N/A                   | No                       | Yes                   | N/A                             |
| Interruptible acquisition | N/A                   | No                       | Yes                   | N/A                             |
| Automatic release         | N/A                   | Yes                      | No                    | N/A                             |
| Reader-side locking       | No                    | Yes                      | Yes                   | No                              |
| Primary use case          | Publication and flags | Simple critical sections | Advanced lock control | Atomic state transitions        |

### **Principal Engineer recommendation**

Start with the simplest mechanism that expresses the actual correctness requirement.

Do not select volatile merely because it appears faster than synchronized. Do not select CAS merely because it is described as lock-free. Establish correctness first, then evaluate the workload and performance characteristics.

## **3. Java Memory Model — Safe-publication relationship map**

```mermaid
flowchart LR
    init["Initialization writes"] --> volatileWrite["Volatile write"]
    init --> unlock["Monitor unlock"]
    init --> start["Thread.start"]
    init --> insert["Concurrent queue insertion"]
    init --> submit["Executor task submission"]
    init --> classInit["Successful class initialization"]
    volatileWrite --> volatileRead["Subsequent volatile read"] --> observed["Safely observable initialized state"]
    unlock --> lock["Subsequent same-monitor lock"] --> observed
    start --> run["Started thread actions"] --> observed
    insert --> access["Consumer access"] --> observed
    submit --> task["Task execution"] --> observed
    classInit --> active["Subsequent active use"] --> observed
```

The exact relationship depends on the applicable language rule or API memory-consistency contract.

## **4. VarHandle memory-ordering cheat sheet**

| Access mode      | Atomic access              | Ordering strength                  | Typical application               |
| ---------------- | -------------------------- | ---------------------------------- | --------------------------------- |
| Plain            | Type-dependent             | Ordinary access                    | Thread-confined state             |
| Opaque           | Yes for supported accesses | Coherent, minimal ordering         | Specialized concurrent algorithms |
| Acquire          | Yes                        | Orders subsequent accesses         | Consumer-side publication         |
| Release          | Yes                        | Orders preceding accesses          | Producer-side publication         |
| Volatile         | Yes                        | Volatile synchronization semantics | General shared-state publication  |
| CAS              | Atomic conditional update  | Method-specific                    | Conditional state transitions     |
| Atomic getAndAdd | Atomic read-modify-write   | Method-specific                    | Counters and sequences            |

VarHandle also provides acquire, release and plain variants of certain atomic operations. Their precise contracts must be checked before using them.

For normal enterprise application code, AtomicInteger, AtomicLong, AtomicReference and established concurrent collections are usually preferable to custom VarHandle algorithms.

### **Specification versus hardware**

| Concept               | Java guarantee                              | Hardware/JVM implementation                                        |
| --------------------- | ------------------------------------------- | ------------------------------------------------------------------ |
| Volatile ordering     | JMM-defined                                 | Architecture-dependent                                             |
| Release/acquire       | API-defined ordering                        | May use barriers or ordered instructions                           |
| CAS                   | Atomic conditional update                   | May use hardware atomic primitives or another valid implementation |
| Cache coherence       | Not the complete JMM                        | Hardware protocol                                                  |
| Compiler optimization | Must preserve permitted observable behavior | JIT-dependent                                                      |
| Lock implementation   | API-defined ownership semantics             | Runtime-specific                                                   |

Avoid explaining volatile as simply “flushing CPU caches to main memory.” That description is not a portable or sufficiently accurate model.

## **5. Concurrency mechanism selection decision tree**

```mermaid
flowchart TD
    start["Identify shared state and invariant"] --> eliminate{"Can mutable sharing be eliminated?"}
    eliminate -->|Yes| confined["Immutable state or thread confinement"]
    eliminate -->|No| independent{"Independent atomic value?"}
    independent -->|Yes| atomic["AtomicInteger or AtomicLong"]
    independent -->|No| snapshot{"Read-heavy aggregate with replacement updates?"}
    snapshot -->|Yes| immutable["Volatile immutable snapshot"]
    snapshot -->|No| conditional{"Concurrent conditional updates required?"}
    conditional -->|Yes| cas["AtomicReference with CAS"]
    conditional -->|No| compound{"Need compound mutable invariant?"}
    compound -->|Yes| timed{"Timed or interruptible acquisition required?"}
    compound -->|No| review["Review domain-specific synchronization"]
    timed -->|Yes| reentrant["ReentrantLock"]
    timed -->|No| longReads{"Long concurrent reads and infrequent writes?"}
    longReads -->|Yes| readWrite["Evaluate ReentrantReadWriteLock"]
    longReads -->|No| monitor["Private synchronized monitor"]
    confined --> verify["Prove safety and liveness"]
    atomic --> verify
    immutable --> verify
    cas --> verify
    review --> verify
    reentrant --> verify
    readWrite --> verify
    monitor --> verify
    verify --> measure["Measure contention and performance"]
```

## **6. Java 17 versus Java 21 — Relevant concurrency distinctions**

| Feature                                          | Java 17        | Java 21                    |
| ------------------------------------------------ | -------------- | -------------------------- |
| Volatile JMM semantics                           | Supported      | Same fundamental semantics |
| Atomic classes                                   | Supported      | Supported                  |
| VarHandle                                        | Supported      | Supported                  |
| ReentrantLock                                    | Supported      | Supported                  |
| ReentrantReadWriteLock                           | Supported      | Supported                  |
| StampedLock                                      | Supported      | Supported                  |
| Virtual threads                                  | Not standard   | Finalized                  |
| Structured concurrency                           | Not standard   | Preview                    |
| ScopedValue                                      | Not standard   | Preview                    |
| ExecutorService AutoCloseable                    | No             | Yes                        |
| Intrinsic-monitor-related virtual-thread pinning | Not applicable | Relevant                   |

All core examples in this batch use Java 17-compatible language and concurrency APIs, excluding external Spring and Micrometer dependencies whose versions must be selected separately.

Java 21 virtual threads do not change the fundamental correctness requirements for:

- Volatile publication.
- Atomic updates.
- Shared mutable state.
- Lock ownership.
- Read-write lock compatibility.
- Cooperative cancellation.

They primarily change the execution and resource-consumption model.

# **Batch 5 — Concurrency Testing Strategy**

## **1. Correctness testing versus performance testing**

| Tool                        | Primary objective                                | Suitable examples                      |
| --------------------------- | ------------------------------------------------ | -------------------------------------- |
| JUnit 5                     | Functional behavior and controlled interleavings | Lock cleanup, shutdown, version checks |
| JCStress                    | JMM outcomes and concurrency correctness         | Unsafe publication, volatile increment |
| JMH                         | Microbenchmark performance                       | AtomicLong versus LongAdder            |
| JFR                         | Runtime profiling and contention analysis        | Lock waits, thread parking             |
| Java Mission Control        | Recording analysis                               | Thread and latency investigation       |
| Representative load testing | End-to-end system behavior                       | Spring Boot throughput and p99 latency |

Passing a conventional multithreaded unit test does not prove that an implementation is JMM-correct.

## **2. JCStress example — Volatile increment lost update**

```java
import org.openjdk.jcstress.annotations.Actor;
import org.openjdk.jcstress.annotations.Arbiter;
import org.openjdk.jcstress.annotations.Expect;
import org.openjdk.jcstress.annotations.JCStressTest;
import org.openjdk.jcstress.annotations.Outcome;
import org.openjdk.jcstress.annotations.State;
import org.openjdk.jcstress.infra.results.I_Result;

@JCStressTest
@Outcome(
        id = "2",
        expect = Expect.ACCEPTABLE,
        desc = "Both increments observed"
)
@Outcome(
        id = "1",
        expect = Expect.ACCEPTABLE_INTERESTING,
        desc = "Lost update"
)
@State
public class VolatileIncrementStressTest {

    private volatile int count;

    @Actor
    public void actor1() {

        count++;
    }

    @Actor
    public void actor2() {

        count++;
    }

    @Arbiter
    public void observe(I_Result result) {

        result.r1 = count;
    }
}
```

### **Expected outcome classification**

| Final value | Classification         | Explanation                             |
| ----------- | ---------------------- | --------------------------------------- |
| 2           | Acceptable             | Both updates succeed                    |
| 1           | Acceptable interesting | Lost update permitted by implementation |
| Other       | Unexpected             | Investigate test or implementation      |

`ACCEPTABLE_INTERESTING` means permitted by the tested concurrency behavior, not acceptable for a business counter that requires exact increments.

The corrected AtomicInteger variant should classify 1 as forbidden.

## **3. JUnit 5 example — Verify explicit lock release after exception**

```java
import org.junit.jupiter.api.Test;

import java.util.concurrent.*;
import java.util.concurrent.locks.ReentrantLock;

import static org.junit.jupiter.api.Assertions.*;

class LockExceptionSafetyTest {

    @Test
    void lockIsReleasedAfterException()
            throws Exception {

        ReentrantLock lock = new ReentrantLock();

        assertThrows(
                IllegalStateException.class,
                () -> {

                    lock.lock();

                    try {

                        throw new IllegalStateException();

                    } finally {

                        lock.unlock();
                    }
                }
        );

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        try {

            Future<Boolean> acquired =
                    executor.submit(() -> {

                        if (!lock.tryLock(
                                1,
                                TimeUnit.SECONDS)) {

                            return false;
                        }

                        try {

                            return true;

                        } finally {

                            lock.unlock();
                        }
                    });

            assertTrue(
                    acquired.get(
                            3,
                            TimeUnit.SECONDS
                    )
            );

        } finally {

            executor.shutdownNow();

            executor.awaitTermination(
                    5,
                    TimeUnit.SECONDS
            );
        }
    }
}
```

The acquisition occurs on a different thread, avoiding a false-positive result caused by reentrant acquisition on the original owning thread.

The test uses bounded waits to avoid an indefinite test hang. Under severe scheduling delays, those bounds can still cause environmental test failures.

## **4. JMH example — AtomicLong versus LongAdder**

```java
import org.openjdk.jmh.annotations.*;

import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.LongAdder;

@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5)
@Measurement(iterations = 5)
@Fork(2)
@Threads(8)
public class CounterBenchmark {

    private final AtomicLong atomic =
            new AtomicLong();

    private final LongAdder adder =
            new LongAdder();

    @Benchmark
    public void atomicIncrement() {

        atomic.incrementAndGet();
    }

    @Benchmark
    public void adderIncrement() {

        adder.increment();
    }
}
```

This benchmark is designed to compare update throughput under shared-counter contention.

It does not compare:

- Exact snapshot-read semantics.
- Memory consumption.
- Tail latency.
- Different contention levels.
- Distributed counters.
- Complete application throughput.

A meaningful benchmark campaign should vary thread count, CPU quotas, read/write ratios and hardware architecture.

**No benchmark results are claimed here.**

Authoritative testing resources: [OpenJDK JCStress](https://openjdk.org/projects/code-tools/jcstress/?utm_source=chatgpt.com) and [OpenJDK JMH](https://openjdk.org/projects/code-tools/jmh/?utm_source=chatgpt.com).

# **Batch 5 — Production Incident Troubleshooting Playbook**

## **Scenario: Spring Boot application fails to terminate during deployment**

Illustrative symptoms:

```
Application shutdown initiated
Readiness changed to refusing traffic
Executor termination deadline exceeded
Several worker threads remain WAITING
Kubernetes termination grace period exhausted
```

### **Diagnostic workflow**

```mermaid
flowchart TD
    deadline["Application shutdown exceeds deadline"] --> logs["Inspect lifecycle and executor logs"]
    logs --> dumps["Capture thread dumps"]
    dumps --> blocked{"Worker blocked on queue or condition?"}
    blocked -->|Yes| signals["Check interruption and shutdown signaling"]
    blocked -->|No| io{"Worker blocked on network or database?"}
    io -->|Yes| cancel["Check I/O deadlines and cancellation"]
    io -->|No| lock{"Worker waiting for lock?"}
    lock -->|Yes| owner["Inspect lock owner and acquisition policy"]
    lock -->|No| cpu["Inspect CPU loops and task dependencies"]
    signals --> work["Identify unfinished accepted work"]
    cancel --> work
    owner --> work
    cpu --> work
    work --> correct["Correct cancellation and drain protocol"]
    correct --> test["Test bounded shutdown and recovery"]
```

### **Diagnostic commands**

```
jcmd <pid> Thread.print -l
```

```
jcmd <pid> JFR.start \
  name=shutdown-investigation \
  settings=profile \
  duration=30s \
  filename=/tmp/shutdown-investigation.jfr
```

```
jfr print \
  --events jdk.ThreadPark,jdk.JavaMonitorEnter,jdk.JavaMonitorWait \
  /tmp/shutdown-investigation.jfr
```

For Java 21 virtual-thread-aware thread dumps:

```
jcmd <pid> Thread.dump_to_file \
  -format=json \
  /tmp/thread-dump.json
```

Check the actual JDK's supported command syntax and event configuration before running production diagnostics.

### **Diagnostic interpretation**

| Observation                                           | Possible cause                             |
| ----------------------------------------------------- | ------------------------------------------ |
| Worker waiting in BlockingQueue.take()                | Missing interruption or termination signal |
| Worker repeatedly ignores InterruptedException        | Broken cooperative cancellation            |
| Threads parked in ReentrantLock acquisition           | Contention or leaked explicit lock         |
| Thread waiting for write lock while holding read lock | Unsupported lock upgrade                   |
| Workers blocked in socket operations                  | Missing I/O timeout or cancellation        |
| Executor queue remains populated                      | Incomplete draining protocol               |
| CPU-bound worker never exits                          | Missing cancellation checks                |
| Configuration versions differ across replicas         | Distributed convergence issue              |

These observations identify investigation paths, not conclusive root causes.

# **Batch 5 — Principal Engineer Code Review Checklist**

### **Concurrency review readiness**

## **0/17**

Volatile is not being used as a substitute for compound atomicity.

Shared object references are safely published.

Published immutable objects are deeply immutable where required.

Readers capture one configuration snapshot per logical operation.

Concurrent writers cannot silently overwrite required updates.

Double-checked locking uses a volatile reference.

Static initialization avoids cyclic dependencies and uncontrolled remote I/O.

Array element accesses use appropriate synchronization semantics.

Workers support cooperative cancellation and interruption.

Blocking I/O has explicit operation-specific deadlines.

Executor queues and shutdown waiting periods are bounded.

Every successful explicit lock acquisition has a matching finally-based release.

Failed lock acquisition never triggers an unmatched unlock.

Read-to-write lock transitions release and revalidate.

Write-to-read downgrading preserves continuous ownership.

JVM-local synchronization is not mistaken for distributed consistency.

Concurrency correctness and performance are verified separately.

Reset checklist

# **Batch 5 — Final Interview Revision Cheat Sheet**

| Interview question                                    | One-line answer                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------------------ |
| Does volatile make count++ atomic?                    | No, it is a compound read-modify-write operation.                        |
| Does volatile make referenced objects thread-safe?    | No, subsequent object mutations need their own synchronization.          |
| Why does DCL need volatile?                           | To safely publish initialized state to readers bypassing the lock.       |
| Why is the holder idiom safe?                         | Java coordinates class initialization and its visibility guarantees.     |
| Are volatile array elements volatile?                 | No, only accesses to the array reference are volatile.                   |
| Does a shutdown flag unblock queue.take()?            | No, use interruption or another appropriate cancellation protocol.       |
| How do immutable snapshots preserve consistency?      | Publish one complete immutable aggregate and capture its reference once. |
| What is safe publication?                             | Making initialization writes safely observable by another thread.        |
| Why unlock in finally?                                | Explicit locks do not automatically release on exceptional completion.   |
| Can a read lock upgrade directly to write?            | Not with ReentrantReadWriteLock.                                         |
| Can a write lock downgrade to read?                   | Yes, acquire read ownership before releasing write ownership.            |
| Does safe publication guarantee future thread safety? | No, later shared mutations need protection.                              |
| Does CAS always guarantee wait-free execution?        | No, individual threads may repeatedly fail and retry.                    |
| Does volatile always require a particular CPU fence?  | No, implementation depends on JVM and hardware.                          |
| Does interruption forcibly terminate a thread?        | No, cancellation is cooperative.                                         |

# **Batch 5 — Completion Report**

### **Overall curriculum progress**

Batch 5 complete

# **50 / 150**

33.33% of the complete interview curriculum

Completed batches

# **5 / 15**

Remaining questions

# **100**

Mandatory technical sections

# **500**

Follow-up interview questions

# **50**

| Module                                     | Question range | Status        |
| ------------------------------------------ | -------------- | ------------- |
| Thread Fundamentals                        | Q001–Q008      | Complete      |
| Java Memory Model                          | Q009–Q020      | Complete      |
| Race Conditions and Atomicity              | Q021–Q030      | Complete      |
| synchronized and Intrinsic Locks           | Q031–Q040      | Complete      |
| volatile and Safe Publication              | Q041–Q048      | Complete      |
| Explicit Locks and Synchronizers           | Q049–Q060      | 2/12 complete |
| Atomic Classes and CAS                     | Q061–Q070      | Pending       |
| Deadlock, Livelock and Starvation          | Q071–Q078      | Pending       |
| Concurrent Collections                     | Q079–Q090      | Pending       |
| Executor Framework                         | Q091–Q102      | Pending       |
| Future and CompletableFuture               | Q103–Q114      | Pending       |
| ForkJoin and Parallel Streams              | Q115–Q122      | Pending       |
| ThreadLocal and Cancellation               | Q123–Q130      | Pending       |
| Virtual Threads and Structured Concurrency | Q131–Q140      | Pending       |
| Production Concurrency Engineering         | Q141–Q150      | Pending       |

## **Verification, assumptions and limitations**

All ten questions preserve the established master-index titles and numbering and include the ten mandatory technical sections. Architecture, sequence, component and data-flow diagrams are supplied as editable, standard fenced Mermaid source.

The Java examples, JMM proofs and interleavings have been reviewed conceptually, but the code has not been compiled or executed during this session. The JUnit, JCStress and JMH examples have not been run, and no empirical performance results are asserted.

Authoritative specification and API links are included without live retrieval. Version-sensitive Spring lifecycle settings, JVM diagnostics and implementation details should be validated against the actual dependency versions and JDK distribution before production adoption.

The Spring Boot executor sizes, queue capacities and shutdown deadlines are illustrative engineering choices rather than workload-derived settings. The application examples demonstrate concurrency mechanisms but do not constitute complete deployable production applications.

# **Next Batch — Q051–Q060**

## **Advanced Explicit Locks and Synchronizers**

| ID   | Upcoming interview question                                                                     |
| ---- | ----------------------------------------------------------------------------------------------- |
| Q051 | Why can re-entering a StampedLock cause self-deadlock?                                          |
| Q052 | Why must a StampedLock optimistic read be validated after reading shared fields?                |
| Q053 | Does a fair ReentrantLock guarantee starvation-free thread scheduling?                          |
| Q054 | How can timed tryLock() prevent indefinite lock acquisition without introducing other failures? |
| Q055 | Why use lockInterruptibly() instead of lock() in cancellable workflows?                         |
| Q056 | How does Condition improve coordination compared with a single monitor wait set?                |
| Q057 | How can incorrect Semaphore release logic silently increase the configured concurrency limit?   |
| Q058 | Why can CountDownLatch not be reset, and how can a missing countDown() block a workflow?        |
| Q059 | What happens to other CyclicBarrier participants when one participant times out?                |
| Q060 | When should Phaser be preferred over CountDownLatch and CyclicBarrier?                          |

Batch 6 will complete the explicit-locks and synchronizers module, covering optimistic reads, stamp conversion, fairness, bounded lock acquisition, interruption, condition queues, semaphore permit accounting, barrier failure propagation and dynamic multiphase coordination.

Continue — Batch 6: Advanced Locks and Synchronizers&#x20;