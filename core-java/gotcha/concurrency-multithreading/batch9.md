# **Batch 9 — Concurrent Collections, Nonblocking Queues and Backpressure**

**Java Multithreading and Concurrency — Top 150 Interview Gotchas**

This batch examines the concurrency contracts, Java Memory Model guarantees, internal algorithms and production trade-offs of Java concurrent collections.

The principal engineering distinction is that **a thread-safe collection protects its documented operations, not necessarily the business workflow, resource limits or distributed consistency requirements surrounding those operations.**

| Attribute          | Details                                        |
| ------------------ | ---------------------------------------------- |
| Batch              | 9 of 15                                        |
| Question range     | Q081–Q090                                      |
| Module             | Concurrent Collections                         |
| Java versions      | Java 17/21                                     |
| Interview level    | Senior / Staff / Principal Engineer            |
| Primary focus      | Concurrent algorithms, iteration, backpressure |
| Architecture scope | JVM-local and distributed systems              |
| Diagram format     | Standard editable fenced Mermaid               |

## **Batch 9 — Master Question Index**

| ID   | Original interview question                                                                       | Difficulty |
| ---- | ------------------------------------------------------------------------------------------------- | ---------- |
| Q081 | Why should computeIfAbsent() mapping functions be short and avoid recursive map updates?          | Expert     |
| Q082 | Why can a ConcurrentHashMap iterator observe only some concurrent modifications?                  | Advanced   |
| Q083 | When does CopyOnWriteArrayList become a serious allocation and performance bottleneck?            | Advanced   |
| Q084 | Why must iteration over Collections.synchronizedMap() still be externally synchronized?           | Advanced   |
| Q085 | Why is ConcurrentLinkedQueue.size() unsuitable for strict admission control?                      | Expert     |
| Q086 | How do BlockingQueue offer(), put(), poll(), and take() affect backpressure?                      | Advanced   |
| Q087 | How do ArrayBlockingQueue and LinkedBlockingQueue differ in capacity, allocation, and contention? | Expert     |
| Q088 | Why does PriorityBlockingQueue not provide bounded producer backpressure?                         | Advanced   |
| Q089 | How can a SynchronousQueue contain no elements yet transfer data between threads?                 | Expert     |
| Q090 | When should ConcurrentSkipListMap be preferred over ConcurrentHashMap?                            | Expert     |

## **Foundational concurrency contracts**

| Contract                          | Meaning                                                                 | Representative collection   |
| --------------------------------- | ----------------------------------------------------------------------- | --------------------------- |
| Atomic per-key operation          | An individual key transition is atomic                                  | ConcurrentHashMap           |
| Weakly consistent traversal       | Iteration can overlap modifications without providing a global snapshot | ConcurrentHashMap           |
| Snapshot traversal                | Iterator retains the collection structure captured at creation          | CopyOnWriteArrayList        |
| Externally synchronized traversal | Caller must hold the documented monitor throughout iteration            | Collections.synchronizedMap |
| Nonblocking FIFO                  | Concurrent queue operations use nonblocking coordination                | ConcurrentLinkedQueue       |
| Bounded blocking queue            | Admission can wait or fail when capacity is exhausted                   | ArrayBlockingQueue          |
| Priority-based retrieval          | Removal follows priority rather than insertion order                    | PriorityBlockingQueue       |
| Synchronous handoff               | Producer transfers directly to a consumer                               | SynchronousQueue            |
| Concurrent ordered map            | Sorted keys and navigable range operations                              | ConcurrentSkipListMap       |

Throughout this batch, public Java API guarantees are distinguished from OpenJDK implementation details. Internal fields, thresholds and algorithms are not portable application contracts.

# **Q081. Why should computeIfAbsent() mapping functions be short and avoid recursive map updates?**

| Attribute          | Details                                                   |
| ------------------ | --------------------------------------------------------- |
| Topic              | ConcurrentHashMap atomic computation and bin coordination |
| Difficulty         | Expert                                                    |
| Interview level    | Staff / Principal                                         |
| Question type      | Code Review / JVM Internals / Architecture                |
| Java version       | Java 17/21                                                |
| Interview priority | Critical                                                  |

## **1. Interview Answer — 60 Seconds**

ConcurrentHashMap.computeIfAbsent atomically computes and installs a value when the key is absent. However, its mapping function executes within the map's internal computation-coordination protocol, which can delay competing updates.

In modern OpenJDK implementations, empty-bin computations may use a ReservationNode, while occupied-bin computations can involve synchronization on the bin head. Consequently, a slow database call or recursive map update can introduce contention, dependency cycles or IllegalStateException for detectable recursive computations.

The mapping function should therefore be short, deterministic where practical and must not modify the same map.

For expensive I/O, I prefer a dedicated asynchronous cache or a single-flight design that atomically installs a promise but executes the actual loading outside map coordination, with bounded concurrency, deadlines and failure cleanup.

## **2. The Gotcha**

A common misconception is that ConcurrentHashMap provides completely independent computation for every distinct key.

```
cache.computeIfAbsent(
        customerId,
        repository::loadCustomer
);
```

Different keys can hash into the same bin. A long-running mapping function can therefore delay updates involving other keys.

The second misconception is that recursive computation is safe because Java intrinsic monitors are reentrant.

Reentrancy does not resolve logical recursion or a computation waiting for its own result.

| Incorrect assumption                              | Actual behavior                                                |
| ------------------------------------------------- | -------------------------------------------------------------- |
| Every key has an independent lock                 | Multiple keys can share a bin                                  |
| Mapping functions execute without coordination    | Competing updates may be blocked                               |
| Recursive computation is safe                     | Detectable recursive updates may throw                         |
| Mapping function executes exactly once forever    | It may execute again after removal or unsuccessful computation |
| Mapping functions can update other entries freely | The API prohibits modifying the map during computation         |

## **3. Problematic Java Code**

### **Problem A — Recursive computation of the same key**

```
import java.util.concurrent.ConcurrentHashMap;

public final class RecursiveComputeDemo {

    private final ConcurrentHashMap<String, String> cache =
            new ConcurrentHashMap<>();

    public String load(String key) {

        return cache.computeIfAbsent(
                key,
                k -> load(k)
        );
    }

    public static void main(String[] args) {

        var demo = new RecursiveComputeDemo();

        try {

            System.out.println(demo.load("orders"));

        } catch (IllegalStateException e) {

            System.out.println(
                    e.getClass().getSimpleName()
            );
        }
    }
}
```

### **Problem B — Expensive work inside map coordination**

```
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Function;

public final class BlockingMappingFunction {

    private final ConcurrentHashMap<String, String> cache =
            new ConcurrentHashMap<>();

    private final Function<String, String> remoteLoader;

    public BlockingMappingFunction(
            Function<String, String> remoteLoader) {

        this.remoteLoader = remoteLoader;
    }

    public String get(String key) {

        return cache.computeIfAbsent(
                key,
                remoteLoader
        );
    }
}
```

The second implementation is not inherently a data race. Its primary problem is potentially unbounded execution time inside the map's coordination path.

## **4. Possible Output or Failure Scenario**

For Problem A, the expected OpenJDK 17/21 behavior for this specific recursive empty-map computation is:

```
IllegalStateException
```

A typical implementation-specific exception message is:

```
Recursive update
```

The public API permits IllegalStateException when a recursive update is detectably incompatible with completion. Do not assume that every possible recursive dependency will be detected.

### **ReservationNode recursion**

### **Colliding keys and slow computations**

The degree of interference depends on the map state, key distribution and implementation path.

## **5. Corrected Java Code**

### **Solution A — Keep mapping functions computationally small**

```
import java.util.concurrent.ConcurrentHashMap;

public final class MetadataRegistry {

    public record Metadata(
            String name,
            int version
    ) {}

    private final ConcurrentHashMap<String, Metadata> cache =
            new ConcurrentHashMap<>();

    public Metadata get(String key) {

        return cache.computeIfAbsent(
                key,
                k -> new Metadata(k, 1)
        );
    }

    public static void main(String[] args) {

        var registry = new MetadataRegistry();

        System.out.println(registry.get("orders"));
        System.out.println(registry.get("orders"));
    }
}
```

Expected output:

```
Metadata[name=orders, version=1]
Metadata[name=orders, version=1]
```

### **Solution B — Bounded asynchronous single-flight loading**

The following design coalesces overlapping requests for the same key without performing remote loading inside a ConcurrentHashMap mapping function.

```
import java.util.Objects;
import java.util.concurrent.*;

public final class BoundedSingleFlight<K, V> {

    @FunctionalInterface
    public interface Loader<K, V> {

        V load(K key) throws Exception;
    }

    private final ConcurrentHashMap<K, CompletableFuture<V>>
            inFlight = new ConcurrentHashMap<>();

    private final Semaphore admission;

    private final Executor executor;

    private final Loader<K, V> loader;

    public BoundedSingleFlight(
            int maxConcurrentLoads,
            Executor executor,
            Loader<K, V> loader) {

        if (maxConcurrentLoads <= 0) {

            throw new IllegalArgumentException(
                    "Positive capacity required"
            );
        }

        this.admission =
                new Semaphore(maxConcurrentLoads);

        this.executor = Objects.requireNonNull(executor);

        this.loader = Objects.requireNonNull(loader);
    }

    public CompletableFuture<V> load(K key) {

        Objects.requireNonNull(key);

        CompletableFuture<V> existing =
                inFlight.get(key);

        if (existing != null) {

            return existing.copy();
        }

        if (!admission.tryAcquire()) {

            existing = inFlight.get(key);

            if (existing != null) {

                return existing.copy();
            }

            return CompletableFuture.failedFuture(
                    new RejectedExecutionException(
                            "Load capacity exhausted"
                    )
            );
        }

        CompletableFuture<V> candidate =
                new CompletableFuture<>();

        existing = inFlight.putIfAbsent(
                key,
                candidate
        );

        if (existing != null) {

            admission.release();

            return existing.copy();
        }

        try {

            executor.execute(
                    () -> executeLoad(key, candidate)
            );

        } catch (RuntimeException e) {

            cleanup(key, candidate);

            candidate.completeExceptionally(e);

        } catch (Error e) {

            cleanup(key, candidate);

            candidate.completeExceptionally(e);

            throw e;
        }

        return candidate.copy();
    }

    private void executeLoad(
            K key,
            CompletableFuture<V> candidate) {

        V value = null;

        Throwable failure = null;

        try {

            value = Objects.requireNonNull(
                    loader.load(key)
            );

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

            failure = e;

        } catch (Throwable e) {

            failure = e;

        } finally {

            cleanup(key, candidate);
        }

        if (failure == null) {

            candidate.complete(value);

        } else {

            candidate.completeExceptionally(failure);

            if (failure instanceof Error error) {

                throw error;
            }
        }
    }

    private void cleanup(
            K key,
            CompletableFuture<V> candidate) {

        inFlight.remove(key, candidate);

        admission.release();
    }
}
```

Example:

```
var executor = Executors.newFixedThreadPool(4);

try {

    var loader = new BoundedSingleFlight<String, String>(
            16,
            executor,
            key -> "customer:" + key
    );

    System.out.println(
            loader.load("1001")
                    .get(2, TimeUnit.SECONDS)
    );

} finally {

    executor.shutdownNow();
}
```

Expected output under normal execution:

```
customer:1001
```

### **Explicit design contracts**

This implementation assumes:

- The executor either executes accepted tasks once or reports rejection.
- Accepted tasks are not silently discarded during shutdown.
- The loader enforces its own I/O deadlines.
- Loaders do not synchronously depend on their own in-flight computation.
- A caller timing out does not automatically cancel the shared load.

Cleanup occurs before future completion so arbitrary dependent completion callbacks do not retain an admission permit.

This creates a small interval in which another load for the same key can begin after the previous loader has returned but before its future is completed. The implementation coalesces active loads; it is not a persistent cache or an exactly-once initialization mechanism.

A production cache library is preferable when expiration, refresh, eviction and lifecycle management are required.

## **6. Why the Solution Works — OpenJDK Internals and JMM Proof**

### **Simplified computeIfAbsent algorithm**

This is conceptual OpenJDK behavior, not verbatim source code.

### **Internal coordination structures**

| Structure           | Implementation responsibility                           |
| ------------------- | ------------------------------------------------------- |
| `ReservationNode`   | Temporarily represents certain in-progress computations |
| `Node`              | Ordinary key-value entry                                |
| `TreeBin`           | Coordinates tree-structured collision bins              |
| `ForwardingNode`    | Redirects operations during resizing                    |
| CAS                 | Installs certain nodes or reservations atomically       |
| Bin synchronization | Coordinates updates involving occupied bins             |

The Java API does not require these specific structures.

### **Single-flight linearization**

For a particular key, successful:

```
inFlight.putIfAbsent(key, candidate)
```

establishes which candidate owns the current registered loading operation.

Competing callers observing that candidate receive dependent futures rather than starting additional work.

The expensive loader runs after the map operation has completed.

### **JMM publication proof**

Let `V` be the loaded object.

\\[ Initialize(V) \xrightarrow{po} Complete(F,V) \xrightarrow{hb} SuccessfulGet(F) \xrightarrow{po} Read(V) \\]

The future's memory-consistency contract safely publishes the computation's preceding actions to the thread retrieving its result.

For values stored directly in ConcurrentHashMap:

\\[ Initialize(V) \xrightarrow{po} MapUpdate(K,V) \xrightarrow{hb} Get(K)=V \\]

Neither mechanism automatically protects subsequent mutable-object updates.

### **Complexity**

| Operation                           | Typical cost                         |
| ----------------------------------- | ------------------------------------ |
| Existing-key lookup                 | Expected O(1)                        |
| Conditional registration            | Expected amortized O(1)              |
| Mapping computation                 | Application-dependent                |
| Concurrent distinct-key load memory | O(b), where b is the admission bound |
| Dependent caller futures            | O(number of attached callers)        |

Bounding active loads does not automatically bound the number of callers waiting on those loads.

## **7. Production Considerations and Trade-offs**

### **Recommended Spring Boot cache architecture**

Prefer a mature cache implementation such as Caffeine when requirements include:

- Maximum cache size and expiration.
- Asynchronous loading and refresh.
- Cache statistics.
- Concurrent request coalescing.
- Eviction and memory management.

### **Failure modes**

| Failure                       | Mitigation                                                             |
| ----------------------------- | ---------------------------------------------------------------------- |
| Slow loader                   | Connect, read and overall deadlines                                    |
| Cache stampede                | Single-flight loading                                                  |
| Excessive distinct-key misses | Bounded admission                                                      |
| Recursive loader dependency   | Acyclic dependency design                                              |
| Executor saturation           | Explicit rejection policy                                              |
| Stale cached data             | Versioning, TTL or invalidation                                        |
| Failed computation            | Exceptional completion and cleanup                                     |
| Distributed duplicate loads   | Accept bounded duplication or coordinate through authoritative storage |

A local single-flight cache does not prevent duplicate loading across Kubernetes replicas.

## **8. Follow-up Interview Questions**

**Question 1:** Does computeIfAbsent guarantee the mapping function is invoked only once during the application's lifetime?

**Answer:** No. A later invocation may compute again if the mapping was removed, the earlier function returned null or the earlier computation failed.

**Question 2:** Can a mapping function safely modify another key in the same ConcurrentHashMap?

**Answer:** The documented contract prohibits modifying the map during computation. Different keys may also share bins or introduce dependency cycles.

**Question 3:** Does returning a CompletableFuture from computeIfAbsent automatically make loading asynchronous?

**Answer:** No. The work that constructs the future still executes inside the mapping function unless explicitly scheduled elsewhere.

## **9. Key Takeaway**

**Use computeIfAbsent for short atomic initialization, not as a general-purpose execution boundary for slow or recursively dependent business operations.**

## **10. Authoritative References**

- [Java 17 ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)
- [Java 21 ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)
- [OpenJDK 21 ConcurrentHashMap source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com)
- [CompletableFuture API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html?utm_source=chatgpt.com)
- [Caffeine documentation](https://github.com/ben-manes/caffeine/wiki?utm_source=chatgpt.com)

# **Q082. Why can a ConcurrentHashMap iterator observe only some concurrent modifications?**

| Attribute          | Details                                              |
| ------------------ | ---------------------------------------------------- |
| Topic              | Weakly consistent iteration and snapshot consistency |
| Difficulty         | Advanced                                             |
| Interview level    | Senior / Staff / Principal                           |
| Question type      | Conceptual / Code Review                             |
| Java version       | Java 17/21                                           |
| Interview priority | Critical                                             |

## **1. Interview Answer — 60 Seconds**

ConcurrentHashMap iterators are weakly consistent rather than fail-fast or snapshot-based. They can traverse the collection while other threads insert, update or remove entries without requiring an external traversal lock.

The iterator may reflect modifications occurring after its creation, but it is not required to reflect every concurrent modification. Consequently, the entries returned by a traversal do not necessarily represent the entire map at one instant.

This is an intentional scalability trade-off that avoids globally locking the map during iteration.

Weakly consistent traversal is suitable for approximate monitoring, diagnostics and independent per-entry processing. It is unsuitable for business operations requiring a coherent aggregate snapshot, such as financial reconciliation. For those requirements, I use immutable aggregate publication, coordinated locking or an authoritative database snapshot.

## **2. The Gotcha**

Developers often confuse three different iterator consistency models.

| Iterator model    | Representative collection | Concurrent modification behavior          |
| ----------------- | ------------------------- | ----------------------------------------- |
| Fail-fast         | HashMap, ArrayList        | May throw ConcurrentModificationException |
| Weakly consistent | ConcurrentHashMap         | May reflect some concurrent modifications |
| Snapshot          | CopyOnWriteArrayList      | Traverses the captured array structure    |

Fail-fast behavior is best-effort bug detection, not a thread-safety mechanism.

Weak consistency does not mean random memory corruption. Each returned mapping follows the collection's applicable concurrency contract, but the traversal as a whole is not an atomic snapshot.

## **3. Problematic Java Code**

```
import java.util.concurrent.ConcurrentHashMap;

public final class InconsistentAccountReport {

    private final ConcurrentHashMap<String, Long> balances =
            new ConcurrentHashMap<>();

    public InconsistentAccountReport() {

        balances.put("A", 1_000L);
        balances.put("B", 1_000L);
    }

    public synchronized void transfer(long amount) {

        balances.compute(
                "A",
                (key, value) -> value - amount
        );

        balances.compute(
                "B",
                (key, value) -> value + amount
        );
    }

    public long totalBalance() {

        long total = 0;

        for (long balance : balances.values()) {

            total += balance;
        }

        return total;
    }
}
```

Assume valid positive transfer amounts and sufficient funds.

Although transfers are serialized against other transfers, the reporting method does not acquire the transfer monitor.

The map's per-key atomicity cannot preserve a cross-key reporting invariant.

## **4. Possible Output or Failure Scenario**

Initial state:

```
A = 1000
B = 1000
Total = 2000
```

Transfer 100 from A to B.

| Step | Transfer thread  | Reporting thread        |
| ---- | ---------------- | ----------------------- |
| 1    | —                | Reads A = 1000          |
| 2    | Updates A = 900  | —                       |
| 3    | Updates B = 1100 | —                       |
| 4    | —                | Reads B = 1100          |
| 5    | —                | Calculates total = 2100 |

Possible totals for this one-transfer example include:

```
1900
2000
2100
```

These outcomes depend on traversal order and thread interleaving.

The report combines values from different logical versions.

## **5. Corrected Java Code**

### **Solution — Publish an immutable aggregate**

```
import java.util.concurrent.atomic.AtomicReference;

public final class ConsistentAccountReport {

    public record Balances(
            long accountA,
            long accountB
    ) {

        public Balances {

            if (accountA < 0 || accountB < 0) {

                throw new IllegalArgumentException(
                        "Negative balance"
                );
            }
        }

        public long total() {

            return Math.addExact(accountA, accountB);
        }
    }

    private final AtomicReference<Balances> state =
            new AtomicReference<>(
                    new Balances(1_000, 1_000)
            );

    public boolean transfer(long amount) {

        if (amount <= 0) {

            throw new IllegalArgumentException();
        }

        for (;;) {

            Balances current = state.get();

            if (current.accountA() < amount) {

                return false;
            }

            Balances next = new Balances(
                    current.accountA() - amount,
                    Math.addExact(
                            current.accountB(),
                            amount
                    )
            );

            if (state.compareAndSet(current, next)) {

                return true;
            }
        }
    }

    public Balances snapshot() {

        return state.get();
    }

    public static void main(String[] args)
            throws InterruptedException {

        var accounts = new ConsistentAccountReport();

        Thread transfer = new Thread(
                () -> accounts.transfer(100)
        );

        transfer.start();

        System.out.println(
                accounts.snapshot().total()
        );

        transfer.join();

        System.out.println(
                accounts.snapshot()
        );

        System.out.println(
                accounts.snapshot().total()
        );
    }
}
```

Expected output:

```
2000
Balances[accountA=900, accountB=1100]
2000
```

The first snapshot can contain either the old or new balances, but its total is always 2000.

For a large aggregate, copying an entire immutable map on every update may be too expensive. A common read-write lock or database snapshot may be more appropriate.

## **6. Why the Solution Works — Snapshot Semantics and JMM**

### **Weakly consistent traversal**

Modern OpenJDK ConcurrentHashMap uses traversal machinery that can follow table structures during concurrent resizing.

Relevant implementation structures include:

- `Traverser`
- `BaseIterator`
- `TableStack`
- `ForwardingNode`

A traverser can follow a forwarding node into a replacement table while retaining enough traversal state to continue processing the original table structure.

This mechanism supports concurrent traversal, not snapshot isolation.

### **Formal distinction**

Let \\(M(t)\\) represent the complete map at time \\(t\\).

A linearizable snapshot would require some instant \\(t^\*\\) during the snapshot operation such that:

\\[ Snapshot=M(t^\*) \\]

Weakly consistent iteration does not provide this guarantee.

### **Immutable aggregate invariant**

For every successful transfer:

\\[ A'=A-x \\]

\\[ B'=B+x \\]

Therefore:

\\[ A'+B'=A+B \\]

Both fields become visible through one atomic reference transition.

### **JMM proof**

\\[ Construct(S\_{new}) \xrightarrow{po} CAS(S\_{new}) \xrightarrow{sw} ReadReference(S\_{new}) \xrightarrow{po} ReadFields \\]

The reader captures one reference and reads only that immutable version.

It cannot combine fields from two separately published versions.

### **Important snapshot misconception**

```
Map.copyOf(concurrentMap);
```

This creates an unmodifiable copy, but copying a concurrently changing map does not automatically create a point-in-time snapshot of the source.

Immutability of the result and consistency of the capture are separate properties.

## **7. Production Considerations and Trade-offs**

### **Choose consistency according to the business requirement**

| Use case                        | Weak traversal acceptable? |
| ------------------------------- | -------------------------- |
| Approximate cache statistics    | Yes                        |
| Debugging active sessions       | Usually                    |
| Best-effort housekeeping        | Usually, with idempotency  |
| Financial reconciliation        | No                         |
| Strict inventory reconciliation | No                         |
| Atomic configuration export     | No                         |
| Exact billing calculation       | No                         |

### **Distributed reporting architecture**

For PostgreSQL, a single SQL aggregate statement can operate over its statement snapshot. When several queries must share a consistent view, an appropriate transaction isolation level such as REPEATABLE READ may be required.

Do not assume that independently executed queries under READ COMMITTED share the same snapshot.

## **8. Follow-up Interview Questions**

**Question 1:** Can ConcurrentHashMap iteration throw ConcurrentModificationException because another thread inserts an entry?

**Answer:** Its iterators are designed not to throw ConcurrentModificationException for concurrent map modifications.

**Question 2:** Does synchronizing on a ConcurrentHashMap instance make its iteration atomic?

**Answer:** Not by itself. Ordinary map updates do not automatically acquire that external monitor. Every relevant participant must follow the same synchronization protocol.

**Question 3:** Is a parallel ConcurrentHashMap reduction an atomic snapshot?

**Answer:** No. Concurrent bulk operations do not generally provide atomicity with respect to the map as a whole.

## **9. Key Takeaway**

**Weakly consistent iteration provides safe concurrent traversal, not a coherent point-in-time business snapshot.**

## **10. Authoritative References**

- [ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)
- [OpenJDK 21 ConcurrentHashMap source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com)
- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)

# **Q083. When does CopyOnWriteArrayList become a serious allocation and performance bottleneck?**

| Attribute          | Details                                               |
| ------------------ | ----------------------------------------------------- |
| Topic              | Copy-on-write algorithms and allocation amplification |
| Difficulty         | Advanced                                              |
| Interview level    | Staff / Principal                                     |
| Question type      | Performance / JVM Internals                           |
| Java version       | Java 17/21                                            |
| Interview priority | Very High                                             |

## **1. Interview Answer — 60 Seconds**

CopyOnWriteArrayList optimizes read-heavy workloads by publishing replacement backing arrays whenever a structural modification requires a change. Readers and iterators can access stable arrays without acquiring the writer's lock.

This makes it particularly useful for small listener registries and collections that are traversed frequently but modified rarely.

The trade-off is write amplification. Adding or removing an element generally requires allocating and copying an array proportional to the collection size. Repeated modifications can therefore generate quadratic aggregate copying, high allocation rates and additional garbage-collection pressure.

Long-lived iterators can also retain historical arrays and references to removed elements.

I avoid CopyOnWriteArrayList for frequently updated transaction buffers, queues or large mutable collections, choosing a collection whose update and consistency semantics match the workload.

## **2. The Gotcha**

```
List<Event> events =
        new CopyOnWriteArrayList<>();
```

Thread safety does not make this an appropriate high-throughput event buffer.

Copy-on-write shifts synchronization and allocation costs from readers to writers.

| Operation         | Typical cost |
| ----------------- | ------------ |
| Indexed get       | O(1)         |
| Iterator creation | O(1)         |
| Full traversal    | O(n)         |
| Append            | O(n)         |
| Removal           | O(n)         |
| Search            | O(n)         |
| Bulk append       | O(n + m)     |

Some no-op modifications can avoid allocating a replacement array. The table describes ordinary modifications that actually change the collection.

## **3. Problematic Java Code**

```
import java.util.concurrent.CopyOnWriteArrayList;

public final class WriteHeavyEventBuffer {

    private final CopyOnWriteArrayList<String> events =
            new CopyOnWriteArrayList<>();

    public void publish(String event) {

        events.add(event);
    }

    public int size() {

        return events.size();
    }

    public static void main(String[] args) {

        var buffer = new WriteHeavyEventBuffer();

        for (int i = 0; i < 10_000; i++) {

            buffer.publish("event-" + i);
        }

        System.out.println(buffer.size());
    }
}
```

Expected functional output:

```
10000
```

The problem is algorithmic cost, not incorrect output.

## **4. Possible Output or Failure Scenario**

For \\(n\\) sequential appends starting with an empty list, the number of existing references copied is approximately:

\\[ C(n)=\sum\_{i=0}^{n-1}i \\]

\\[ C(n)=\frac{n(n-1)}{2} \\]

Therefore:

\\[ C(n)\in\Theta(n^2) \\]

### **Theoretical reference-copy amplification**

| Appends | Existing references copied | Copy payload at 4 bytes/reference |
| ------- | -------------------------- | --------------------------------- |
| 1,000   | 499,500                    | 2.00 MB                           |
| 10,000  | 49,995,000                 | 199.98 MB                         |
| 50,000  | 1,249,975,000              | 5.00 GB                           |
| 100,000 | 4,999,950,000              | 20.00 GB                          |

These are calculated cumulative reference-copy volumes, not measured heap usage or actual benchmark results.

The calculation assumes four-byte references, as commonly found with compressed ordinary object pointers. Eight-byte references would approximately double the reference-copy payload.

It excludes array headers, newly inserted references, alignment, element allocation and GC overhead.

0 GB6 GB12 GB18 GB24 GB1K10K50K100K

## **5. Corrected Java Code**

### **Solution A — Use a bounded queue for event buffering**

```
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.TimeUnit;

public final class BoundedEventBuffer {

    private final ArrayBlockingQueue<String> events;

    public BoundedEventBuffer(int capacity) {

        events = new ArrayBlockingQueue<>(capacity);
    }

    public boolean publish(String event)
            throws InterruptedException {

        return events.offer(
                event,
                100,
                TimeUnit.MILLISECONDS
        );
    }

    public String consume()
            throws InterruptedException {

        return events.take();
    }

    public static void main(String[] args)
            throws InterruptedException {

        var buffer = new BoundedEventBuffer(2);

        System.out.println(buffer.publish("A"));
        System.out.println(buffer.publish("B"));
        System.out.println(buffer.publish("C"));

        System.out.println(buffer.consume());
        System.out.println(buffer.consume());
    }
}
```

Expected output without interruption:

```
true
true
false
A
B
```

The corrected implementation intentionally changes the abstraction from an accumulating list to a bounded producer-consumer queue.

### **Solution B — Appropriate CopyOnWriteArrayList usage**

```
import java.util.Objects;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.Consumer;

public final class ListenerRegistry {

    private final CopyOnWriteArrayList<Consumer<String>>
            listeners = new CopyOnWriteArrayList<>();

    public boolean register(Consumer<String> listener) {

        return listeners.addIfAbsent(
                Objects.requireNonNull(listener)
        );
    }

    public boolean unregister(Consumer<String> listener) {

        return listeners.remove(listener);
    }

    public void publish(String event) {

        for (Consumer<String> listener : listeners) {

            listener.accept(event);
        }
    }

    public static void main(String[] args) {

        var registry = new ListenerRegistry();

        registry.register(
                value -> System.out.println("L1: " + value)
        );

        registry.register(
                value -> System.out.println("L2: " + value)
        );

        registry.publish("ORDER_CREATED");
    }
}
```

Expected output:

```
L1: ORDER_CREATED
L2: ORDER_CREATED
```

The example assumes trusted, nonthrowing listeners. Production notification systems must define exception isolation, ordering and callback execution policies.

## **6. Why the Solution Works — OpenJDK Internals**

CopyOnWriteArrayList uses a volatile backing-array reference.

Modern OpenJDK implementations coordinate writers through an internal lock and publish replacement arrays.

### **Conceptual write path**

```
// Simplified pseudocode.

synchronized (internalLock) {

    Object[] current = getArray();

    Object[] next =
            copyWithAdditionalCapacity(current);

    next[current.length] = newElement;

    setArray(next);
}
```

The exact internal locking mechanism is implementation-specific.

### **JMM proof**

\\[ Initialize(Array\_{new}) \xrightarrow{po} VolatileWrite(ArrayRef) \xrightarrow{sw} VolatileRead(ArrayRef) \xrightarrow{po} Read(Array\_{new}) \\]

The reader sees the initialized array published through the volatile reference.

### **Snapshot iterator demonstration**

```
import java.util.concurrent.CopyOnWriteArrayList;

public class SnapshotIteratorDemo {

    public static void main(String[] args) {

        var list =
                new CopyOnWriteArrayList<String>();

        list.add("A");
        list.add("B");

        var iterator = list.iterator();

        list.add("C");

        iterator.forEachRemaining(
                System.out::println
        );

        System.out.println(list);
    }
}
```

Deterministic output:

```
A
B
[A, B, C]
```

### **Snapshot does not imply deep immutability**

If the array contains mutable objects, the iterator retains references to those objects, not independent immutable copies.

Concurrent mutation of an element requires its own synchronization protocol.

### **Historical-array retention**

An iterator can retain an older backing array after the collection publishes a new array.

Consequences include:

- Historical array memory retention.
- Retention of removed element references.
- Increased live-set size.
- Additional GC pressure when many versions remain reachable.

## **7. Production Considerations and Trade-offs**

### **Read/write workload decision matrix**

| Workload                              | Recommendation                                     |
| ------------------------------------- | -------------------------------------------------- |
| Small listener registry, rare changes | CopyOnWriteArrayList                               |
| Frequently updated indexed collection | ArrayList with appropriate locking                 |
| High-throughput event buffering       | Bounded BlockingQueue                              |
| Read-mostly configuration             | Immutable snapshot                                 |
| Keyed concurrent updates              | ConcurrentHashMap                                  |
| Large, continuously modified list     | Avoid copy-on-write unless measurements justify it |

### **Spring Boot use case**

A local plugin registry may reasonably use CopyOnWriteArrayList when plugins are registered during startup and traversed for every request.

A Kafka ingestion buffer should not use it merely because it is thread-safe.

### **Observability**

Measure:

- Allocation bytes per operation.
- Allocation rate.
- GC pause distributions.
- Writer latency.
- Collection size.
- Iterator lifetime.
- Retained heap size.

JFR allocation events and heap-dump analysis are particularly useful when historical arrays remain reachable.

## **8. Follow-up Interview Questions**

**Question 1:** Why does CopyOnWriteArrayList iteration not throw ConcurrentModificationException after a structural modification?

**Answer:** Its iterator retains the array captured when the iterator was created. Later structural modifications publish different arrays.

**Question 2:** Can a listener receive an event after it has been unregistered?

**Answer:** Yes. An already-created iterator may still contain the listener reference.

**Question 3:** Why is addAll potentially much cheaper than repeatedly calling add?

**Answer:** Bulk addition can construct one replacement array instead of repeatedly copying progressively larger arrays.

## **9. Key Takeaway**

**CopyOnWriteArrayList exchanges cheap snapshot reads for expensive writes; use it only when the workload genuinely favors that trade-off.**

## **10. Authoritative References**

- [Java 17 CopyOnWriteArrayList API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html?utm_source=chatgpt.com)
- [Java 21 CopyOnWriteArrayList API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html?utm_source=chatgpt.com)
- [OpenJDK 21 CopyOnWriteArrayList source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java?utm_source=chatgpt.com)
- [JLS §17.4.5](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)

# **Q084. Why must iteration over Collections.synchronizedMap() still be externally synchronized?**

| Attribute          | Details                                      |
| ------------------ | -------------------------------------------- |
| Topic              | Synchronized wrappers and compound traversal |
| Difficulty         | Advanced                                     |
| Interview level    | Senior / Staff                               |
| Question type      | Code Review / JMM                            |
| Java version       | Java 17/21                                   |
| Interview priority | Critical                                     |

## **1. Interview Answer — 60 Seconds**

Collections.synchronizedMap wraps an underlying map and synchronizes its individual supported operations using a common mutex. However, iteration is a compound operation involving iterator creation and multiple hasNext and next calls.

The wrapper cannot automatically hold its monitor throughout an arbitrary caller-controlled traversal. The API therefore requires the caller to synchronize on the returned map while traversing its collection views.

Synchronizing on the iterator, entrySet or underlying raw map is not equivalent to acquiring the wrapper's monitor.

When coherent traversal is required, I acquire the wrapper monitor, capture an independent immutable snapshot and release the monitor before performing expensive processing. For workloads that only require weakly consistent traversal, ConcurrentHashMap is often a better scalability choice.

## **2. The Gotcha**

```
Map<String, Integer> map =
        Collections.synchronizedMap(new HashMap<>());
```

This does not make every compound operation automatically atomic.

In particular:

```
for (var entry : map.entrySet()) {

    process(entry);
}
```

does not hold the map monitor throughout the traversal.

The same concern applies to caller-controlled traversal through iterators, spliterators and streams.

## **3. Problematic Java Code**

```
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

public final class UnsafeSynchronizedTraversal {

    private final Map<String, Integer> map =
            Collections.synchronizedMap(
                    new HashMap<>()
            );

    public void update(String key, int value) {

        map.put(key, value);
    }

    public int total() {

        int result = 0;

        for (int value : map.values()) {

            result += value;
        }

        return result;
    }
}
```

Another thread may structurally modify the underlying HashMap during traversal.

## **4. Possible Output or Failure Scenario**

Possible outcome:

```
java.util.ConcurrentModificationException
```

Other outcomes are possible. Fail-fast detection is not guaranteed and must not be relied upon for correctness.

Replacing an existing value without structural modification may not trigger fail-fast detection at all.

## **5. Corrected Java Code**

### **Solution A — Hold the wrapper monitor during traversal**

```
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

public final class SafeSynchronizedTraversal {

    private final Map<String, Integer> map =
            Collections.synchronizedMap(
                    new HashMap<>()
            );

    public void update(String key, int value) {

        map.put(key, value);
    }

    public long total() {

        synchronized (map) {

            long result = 0;

            for (int value : map.values()) {

                result += value;
            }

            return result;
        }
    }

    public static void main(String[] args) {

        var registry =
                new SafeSynchronizedTraversal();

        registry.update("A", 10);
        registry.update("B", 20);

        System.out.println(registry.total());
    }
}
```

Expected output:

```
30
```

### **Solution B — Capture a snapshot and process outside the lock**

```
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;

public final class SnapshotSynchronizedMap {

    private final Map<String, Integer> map =
            Collections.synchronizedMap(
                    new HashMap<>()
            );

    public void update(String key, int value) {

        map.put(key, value);
    }

    public Map<String, Integer> snapshot() {

        synchronized (map) {

            return Map.copyOf(map);
        }
    }

    public long total() {

        return snapshot()
                .values()
                .stream()
                .mapToLong(Integer::longValue)
                .sum();
    }
}
```

This example assumes non-null keys and values because Map.copyOf rejects nulls.

The snapshot is captured while every supported writer is excluded.

## **6. Why the Solution Works — Shared Monitor Protocol**

### **Correct lock identity**

```
synchronized (map) {

    for (var entry : map.entrySet()) {

        // Protected traversal.
    }
}
```

Incorrect alternatives include:

```
synchronized (map.entrySet()) {
    // Wrong monitor.
}
```

```
synchronized (iterator) {
    // Wrong monitor.
}
```

### **JMM proof**

For writer \\(W\\) and reader \\(R\\):

\\[ Write_W \xrightarrow{po} Unlock(M) \xrightarrow{sw} Lock_R(M) \xrightarrow{po} Read_R \\]

The common monitor provides both mutual exclusion and visibility.

The traversal is coherent with respect to writers using that monitor.

### **Underlying map aliasing hazard**

```
Map<String, Integer> raw = new HashMap<>();

Map<String, Integer> wrapped =
        Collections.synchronizedMap(raw);
```

If another component directly executes:

```
raw.put("A", 100);
```

it bypasses the wrapper's synchronization.

The raw map must remain encapsulated.

### **Complexity**

| Operation                    | Cost                                        |
| ---------------------------- | ------------------------------------------- |
| Typical get/put              | Expected O(1), plus monitor acquisition     |
| Full traversal               | O(n + capacity) for HashMap                 |
| Snapshot capture             | O(n + capacity)                             |
| Snapshot memory              | O(n)                                        |
| Writer delay during snapshot | Depends on snapshot duration and contention |

## **7. Production Considerations and Trade-offs**

### **Locking architecture**

Do not execute remote calls, arbitrary callbacks or long-running calculations while holding the map monitor.

For a Spring Boot singleton registry:

- Use ConcurrentHashMap when independent per-key operations are sufficient.
- Use an immutable snapshot when configuration is replaced as a unit.
- Use explicit aggregate locking when multi-key invariants require coordinated mutation.
- Use a synchronized wrapper primarily for simpler or legacy collection integration.

## **8. Follow-up Interview Questions**

**Question 1:** Does synchronizedMap automatically make containsKey followed by put atomic?

**Answer:** No. The calls acquire and release the monitor separately unless the caller wraps the compound operation in one synchronized block.

**Question 2:** Is Collections.unmodifiableMap thread-safe?

**Answer:** Not necessarily. It prevents modification through that view but can still expose changes to the underlying mutable map.

**Question 3:** Can parallel stream workers safely modify a synchronized map while the initiating thread holds its monitor and waits for them?

**Answer:** That can create a deadlock if workers need the same monitor. Capture a snapshot before parallel processing.

## **9. Key Takeaway**

**Synchronized wrappers protect individual operations; compound traversal must explicitly use the documented shared monitor.**

## **10. Authoritative References**

- [Java 21 Collections API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html?utm_source=chatgpt.com)
- [HashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com)
- [OpenJDK 21 Collections source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/Collections.java?utm_source=chatgpt.com)
- [JLS §17.4.5](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)

# **Q085. Why is ConcurrentLinkedQueue.size() unsuitable for strict admission control?**

| Attribute          | Details                                              |
| ------------------ | ---------------------------------------------------- |
| Topic              | Nonblocking FIFO algorithms and capacity enforcement |
| Difficulty         | Expert                                               |
| Interview level    | Staff / Principal                                    |
| Question type      | Algorithm / Code Review / Architecture               |
| Java version       | Java 17/21                                           |
| Interview priority | Critical                                             |

## **1. Interview Answer — 60 Seconds**

ConcurrentLinkedQueue is an unbounded concurrent FIFO queue based on a nonblocking linked-node algorithm. Its size operation requires traversal rather than reading a constant-time authoritative size field.

During concurrent modification, that traversal may produce a result that does not represent the queue at a single instant.

Even if size were exact at the moment it returned, checking size and subsequently calling offer would still create a check-then-act race. Multiple producers could simultaneously observe available capacity and exceed the intended limit.

For strict admission control, I prefer a bounded BlockingQueue whose insertion operation atomically enforces capacity. When the requirement is to limit total in-flight work rather than queued elements, I use explicit permit accounting with carefully defined ownership and release semantics.

## **2. The Gotcha**

```
if (queue.size() < MAX_CAPACITY) {

    queue.offer(task);
}
```

There are two independent defects:

1. `size()` is not a constant-time operation and may be inaccurate during concurrent modification.
2. The size check and insertion are not atomic together.

Adding an AtomicInteger alongside the queue does not automatically solve the second problem.

## **3. Problematic Java Code**

```
import java.util.concurrent.ConcurrentLinkedQueue;

public final class UnsafeAdmissionQueue {

    private final ConcurrentLinkedQueue<String> queue =
            new ConcurrentLinkedQueue<>();

    private final int capacity;

    public UnsafeAdmissionQueue(int capacity) {

        this.capacity = capacity;
    }

    public boolean submit(String task) {

        if (queue.size() >= capacity) {

            return false;
        }

        return queue.offer(task);
    }

    public int size() {

        return queue.size();
    }
}
```

The underlying queue remains unbounded.

The capacity is merely an application-level observation.

## **4. Possible Output or Failure Scenario**

Assume capacity is one and the queue is initially empty.

| Step | Producer A      | Producer B      | Queue size |
| ---- | --------------- | --------------- | ---------- |
| 1    | Observes size 0 | —               | 0          |
| 2    | —               | Observes size 0 | 0          |
| 3    | Offers task A   | —               | 1          |
| 4    | —               | Offers task B   | 2          |

Possible final state:

```
Configured capacity: 1
Actual queue size: 2
```

This race exists even if both size observations were individually accurate.

## **5. Corrected Java Code**

### **Solution A — Bounded queue**

```
import java.util.concurrent.ArrayBlockingQueue;

public final class StrictAdmissionQueue {

    private final ArrayBlockingQueue<String> queue;

    public StrictAdmissionQueue(int capacity) {

        queue = new ArrayBlockingQueue<>(capacity);
    }

    public boolean submit(String task) {

        return queue.offer(task);
    }

    public String poll() {

        return queue.poll();
    }

    public static void main(String[] args) {

        var queue = new StrictAdmissionQueue(1);

        System.out.println(queue.submit("A"));
        System.out.println(queue.submit("B"));
        System.out.println(queue.poll());
        System.out.println(queue.submit("C"));
    }
}
```

Expected output:

```
true
false
A
true
```

### **Solution B — Bound total accepted work**

Queue capacity and in-flight processing capacity are different requirements.

```
import java.util.Objects;
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.Semaphore;
import java.util.function.Consumer;

public final class InFlightWorkLimiter<T> {

    private final ConcurrentLinkedQueue<T> queue =
            new ConcurrentLinkedQueue<>();

    private final Semaphore permits;

    public InFlightWorkLimiter(int capacity) {

        if (capacity <= 0) {

            throw new IllegalArgumentException();
        }

        permits = new Semaphore(capacity);
    }

    public boolean submit(T task) {

        Objects.requireNonNull(task);

        if (!permits.tryAcquire()) {

            return false;
        }

        boolean accepted = false;

        try {

            accepted = queue.offer(task);

            return accepted;

        } finally {

            if (!accepted) {

                permits.release();
            }
        }
    }

    public boolean processOne(
            Consumer<? super T> processor) {

        Objects.requireNonNull(processor);

        T task = queue.poll();

        if (task == null) {

            return false;
        }

        try {

            processor.accept(task);

            return true;

        } finally {

            permits.release();
        }
    }
}
```

This design retains a permit from admission until processing finishes.

If processing throws, the permit is released, but the dequeued task is not automatically retried. Durable recovery and retry policies are separate requirements.

## **6. Why the Solution Works — Michael–Scott-Style Queue Algorithm**

ConcurrentLinkedQueue is based on a nonblocking linked-node algorithm derived from the Michael–Scott queue.

Modern OpenJDK adds implementation optimizations for traversal, logical deletion, head advancement and memory retention.

### **Conceptual node structure**

```
// Conceptual representation.

class Node<E> {

    volatile E item;

    volatile Node<E> next;
}
```

### **Logical structure**

Head and tail references can lag behind the logical queue boundaries.

### **Enqueue linearization**

Conceptually:

```
CAS(last.next, null, newNode)
```

The successful link CAS establishes insertion.

Updating the tail reference afterward is an optimization; tail advancement is not necessarily the insertion's linearization point.

### **Dequeue linearization**

Conceptually:

```
CAS(node.item, observedItem, null)
```

Successful logical deletion claims the item.

Physical unlinking or head advancement may happen afterward.

### **Why size is expensive**

A traversal must inspect linked nodes and count logically present items.

In a quiescent queue:

\\[ T\_{size}(n)\in O(n) \\]

During concurrent modification, traversal cost and the returned count depend on the changing structure.

The public API does not provide an atomic snapshot count.

### **JMM proof**

For a successfully transferred element:

\\[ Initialize(Task) \xrightarrow{po} Offer(Task) \xrightarrow{hb} Poll(Task) \xrightarrow{po} Process(Task) \\]

The concurrent collection's memory-consistency guarantee safely publishes the element.

### **Permit invariant**

For capacity \\(C\\):

\\[ AvailablePermits+OwnedPermits=C \\]

Owned permits include:

- Tasks admitted but not yet enqueued.
- Queued tasks.
- Tasks currently being processed.

Therefore:

\\[ Queued+Processing\leq C \\]

The invariant depends on exactly one release for each successfully acquired permit.

## **7. Production Considerations and Trade-offs**

### **Distinguish three limits**

| Limit             | What it controls                   |
| ----------------- | ---------------------------------- |
| Queue capacity    | Waiting backlog                    |
| Worker count      | Simultaneous execution             |
| In-flight permits | Total admitted but unfinished work |

A queue capacity of 100 and worker count of 20 can allow approximately 120 admitted unfinished tasks, depending on the surrounding submission protocol.

If the business requirement is at most 100 total unfinished tasks, enforce that explicitly.

### **Distributed boundary**

A Semaphore or bounded queue inside one Spring Boot instance limits only that instance.

For ten replicas with a local concurrency limit of 20:

\\[ GlobalConcurrency\leq 10\times20=200 \\]

This assumes all ten replicas obey the limit and there are no other callers.

A downstream global quota of 50 requires coordinated allocation, conservative per-replica budgeting or enforcement at the downstream service.

## **8. Follow-up Interview Questions**

**Question 1:** Is ConcurrentLinkedQueue lock-free or wait-free?

**Answer:** Its core queue algorithm is nonblocking and generally described as lock-free. Individual operations may retry indefinitely under contention, so wait-free completion should not be inferred.

**Question 2:** Does a separate AtomicInteger make queue admission atomic?

**Answer:** Not unless it participates in a correct reservation protocol. A separate get followed by increment is still a compound race.

**Question 3:** Why not maintain a globally updated exact counter inside every nonblocking queue?

**Answer:** A shared counter can introduce a contention hotspot, and coordinating it atomically with queue transitions complicates correctness.

## **9. Key Takeaway**

**Queue size is an observation, not a reservation; strict admission requires an atomic capacity-enforcing operation or permit protocol.**

## **10. Authoritative References**

- [ConcurrentLinkedQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html?utm_source=chatgpt.com)
- [OpenJDK 21 ConcurrentLinkedQueue source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentLinkedQueue.java?utm_source=chatgpt.com)
- [Semaphore API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html?utm_source=chatgpt.com)
- Michael and Scott, *Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms*, 1996.

# **Q086. How do BlockingQueue offer(), put(), poll(), and take() affect backpressure?**

| Attribute          | Details                                                |
| ------------------ | ------------------------------------------------------ |
| Topic              | Producer-consumer coordination and overload management |
| Difficulty         | Advanced                                               |
| Interview level    | Staff / Principal                                      |
| Question type      | API Semantics / Architecture                           |
| Java version       | Java 17/21                                             |
| Interview priority | Critical                                               |

## **1. Interview Answer — 60 Seconds**

BlockingQueue provides several insertion and retrieval methods with different waiting and failure semantics.

Offer attempts immediate admission and returns false when a bounded queue is full. Put waits until capacity becomes available. Timed offer waits only within the specified timeout. On the consumer side, poll returns null when no item is available, while take waits until an item arrives.

These differences define the application's overload and backpressure behavior.

For latency-sensitive request processing, I generally prefer immediate or deadline-bounded admission with explicit rejection rather than indefinitely blocking request threads.

A bounded queue limits waiting backlog, but end-to-end backpressure also requires controlling upstream demand, execution concurrency and downstream capacity. BlockingQueue is a coordination primitive, not a complete overload-management architecture.

## **2. The Gotcha**

### **BlockingQueue operation semantics**

| Operation | Throws on failure | Immediate result | Waits indefinitely | Timed waiting  |
| --------- | ----------------- | ---------------- | ------------------ | -------------- |
| Insert    | `add(e)`          | `offer(e)`       | `put(e)`           | `offer(e,t,u)` |
| Remove    | `remove()`        | `poll()`         | `take()`           | `poll(t,u)`    |
| Examine   | `element()`       | `peek()`         | —                  | —              |

For a bounded queue:

- `add()` throws IllegalStateException when full.
- `offer()` returns false when full.
- `put()` waits for capacity.
- Timed `offer()` returns false if capacity does not become available within the wait budget.

Blocking operations are interruptible.

An immediate operation does not necessarily mean a wait-free algorithm; internal lock contention can still affect latency.

## **3. Problematic Java Code**

```
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

public final class UnboundedTaskBuffer {

    private final BlockingQueue<Runnable> queue =
            new LinkedBlockingQueue<>();

    public void submit(Runnable task)
            throws InterruptedException {

        queue.put(task);
    }

    public Runnable next()
            throws InterruptedException {

        return queue.take();
    }
}
```

The default LinkedBlockingQueue capacity is Integer.MAX_VALUE.

Consequently, put generally does not provide meaningful memory protection for ordinary overload scenarios.

A producer can continue admitting work until the application experiences excessive memory pressure.

## **4. Possible Output or Failure Scenario**

Assume:

```
Producer arrival rate:  2,000 tasks/sec
Consumer service rate:  1,500 tasks/sec
Net backlog growth:       500 tasks/sec
```

Under a simplified constant-rate model:

\\[ Q(t)=Q_0+(\lambda-\mu)t \\]

Where:

- \\(\lambda\\): Arrival rate.
- \\(\mu\\): Aggregate processing rate.
- \\(Q_0\\): Initial backlog.

After 60 seconds:

\\[ Q(60)=500\times60=30,000 \\]

After ten minutes:

\\[ Q(600)=300,000 \\]

If each queued task retains approximately 4 KiB:

\\[ 300,000\times4096 =1,228,800,000\ bytes \\]

Approximately 1.23 GB of retained task payload, excluding queue nodes, object overhead and other application memory.

These are illustrative capacity calculations, not measured production data.

## **5. Corrected Java Code**

### **Deadline-bounded producer-consumer admission**

```
import java.util.Objects;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.TimeUnit;

public final class BoundedTaskBuffer {

    private final ArrayBlockingQueue<Runnable> queue;

    public BoundedTaskBuffer(int capacity) {

        queue = new ArrayBlockingQueue<>(capacity);
    }

    public boolean submit(
            Runnable task,
            long timeout,
            TimeUnit unit)
            throws InterruptedException {

        Objects.requireNonNull(task);

        return queue.offer(task, timeout, unit);
    }

    public boolean processNext(
            long timeout,
            TimeUnit unit)
            throws InterruptedException {

        Runnable task = queue.poll(timeout, unit);

        if (task == null) {

            return false;
        }

        task.run();

        return true;
    }

    public static void main(String[] args)
            throws InterruptedException {

        var buffer = new BoundedTaskBuffer(1);

        System.out.println(
                buffer.submit(
                        () -> System.out.println("Task A"),
                        0,
                        TimeUnit.MILLISECONDS
                )
        );

        System.out.println(
                buffer.submit(
                        () -> System.out.println("Task B"),
                        50,
                        TimeUnit.MILLISECONDS
                )
        );

        buffer.processNext(
                100,
                TimeUnit.MILLISECONDS
        );

        System.out.println(
                buffer.processNext(
                        50,
                        TimeUnit.MILLISECONDS
                )
        );
    }
}
```

Expected output:

```
true
false
Task A
false
```

The application must handle false as a meaningful admission failure rather than silently dropping work.

## **6. Why the Solution Works — Capacity and JMM**

### **Bounded producer-consumer coordination**

For a queue of capacity \\(C\\):

\\[ 0\leq Q(t)\leq C \\]

Capacity enforcement occurs within the queue's insertion protocol.

### **JMM proof**

The BlockingQueue API provides a memory-consistency guarantee:

\\[ Initialize(Task) \xrightarrow{po} Enqueue(Task) \xrightarrow{hb} Dequeue(Task) \xrightarrow{po} Execute(Task) \\]

The producer does not need an additional volatile field solely to publish the task's preceding initialization.

Mutating the task after enqueueing remains a separate synchronization concern.

### **Little's Law**

For a stable system over an appropriate measurement interval:

\\[ L=\lambda W \\]

Where:

- \\(L\\): Average number of items in the system.
- \\(\lambda\\): Effective throughput.
- \\(W\\): Average time spent in the system.

For queue-only measurements:

\\[ L_q=\lambda W_q \\]

If effective throughput is 1,500 tasks/sec and the target average queueing delay is 100 ms:

\\[ L_q=1500\times0.1=150 \\]

This suggests an average backlog of 150 under the model. It does not prove that a capacity of 150 guarantees a 100 ms latency bound.

Burstiness, service-time variance and tail-latency objectives must also be considered.

## **7. Production Considerations and Trade-offs**

### **Spring Boot bounded executor configuration**

```
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.*;

@Configuration
public class WorkerConfiguration {

    @Bean(destroyMethod = "shutdown")
    public ThreadPoolExecutor orderExecutor() {

        return new ThreadPoolExecutor(
                16,
                16,
                0,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(256),
                Executors.defaultThreadFactory(),
                new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

Illustrative configuration:

```
Maximum workers: 16
Waiting queue capacity: 256
Overload behavior: RejectedExecutionException
```

The values require workload testing and downstream-capacity analysis.

The bean's shutdown method initiates orderly shutdown but does not itself await completion. A production deployment should coordinate graceful termination and recovery of accepted work.

### **HTTP overload handling**

Use HTTP 429 for applicable client or quota-based rate limiting and HTTP 503 for temporary service unavailability.

Do not return HTTP 202 as a durable acceptance guarantee if the only copy of the task exists in an in-memory queue.

### **Kafka consumer backpressure**

A Kafka consumer feeding a bounded local worker queue should coordinate:

- Partition pause and resume.
- Poll-loop responsiveness.
- Maximum in-flight records.
- Offset commit boundaries.
- Processing deadlines.
- Partition rebalance behavior.
- Idempotent processing.

Indefinitely blocking the Kafka poll thread on a full queue can interfere with consumer-group liveness.

## **8. Follow-up Interview Questions**

**Question 1:** Does put guarantee that the consumer has finished processing the item?

**Answer:** No. It guarantees successful insertion according to the queue's semantics, not business completion.

**Question 2:** Can remainingCapacity guarantee that the next offer succeeds?

**Answer:** No. Other producers can consume capacity between observation and insertion.

**Question 3:** Is blocking a producer always undesirable?

**Answer:** No. Blocking can be appropriate in controlled worker pipelines. It becomes problematic when waiting is unbounded or consumes resources required for progress.

## **9. Key Takeaway**

**A bounded queue is an overload boundary; choose insertion semantics according to deadlines, resource ownership and the application's rejection policy.**

## **10. Authoritative References**

- [BlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)
- [ArrayBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html?utm_source=chatgpt.com)
- [ThreadPoolExecutor API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html?utm_source=chatgpt.com)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com)
- Little, *A Proof for the Queuing Formula L = λW*, 1961.

# **Q087. How do ArrayBlockingQueue and LinkedBlockingQueue differ in capacity, allocation, and contention?**

| Attribute          | Details                                            |
| ------------------ | -------------------------------------------------- |
| Topic              | Bounded queue internals and performance trade-offs |
| Difficulty         | Expert                                             |
| Interview level    | Staff / Principal                                  |
| Question type      | JVM Internals / Performance                        |
| Java version       | Java 17/21                                         |
| Interview priority | Very High                                          |

## **1. Interview Answer — 60 Seconds**

ArrayBlockingQueue uses a fixed-size circular array and requires an explicit capacity. In OpenJDK, a single ReentrantLock coordinates producers and consumers, with separate conditions for not-empty and not-full states.

LinkedBlockingQueue uses linked nodes and optionally accepts a capacity. Its default capacity is effectively unbounded for most applications. OpenJDK uses separate put and take locks with an atomic count, allowing some producer and consumer operations to overlap.

ArrayBlockingQueue generally provides predictable storage and avoids allocating a queue node for every insertion. LinkedBlockingQueue may offer better producer-consumer overlap but introduces node allocation, pointer traversal and shared-count contention.

Neither is universally faster. I select according to memory limits, contention patterns, fairness requirements and measured throughput and tail latency.

## **2. The Gotcha**

The assumption that LinkedBlockingQueue is always faster because it uses two locks is incorrect.

Performance depends on:

- Producer-to-consumer ratio.
- Queue occupancy.
- Allocation rate.
- Garbage collector behavior.
- Cache locality.
- Shared counter contention.
- Fairness requirements.
- Task size and processing duration.

A queue with higher isolated throughput can still produce worse end-to-end latency or memory behavior.

## **3. Problematic Java Code**

```
import java.util.concurrent.*;

public final class UnsafeExecutorSizing {

    public static ThreadPoolExecutor create() {

        return new ThreadPoolExecutor(
                8,
                64,
                60,
                TimeUnit.SECONDS,
                new LinkedBlockingQueue<>()
        );
    }
}
```

A common expectation is that the executor will expand from eight to 64 workers as load increases.

With an effectively unbounded queue, submissions are normally queued after the core workers are occupied.

The maximum pool size is therefore rarely reached through ordinary queue-saturation behavior.

## **4. Possible Output or Failure Scenario**

Illustrative executor state:

```
Core pool size:     8
Maximum pool size: 64
Active workers:     8
Queued tasks:   10000
```

The executor is behaving according to its admission algorithm.

The configuration is incompatible with the intended elasticity and backlog limit.

An unbounded queue causes the queue-admission branch to succeed under most ordinary conditions.

## **5. Corrected Java Code**

### **Solution — Explicit bounded capacity**

```
import java.util.concurrent.*;

public final class QueueSelectionDemo {

    public static void main(String[] args)
            throws InterruptedException {

        BlockingQueue<String> arrayQueue =
                new ArrayBlockingQueue<>(2);

        BlockingQueue<String> linkedQueue =
                new LinkedBlockingQueue<>(2);

        demonstrate(arrayQueue);

        demonstrate(linkedQueue);
    }

    private static void demonstrate(
            BlockingQueue<String> queue)
            throws InterruptedException {

        System.out.println(
                queue.getClass().getSimpleName()
        );

        System.out.println(queue.offer("A"));
        System.out.println(queue.offer("B"));
        System.out.println(queue.offer("C"));

        System.out.println(queue.take());
        System.out.println(queue.take());
    }
}
```

Expected output:

```
ArrayBlockingQueue
true
true
false
A
B
LinkedBlockingQueue
true
true
false
A
B
```

Both implementations provide bounded FIFO behavior.

### **Corrected executor factory**

```
import java.util.concurrent.*;

public final class BoundedExecutorFactory {

    public static ThreadPoolExecutor create() {

        return new ThreadPoolExecutor(
                8,
                32,
                30,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(128),
                new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

This allows worker expansion after the queue reaches capacity.

If low queueing latency is more important than elastic worker expansion, a fixed-size pool with a smaller queue may be preferable.

## **6. Why the Solution Works — OpenJDK Internal Implementation**

### **A. ArrayBlockingQueue**

Representative internal structures:

```
Object[] items;

int takeIndex;

int putIndex;

int count;

ReentrantLock lock;

Condition notEmpty;

Condition notFull;
```

These are conceptual declarations reflecting the implementation architecture.

#### **Circular index progression**

For capacity \\(C\\):

\\[ NextIndex=(CurrentIndex+1)\bmod C \\]

OpenJDK can implement this through increment-and-wrap logic rather than literal modulo arithmetic.

Insertion and removal normally require constant-time index updates.

### **B. LinkedBlockingQueue**

Representative structures:

```
Node<E> head;

Node<E> last;

AtomicInteger count;

ReentrantLock putLock;

ReentrantLock takeLock;

Condition notFull;

Condition notEmpty;
```

The producer and consumer can often operate on different ends of the linked structure concurrently.

Cross-lock signaling is needed when the queue transitions:

- From empty to non-empty.
- From full to non-full.

Some operations require both locks.

### **C. Complexity comparison**

| Operation               | ArrayBlockingQueue        | LinkedBlockingQueue              |
| ----------------------- | ------------------------- | -------------------------------- |
| Offer/put               | O(1) structural work      | O(1) structural work             |
| Poll/take               | O(1) structural work      | O(1) structural work             |
| Size                    | O(1), lock-protected      | O(1), atomic count               |
| Remove arbitrary object | O(n)                      | O(n)                             |
| Iteration               | O(n)                      | O(n)                             |
| Queue node allocation   | None per normal insertion | Generally one node per insertion |
| Waiting latency         | Contention-dependent      | Contention-dependent             |

The structural complexity excludes lock waiting and scheduling delays.

### **D. JMM guarantees**

Both implementations satisfy BlockingQueue's memory-consistency contract:

\\[ ProducerInitialization \xrightarrow{hb} ConsumerAccess \\]

ArrayBlockingQueue establishes this through its coordinated locking protocol.

LinkedBlockingQueue combines lock-based coordination, atomic count operations and cross-lock signaling.

Applications should rely on the public contract rather than reconstructing visibility guarantees from implementation fields.

## **7. Production Considerations and Trade-offs**

### **Queue memory model**

For an array queue of capacity \\(C\\):

\\[ Memory\_{array}\approx H_a+C\times R \\]

Where \\(H_a\\) is array overhead and \\(R\\) is reference size.

For a linked queue containing \\(n\\) entries:

\\[ Memory\_{linked}\approx n\times S\_{node} \\]

Where \\(S\_{node}\\) includes node headers, references and alignment.

Both also retain the actual queued elements.

### **Selection matrix**

| Requirement                                          | Preferred starting point    |
| ---------------------------------------------------- | --------------------------- |
| Predictable bounded storage                          | ArrayBlockingQueue          |
| Minimize per-insertion allocation                    | ArrayBlockingQueue          |
| Explicit fairness option                             | ArrayBlockingQueue          |
| Potential producer-consumer overlap                  | LinkedBlockingQueue         |
| Large configured capacity with low typical occupancy | Bounded LinkedBlockingQueue |
| Direct task handoff                                  | SynchronousQueue            |

ArrayBlockingQueue offers a constructor-level fairness option. LinkedBlockingQueue does not expose an equivalent fairness parameter.

### **Engineering recommendation**

For bounded Spring Boot worker pools, start with ArrayBlockingQueue when predictable memory and simple capacity management are priorities.

Switch to LinkedBlockingQueue only when its allocation and concurrency trade-offs are justified by representative measurements.

## **8. Follow-up Interview Questions**

**Question 1:** Why can LinkedBlockingQueue still experience contention despite separate put and take locks?

**Answer:** Both sides update the shared atomic count, and certain transitions or bulk operations require additional coordination.

**Question 2:** Is ArrayBlockingQueue lock-free?

**Answer:** No. Its operations use an internal ReentrantLock.

**Question 3:** Does fair ArrayBlockingQueue guarantee bounded waiting time?

**Answer:** No. Fairness influences access ordering but does not guarantee scheduler progress or a hard latency bound.

## **9. Key Takeaway**

**ArrayBlockingQueue favors predictable bounded storage; LinkedBlockingQueue trades node allocation for potential producer-consumer concurrency. Benchmark the actual workload.**

## **10. Authoritative References**

- [ArrayBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html?utm_source=chatgpt.com)
- [LinkedBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html?utm_source=chatgpt.com)
- [OpenJDK 21 ArrayBlockingQueue source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java?utm_source=chatgpt.com)
- [OpenJDK 21 LinkedBlockingQueue source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java?utm_source=chatgpt.com)
- [ThreadPoolExecutor API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html?utm_source=chatgpt.com)

# **Q088. Why does PriorityBlockingQueue not provide bounded producer backpressure?**

| Attribute          | Details                                               |
| ------------------ | ----------------------------------------------------- |
| Topic              | Priority scheduling, admission control and starvation |
| Difficulty         | Advanced                                              |
| Interview level    | Staff / Principal                                     |
| Question type      | Architecture / API Gotcha                             |
| Java version       | Java 17/21                                            |
| Interview priority | Critical                                              |

## **1. Interview Answer — 60 Seconds**

PriorityBlockingQueue is a logically unbounded blocking queue that retrieves elements according to their natural ordering or a supplied comparator.

Its blocking behavior primarily applies to consumers waiting for elements. Producers are not blocked by a configured capacity because the queue has no fixed maximum size. The constructor's initial capacity controls initial storage allocation, not admission limits.

Consequently, PriorityBlockingQueue cannot independently protect a service against unbounded backlog or memory exhaustion.

It also does not guarantee FIFO ordering among equal-priority elements, and sustained high-priority arrivals can starve lower-priority work.

For production priority scheduling, I combine explicit admission limits with immutable priority keys, deterministic tie-breaking and a deliberate fairness policy. When necessary, I isolate workloads into separate bounded priority classes.

## **2. The Gotcha**

```
new PriorityBlockingQueue<>(100);
```

This does not create a queue limited to 100 elements.

The argument is an initial capacity.

| Operation             | PriorityBlockingQueue behavior               |
| --------------------- | -------------------------------------------- |
| `offer()`             | Normally accepts valid elements              |
| `put()`               | Does not wait for capacity                   |
| Timed `offer()`       | Does not use timeout to enforce capacity     |
| `take()`              | Waits when empty                             |
| `remainingCapacity()` | Integer.MAX_VALUE                            |
| Iterator              | Not guaranteed to traverse in priority order |

Memory exhaustion and invalid elements can still cause insertion failure.

## **3. Problematic Java Code**

```
import java.util.concurrent.PriorityBlockingQueue;

public final class IncorrectPriorityCapacity {

    public static void main(String[] args) {

        var queue =
                new PriorityBlockingQueue<Integer>(2);

        queue.offer(30);
        queue.offer(10);
        queue.offer(20);

        System.out.println(queue.size());

        System.out.println(queue.poll());
        System.out.println(queue.poll());
        System.out.println(queue.poll());
    }
}
```

## **4. Possible Output or Failure Scenario**

Deterministic output:

```
3
10
20
30
```

The queue accepts three elements despite an initial capacity of two.

### **Priority starvation scenario**

If higher-priority work continuously arrives at or above processing capacity, lower-priority tasks may never be selected.

## **5. Corrected Java Code**

### **Bounded priority admission with stable tie-breaking**

```
import java.util.Objects;
import java.util.concurrent.PriorityBlockingQueue;
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;

public final class BoundedPriorityScheduler {

    public record Task(
            int priority,
            long sequence,
            String payload
    ) implements Comparable<Task> {

        @Override
        public int compareTo(Task other) {

            int comparison = Integer.compare(
                    priority,
                    other.priority
            );

            if (comparison != 0) {

                return comparison;
            }

            return Long.compare(
                    sequence,
                    other.sequence
            );
        }
    }

    private final PriorityBlockingQueue<Task> queue =
            new PriorityBlockingQueue<>();

    private final Semaphore slots;

    private final AtomicLong sequence =
            new AtomicLong();

    public BoundedPriorityScheduler(int capacity) {

        if (capacity <= 0) {

            throw new IllegalArgumentException();
        }

        slots = new Semaphore(capacity);
    }

    public boolean submit(
            int priority,
            String payload,
            long timeout,
            TimeUnit unit)
            throws InterruptedException {

        Objects.requireNonNull(payload);

        if (!slots.tryAcquire(timeout, unit)) {

            return false;
        }

        boolean accepted = false;

        try {

            long id = sequence.updateAndGet(
                    Math::incrementExact
            );

            accepted = queue.offer(
                    new Task(priority, id, payload)
            );

            return accepted;

        } finally {

            if (!accepted) {

                slots.release();
            }
        }
    }

    public Task take()
            throws InterruptedException {

        Task task = queue.take();

        slots.release();

        return task;
    }

    public static void main(String[] args)
            throws InterruptedException {

        var scheduler =
                new BoundedPriorityScheduler(3);

        scheduler.submit(
                2, "NORMAL", 0,
                TimeUnit.MILLISECONDS
        );

        scheduler.submit(
                1, "URGENT-A", 0,
                TimeUnit.MILLISECONDS
        );

        scheduler.submit(
                1, "URGENT-B", 0,
                TimeUnit.MILLISECONDS
        );

        System.out.println(
                scheduler.submit(
                        1, "OVERFLOW", 0,
                        TimeUnit.MILLISECONDS
                )
        );

        System.out.println(
                scheduler.take().payload()
        );

        System.out.println(
                scheduler.take().payload()
        );

        System.out.println(
                scheduler.take().payload()
        );
    }
}
```

Expected output:

```
false
URGENT-A
URGENT-B
NORMAL
```

The sequence number establishes ordering among simultaneously queued equal-priority tasks according to sequence allocation.

It does not guarantee that a task assigned an earlier sequence will be consumed before a later task that was already enqueued and removed.

This implementation bounds waiting and reserved queue slots, not tasks already being processed.

## **6. Why the Solution Works — Heap and Admission Invariants**

### **OpenJDK heap structure**

PriorityBlockingQueue uses an array-backed binary heap with lock-based coordination.

For zero-based index \\(i\\):

\\[ Parent(i)=\left\lfloor\frac{i-1}{2}\right\rfloor \\]

\\[ Left(i)=2i+1 \\]

\\[ Right(i)=2i+2 \\]

The heap invariant requires each parent to precede or equal its children according to the comparator.

It does not require the entire backing array to be globally sorted.

### **Internal coordination**

Representative OpenJDK implementation elements include:

- Array-backed heap.
- ReentrantLock.
- `notEmpty` condition.
- Array-growth coordination.
- Sift-up and sift-down operations.

### **Complexity**

| Operation                | Typical structural complexity |
| ------------------------ | ----------------------------- |
| Peek highest priority    | O(1)                          |
| Offer                    | O(log n)                      |
| Poll/take                | O(log n)                      |
| Remove arbitrary element | O(n)                          |
| Resize backing array     | O(n)                          |
| Size                     | O(1), plus locking            |
| Full sorted extraction   | O(n log n)                    |

### **Capacity proof**

Let:

- \\(C\\): Configured capacity.
- \\(P\\): Available permits.
- \\(R\\): Reserved but not yet enqueued slots.
- \\(Q\\): Queued tasks.

Under correct accounting:

\\[ P+R+Q=C \\]

Ignoring transient dequeue-to-release intervals in this simplified state model:

\\[ Q\leq C \\]

More precisely, a removed task awaiting permit release temporarily retains ownership of its permit.

### **JMM proof**

\\[ Construct(Task) \xrightarrow{po} QueueOffer(Task) \xrightarrow{hb} QueueTake(Task) \\]

The consumer receives a safely published immutable task record.

## **7. Production Considerations and Trade-offs**

### **Mutable priority hazard**

Never mutate fields participating in comparison while an element is queued.

```
task.setPriority(0);
```

The queue does not automatically reheapify when an existing object's priority changes.

Similarly, a comparator that derives ordering directly from continuously changing wall-clock time can invalidate the heap's ordering assumptions.

Implement aging through explicit promotion, removal and reinsertion, or a scheduler designed for dynamic priorities.

### **Priority classes with weighted scheduling**

An illustrative policy could allocate service opportunities in a 5:3:1 ratio across high, normal and low priorities.

This can reduce starvation when the scheduler consistently services nonempty classes and individual tasks eventually complete.

It does not automatically guarantee equal processing time because task durations may differ.

### **ThreadPoolExecutor integration hazard**

When using PriorityBlockingQueue with ThreadPoolExecutor:

- Queue elements must be mutually comparable or supported by the comparator.
- `submit()` typically wraps tasks in FutureTask.
- A comparable original Runnable does not make the wrapper comparable.
- The unbounded queue can prevent ordinary growth beyond core pool size.
- Priority ordering applies to queued work, not already-running tasks.

## **8. Follow-up Interview Questions**

**Question 1:** Does PriorityBlockingQueue provide preemptive scheduling?

**Answer:** No. It selects the next queued element according to priority. It does not interrupt an already-running lower-priority task.

**Question 2:** Does PriorityBlockingQueue guarantee FIFO ordering among equal priorities?

**Answer:** No. Add an explicit immutable tie-breaker when that ordering matters.

**Question 3:** Is the iterator ordered by priority?

**Answer:** No. Use repeated removal for priority-ordered extraction or create and sort an appropriate snapshot.

## **9. Key Takeaway**

**PriorityBlockingQueue controls retrieval order, not backlog size or starvation; admission and fairness require explicit policies.**

## **10. Authoritative References**

- [PriorityBlockingQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/PriorityBlockingQueue.html?utm_source=chatgpt.com)
- [OpenJDK 21 PriorityBlockingQueue source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/PriorityBlockingQueue.java?utm_source=chatgpt.com)
- [Semaphore API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html?utm_source=chatgpt.com)
- [ThreadPoolExecutor API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html?utm_source=chatgpt.com)

# **Q089. How can a SynchronousQueue contain no elements yet transfer data between threads?**

| Attribute          | Details                                   |
| ------------------ | ----------------------------------------- |
| Topic              | Rendezvous queues and direct task handoff |
| Difficulty         | Expert                                    |
| Interview level    | Staff / Principal                         |
| Question type      | JVM Internals / Executor Architecture     |
| Java version       | Java 17/21                                |
| Interview priority | Critical                                  |

## **1. Interview Answer — 60 Seconds**

SynchronousQueue is a zero-capacity blocking queue that implements a rendezvous between producers and consumers.

Unlike a buffered queue, an insertion cannot complete successfully unless a corresponding consumer receives the element. A producer calling put may wait for a consumer, while a consumer calling take may wait for a producer.

The queue therefore transfers ownership directly rather than storing elements in a conventional backlog.

OpenJDK implementations use specialized transfer structures, with fair mode favoring FIFO access and nonfair mode permitting different matching policies.

SynchronousQueue is useful for direct executor handoff and workloads where buffering is undesirable. However, it must be combined with bounded worker creation or explicit rejection because zero queue capacity does not mean unlimited processing capacity.

## **2. The Gotcha**

A SynchronousQueue can have waiting producers and consumers while reporting:

```
size() = 0
isEmpty() = true
remainingCapacity() = 0
peek() = null
```

This is not contradictory.

Waiting transfer participants are not ordinary buffered queue elements.

## **3. Problematic Java Code**

```
import java.util.concurrent.SynchronousQueue;

public final class IncorrectHandoff {

    public static void main(String[] args) {

        var queue =
                new SynchronousQueue<String>();

        System.out.println(queue.offer("A"));

        System.out.println(queue.size());

        System.out.println(queue.poll());
    }
}
```

The developer expects offer to store the element for later consumption.

## **4. Possible Output or Failure Scenario**

Deterministic output when no other participants exist:

```
false
0
null
```

Calling put followed by take on the same thread would instead block at put because the consumer cannot execute until the producer returns.

A successful handoff requires a matching participant.

## **5. Corrected Java Code**

### **Producer-consumer rendezvous**

```
import java.util.concurrent.*;

public final class SynchronousHandoffDemo {

    public static void main(String[] args)
            throws Exception {

        var queue =
                new SynchronousQueue<String>(true);

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        try {

            Future<String> consumer =
                    executor.submit(
                            () -> queue.take()
                    );

            boolean transferred = queue.offer(
                    "ORDER_CREATED",
                    2,
                    TimeUnit.SECONDS
            );

            if (!transferred) {

                consumer.cancel(true);

                throw new TimeoutException(
                        "No consumer available"
                );
            }

            System.out.println(transferred);

            System.out.println(
                    consumer.get(
                            2,
                            TimeUnit.SECONDS
                    )
            );

            System.out.println(queue.size());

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

Expected output under successful scheduling within the timeouts:

```
true
ORDER_CREATED
0
```

### **Bounded direct-handoff executor**

```
import java.util.concurrent.*;

public final class DirectHandoffExecutor {

    public static ThreadPoolExecutor create() {

        return new ThreadPoolExecutor(
                4,
                32,
                30,
                TimeUnit.SECONDS,
                new SynchronousQueue<>(),
                new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

When no idle worker can accept a handoff, the executor may create another worker up to its configured maximum.

If no worker can accept the task and no additional worker can be created, the executor rejects the submission.

## **6. Why the Solution Works — Dual Transfer Algorithms**

SynchronousQueue conceptually matches two types of operations:

- Data operations from producers.
- Request operations from consumers.

A transfer structure can temporarily represent waiting operations without providing ordinary buffered queue capacity.

### **OpenJDK 17/21 implementation architecture**

Representative implementation structures include:

| Mode    | Transfer structure |
| ------- | ------------------ |
| Nonfair | `TransferStack`    |
| Fair    | `TransferQueue`    |

The nonfair implementation uses a stack-oriented matching strategy.

The fair implementation uses a queue-oriented matching strategy intended to serve waiting participants in FIFO order.

These internal class names and algorithms are implementation details, not permanent Java API requirements.

### **Producer arrives first**

### **Consumer arrives first**

### **Linearization point**

A successful matching CAS is typically the conceptual linearization point of a transfer.

The exact field and matching path depend on the transfer implementation.

### **JMM proof**

\\[ Initialize(Task) \xrightarrow{po} ProducerTransfer \xrightarrow{hb} ConsumerReceive \xrightarrow{po} Process(Task) \\]

The BlockingQueue memory-consistency guarantee applies even though there is no ordinary stored backlog.

### **Progress qualification**

A blocking put operation is not wait-free because it requires a corresponding consumer.

The use of CAS inside the transfer algorithm does not eliminate the blocking semantics of the public API.

## **7. Production Considerations and Trade-offs**

### **Cached thread pool hazard**

```
Executors.newCachedThreadPool();
```

This factory uses a direct-handoff design with SynchronousQueue and a very large maximum worker count.

Under sustained blocking workloads, it can create excessive numbers of platform threads.

Potential consequences include:

- Native stack memory pressure.
- Context-switch overhead.
- Downstream connection exhaustion.
- Excessive scheduling overhead.
- Failure to create additional native threads.

### **Executor topology**

This is a simplified admission model after considering core-worker creation.

### **Java 21 virtual threads**

Virtual-thread-per-task executors offer a different model for blocking workloads.

They do not eliminate the need to limit scarce downstream resources.

For example, 100,000 virtual threads cannot safely imply 100,000 concurrent database connections.

Use explicit bulkheads or semaphores around constrained resources.

## **8. Follow-up Interview Questions**

**Question 1:** Why does SynchronousQueue.size always return zero?

**Answer:** The collection has no internal element capacity. Pending transfer operations do not count as buffered elements.

**Question 2:** Does fair mode guarantee the producer thread returns before a later producer?

**Answer:** Not necessarily. Matching order and actual thread scheduling or return order are different properties.

**Question 3:** Can a successful put guarantee that business processing is complete?

**Answer:** No. It guarantees a successful handoff, not completion of downstream processing.

## **9. Key Takeaway**

**SynchronousQueue is a rendezvous mechanism, not a storage buffer; zero backlog requires explicit execution-capacity and rejection policies.**

## **10. Authoritative References**

- [Java 17 SynchronousQueue API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/SynchronousQueue.html?utm_source=chatgpt.com)
- [Java 21 SynchronousQueue API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/SynchronousQueue.html?utm_source=chatgpt.com)
- [OpenJDK 21 SynchronousQueue source](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/SynchronousQueue.java?utm_source=chatgpt.com)
- [ThreadPoolExecutor API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html?utm_source=chatgpt.com)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444?utm_source=chatgpt.com)
- Scherer, Lea and Scott, *Scalable Synchronous Queues*, 2006.

# **Q090. When should ConcurrentSkipListMap be preferred over ConcurrentHashMap?**

| Attribute          | Details                                                     |
| ------------------ | ----------------------------------------------------------- |
| Topic              | Concurrent ordered maps and probabilistic search algorithms |
| Difficulty         | Expert                                                      |
| Interview level    | Staff / Principal / Solution Architect                      |
| Question type      | Data Structures / Architecture                              |
| Java version       | Java 17/21                                                  |
| Interview priority | Very High                                                   |

## **1. Interview Answer — 60 Seconds**

ConcurrentSkipListMap should be preferred when the application requires concurrent updates together with sorted keys, range queries or navigational operations such as floorEntry, ceilingEntry, firstEntry and subMap.

ConcurrentHashMap generally provides better expected point-lookup complexity, but it does not maintain key ordering. ConcurrentSkipListMap uses a probabilistically layered linked structure that provides expected logarithmic search, insertion and removal.

Its iterators are weakly consistent, so ordered traversal does not imply snapshot isolation.

I use ConcurrentSkipListMap for local time-indexed registries, ordered scheduling indexes and range-based lookups when concurrent mutation is required. For simple key-value access, ConcurrentHashMap is usually the simpler and faster starting point. Distributed or durable ordered queries belong in an appropriate authoritative datastore.

## **2. The Gotcha**

Using ConcurrentHashMap for an ordered query often results in scanning every entry.

```
map.entrySet()
        .stream()
        .filter(entry -> entry.getKey() <= deadline)
        .sorted(Map.Entry.comparingByKey())
        .toList();
```

This performs work proportional to the full map size even when the requested range contains very few entries.

The result is also not necessarily an atomic snapshot.

## **3. Problematic Java Code**

```
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public final class UnorderedDeadlineIndex {

    private final ConcurrentHashMap<Long, String> tasks =
            new ConcurrentHashMap<>();

    public void schedule(long deadline, String task) {

        tasks.put(deadline, task);
    }

    public List<String> dueTasks(long now) {

        return tasks.entrySet()
                .stream()
                .filter(entry -> entry.getKey() <= now)
                .sorted(Map.Entry.comparingByKey())
                .map(Map.Entry::getValue)
                .toList();
    }
}
```

Problems:

- Every query scans the map.
- Matching entries require sorting.
- Tasks with identical deadline keys overwrite each other.
- Traversal does not atomically claim due tasks.
- The result is not a coherent concurrent snapshot.

## **4. Possible Output or Failure Scenario**

Suppose the map contains one million tasks and only ten tasks are due.

The query may still inspect approximately one million entries, then sort the ten matches.

Let \\(n\\) be total entries and \\(k\\) be matching entries:

\\[ T\_{hash-range}\in O(n+k\log k) \\]

A sparse ordered range query can be substantially cheaper with an ordered index.

A separate correctness failure occurs when:

```
schedule(1000, "A");
schedule(1000, "B");
```

The second task replaces the first because the deadline is used as the sole key.

## **5. Corrected Java Code**

### **Concurrent ordered deadline index**

```
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.atomic.AtomicLong;

public final class OrderedDeadlineIndex {

    public record DeadlineKey(
            long deadline,
            long sequence
    ) implements Comparable<DeadlineKey> {

        @Override
        public int compareTo(DeadlineKey other) {

            int comparison = Long.compare(
                    deadline,
                    other.deadline
            );

            if (comparison != 0) {

                return comparison;
            }

            return Long.compare(
                    sequence,
                    other.sequence
            );
        }
    }

    private final ConcurrentSkipListMap<DeadlineKey, String>
            tasks = new ConcurrentSkipListMap<>();

    private final AtomicLong sequence =
            new AtomicLong();

    public DeadlineKey schedule(
            long deadline,
            String task) {

        Objects.requireNonNull(task);

        long id = sequence.updateAndGet(
                Math::incrementExact
        );

        DeadlineKey key =
                new DeadlineKey(deadline, id);

        tasks.put(key, task);

        return key;
    }

    public Optional<String> claimDueTask(long now) {

        for (;;) {

            Map.Entry<DeadlineKey, String> first =
                    tasks.firstEntry();

            if (first == null) {

                return Optional.empty();
            }

            if (first.getKey().deadline() > now) {

                return Optional.empty();
            }

            if (tasks.remove(
                    first.getKey(),
                    first.getValue())) {

                return Optional.of(first.getValue());
            }
        }
    }

    public static void main(String[] args) {

        var index = new OrderedDeadlineIndex();

        index.schedule(200, "LATER");
        index.schedule(100, "FIRST");
        index.schedule(100, "SECOND");

        System.out.println(
                index.claimDueTask(100)
        );

        System.out.println(
                index.claimDueTask(100)
        );

        System.out.println(
                index.claimDueTask(100)
        );

        System.out.println(
                index.claimDueTask(200)
        );
    }
}
```

Expected output:

```
Optional[FIRST]
Optional[SECOND]
Optional.empty
Optional[LATER]
```

### **Important concurrency qualification**

The conditional removal prevents two consumers from successfully claiming the same registered entry.

However, the entire firstEntry/check/remove sequence is not one atomic minimum-removal operation.

A concurrent producer may insert an earlier deadline between the lookup and removal. Consequently, this implementation provides exclusive claims of observed due entries, not strict globally earliest-deadline linearizability.

It also does not provide durable recovery if a consumer crashes after claiming a task.

## **6. Why the Solution Works — Skip List Internals**

A skip list maintains a sorted base-level linked structure and additional index levels that skip over intermediate nodes.