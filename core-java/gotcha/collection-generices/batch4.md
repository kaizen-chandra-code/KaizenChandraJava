# **Java Collections & Generics — Batch 4**

## **Q031–Q040: HashMap Internals, Set Equality, Sorting and Comparator Contracts**

**Target audience:** Senior Software Engineer, Staff Engineer, Principal Engineer, Technical Lead and Solution Architect.

**Technology baseline:** Java 17/21.

**Technical focus:** Specialized maps, HashMap collision handling, red-black trees, recursive map computations, equality contracts, mutable collection elements, Comparable, Comparator, integer overflow and TimSort.

## **Batch 4 question index**

| ID   | Interview question                                                                                                 | Difficulty   |
| ---- | ------------------------------------------------------------------------------------------------------------------ | ------------ |
| Q031 | Why does EnumMap outperform general-purpose maps in suitable workloads, and how does Map.of handle duplicate keys? | Advanced     |
| Q032 | Why does a HashMap bucket not always become a tree after eight collisions?                                         | Expert       |
| Q033 | Why can recursive or interfering updates inside map computation functions fail?                                    | Expert       |
| Q034 | Why can HashSet contain logically duplicate domain objects?                                                        | Intermediate |
| Q035 | Why does BigDecimal behave differently in HashSet and TreeSet?                                                     | Intermediate |
| Q036 | Why can TreeSet silently discard distinct objects?                                                                 | Advanced     |
| Q037 | Why is subtraction unsafe inside an integer comparator?                                                            | Intermediate |
| Q038 | Why can mutating an element break HashSet or TreeSet lookup?                                                       | Advanced     |
| Q039 | Why can sorting fail with a comparator contract violation?                                                         | Expert       |
| Q040 | Why does TreeMap replace a value even when its new key is not equal to an existing key?                            | Advanced     |

All original question numbers and question wording are preserved. The overall difficulty-distribution target remains **25 intermediate, 50 advanced and 25 expert questions**.

# **Q031. Why does EnumMap outperform general-purpose maps in suitable workloads, and how does Map.of handle duplicate keys?**

## **1. Interview-style answer — 60 seconds**

EnumMap is a specialized Map implementation designed exclusively for keys belonging to a single enum type. Unlike HashMap, it does not need general-purpose hashing, bucket selection or collision resolution. OpenJDK implements it using an array indexed by each enum constant's ordinal.

This provides constant-time basic operations, compact storage for suitable enum domains and predictable iteration in enum declaration order.

However, EnumMap is not automatically the best choice for every workload, particularly when an enum has many constants but only a few mappings are stored.

Map.of serves a different purpose. It creates an unmodifiable map, rejects null keys and values, and throws IllegalArgumentException when duplicate keys are supplied. Unlike HashMap.put, it does not silently replace an existing mapping during construction.

## **2. Gotcha / common misconception**

Developers frequently use HashMap for every key-value requirement, even when the complete key domain is known at compile time.

Another misconception is that Map.of behaves like a sequence of HashMap.put operations.

| Property                | HashMap         | EnumMap                | Map.of                  |
| ----------------------- | --------------- | ---------------------- | ----------------------- |
| Key domain              | General objects | Single enum type       | General objects         |
| Storage strategy        | Hash table      | Ordinal-indexed array  | Implementation-specific |
| Null keys               | Allowed         | Rejected on insertion  | Rejected                |
| Null values             | Allowed         | Allowed                | Rejected                |
| Duplicate key insertion | Replaces value  | Replaces value         | Construction fails      |
| Mutable mappings        | Yes             | Yes                    | No                      |
| Iteration order         | Unspecified     | Enum declaration order | Unspecified             |

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class EnumMapGotcha {

    enum OrderStatus {
        CREATED,
        PAID,
        SHIPPED,
        CANCELLED
    }

    public static void main(String[] args) {

        Map<OrderStatus, Integer> counters =
                new HashMap<>();

        counters.put(OrderStatus.CREATED, 10);
        counters.put(OrderStatus.PAID, 20);

        System.out.println(
                counters.get(OrderStatus.CREATED)
        );

        // Incorrect assumption:
        // Duplicate keys behave like repeated put().
        Map<OrderStatus, String> configuration =
                Map.of(
                        OrderStatus.CREATED, "Pending",
                        OrderStatus.CREATED, "Initialized"
                );

        System.out.println(configuration);
    }
}
```

## **4. Expected output or behavior**

```
10
Exception in thread "main" java.lang.IllegalArgumentException
```

Using HashMap for enum keys is functionally correct. It is potentially a suboptimal collection choice rather than a correctness defect.

The actual runtime failure occurs because Map.of rejects duplicate keys.

The exact exception message is implementation-specific.

## **5. Corrected Java code**

### **Solution A: Use EnumMap for enum-keyed mutable state**

```java
import java.util.EnumMap;
import java.util.Map;

public class EnumMapSolution {

    enum OrderStatus {
        CREATED,
        PAID,
        SHIPPED,
        CANCELLED
    }

    public static void main(String[] args) {

        Map<OrderStatus, Integer> counters =
                new EnumMap<>(OrderStatus.class);

        counters.put(OrderStatus.SHIPPED, 30);
        counters.put(OrderStatus.CREATED, 10);
        counters.put(OrderStatus.PAID, 20);

        counters.merge(
                OrderStatus.CREATED,
                1,
                Integer::sum
        );

        counters.forEach(
                (status, count) ->
                        System.out.println(
                                status + "=" + count
                        )
        );
    }
}
```

**Output:**

```
CREATED=11
PAID=20
SHIPPED=30
```

Iteration follows enum declaration order, not insertion order.

### **Solution B: Use Map.of for fixed configuration**

```java
import java.util.Map;

public class ImmutableConfigurationSolution {

    enum OrderStatus {
        CREATED,
        PAID,
        SHIPPED,
        CANCELLED
    }

    public static void main(String[] args) {

        Map<OrderStatus, String> descriptions =
                Map.of(
                        OrderStatus.CREATED, "Pending",
                        OrderStatus.PAID, "Payment received",
                        OrderStatus.SHIPPED, "Dispatched",
                        OrderStatus.CANCELLED, "Cancelled"
                );

        System.out.println(
                descriptions.get(OrderStatus.PAID)
        );

        System.out.println(descriptions.size());
    }
}
```

**Output:**

```
Payment received
4
```

### **Solution C: Preserve enum order in an unmodifiable snapshot**

```java
import java.util.Collections;
import java.util.EnumMap;
import java.util.Map;

public class EnumConfigurationSnapshot {

    enum Status {
        CREATED,
        PAID,
        SHIPPED
    }

    public static void main(String[] args) {

        var source =
                new EnumMap<Status, String>(Status.class);

        source.put(Status.SHIPPED, "Dispatched");
        source.put(Status.CREATED, "Pending");

        Map<Status, String> snapshot =
                Collections.unmodifiableMap(
                        new EnumMap<>(source)
                );

        source.put(Status.PAID, "Payment received");

        System.out.println(snapshot);
    }
}
```

**Output:**

```
{CREATED=Pending, SHIPPED=Dispatched}
```

The defensive copy preserves EnumMap ordering and isolates subsequent structural changes to the source.

## **6. Why the solution works**

Enum constants have a fixed declaration position accessible through ordinal.

```java
enum OrderStatus {
    CREATED,    // ordinal 0
    PAID,       // ordinal 1
    SHIPPED,    // ordinal 2
    CANCELLED   // ordinal 3
}
```

OpenJDK EnumMap uses these positions to access an internal value array.

```mermaid
flowchart TD
    lookup["EnumMap.get(PAID)"] --> validate["Validate enum key type"]
    validate --> ordinal["PAID.ordinal() = 1"]
    ordinal --> access["Access values array at index 1"]

    subgraph values [Internal value array]
        direction LR
        created["Index 0: CREATED = 10"]
        paid["Index 1: PAID = 20"]
        shipped["Index 2: SHIPPED = 30"]
        cancelled["Index 3: CANCELLED is absent"]
    end

    access --> paid
    paid --> value["Return associated value"]
```

There is no ordinary hash-bucket traversal or collision-chain search.

## **7. Internal implementation and complexity**

### **Conceptual OpenJDK representation**

```java
class EnumMapRepresentation<K extends Enum<K>, V> {

    Class<K> keyType;

    K[] keyUniverse;

    Object[] vals;

    int size;
}
```

A simplified insertion operation is:

```java
int index = key.ordinal();

vals[index] = maskNull(value);
```

EnumMap internally distinguishes an absent mapping from an explicitly stored null value using a sentinel.

### **Complexity comparison**

Let:

- U = total number of constants in the enum.
- N = number of stored mappings.
- M = HashMap bucket capacity.

| Operation               | EnumMap         | HashMap                 |
| ----------------------- | --------------- | ----------------------- |
| get                     | O(1)            | Expected O(1)           |
| put                     | O(1)            | Expected amortized O(1) |
| remove                  | O(1)            | Expected O(1)           |
| containsKey             | O(1)            | Expected O(1)           |
| containsValue           | O(U)            | O(M + N)                |
| Full iteration          | O(U) in OpenJDK | O(M + N)                |
| Primary backing storage | O(U)            | O(M + N)                |
| Hash collisions         | Not applicable  | Possible                |

### **Illustrative storage comparison**

Assume an enum contains 16 constants, with 12 mappings populated.

For EnumMap, the value array requires approximately:

\\[ 16\times4=64\text{ bytes} \\]

assuming four-byte compressed object references.

For a HashMap with 16 buckets, the bucket-reference array also requires approximately 64 bytes, but separate mapping nodes are additionally required.

These estimates exclude object headers, alignment, enum metadata and stored values.

For a very sparse enum containing thousands of constants, the O(U) array allocation can weaken EnumMap's advantage.

### **Map.of duplicate-key semantics**

```java
Map.of("A", 1, "A", 2);
```

Throws IllegalArgumentException.

By comparison:

```java
Map<String, Integer> map = new HashMap<>();

map.put("A", 1);
map.put("A", 2);
```

Produces one mapping with value 2.

Map.of is an unmodifiable factory, not a mutable-map update mechanism.

## **8. Production best practices**

- Prefer EnumMap for state-machine configuration, enum-keyed counters, routing policies and finite-domain lookups when the enum universe is reasonably sized.
- Use Map.of or Map.copyOf for unmodifiable configuration when their null and ordering contracts are acceptable.
- Never persist enum ordinal as a durable business identifier. Reordering enum declarations can change ordinal values.

For distributed event contracts, use stable explicit codes or carefully governed enum names instead of ordinal values.

## **9. Interviewer follow-up questions**

**Q: Is EnumMap thread-safe because it uses an array internally?**

No. Array-backed storage does not establish thread safety. Shared mutable access requires synchronization or another appropriate concurrency strategy.

**Q: Does Map.copyOf preserve EnumMap iteration order?**

No ordering preservation is guaranteed. If enum declaration order matters, use an appropriately isolated EnumMap wrapped with Collections.unmodifiableMap.

## **10. Key takeaway**

**Choose EnumMap for suitable finite enum-key domains and Map.of for fixed unmodifiable mappings with strict duplicate-key validation.**

# **Q032. Why does a HashMap bucket not always become a tree after eight collisions?**

## **1. Interview-style answer — 60 seconds**

Since Java 8, OpenJDK HashMap can convert heavily populated collision bins from linked lists into balanced red-black trees.

However, the commonly quoted treeification threshold of eight is not an unconditional guarantee that inserting the eighth colliding key creates a tree.

The ordinary put implementation considers treeification when adding an entry to a sufficiently populated bin. Additionally, the table must have a capacity of at least sixty-four. Below that capacity, HashMap generally attempts resizing instead.

Resizing may distribute keys across different buckets and eliminate the need for treeification.

Tree bins improve collision handling, particularly when keys have distinct hashes or suitable comparison ordering. Nevertheless, arbitrary non-comparable keys with identical hashes can still require linear searches. These thresholds and algorithms are OpenJDK implementation details, not universal Map API guarantees.

## **2. Gotcha / common misconception**

The frequently repeated interview answer is:

> HashMap converts a linked list into a red-black tree whenever eight collisions occur.

This statement misses several important distinctions.

| OpenJDK constant     | Value | Purpose                                       |
| -------------------- | ----- | --------------------------------------------- |
| TREEIFY_THRESHOLD    | 8     | Threshold used by treeification logic         |
| UNTREEIFY_THRESHOLD  | 6     | Threshold used during certain tree-bin splits |
| MIN_TREEIFY_CAPACITY | 64    | Minimum table capacity for treeification      |

The number of colliding entries, number of collision events, insertion path and table capacity are separate concepts.

For the ordinary putVal insertion path, adding the ninth entry to a linked bin containing eight existing entries triggers consideration of treeification.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class HashCollisionGotcha {

    record BadKey(int id) {

        @Override
        public int hashCode() {

            // Every key produces the same hash.
            return 42;
        }
    }

    public static void main(String[] args) {

        Map<BadKey, Integer> map =
                new HashMap<>();

        for (int i = 1; i <= 12; i++) {

            map.put(new BadKey(i), i);

            System.out.println(
                    "Inserted: " + i
                            + ", Size: " + map.size()
            );
        }

        System.out.println(
                map.get(new BadKey(10))
        );
    }
}
```

The class satisfies the equals/hashCode correctness contract because equal keys have equal hashes.

However, its hash distribution is deliberately poor.

## **4. Expected output or behavior**

```
Inserted: 1, Size: 1
Inserted: 2, Size: 2
Inserted: 3, Size: 3
Inserted: 4, Size: 4
Inserted: 5, Size: 5
Inserted: 6, Size: 6
Inserted: 7, Size: 7
Inserted: 8, Size: 8
Inserted: 9, Size: 9
Inserted: 10, Size: 10
Inserted: 11, Size: 11
Inserted: 12, Size: 12
10
```

For this particular workload, the expected ordinary OpenJDK 17/21 insertion progression is:

| Distinct mappings | Table capacity | Bin representation |
| ----------------- | -------------- | ------------------ |
| 1–8               | 16             | Linked list        |
| 9                 | 32             | Linked list        |
| 10                | 64             | Linked list        |
| 11–12             | 64             | Red-black tree     |

The ninth and tenth insertions trigger collision-related resizing rather than immediate treeification.

These internal states are analytically derived; the example does not inspect or print the internal table.

## **5. Corrected Java code**

### **Solution A: Correct the key's hash distribution**

```java
import java.util.HashMap;
import java.util.Map;

public class HashDistributionSolution {

    record CustomerKey(int id) {

        @Override
        public int hashCode() {

            return Integer.hashCode(id);
        }
    }

    public static void main(String[] args) {

        Map<CustomerKey, Integer> map =
                new HashMap<>();

        for (int i = 1; i <= 12; i++) {

            map.put(new CustomerKey(i), i);
        }

        System.out.println(map.size());

        System.out.println(
                map.get(new CustomerKey(10))
        );
    }
}
```

**Output:**

```
12
10
```

For this small sequential integer domain, the keys distribute across distinct buckets in the initial sixteen-bucket table.

The application no longer depends on treeification to compensate for deliberately poor hashing.

### **Solution B: Diagnostic example demonstrating treeification**

The following example intentionally retains collisions to study OpenJDK internals.

```java
import java.lang.reflect.Field;
import java.util.HashMap;

public class TreeificationDiagnostic {

    record CollisionKey(int id)
            implements Comparable<CollisionKey> {

        @Override
        public int hashCode() {
            return 42;
        }

        @Override
        public int compareTo(CollisionKey other) {

            return Integer.compare(id, other.id);
        }
    }

    public static void main(String[] args)
            throws ReflectiveOperationException {

        var map =
                new HashMap<CollisionKey, Integer>(64);

        Field tableField =
                HashMap.class.getDeclaredField("table");

        tableField.setAccessible(true);

        for (int i = 1; i <= 10; i++) {

            map.put(new CollisionKey(i), i);

            Object[] table =
                    (Object[]) tableField.get(map);

            int bucket = 42 & (table.length - 1);

            Object head = table[bucket];

            System.out.printf(
                    "Size=%d, Capacity=%d, Bin=%s%n",
                    map.size(),
                    table.length,
                    head.getClass().getSimpleName()
            );
        }
    }
}
```

Run with Java 17 or Java 21:

```
javac TreeificationDiagnostic.java

java --add-opens java.base/java.util=ALL-UNNAMED \
     TreeificationDiagnostic
```

**Expected OpenJDK output:**

```
Size=1, Capacity=64, Bin=Node
Size=2, Capacity=64, Bin=Node
Size=3, Capacity=64, Bin=Node
Size=4, Capacity=64, Bin=Node
Size=5, Capacity=64, Bin=Node
Size=6, Capacity=64, Bin=Node
Size=7, Capacity=64, Bin=Node
Size=8, Capacity=64, Bin=Node
Size=9, Capacity=64, Bin=TreeNode
Size=10, Capacity=64, Bin=TreeNode
```

This reflective inspection is appropriate for diagnostics and learning, not production application logic. It deliberately opens a strongly encapsulated JDK package.

## **6. Why the solution works**

HashMap prefers resizing when the table is small because increasing capacity can distribute entries that previously occupied the same bucket.

```mermaid
flowchart TD
    insert["Insert key into occupied bin"] --> search["Search existing bin"]
    search --> equivalent{"Equivalent key exists?"}
    equivalent -->|Yes| replace["Replace existing value"]
    equivalent -->|No| append["Append new entry"]
    append --> threshold{"Treeification condition reached?"}
    threshold -->|No| retain["Retain linked bin"]
    threshold -->|Yes| capacity{"Table capacity at least 64?"}
    capacity -->|No| resize["Resize table"]
    resize --> redistribute["Redistribute entries"]
    capacity -->|Yes| convert["Convert bin to red-black tree"]
    replace --> continueOperations["Continue normal map operations"]
    retain --> continueOperations
    redistribute --> continueOperations
    convert --> continueOperations
```

### **Linked bin versus balanced tree bin**

```mermaid
flowchart LR
    subgraph linked [Linked collision bin]
        direction TB
        linked1["Key 1"] --> linked2["Key 2"] --> linked3["Key 3"] --> linked4["Key 4"] --> linked5["Key 5"]
    end

    subgraph tree [Illustrative balanced tree bin]
        direction TB
        tree3["Key 3"] --> tree2["Key 2"]
        tree3 --> tree5["Key 5"]
        tree2 --> tree1["Key 1"]
        tree5 --> tree4["Key 4"]
    end

    linked -->|Treeification| tree
```

The tree shape is illustrative; actual red-black tree structure depends on insertion order, hashes, comparison and balancing operations.

## **7. Internal implementation and mathematical complexity**

### **OpenJDK constants**

```java
static final int TREEIFY_THRESHOLD = 8;

static final int UNTREEIFY_THRESHOLD = 6;

static final int MIN_TREEIFY_CAPACITY = 64;
```

### **Simplified ordinary insertion condition**

```java
if (binCount >= TREEIFY_THRESHOLD - 1) {

    treeifyBin(table, hash);
}
```

The binCount variable's starting position and loop structure explain why the ordinary put path typically considers treeification on the ninth entry.

Other insertion methods can use different internal counting logic.

### **Simplified treeifyBin behavior**

```java
if (table == null
        || table.length < MIN_TREEIFY_CAPACITY) {

    resize();

} else {

    convertBinToTree();
}
```

### **Red-black tree invariants**

A red-black tree maintains the following structural properties:

- Each node is red or black.
- The root is black.
- Null leaves are treated as black.
- A red node cannot have a red child.
- Every path from a node to a descendant null leaf has the same black height.

These properties bound the tree height.

For a tree containing k nodes:

\\[ h\leq2\log_2(k+1) \\]

For 1,023 nodes:

\\[ h\leq20 \\]

A linked list containing the same number of entries can require up to 1,023 candidate inspections.

However, bounded tree height does not automatically guarantee that every HashMap lookup follows only one root-to-leaf path.

### **Why tree-bin lookup can still be linear**

When two keys have the same stored hash:

1. HashMap checks reference identity and equals.
2. If the keys support suitable Comparable ordering, it may use that ordering to select a subtree.
3. If ordering cannot distinguish the keys, the search may need to inspect both subtrees.

Therefore:

| Collision scenario                                     | Lookup complexity |
| ------------------------------------------------------ | ----------------- |
| Well-distributed hashes                                | Expected O(1)     |
| Linked bin containing k entries                        | O(k)              |
| Tree bin with distinguishable hash/comparison ordering | O(log k)          |
| Identical hashes and unsuitable comparison ordering    | O(k) possible     |

This is an important distinction between **red-black tree structural guarantees** and **HashMap key-search guarantees**.

### **Untreeification**

The constant UNTREEIFY_THRESHOLD = 6 is used when splitting tree bins during resizing.

Tree removal also uses structural conditions to decide whether conversion back to a linked bin is appropriate.

It is therefore inaccurate to claim that every tree bin automatically becomes a linked list whenever its size reaches six.

### **Security implications**

Treeification mitigates some hash-collision performance problems, but it is not a complete denial-of-service defense.

Applications accepting externally controlled keys should still enforce request-size limits, cardinality bounds and resource budgets.

## **8. Production best practices**

- Correct poor hashCode implementations instead of depending on treeification.
- Treat treeification thresholds as version-specific implementation details.
- Use JMH, Java Flight Recorder and realistic key distributions when investigating collision-related performance degradation.

Avoid reflective access to internal JDK collections in normal production code.

## **9. Interviewer follow-up questions**

**Q: Why does HashMap require a minimum table capacity of 64 before treeification?**

For smaller tables, resizing can often reduce bucket collisions at lower complexity and memory cost than converting bins into tree nodes.

**Q: Does every HashMap key need to implement Comparable for treeification?**

No. Non-comparable keys can also be stored in tree bins. OpenJDK uses additional tie-breaking logic for insertion, but lookup may require broader searches when hash and comparison ordering cannot distinguish keys.

## **10. Key takeaway**

**Eight is a treeification threshold constant, not an unconditional conversion guarantee; capacity, insertion path and key ordering determine actual behavior.**

# **Q033. Why can recursive or interfering updates inside map computation functions fail?**

## **1. Interview-style answer — 60 seconds**

Map computation methods such as computeIfAbsent, compute and merge execute user-provided functions while determining how a mapping should change.

Those functions should not recursively or structurally modify the same map in ways that interfere with the ongoing computation.

HashMap may detect structural interference using its modification counter and throw ConcurrentModificationException. ConcurrentHashMap can detect certain recursive updates and throw IllegalStateException.

The problem is that the outer computation may depend on internal state that a nested update changes, including bucket structure, mapping existence or reservation state.

Atomic computation does not imply arbitrary reentrant transaction support, and exceptions do not necessarily roll back side effects already performed by the callback.

The safest design keeps computation functions focused on calculating values and moves dependent map mutations, blocking I/O and cross-key orchestration into explicitly coordinated workflows.

## **2. Gotcha / common misconception**

The following assumption is incorrect:

> Because computeIfAbsent is atomic in ConcurrentHashMap, I can safely invoke another computeIfAbsent on the same map inside its mapping function.

Atomicity and reentrancy are different properties.

Even computations involving different keys can interfere with internal bin-level coordination.

## **3. Problematic Java code**

### **Example A: Structural interference in HashMap**

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapRecursiveUpdateGotcha {

    public static void main(String[] args) {

        Map<String, Integer> map =
                new HashMap<>();

        try {

            map.computeIfAbsent("A", key -> {

                map.put("B", 20);

                return 10;
            });

        } catch (RuntimeException exception) {

            System.out.println(
                    exception.getClass().getSimpleName()
            );
        }

        System.out.println(map.containsKey("A"));

        System.out.println(map.get("B"));
    }
}
```

### **Example B: Recursive same-key computation in ConcurrentHashMap**

```java
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentRecursiveUpdateGotcha {

    public static void main(String[] args) {

        var map =
                new ConcurrentHashMap<String, Integer>();

        try {

            map.computeIfAbsent("A", key ->

                    map.computeIfAbsent(
                            "A",
                            nestedKey -> 10
                    )
            );

        } catch (RuntimeException exception) {

            System.out.println(
                    exception.getClass().getSimpleName()
            );
        }

        System.out.println(map.size());
    }
}
```

## **4. Expected output or behavior**

**Example A — OpenJDK 17/21:**

```
ConcurrentModificationException
false
20
```

The outer computation fails, but the nested insertion of B remains.

There is no transactional rollback.

**Example B — OpenJDK 17/21:**

```
IllegalStateException
0
```

The recursive same-key update is detected.

These outcomes apply to the demonstrated execution paths. Detection of arbitrary interfering updates is not guaranteed.

## **5. Corrected Java code**

### **Solution A: Separate calculation from map mutation**

```java
import java.util.HashMap;
import java.util.Map;

public class NonInterferingComputation {

    public static void main(String[] args) {

        Map<String, Integer> map =
                new HashMap<>();

        int dependentValue =
                map.computeIfAbsent(
                        "B",
                        key -> 20
                );

        map.computeIfAbsent(
                "A",
                key -> dependentValue / 2
        );

        System.out.println(map.get("A"));

        System.out.println(map.get("B"));
    }
}
```

**Output:**

```
10
20
```

This is appropriate for sequential execution. It does not establish atomicity across both keys.

### **Solution B: Represent related state as one immutable aggregate**

```java
import java.util.concurrent.ConcurrentHashMap;

public class AtomicAggregateSolution {

    record AccountState(
            int available,
            int reserved
    ) {

        AccountState reserve(int amount) {

            if (amount <= 0 || amount > available) {

                throw new IllegalArgumentException(
                        "Invalid reservation"
                );
            }

            return new AccountState(
                    available - amount,
                    Math.addExact(reserved, amount)
            );
        }
    }

    private final ConcurrentHashMap<String, AccountState>
            accounts = new ConcurrentHashMap<>();

    public void initialize(String accountId, int balance) {

        if (balance < 0) {
            throw new IllegalArgumentException();
        }

        accounts.putIfAbsent(
                accountId,
                new AccountState(balance, 0)
        );
    }

    public AccountState reserve(
            String accountId,
            int amount
    ) {

        return accounts.compute(
                accountId,
                (id, current) -> {

                    if (current == null) {

                        throw new IllegalStateException(
                                "Account not found"
                        );
                    }

                    return current.reserve(amount);
                }
        );
    }

    public static void main(String[] args) {

        var service = new AtomicAggregateSolution();

        service.initialize("A-101", 100);

        System.out.println(
                service.reserve("A-101", 30)
        );
    }
}
```

**Output:**

```
AccountState[available=70, reserved=30]
```

The related state is represented by one immutable value and updated through one atomic mapping operation.

The invariant is:

\\[ available+reserved=100 \\]

For this reservation:

\\[ 70+30=100 \\]

This design is still process-local. Durable financial or inventory transactions require persistence and appropriate transactional guarantees.

## **6. Why the solution works**

### **Problematic recursive computation**

```mermaid
sequenceDiagram
    participant App as Application Thread
    participant Map as ConcurrentHashMap
    participant Fn as Mapping Function
    App->>Map: computeIfAbsent(A)
    Note over Map: Establish computation state
    Map->>Fn: Invoke mapping function
    Fn->>Map: computeIfAbsent(A)
    Note over Map: Detect recursive update
    Map-->>Fn: IllegalStateException
    Fn-->>Map: Propagate exception
    Map-->>App: Computation fails
```

### **Corrected aggregate update**

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant Map as ConcurrentHashMap
    participant T2 as Thread 2
    Note over Map: Account = available 100, reserved 0
    T1->>Map: compute account reservation 30
    Note over Map: Validate and publish immutable state
    Map-->>T1: available 70, reserved 30
    T2->>Map: compute account reservation 20
    Note over Map: Calculate from current state
    Map-->>T2: available 50, reserved 50
```

This illustrates one possible ordering of two successful atomic updates.

No callback recursively modifies the map.

## **7. Internal implementation and complexity**

### **HashMap modification-count detection**

OpenJDK HashMap computation methods use logic conceptually similar to:

```java
int expectedModCount = modCount;

V computed = mappingFunction.apply(key);

if (expectedModCount != modCount) {

    throw new ConcurrentModificationException();
}
```

The modification counter tracks structural changes.

Replacing an existing value may not increment it, so the absence of an exception does not prove that an interfering callback is valid.

### **ConcurrentHashMap reservation nodes**

For certain absent-key computation paths, ConcurrentHashMap uses an internal reservation node while calculating a value.

A nested computation encountering that reservation state can detect recursion and throw IllegalStateException.

Other paths use bin-level synchronization or different internal coordination.

It is inaccurate to describe modern ConcurrentHashMap as using one independent lock for every key.

### **Java Memory Model considerations**

ConcurrentHashMap documents a happens-before relationship between an update for a key and a subsequent non-null retrieval reporting that updated value.

For the immutable AccountState example:

```mermaid
flowchart LR
    construct["Construct immutable AccountState"] -->|Program order| publish["Publish through ConcurrentHashMap"]
    publish -->|Happens-before for observed update| retrieve["Another thread retrieves state"]
    retrieve -->|Program order| readState["Read available and reserved"]
```

This supports safe publication of the immutable state.

It does not establish a consistent snapshot across multiple independently updated keys.

### **Complexity**

Let F represent computation-function cost.

| Operation                     | Expected complexity                        |
| ----------------------------- | ------------------------------------------ |
| computeIfAbsent hit           | O(1)                                       |
| computeIfAbsent miss          | O(1 + F)                                   |
| compute                       | O(1 + F)                                   |
| Nested dependent computations | Depends on dependency graph                |
| Contended computation         | Includes synchronization and waiting costs |

A slow callback can increase contention for other updates, potentially including updates involving different keys in the same bin.

## **8. Production best practices**

- Keep mapping functions short and non-interfering.
- Model related state as one immutable aggregate when the consistency boundary naturally fits one key.
- Avoid executing non-idempotent external side effects inside map computations.

For cross-key transactions, use explicit coordination or an appropriate transactional storage system. For cross-service workflows, consider idempotency, outbox or Saga patterns only when the business consistency requirements justify them.

## **9. Interviewer follow-up questions**

**Q: Does ConcurrentModificationException mean another thread modified the map?**

No. Structural interference can occur entirely within one thread, including inside a map computation callback.

**Q: If a mapping function throws an exception, are all its side effects rolled back?**

No. The failed mapping update has its documented exception semantics, but unrelated mutations, external calls and mutable-object changes performed by the callback are not automatically rolled back.

## **10. Key takeaway**

**Atomic map computation is not a reentrant transaction mechanism; callbacks must respect the map's computation contract and consistency boundary.**

# **Q034. Why can HashSet contain logically duplicate domain objects?**

## **1. Interview-style answer — 60 seconds**

HashSet guarantees uniqueness according to Java object equality, not according to an application's informal definition of duplicate business data.

If a domain class does not override equals and hashCode appropriately, two distinct instances representing the same customer, order or product can be treated as different elements.

The default Object.equals implementation uses reference identity. HashSet therefore cannot infer that two objects with identical field values represent the same business identity.

A correct solution defines equality and hashing using stable fields that represent the intended identity. Immutable records are useful when equality should include all record components.

For entities, equality must be designed carefully because mutable fields and database-generated identifiers can change during the entity lifecycle. Deduplication semantics should be explicit rather than accidentally inherited from object identity.

## **2. Gotcha / common misconception**

HashSet does not automatically compare every field of an object.

These are different concepts:

| Equality type       | Meaning                                   |
| ------------------- | ----------------------------------------- |
| Reference identity  | Same object instance                      |
| Logical equality    | Equal according to equals                 |
| Business identity   | Same domain entity or business identifier |
| Structural equality | Equivalent component values               |

HashSet uses logical equality together with hashing.

The application must ensure that logical equality represents the intended domain semantics.

## **3. Problematic Java code**

```java
import java.util.HashSet;
import java.util.Set;

public class HashSetDuplicateGotcha {

    static final class Customer {

        private final long id;

        private final String name;

        Customer(long id, String name) {

            this.id = id;
            this.name = name;
        }
    }

    public static void main(String[] args) {

        Set<Customer> customers =
                new HashSet<>();

        Customer first =
                new Customer(101, "Alice");

        Customer second =
                new Customer(101, "Alice");

        System.out.println(customers.add(first));

        System.out.println(customers.add(second));

        System.out.println(first.equals(second));

        System.out.println(customers.size());
    }
}
```

## **4. Expected output or behavior**

```
true
true
false
2
```

Both objects represent the same apparent business customer, but they are distinct according to the inherited Object.equals implementation.

HashSet is behaving correctly according to the supplied equality semantics.

## **5. Corrected Java code**

### **Solution A: Define stable domain identity**

```java
import java.util.HashSet;
import java.util.Set;

public class HashSetEqualitySolution {

    static final class Customer {

        private final long id;

        private final String name;

        Customer(long id, String name) {

            this.id = id;
            this.name = name;
        }

        @Override
        public boolean equals(Object other) {

            if (this == other) {
                return true;
            }

            return other instanceof Customer customer
                    && id == customer.id;
        }

        @Override
        public int hashCode() {

            return Long.hashCode(id);
        }
    }

    public static void main(String[] args) {

        Set<Customer> customers =
                new HashSet<>();

        System.out.println(
                customers.add(
                        new Customer(101, "Alice")
                )
        );

        System.out.println(
                customers.add(
                        new Customer(101, "Alice Smith")
                )
        );

        System.out.println(customers.size());
    }
}
```

**Output:**

```
true
false
1
```

Customer equality depends on stable identity rather than the mutable or potentially changing customer name.

### **Solution B: Use immutable composite identity records**

```java
import java.util.HashSet;
import java.util.Set;

public class CompositeIdentitySolution {

    record CustomerKey(
            String tenantId,
            long customerId
    ) {}

    public static void main(String[] args) {

        Set<CustomerKey> processed =
                new HashSet<>();

        System.out.println(
                processed.add(
                        new CustomerKey("tenant-a", 101)
                )
        );

        System.out.println(
                processed.add(
                        new CustomerKey("tenant-a", 101)
                )
        );

        System.out.println(
                processed.add(
                        new CustomerKey("tenant-b", 101)
                )
        );

        System.out.println(processed.size());
    }
}
```

**Output:**

```
true
false
true
2
```

Tenant identity is included to prevent accidental deduplication across tenant boundaries.

## **6. Why the solution works**

HashSet is backed by a HashMap in OpenJDK.

The set elements are stored as map keys, with a shared internal placeholder as the associated value.

```mermaid
flowchart TD
    addCustomer["HashSet.add(customer)"] --> hash["Calculate customer hashCode"]
    hash --> bucket["Locate candidate bucket"]
    bucket --> equivalent{"Equivalent key exists?"}
    equivalent -->|Yes| duplicate["Return false<br/>Set size unchanged"]
    equivalent -->|No| insert["Insert customer as backing map key"]
    insert --> added["Return true<br/>Increase set size"]
```

When equals and hashCode consistently represent business identity, equivalent domain objects resolve to the same logical set element.

## **7. Internal implementation and complexity**

### **Conceptual HashSet representation**

```java
private transient HashMap<E, Object> map;

private static final Object PRESENT =
        new Object();
```

### **Conceptual add implementation**

```java
public boolean add(E element) {

    return map.put(element, PRESENT) == null;
}
```

Because HashSet stores a non-null placeholder value, a null return from put indicates that no previous mapping existed.

### **Equality and hashing contract**

\\[ a.equals(b)=true \Rightarrow a.hashCode()=b.hashCode() \\]

However:

\\[ a.hashCode()=b.hashCode() \not\Rightarrow a.equals(b)=true \\]

A hash collision does not automatically make two elements duplicates.

### **Complexity**

| Operation          | HashSet                 |
| ------------------ | ----------------------- |
| add                | Expected amortized O(1) |
| contains           | Expected O(1)           |
| remove             | Expected O(1)           |
| Iteration          | O(capacity + size)      |
| Additional storage | O(capacity + size)      |

The costs assume reasonably distributed hashes and constant-time equality operations.

### **Distributed deduplication limitation**

Consider:

```java
Set<String> processedEventIds =
        new HashSet<>();
```

This only tracks events within the current set instance.

It does not protect against:

- Application restart.
- Multiple service replicas.
- Consumer rebalancing.
- Concurrent processing without coordination.
- Event replay after local state is lost.

For durable event deduplication, a database uniqueness constraint or transactional idempotency store may be more appropriate.

## **8. Production best practices**

- Define entity identity and value-object equality deliberately.
- Prefer immutable identifiers for deduplication keys.
- Do not rely on process-local HashSet state for distributed exactly-once business processing.

For JPA/Hibernate entities, consider proxy behavior, transient entity identity and database-generated identifier assignment before defining equals and hashCode.

## **9. Interviewer follow-up questions**

**Q: Does HashSet.add replace an existing equal object with the newly supplied object?**

No. It returns false and retains the existing set element.

**Q: Can two objects with identical hash codes both exist in HashSet?**

Yes. If equals considers them different, HashSet can retain both.

## **10. Key takeaway**

**HashSet guarantees uniqueness according to equals and hashCode, not according to an application's unstated business identity.**

# **Q035. Why does BigDecimal behave differently in HashSet and TreeSet?**

## **1. Interview-style answer — 60 seconds**

BigDecimal is a classic example of a Java type whose natural ordering is inconsistent with equals.

Its equals method considers both numerical value and scale. Therefore, BigDecimal values constructed from `"1.0"` and `"1.00"` are not equal because their scales differ.

However, compareTo compares numerical magnitude, so those two values compare as zero.

HashSet uses equals and hashCode, meaning it can retain both representations. TreeSet uses natural ordering or a supplied comparator to determine element equivalence, so it treats them as the same element.

Neither collection is inherently incorrect. The application must decide whether scale is meaningful. For numerical deduplication, canonicalize values consistently. For scale-sensitive identity, preserve the scale or use a comparator consistent with equals.

## **2. Gotcha / common misconception**

```java
BigDecimal a = new BigDecimal("1.0");

BigDecimal b = new BigDecimal("1.00");
```

| Expression     | Result |
| -------------- | ------ |
| a.equals(b)    | false  |
| a.compareTo(b) | 0      |
| a.scale()      | 1      |
| b.scale()      | 2      |

Mathematical equivalence and representation equality are different.

## **3. Problematic Java code**

```java
import java.math.BigDecimal;
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class BigDecimalSetGotcha {

    public static void main(String[] args) {

        BigDecimal first =
                new BigDecimal("1.0");

        BigDecimal second =
                new BigDecimal("1.00");

        Set<BigDecimal> hashSet =
                new HashSet<>();

        Set<BigDecimal> treeSet =
                new TreeSet<>();

        hashSet.add(first);
        hashSet.add(second);

        treeSet.add(first);
        treeSet.add(second);

        System.out.println(
                first.equals(second)
        );

        System.out.println(
                first.compareTo(second)
        );

        System.out.println(
                "HashSet size: " + hashSet.size()
        );

        System.out.println(
                "TreeSet size: " + treeSet.size()
        );
    }
}
```

## **4. Expected output or behavior**

```
false
0
HashSet size: 2
TreeSet size: 1
```

HashSet preserves both scale-sensitive representations.

TreeSet retains only one element because the natural ordering considers them equivalent.

## **5. Corrected Java code**

### **Solution A: Normalize values for numerical equality**

```java
import java.math.BigDecimal;
import java.util.HashSet;
import java.util.Set;

public class BigDecimalNormalizationSolution {

    static BigDecimal normalize(BigDecimal value) {

        return value.stripTrailingZeros();
    }

    public static void main(String[] args) {

        Set<BigDecimal> amounts =
                new HashSet<>();

        amounts.add(
                normalize(new BigDecimal("1.0"))
        );

        amounts.add(
                normalize(new BigDecimal("1.00"))
        );

        System.out.println(amounts.size());

        System.out.println(
                amounts.contains(
                        normalize(
                                new BigDecimal("1.000")
                        )
                )
        );
    }
}
```

**Output:**

```
1
true
```

Normalization must be applied consistently to both insertion and lookup.

### **Solution B: Preserve scale-sensitive identity in TreeSet**

```java
import java.math.BigDecimal;
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class ScaleSensitiveTreeSetSolution {

    public static void main(String[] args) {

        Comparator<BigDecimal> comparator =
                Comparator
                        .<BigDecimal>naturalOrder()
                        .thenComparingInt(
                                BigDecimal::scale
                        );

        Set<BigDecimal> amounts =
                new TreeSet<>(comparator);

        amounts.add(new BigDecimal("1.0"));

        amounts.add(new BigDecimal("1.00"));

        System.out.println(amounts.size());

        System.out.println(amounts);
    }
}
```

**Output:**

```
2
[1.0, 1.00]
```

The comparator first compares numerical value and then scale.

For BigDecimal, this makes comparator equivalence consistent with equals.

### **Solution C: Explicit monetary precision policy**

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class MonetaryPrecisionSolution {

    static BigDecimal normalizeAmount(
            BigDecimal amount
    ) {

        return amount.setScale(
                2,
                RoundingMode.UNNECESSARY
        );
    }

    public static void main(String[] args) {

        BigDecimal first =
                normalizeAmount(
                        new BigDecimal("1.0")
                );

        BigDecimal second =
                normalizeAmount(
                        new BigDecimal("1.00")
                );

        System.out.println(first.equals(second));

        System.out.println(first);
    }
}
```

**Output:**

```
true
1.00
```

The two-decimal policy is illustrative. Real monetary precision must follow the currency and business-domain rules.

## **6. Why the solution works**

A BigDecimal represents:

\\[ value=unscaledValue\times10^{-scale} \\]

For the first value:

\\[ 1.0=10\times10^{-1} \\]

For the second value:

\\[ 1.00=100\times10^{-2} \\]

The numerical values are equal, but the representation components differ.

```mermaid
flowchart TD
    first["BigDecimal 1.0"] --> equalsCheck["equals comparison"]
    second["BigDecimal 1.00"] --> equalsCheck
    equalsCheck --> scale["Different scales"]
    scale --> hashSet["HashSet retains both"]

    first --> compareCheck["compareTo comparison"]
    second --> compareCheck
    compareCheck --> magnitude["Equal numerical magnitude"]
    magnitude --> treeSet["TreeSet retains one"]
```

## **7. Internal implementation and complexity**

### **Hash-based versus comparison-based equivalence**

HashSet determines equivalence using:

```java
a.equals(b)
```

TreeSet determines equivalence using:

```java
comparator.compare(a, b) == 0
```

or:

```java
a.compareTo(b) == 0
```

### **Consistency with equals**

A comparator is consistent with equals when:

\\[ compare(a,b)=0 \iff a.equals(b) \\]

BigDecimal natural ordering does not satisfy this equivalence for differently scaled representations of the same number.

### **Cross-collection equality asymmetry**

Consider:

```java
Set<BigDecimal> hash =
        new HashSet<>();

Set<BigDecimal> tree =
        new TreeSet<>();

hash.add(new BigDecimal("1.0"));

tree.add(new BigDecimal("1.00"));

System.out.println(hash.equals(tree));

System.out.println(tree.equals(hash));
```

For standard implementations:

```
false
true
```

The two sets use incompatible element-equivalence rules.

This is an important example of why sorted-set ordering should generally be consistent with equals when interoperating through the Set contract.

### **Complexity**

| Operation        | HashSet        | TreeSet              |
| ---------------- | -------------- | -------------------- |
| add              | Expected O(1)  | O(log N) comparisons |
| contains         | Expected O(1)  | O(log N) comparisons |
| remove           | Expected O(1)  | O(log N) comparisons |
| Sorted iteration | Not guaranteed | O(N)                 |

BigDecimal arithmetic, comparison, hashing and normalization costs also depend on representation size and scale. They should not be assumed to be constant-time for arbitrarily large numbers.

### **Normalization nuance**

```java
new BigDecimal("1000")
        .stripTrailingZeros();
```

Can produce a representation such as:

```
1E+3
```

with a negative scale.

Canonical numerical equality does not necessarily preserve the original display format.

## **8. Production best practices**

- Define monetary equality, currency and precision policies explicitly.
- Normalize values consistently at appropriate domain boundaries.
- Avoid using floating-point constructors for exact decimal business amounts when a decimal string or another exact representation is available.

Do not normalize away scale when it represents measurement precision, regulatory requirements or other meaningful domain information.

## **9. Interviewer follow-up questions**

**Q: Does BigDecimal.compareTo consider scale?**

It compares numerical value, not scale as an independent equality criterion. Numerically equal values with different scales compare as zero.

**Q: Why is&#x20;**`new BigDecimal(0.1)`**&#x20;often problematic?**

The double value 0.1 is not represented exactly in binary floating point. The constructor captures that binary floating-point value as a decimal representation. Use `new BigDecimal("0.1")` when exact decimal input is intended.

## **10. Key takeaway**

**BigDecimal equals is representation-sensitive, while compareTo is numerical; choose collection equivalence according to the domain's intended semantics.**

# **Q036. Why can TreeSet silently discard distinct objects?**

## **1. Interview-style answer — 60 seconds**

TreeSet uses a comparator or natural ordering to determine both element ordering and uniqueness.

If comparing two objects returns zero, TreeSet considers them equivalent, even when their equals method returns false.

A common mistake is sorting employees by salary or orders by timestamp without adding an appropriate tie-breaker. Two distinct employees with identical salaries then compare as zero, causing the second insertion to return false.

This behavior follows TreeSet's comparison-based semantics, but it can violate the general Set equality expectations when ordering is inconsistent with equals.

The solution is to design a comparator whose zero-equivalence matches the intended identity, or choose a List when duplicate sort keys must be preserved. Ordering requirements and uniqueness requirements should be modeled separately when they represent different business concepts.

## **2. Gotcha / common misconception**

The following comparator does more than determine display order when used by TreeSet:

```java
Comparator.comparingInt(Employee::salary)
```

It also determines which employees the set considers equivalent.

Two employees earning the same salary can be treated as one element.

## **3. Problematic Java code**

```java
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class TreeSetComparatorGotcha {

    record Employee(
            long id,
            String name,
            int salary
    ) {}

    public static void main(String[] args) {

        Set<Employee> employees =
                new TreeSet<>(
                        Comparator.comparingInt(
                                Employee::salary
                        )
                );

        Employee alice =
                new Employee(101, "Alice", 100_000);

        Employee bob =
                new Employee(102, "Bob", 100_000);

        System.out.println(alice.equals(bob));

        System.out.println(employees.add(alice));

        System.out.println(employees.add(bob));

        System.out.println(employees.size());
    }
}
```

## **4. Expected output or behavior**

```
false
true
false
1
```

Bob is not inserted because the comparator returns zero for Alice and Bob.

TreeSet does not throw an exception.

This makes the defect particularly dangerous in data-processing pipelines where insertion results are ignored.

## **5. Corrected Java code**

### **Solution A: Comparator consistent with record equality**

```java
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class TreeSetComparatorSolution {

    record Employee(
            long id,
            String name,
            int salary
    ) {}

    public static void main(String[] args) {

        Comparator<Employee> ordering =
                Comparator
                        .comparingInt(Employee::salary)
                        .thenComparingLong(Employee::id)
                        .thenComparing(Employee::name);

        Set<Employee> employees =
                new TreeSet<>(ordering);

        employees.add(
                new Employee(101, "Alice", 100_000)
        );

        employees.add(
                new Employee(102, "Bob", 100_000)
        );

        employees.forEach(
                employee ->
                        System.out.println(employee.name())
        );

        System.out.println(employees.size());
    }
}
```

**Output:**

```
Alice
Bob
2
```

For this record with non-null names, all equality-defining components participate in the comparator.

### **Solution B: Use a List when uniqueness is not required**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class EmployeeSortingSolution {

    record Employee(
            long id,
            String name,
            int salary
    ) {}

    public static void main(String[] args) {

        List<Employee> employees =
                new ArrayList<>(
                        List.of(
                                new Employee(
                                        101, "Alice", 100_000
                                ),
                                new Employee(
                                        102, "Bob", 100_000
                                )
                        )
                );

        employees.sort(
                Comparator.comparingInt(
                        Employee::salary
                )
        );

        employees.forEach(
                employee ->
                        System.out.println(employee.name())
        );
    }
}
```

**Output:**

```
Alice
Bob
```

List.sort preserves elements that compare as zero. Its documented stable sorting semantics preserve their relative encounter order.

### **Solution C: Separate identity from sorting**

```java
Map<Long, Employee> employeesById =
        new HashMap<>();

employeesById.put(employee.id(), employee);

List<Employee> sorted =
        employeesById.values()
                .stream()
                .sorted(
                        Comparator
                                .comparingInt(Employee::salary)
                                .thenComparingLong(Employee::id)
                )
                .toList();
```

This fragment is appropriate when employee ID determines uniqueness and salary determines presentation order.

It avoids overloading one comparator with two distinct domain responsibilities.

## **6. Why the solution works**

```mermaid
flowchart TD
    insert["Insert employee into TreeSet"] --> compare["Compare with existing tree node"]
    compare --> result{"Comparison result"}
    result -->|Negative| left["Search left subtree"]
    result -->|Positive| right["Search right subtree"]
    result -->|Zero| equivalent["Equivalent element already exists"]
    left --> proceed["Continue search or insert"]
    right --> proceed
    equivalent --> duplicate["Return false without inserting"]
```

With a salary-only comparator:

\\[ compare(Alice,Bob)=0 \\]

With a salary-and-ID comparator:

\\[ compare(Alice,Bob)<0 \\]

The second employee now occupies a distinct ordered position.

## **7. Internal implementation and complexity**

TreeSet is backed by a NavigableMap, ordinarily TreeMap.

Conceptually:

```java
public boolean add(E element) {

    return backingMap.put(element, PRESENT) == null;
}
```

TreeMap uses comparison-based key equivalence.

### **Comparator composition**

```java
Comparator<Employee> ordering =
        Comparator
                .comparingInt(Employee::salary)
                .thenComparingLong(Employee::id);
```

The secondary comparator is evaluated only when the primary comparison returns zero.

For a comparator with m comparison stages, worst-case comparison cost is:

\\[ C=C_1+C_2+\cdots+C_m \\]

TreeSet insertion complexity becomes:

\\[ O(C\log N) \\]

### **Collection selection trade-off**

| Requirement                                   | Appropriate structure      |
| --------------------------------------------- | -------------------------- |
| Unique elements with no sorted order          | HashSet                    |
| Unique elements with encounter order          | LinkedHashSet              |
| Unique elements with maintained sorted order  | TreeSet                    |
| Sorted elements allowing duplicates           | List plus sorting          |
| Unique business ID and independent sort order | Map plus sorted projection |
| Multiple values for the same sort key         | TreeMap of collections     |

### **Why adding an ID tie-breaker is not always sufficient**

Suppose Employee.equals compares only employee ID.

A comparator that compares salary before ID can distinguish two objects with the same ID but different salaries.

Such a comparator remains inconsistent with equals.

When equality represents entity identity and sorting represents changing business attributes, a separate identity index and sorted projection are often simpler and safer.

## **8. Production best practices**

- Treat comparator-zero equivalence as part of a sorted collection's data model.
- Verify that tie-breakers reflect the intended uniqueness semantics.
- Prefer List sorting or a separate ordered index when ordering and identity have different meanings.

## **9. Interviewer follow-up questions**

**Q: Can TreeSet.contains return true for an object that is not equal to any stored object?**

Yes. It can return true when the comparator considers the supplied object equivalent to a stored element.

**Q: Does List.sort remove objects that compare as zero?**

No. Sorting reorders elements; it does not deduplicate them.

## **10. Key takeaway**

**In TreeSet, comparator equality determines uniqueness; a comparator designed only for display sorting can silently lose distinct business objects.**

# **Q037. Why is subtraction unsafe inside an integer comparator?**

## **1. Interview-style answer — 60 seconds**

A comparator only needs to return a negative number, zero or a positive number to express ordering. Developers sometimes implement integer comparison using subtraction, such as `a - b`.

This is unsafe because Java int arithmetic uses signed thirty-two-bit values and overflow does not normally throw an exception.

If the mathematical difference exceeds the representable integer range, the result wraps around and may have the opposite sign.

The comparator can then report incorrect ordering, violate antisymmetry or transitivity, corrupt sorted collection semantics, or cause a sorting algorithm to detect a comparator contract violation.

The correct approach is Integer.compare, Long.compare or comparator factories such as Comparator.comparingInt and comparingLong. For descending ordering, use reversed or reverse the comparison operands rather than negating an arbitrary comparator result.

## **2. Gotcha / common misconception**

```java
Comparator<Integer> comparator =
        (a, b) -> a - b;
```

This works for many ordinary inputs but fails near integer boundaries.

Java int range:

\\[ -2^{31}\leq x\leq2^{31}-1 \\]

That is:

```
Minimum: -2147483648
Maximum:  2147483647
```

The mathematical difference between two valid integers may not itself fit inside an int.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class ComparatorOverflowGotcha {

    public static void main(String[] args) {

        Comparator<Integer> unsafe =
                (a, b) -> a - b;

        int maximum = Integer.MAX_VALUE;

        int minimum = Integer.MIN_VALUE;

        System.out.println(
                unsafe.compare(maximum, minimum)
        );

        List<Integer> values =
                new ArrayList<>(
                        List.of(minimum, maximum)
                );

        values.sort(unsafe);

        System.out.println(values);
    }
}
```

## **4. Expected output or behavior**

For standard OpenJDK 17/21:

```
-1
[2147483647, -2147483648]
```

The comparator incorrectly reports that Integer.MAX_VALUE is smaller than Integer.MIN_VALUE.

The sorting result is consequently incorrect.

## **5. Corrected Java code**

### **Solution A: Integer.compare**

```java
import java.util.ArrayList;
import java.util.List;

public class SafeIntegerComparator {

    public static void main(String[] args) {

        List<Integer> values =
                new ArrayList<>(
                        List.of(
                                Integer.MIN_VALUE,
                                Integer.MAX_VALUE,
                                0
                        )
                );

        values.sort(Integer::compare);

        System.out.println(values);

        System.out.println(
                Integer.compare(
                        Integer.MAX_VALUE,
                        Integer.MIN_VALUE
                )
        );
    }
}
```

**Output:**

```
[-2147483648, 0, 2147483647]
1
```

### **Solution B: Comparator factories for domain objects**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class SafePriorityComparator {

    record Task(
            long id,
            int priority
    ) {}

    public static void main(String[] args) {

        List<Task> tasks =
                new ArrayList<>(
                        List.of(
                                new Task(
                                        1,
                                        Integer.MIN_VALUE
                                ),
                                new Task(
                                        2,
                                        Integer.MAX_VALUE
                                ),
                                new Task(3, 0)
                        )
                );

        tasks.sort(
                Comparator
                        .comparingInt(Task::priority)
                        .reversed()
                        .thenComparingLong(Task::id)
        );

        tasks.forEach(
                task ->
                        System.out.println(
                                task.priority()
                        )
        );
    }
}
```

**Output:**

```
2147483647
0
-2147483648
```

### **Solution C: Avoid unsafe comparator negation**

Problematic descending comparator:

```java
Comparator<Integer> descending =
        (a, b) -> -original.compare(a, b);
```

Correct approach:

```java
Comparator<Integer> descending =
        original.reversed();
```

An arbitrary valid comparator can return Integer.MIN_VALUE. Negating that value overflows and remains negative.

## **6. Why the solution works**

Integer.compare conceptually performs relational comparisons rather than arithmetic subtraction.

```java
public static int compare(int x, int y) {

    return x < y
            ? -1
            : x == y
                ? 0
                : 1;
}
```

```mermaid
flowchart TD
    compare["Compare integers x and y"] --> less{"x less than y?"}
    less -->|Yes| negative["Return -1"]
    less -->|No| equal{"x equals y?"}
    equal -->|Yes| zero["Return 0"]
    equal -->|No| positive["Return 1"]
```

No potentially overflowing difference is calculated.

## **7. Internal implementation and mathematical analysis**

### **Overflow calculation**

Let:

\\[ a=2147483647 \\]

\\[ b=-2147483648 \\]

The mathematical difference is:

\\[ a-b=4294967295 \\]

However, Java int arithmetic retains the low-order 32 bits.

\\[ 4294967295\bmod2^{32}=4294967295 \\]

Interpreted as a signed two's-complement integer, this bit pattern represents:

\\[ -1 \\]

The comparator therefore returns a negative result when it should return a positive one.

### **Antisymmetry violation**

Consider:

```java
int a = Integer.MIN_VALUE;

int b = 0;

System.out.println(a - b);

System.out.println(b - a);
```

**Output:**

```
-2147483648
-2147483648
```

Both directions return a negative number.

A valid comparator requires:

\\[ sgn(compare(a,b)) = -sgn(compare(b,a)) \\]

The subtraction comparator violates this requirement.

### **Transitivity violation**

Let:

```
a = Integer.MAX_VALUE
b = 0
c = -1
```

Then:

```
a - b = 2147483647  (positive)
b - c = 1           (positive)
a - c = -2147483648 (negative)
```

The comparator reports:

\\[ a>b,\quad b>c,\quad a\<c \\]

This violates transitivity.

### **Complexity**

| Comparison method       | Complexity                             | Overflow-safe |
| ----------------------- | -------------------------------------- | ------------- |
| a - b                   | O(1)                                   | No            |
| Integer.compare(a, b)   | O(1)                                   | Yes           |
| Long.compare(a, b)      | O(1)                                   | Yes           |
| Comparator.comparingInt | O(1), assuming constant-time extractor | Yes           |

There is no sound reason to trade comparator correctness for subtraction-based micro-optimization.

## **8. Production best practices**

- Use Integer.compare, Long.compare and standard comparator factories.
- Test minimum, maximum, zero, negative values and equal values.
- Avoid narrowing long differences to int or subtracting timestamps to determine ordering.

For timestamp comparisons, prefer Instant.compareTo or Long.compare as appropriate.

## **9. Interviewer follow-up questions**

**Q: Would&#x20;**`Math.subtractExact(a, b)`**&#x20;solve the comparator problem?**

It detects overflow by throwing ArithmeticException, but it does not provide a valid total ordering for all int inputs. Integer.compare is the appropriate solution.

**Q: Why is casting a long subtraction result to int unsafe?**

The long subtraction can overflow, and narrowing to int can discard significant bits or change the sign. Use Long.compare directly.

## **10. Key takeaway**

**Comparators must compare values, not subtract them; integer overflow can invalidate ordering and collection correctness.**

# **Q038. Why can mutating an element break HashSet or TreeSet lookup?**

## **1. Interview-style answer — 60 seconds**

HashSet and TreeSet rely on different structural invariants, but both can fail when an element changes fields used to determine its position or identity.

HashSet stores elements according to their hash and equality semantics. Changing a hash-defining field after insertion can make the element unreachable through normal lookup.

TreeSet positions elements according to natural ordering or a comparator. Changing a comparison-defining field does not automatically relocate the existing tree node, potentially violating the search-tree ordering invariant.

The element may remain visible during iteration while contains or remove fails.

The recommended solution is to use immutable collection keys or immutable ordering projections. If an ordering attribute must change, remove the element before mutation and reinsert it under appropriate coordination, or maintain identity and ordering through separate data structures.

## **2. Gotcha / common misconception**

A collection does not automatically monitor field changes inside its elements.

| Collection    | Invariant at risk              |
| ------------- | ------------------------------ |
| HashSet       | Hash and equality consistency  |
| TreeSet       | Comparison-based tree ordering |
| PriorityQueue | Heap ordering                  |
| HashMap       | Key hashing and equality       |
| TreeMap       | Key comparison ordering        |

Changing a field unrelated to equality, hashing or ordering does not necessarily cause a structural problem.

## **3. Problematic Java code**

```java
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class MutableSetElementGotcha {

    static final class Key
            implements Comparable<Key> {

        private int value;

        Key(int value) {
            this.value = value;
        }

        void changeValue(int value) {
            this.value = value;
        }

        @Override
        public int compareTo(Key other) {

            return Integer.compare(
                    value,
                    other.value
            );
        }

        @Override
        public boolean equals(Object other) {

            return other instanceof Key key
                    && value == key.value;
        }

        @Override
        public int hashCode() {

            return Integer.hashCode(value);
        }

        @Override
        public String toString() {

            return Integer.toString(value);
        }
    }

    public static void main(String[] args) {

        Key first = new Key(10);

        Key second = new Key(20);

        Key third = new Key(30);

        Set<Key> hashSet = new HashSet<>();

        Set<Key> treeSet = new TreeSet<>();

        hashSet.add(first);
        hashSet.add(second);
        hashSet.add(third);

        treeSet.add(second);
        treeSet.add(first);
        treeSet.add(third);

        first.changeValue(40);

        System.out.println(
                "HashSet contains: "
                        + hashSet.contains(first)
        );

        System.out.println(
                "TreeSet contains: "
                        + treeSet.contains(first)
        );

        System.out.println(treeSet);

        System.out.println(
                "TreeSet remove: "
                        + treeSet.remove(first)
        );
    }
}
```

## **4. Expected output or behavior**

For the demonstrated OpenJDK 17/21 execution:

```
HashSet contains: false
TreeSet contains: false
[40, 20, 30]
TreeSet remove: false
```

The TreeSet iteration result is no longer sorted according to the elements' current values.

The mutated element remains physically positioned in the old tree location.

These outcomes are implementation-derived illustrations of violated collection invariants, not portable guarantees for arbitrary mutable-element misuse.

## **5. Corrected Java code**

### **Solution A: Use immutable elements and explicit replacement**

```java
import java.util.Set;
import java.util.TreeSet;

public class ImmutableSetElementSolution {

    record Key(int value)
            implements Comparable<Key> {

        @Override
        public int compareTo(Key other) {

            return Integer.compare(
                    value,
                    other.value
            );
        }
    }

    public static void main(String[] args) {

        Set<Key> keys = new TreeSet<>();

        Key original = new Key(10);

        keys.add(original);
        keys.add(new Key(20));
        keys.add(new Key(30));

        keys.remove(original);

        keys.add(new Key(40));

        System.out.println(keys);

        System.out.println(
                keys.contains(new Key(40))
        );
    }
}
```

**Output:**

```
[Key[value=20], Key[value=30], Key[value=40]]
true
```

### **Solution B: Remove before mutation and reinsert**

```java
if (!sortedSet.remove(employee)) {

    throw new IllegalStateException(
            "Employee not indexed"
    );
}

employee.changeSalary(newSalary);

if (!sortedSet.add(employee)) {

    throw new IllegalStateException(
            "New ordering key conflicts"
    );
}
```

This fragment assumes exclusive access and a valid collection before mutation.

It is not failure-atomic: if mutation or reinsertion fails, the original mapping may already have been removed. A production implementation must validate conflicts in advance or provide rollback/replacement semantics.

### **Solution C: Maintain immutable ordering projections**

```java
import java.util.Comparator;
import java.util.HashMap;
import java.util.Map;
import java.util.NavigableSet;
import java.util.TreeSet;

public class ImmutableOrderingIndex {

    record Employee(long id, int salary) {}

    record SalaryKey(int salary, long id) {}

    private final Map<Long, Employee> employees =
            new HashMap<>();

    private final NavigableSet<SalaryKey> salaryIndex =
            new TreeSet<>(
                    Comparator
                            .comparingInt(SalaryKey::salary)
                            .thenComparingLong(SalaryKey::id)
            );

    public synchronized void upsert(Employee employee) {

        Employee previous =
                employees.get(employee.id());

        if (previous != null) {

            salaryIndex.remove(
                    new SalaryKey(
                            previous.salary(),
                            previous.id()
                    )
            );
        }

        employees.put(employee.id(), employee);

        salaryIndex.add(
                new SalaryKey(
                        employee.salary(),
                        employee.id()
                )
        );
    }

    public synchronized Employee highestPaid() {

        if (salaryIndex.isEmpty()) {
            return null;
        }

        return employees.get(
                salaryIndex.last().id()
        );
    }

    public static void main(String[] args) {

        var index = new ImmutableOrderingIndex();

        index.upsert(new Employee(1, 100));

        index.upsert(new Employee(2, 200));

        index.upsert(new Employee(1, 300));

        System.out.println(index.highestPaid());
    }
}
```

**Output:**

```
Employee[id=1, salary=300]
```

The monitor coordinates ordinary updates to both indexes. This remains an in-memory example rather than a durable or fully failure-atomic indexing system.

## **6. Why the solution works**

### **Broken TreeSet ordering after mutation**

```mermaid
flowchart LR
    subgraph before [Before mutation]
        direction TB
        oldRoot["20"] -->|Left| oldLeft["10"]
        oldRoot -->|Right| oldRight["30"]
    end

    subgraph after [After changing 10 to 40]
        direction TB
        newRoot["20"] -->|Left| newLeft["40: incorrect position"]
        newRoot -->|Right| newRight["30"]
    end
```

### **Failed lookup**

```mermaid
flowchart TD
    search["Search for 40"] --> root["Compare against root 20"]
    root -->|40 greater than 20| right["Search right subtree"]
    right --> child["Compare against 30"]
    child -->|40 greater than 30| nextChild["Search right child"]
    nextChild --> missing["No node found"]
    missing -.-> misplaced["Actual object 40 remains in left subtree"]
```

TreeSet does not scan every node to compensate for a violated ordering invariant.

## **7. Internal implementation and complexity**

### **HashSet invariant**

For an element inserted using hash h:

\\[ bucketIndex=h\ \&\ (capacity-1) \\]

If the element's current hash becomes h′, lookup may search a different bucket or reject the stored hash.

### **TreeSet invariant**

For each tree node x:

\\[ compare(left,x)<0 \\]

\\[ compare(right,x)>0 \\]

These conditions extend to the corresponding subtrees.

Mutating a comparison-defining field can violate these conditions without changing the tree links.

### **Complexity**

| Operation                                 | HashSet                              | TreeSet              |
| ----------------------------------------- | ------------------------------------ | -------------------- |
| Insert immutable element                  | Expected O(1)                        | O(log N)             |
| Remove immutable element                  | Expected O(1)                        | O(log N)             |
| Explicit remove and reinsert              | Expected O(1)                        | O(log N)             |
| Rebuild collection from N elements        | Expected O(N), plus source traversal | O(N log N) generally |
| Automatic relocation after field mutation | Unsupported                          | Unsupported          |

### **Concurrency implications**

Declaring the mutable field volatile does not solve the structural problem.

```java
private volatile int salary;
```

Volatile can provide visibility guarantees for the field, but it does not automatically:

- Recompute a stored hash.
- Relocate a tree node.
- Update secondary indexes.
- Make remove-and-reinsert atomic.

Memory visibility and data-structure consistency are different correctness properties.

## **8. Production best practices**

- Use immutable keys and immutable ordering projections.
- Encapsulate multi-index updates behind one consistency boundary.
- Never mutate equality-defining or comparison-defining fields while an object remains indexed without a suitable reindexing protocol.

For persistent secondary indexes, rely on database transaction and indexing mechanisms rather than attempting to coordinate unrelated in-memory structures across replicas.

## **9. Interviewer follow-up questions**

**Q: Would using ConcurrentSkipListSet fix mutable comparison fields?**

No. ConcurrentSkipListSet supports concurrent collection operations, but it still requires stable ordering semantics for indexed elements.

**Q: Can changing an object's name while it is in HashSet be safe?**

Yes, provided name does not participate in equals or hashCode and the mutation itself follows appropriate thread-safety rules.

## **10. Key takeaway**

**Hash-based and sorted collections require stable indexing semantics; visibility of a mutated field does not repair an invalid collection structure.**

# **Q039. Why can sorting fail with a comparator contract violation?**

## **1. Interview-style answer — 60 seconds**

Java sorting algorithms assume that a comparator defines a consistent ordering. The comparator contract requires sign symmetry, transitivity and consistent treatment of elements that compare as zero.

A comparator that violates these properties can produce contradictory ordering decisions. Examples include integer subtraction overflow, random comparison results, cyclic business rules or comparisons based on mutable external state.

OpenJDK commonly uses TimSort for object-array sorting and ArrayList sorting. During merging, TimSort may detect an impossible state caused by an invalid comparator and throw IllegalArgumentException indicating that the comparison method violates its general contract.

However, this detection is not guaranteed for every invalid comparator or input arrangement.

The correct solution is to define a deterministic total ordering, compose comparators using standard APIs and validate their mathematical properties through boundary-value and property-based tests.

## **2. Gotcha / common misconception**

A comparator is not simply a function that returns any negative, zero or positive number.

Its results must satisfy mathematical consistency properties across all relevant input combinations.

### **Required properties**

| Property                     | Requirement                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------- |
| Sign symmetry                | Comparing A with B reverses the sign of comparing B with A                       |
| Transitivity                 | If A is greater than B and B is greater than C, A must be greater than C         |
| Zero-equivalence consistency | Elements comparing as zero must compare consistently against every third element |

Consistency with equals is strongly recommended for sorted sets and maps, but it is not a universal requirement for every valid comparator.

## **3. Problematic Java code**

### **Example A: Cyclic comparator**

```java
import java.util.Comparator;

public class CyclicComparatorGotcha {

    enum Priority {
        LOW,
        MEDIUM,
        HIGH
    }

    static final Comparator<Priority> CYCLIC =
            (first, second) -> {

                if (first == second) {
                    return 0;
                }

                if ((first == Priority.LOW
                        && second == Priority.MEDIUM)

                        || (first == Priority.MEDIUM
                        && second == Priority.HIGH)

                        || (first == Priority.HIGH
                        && second == Priority.LOW)) {

                    return -1;
                }

                return 1;
            };

    public static void main(String[] args) {

        System.out.println(
                CYCLIC.compare(
                        Priority.LOW,
                        Priority.MEDIUM
                )
        );

        System.out.println(
                CYCLIC.compare(
                        Priority.MEDIUM,
                        Priority.HIGH
                )
        );

        System.out.println(
                CYCLIC.compare(
                        Priority.LOW,
                        Priority.HIGH
                )
        );
    }
}
```

### **Example B: Comparator with inconsistent zero equivalence**

```java
import java.util.Comparator;

public class InconsistentEquivalenceGotcha {

    public static void main(String[] args) {

        Comparator<Integer> unsafe =
                (a, b) -> {

                    long difference =
                            (long) a - b;

                    if (Math.abs(difference) <= 1) {
                        return 0;
                    }

                    return Integer.compare(a, b);
                };

        System.out.println(unsafe.compare(1, 2));

        System.out.println(unsafe.compare(2, 3));

        System.out.println(unsafe.compare(1, 3));
    }
}
```

The second comparator attempts to treat nearby numbers as equivalent.

However, this tolerance-based equivalence is not transitive.

## **4. Expected output or behavior**

**Example A:**

```
-1
-1
1
```

The comparator reports:

\\[ LOW\<MEDIUM \\]

\\[ MEDIUM\<HIGH \\]

but:

\\[ LOW>HIGH \\]

**Example B:**

```
0
0
-1
```

It reports:

\\[ 1\sim2,\quad2\sim3,\quad1\not\sim3 \\]

Both examples deterministically demonstrate invalid comparator contracts.

When these comparators are supplied to sorting algorithms, possible outcomes include incorrect ordering or:

```
java.lang.IllegalArgumentException:
Comparison method violates its general contract!
```

The exception is not guaranteed for every input. A small test list can sort without throwing while still using an invalid comparator.

## **5. Corrected Java code**

### **Solution A: Define an explicit total priority ordering**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class ValidPriorityComparator {

    enum Priority {

        LOW(10),
        MEDIUM(20),
        HIGH(30);

        private final int rank;

        Priority(int rank) {
            this.rank = rank;
        }

        int rank() {
            return rank;
        }
    }

    public static void main(String[] args) {

        List<Priority> priorities =
                new ArrayList<>(
                        List.of(
                                Priority.HIGH,
                                Priority.LOW,
                                Priority.MEDIUM
                        )
                );

        priorities.sort(
                Comparator.comparingInt(
                        Priority::rank
                )
        );

        System.out.println(priorities);
    }
}
```

**Output:**

```
[LOW, MEDIUM, HIGH]
```

Explicit rank values make business ordering independent of enum declaration position.

### **Solution B: Use deterministic comparator composition**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class OrderComparatorSolution {

    record Order(
            long id,
            int priority,
            long createdAt
    ) {}

    public static void main(String[] args) {

        Comparator<Order> ordering =
                Comparator
                        .comparingInt(Order::priority)
                        .reversed()
                        .thenComparingLong(Order::createdAt)
                        .thenComparingLong(Order::id);

        List<Order> orders =
                new ArrayList<>(
                        List.of(
                                new Order(3, 5, 100),
                                new Order(1, 10, 200),
                                new Order(2, 10, 100)
                        )
                );

        orders.sort(ordering);

        orders.forEach(
                order ->
                        System.out.println(order.id())
        );
    }
}
```

**Output:**

```
2
1
3
```

The ordering is:

1. Priority descending.
2. Creation timestamp ascending.
3. ID ascending.

### **Solution C: Validate comparator contracts programmatically**

```java
import java.util.Comparator;
import java.util.List;

public class ComparatorContractValidator {

    static <T> void validate(
            Comparator<? super T> comparator,
            List<T> samples
    ) {

        for (T a : samples) {

            if (comparator.compare(a, a) != 0) {

                throw new AssertionError(
                        "Self-comparison violation"
                );
            }

            for (T b : samples) {

                int ab = Integer.signum(
                        comparator.compare(a, b)
                );

                int ba = Integer.signum(
                        comparator.compare(b, a)
                );

                if (ab != -ba) {

                    throw new AssertionError(
                            "Sign symmetry violation"
                    );
                }

                for (T c : samples) {

                    int bc = Integer.signum(
                            comparator.compare(b, c)
                    );

                    int ac = Integer.signum(
                            comparator.compare(a, c)
                    );

                    if (ab > 0 && bc > 0 && ac <= 0) {

                        throw new AssertionError(
                                "Transitivity violation"
                        );
                    }

                    if (ab < 0 && bc < 0 && ac >= 0) {

                        throw new AssertionError(
                                "Transitivity violation"
                        );
                    }

                    if (ab == 0 && ac != bc) {

                        throw new AssertionError(
                                "Zero-equivalence violation"
                        );
                    }
                }
            }
        }
    }

    public static void main(String[] args) {

        List<Integer> samples =
                List.of(
                        Integer.MIN_VALUE,
                        -1,
                        0,
                        1,
                        Integer.MAX_VALUE
                );

        validate(Integer::compare, samples);

        System.out.println("Safe comparator passed");

        try {

            validate(
                    (a, b) -> a - b,
                    samples
            );

        } catch (AssertionError error) {

            System.out.println(error.getMessage());
        }
    }
}
```

**Expected output:**

```
Safe comparator passed
Transitivity violation
```

The validator checks sampled triples exhaustively. It is useful for regression testing, but passing a finite sample does not mathematically prove correctness over an unlimited input domain.

## **6. Why the solution works**

### **Invalid cyclic ordering**

```mermaid
flowchart LR
    low["LOW"] -->|Less than| medium["MEDIUM"]
    medium -->|Less than| high["HIGH"]
    high -->|Less than| low
```

No linear ordering can satisfy all three relationships simultaneously.

### **Valid total ordering**

```mermaid
flowchart LR
    low["LOW: rank 10"] --> medium["MEDIUM: rank 20"]
    medium --> high["HIGH: rank 30"]
```

Transitivity follows directly from the numerical rank ordering.

### **Comparator composition**

```mermaid
flowchart TD
    orders["Compare two orders"] --> priority["Compare priority descending"]
    priority --> priorityZero{"Comparison is zero?"}
    priorityZero -->|No| returnPriority["Return priority comparison"]
    priorityZero -->|Yes| timestamp["Compare creation timestamp"]
    timestamp --> timestampZero{"Comparison is zero?"}
    timestampZero -->|No| returnTimestamp["Return timestamp comparison"]
    timestampZero -->|Yes| compareId["Compare unique ID"]
    compareId --> returnId["Return ID comparison"]
```

Lexicographic composition of valid comparators preserves ordering consistency when their comparison inputs remain stable.

## **7. Internal implementation and mathematical complexity**

### **Comparator contract**

For comparator c:

**Sign symmetry:**

\\[ sgn(c(x,y))=-sgn(c(y,x)) \\]

**Transitivity:**

\\[ c(x,y)>0\land c(y,z)>0 \Rightarrow c(x,z)>0 \\]

**Zero-equivalence consistency:**

\\[ c(x,y)=0 \Rightarrow sgn(c(x,z))=sgn(c(y,z)) \\]

These properties ensure that comparisons form a coherent ordering over equivalence classes.

### **TimSort internals**

TimSort is an adaptive, stable sorting algorithm used by standard OpenJDK object-sorting paths.

Its major phases include:

- Detect naturally ordered runs.
- Reverse strictly descending runs where appropriate.
- Extend short runs using binary insertion sorting.
- Maintain run-stack invariants.
- Merge runs, including optimized galloping searches where appropriate.

```mermaid
flowchart TD
    input["Input object sequence"] --> runs["Detect ascending or descending runs"]
    runs --> extend["Extend short runs"]
    extend --> stack["Push runs onto stack"]
    stack --> evaluate["Evaluate merge conditions"]
    evaluate --> merge["Merge adjacent sorted runs"]
    merge --> impossible{"Detected impossible merge state?"}
    impossible -->|Yes| error["Possible IllegalArgumentException"]
    impossible -->|No| done{"All runs merged?"}
    done -->|No| evaluate
    done -->|Yes| output["Return sorted sequence"]
```

The exception branch represents certain detectable internal inconsistencies, not a comprehensive comparator-validation phase.

### **Simplified defensive check**

OpenJDK TimSort contains merge-path checks conceptually resembling:

```java
if (unexpectedRunExhaustion) {

    throw new IllegalArgumentException(
            "Comparison method violates "
                    + "its general contract!"
    );
}
```

An invalid comparator can violate assumptions about the remaining elements in a merge.

### **Sorting complexity**

Let N represent the number of elements and C the cost of one comparison.

| Scenario                                 | Complexity     |
| ---------------------------------------- | -------------- |
| Already ordered input                    | O(N × C)       |
| General object sorting                   | O(N log N × C) |
| Worst-case TimSort auxiliary storage     | O(N)           |
| Exhaustive sampled comparator validation | O(S³ × C)      |

S represents the number of samples used by the contract validator.

For 100 sample values:

\\[ 100^3=1,000,000 \\]

sample triples are evaluated.

For larger domains, randomized property-based testing is more practical than exhaustive triple enumeration.

### **Mutable comparator state**

The following comparator is unsafe if the score map changes during sorting:

```java
Comparator<String> comparator =
        Comparator.comparingInt(
                name -> liveScores.get(name)
        );
```

A comparison between the same two objects can produce different results during one sort.

A safer approach is to capture a stable snapshot:

```java
Map<String, Integer> scores =
        Map.copyOf(liveScores);

Comparator<String> comparator =
        Comparator.comparingInt(scores::get);
```

The source snapshot must itself be captured under appropriate coordination when concurrent consistency matters.

## **8. Production best practices**

- Compose standard comparators rather than implementing complex comparison logic manually.
- Freeze mutable comparison inputs for the duration of sorting.
- Use property-based tests with extreme values, equal keys and randomized input permutations.

Do not catch comparator contract exceptions and retry with the same invalid comparator. Fix the ordering definition.

## **9. Interviewer follow-up questions**

**Q: Can a comparator be inconsistent with equals and still satisfy the Comparator contract?**

Yes. BigDecimal natural ordering is a standard example. However, using such ordering in TreeSet or TreeMap can cause interoperability problems with ordinary Set or Map equality expectations.

**Q: Does a successful sorting operation prove the comparator is valid?**

No. An invalid comparator may appear to work for many inputs. TimSort's exception detection is not a complete mathematical contract validator.

## **10. Key takeaway**

**Sorting algorithms depend on a coherent ordering relation; comparator correctness must be established independently of whether a particular sort throws an exception.**

# **Q040. Why does TreeMap replace a value even when its new key is not equal to an existing key?**

## **1. Interview-style answer — 60 seconds**

TreeMap is a comparison-based sorted map. Unlike HashMap, it does not use hashCode and equals to determine whether two keys identify the same mapping.

Instead, it uses natural ordering or a supplied comparator. When comparing a new key against an existing key returns zero, TreeMap treats them as the same logical key and replaces the associated value.

This can occur even when equals returns false, such as with differently scaled BigDecimal values or strings compared using case-insensitive ordering.

The behavior is useful when comparison-based equivalence is intentional, but it can cause silent data loss when a comparator omits identity-defining fields.

The solution is to align comparator equivalence with the intended key identity, canonicalize keys consistently, or separate the identity map from the sorted index when ordering and identity represent different requirements.

## **2. Gotcha / common misconception**

Developers often assume that Map key uniqueness is always determined by equals.

For TreeMap, the operational equivalence condition is:

```java
comparator.compare(existingKey, newKey) == 0
```

The following comparator:

```java
String.CASE_INSENSITIVE_ORDER
```

treats `"ADMIN"` and `"admin"` as equivalent keys even though String.equals considers them different.

## **3. Problematic Java code**

```java
import java.util.Map;
import java.util.TreeMap;

public class TreeMapKeyReplacementGotcha {

    public static void main(String[] args) {

        Map<String, String> permissions =
                new TreeMap<>(
                        String.CASE_INSENSITIVE_ORDER
                );

        permissions.put(
                "ADMIN",
                "Tenant A permissions"
        );

        String previous =
                permissions.put(
                        "admin",
                        "Tenant B permissions"
                );

        System.out.println(
                "ADMIN".equals("admin")
        );

        System.out.println(
                "Previous: " + previous
        );

        System.out.println(
                "Size: " + permissions.size()
        );

        System.out.println(permissions);
    }
}
```

## **4. Expected output or behavior**

For standard OpenJDK 17/21:

```
false
Previous: Tenant A permissions
Size: 1
{ADMIN=Tenant B permissions}
```

The second insertion replaces the existing mapping's value.

OpenJDK retains the original key object in this ordinary replacement path.

The comparator-based key equivalence is documented behavior; retaining the original key representation in this particular path is an implementation detail that application logic should not unnecessarily depend on.

In a permission-management system, using an inappropriate key equivalence rule can have serious authorization and tenant-isolation consequences.

## **5. Corrected Java code**

### **Solution A: Preserve case-sensitive identity**

```java
import java.util.Comparator;
import java.util.Map;
import java.util.TreeMap;

public class CaseSensitiveTreeMapSolution {

    public static void main(String[] args) {

        Comparator<String> ordering =
                String.CASE_INSENSITIVE_ORDER
                        .thenComparing(
                                Comparator.naturalOrder()
                        );

        Map<String, String> permissions =
                new TreeMap<>(ordering);

        permissions.put(
                "ADMIN",
                "Tenant A permissions"
        );

        permissions.put(
                "admin",
                "Tenant B permissions"
        );

        System.out.println(permissions.size());

        System.out.println(
                permissions.get("ADMIN")
        );

        System.out.println(
                permissions.get("admin")
        );
    }
}
```

**Output:**

```
2
Tenant A permissions
Tenant B permissions
```

The comparator groups case-insensitively similar strings together but uses case-sensitive natural ordering as a tie-breaker.

Its zero-equivalence is consistent with String.equals.

### **Solution B: Explicit canonicalization for case-insensitive identity**

```java
import java.util.Locale;
import java.util.Map;
import java.util.TreeMap;

public class CanonicalKeySolution {

    static String normalize(String key) {

        return key.toLowerCase(Locale.ROOT);
    }

    public static void main(String[] args) {

        Map<String, String> roles =
                new TreeMap<>();

        roles.put(
                normalize("ADMIN"),
                "Administrator"
        );

        String previous =
                roles.putIfAbsent(
                        normalize("admin"),
                        "Another administrator"
                );

        System.out.println(previous);

        System.out.println(roles.size());

        System.out.println(
                roles.get(normalize("AdMiN"))
        );
    }
}
```

**Output:**

```
Administrator
1
Administrator
```

This solution intentionally treats case variants as the same identity.

Locale.ROOT lowercasing is appropriate for many controlled identifier domains, but it is not a universal Unicode case-folding or security-identifier normalization policy.

### **Solution C: Use tenant-aware composite keys**

```java
import java.util.Comparator;
import java.util.Map;
import java.util.TreeMap;

public class TenantAwareTreeMapSolution {

    record RoleKey(
            String tenantId,
            String roleName
    ) {}

    public static void main(String[] args) {

        Comparator<RoleKey> ordering =
                Comparator
                        .comparing(RoleKey::tenantId)
                        .thenComparing(RoleKey::roleName);

        Map<RoleKey, String> permissions =
                new TreeMap<>(ordering);

        permissions.put(
                new RoleKey("tenant-a", "ADMIN"),
                "Tenant A permissions"
        );

        permissions.put(
                new RoleKey("tenant-b", "ADMIN"),
                "Tenant B permissions"
        );

        System.out.println(permissions.size());

        System.out.println(
                permissions.get(
                        new RoleKey(
                                "tenant-a",
                                "ADMIN"
                        )
                )
        );
    }
}
```

**Output:**

```
2
Tenant A permissions
```

This correctly incorporates tenant identity into the key.

A composite map key is not, by itself, an authorization boundary. Access control must still validate the authenticated principal's tenant and permissions.

### **Solution D: Group multiple records by the same sort key**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.NavigableMap;
import java.util.TreeMap;

public class GroupedTreeMapSolution {

    record Order(
            long id,
            long createdAt
    ) {}

    public static void main(String[] args) {

        NavigableMap<Long, List<Order>> orders =
                new TreeMap<>();

        Order first = new Order(101, 1000);

        Order second = new Order(102, 1000);

        for (Order order : List.of(first, second)) {

            orders.computeIfAbsent(
                    order.createdAt(),
                    ignored -> new ArrayList<>()
            ).add(order);
        }

        System.out.println(orders.size());

        System.out.println(
                orders.get(1000L).size()
        );
    }
}
```

**Output:**

```
1
2
```

The timestamp identifies a group rather than a unique order.

This preserves all orders sharing the same timestamp while supporting ordered timestamp-range queries.

## **6. Why the solution works**

TreeMap traverses a balanced search tree using key comparisons.

```mermaid
flowchart TD
    put["TreeMap.put(newKey, newValue)"] --> compare["Compare new key with current node"]
    compare --> result{"Comparison result"}
    result -->|Negative| left["Search left subtree"]
    result -->|Positive| right["Search right subtree"]
    result -->|Zero| replace["Replace existing node value"]
    replace --> previous["Return previous value"]
    left --> child{"Child exists?"}
    right --> child
    child -->|Yes| compare
    child -->|No| insert["Insert new tree node"]
    insert --> rebalance["Rebalance red-black tree"]
    rebalance --> newMapping["Return null for new mapping"]
```

### **Case-insensitive replacement**

```mermaid
sequenceDiagram
    participant Caller
    participant Map as TreeMap
    participant Comparator
    Caller->>Map: put(ADMIN, Value A)
    Map-->>Caller: null
    Caller->>Map: put(admin, Value B)
    Map->>Comparator: compare(admin, ADMIN)
    Comparator-->>Map: 0
    Note over Map: Existing key considered equivalent
    Note over Map: Replace Value A with Value B
    Map-->>Caller: Value A
```

The comparator determines whether a new tree node is needed.

## **7. Internal implementation and mathematical complexity**

### **Conceptual TreeMap node structure**

```java
static final class Entry<K, V> {

    K key;

    V value;

    Entry<K, V> left;

    Entry<K, V> right;

    Entry<K, V> parent;

    boolean color;
}
```

TreeMap uses a red-black tree to maintain balanced search paths.

### **Conceptual insertion logic**

```java
int comparison =
        comparator.compare(newKey, current.key);

if (comparison < 0) {

    current = current.left;

} else if (comparison > 0) {

    current = current.right;

} else {

    return current.setValue(newValue);
}
```

The equals method is not required for this key-search decision.

### **Comparator equivalence classes**

Define the relation:

\\[ a\sim b \iff compare(a,b)=0 \\]

TreeMap stores one mapping per comparison-equivalence class.

For a case-insensitive comparator:

\\[ ADMIN\sim admin\sim Admin \\]

Although:

```java
"ADMIN".equals("admin") == false
```

all three representations can identify the same TreeMap mapping.

### **TreeMap versus HashMap**

| Property             | HashMap                 | TreeMap                                            |
| -------------------- | ----------------------- | -------------------------------------------------- |
| Key equivalence      | equals and hashCode     | Comparator or Comparable                           |
| get                  | Expected O(1)           | O(log N)                                           |
| put                  | Expected amortized O(1) | O(log N)                                           |
| remove               | Expected O(1)           | O(log N)                                           |
| Sorted key traversal | No                      | Yes                                                |
| Range queries        | No direct support       | Yes                                                |
| Null keys            | One allowed             | Depends on ordering; natural ordering rejects null |
| Null values          | Allowed                 | Allowed                                            |
| Internal structure   | Hash table              | Red-black tree                                     |

The TreeMap complexity assumes constant-time key comparisons.

For comparison cost C:

\\[ T\_{lookup}=O(C\log N) \\]

### **Range-query complexity**

TreeMap supports:

```java
map.subMap(fromKey, true, toKey, false);
```

Obtaining the backed range view does not require copying all matching entries.

Locating and traversing K matching entries generally costs:

\\[ O(\log N+K) \\]

assuming constant-time comparisons.

### **Cross-map equality asymmetry**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class MapEqualityAsymmetry {

    public static void main(String[] args) {

        Map<String, Integer> hash =
                new HashMap<>();

        Map<String, Integer> tree =
                new TreeMap<>(
                        String.CASE_INSENSITIVE_ORDER
                );

        hash.put("ADMIN", 1);

        tree.put("admin", 1);

        System.out.println(hash.equals(tree));

        System.out.println(tree.equals(hash));
    }
}
```

**Expected OpenJDK output:**

```
true
false
```

The ordinary HashMap equality check can retrieve the equivalent key from TreeMap, whereas the reverse lookup against HashMap fails.

This violates the symmetry expected of ordinary Map equality and demonstrates why TreeMap ordering should be consistent with equals when full Map interoperability is required.

### **Java 21 consideration**

TreeMap participates in the SequencedMap hierarchy through its sorted-map interfaces.

However, its encounter order remains determined by key comparison.

Explicit positioning operations such as putFirst and putLast are unsupported because arbitrary positioning would conflict with sorted ordering.

## **8. Production best practices**

- Ensure comparison-zero equivalence represents the intended business key identity.
- Use immutable composite keys for multi-tenant and multidimensional indexes.
- Separate identity, grouping and sorting when they have different semantics.

For persistent applications, use database uniqueness constraints and appropriate collation policies to enforce durable identity rules.

Do not assume Java case normalization, database collation and external identity-provider normalization necessarily have identical semantics.

## **9. Interviewer follow-up questions**

**Q: Can TreeMap contain two keys for which equals returns true?**

Yes, if the comparator distinguishes them. However, such ordering is inconsistent with equals and can violate the general Map contract.

**Q: Does TreeMap.putIfAbsent prevent all accidental key-equivalence conflicts?**

No. It follows TreeMap's comparison-based key equivalence and treats an existing null-valued mapping as eligible for replacement. If conflicts require explicit rejection, validate mapping existence using the intended identity semantics.

## **10. Key takeaway**

**TreeMap identifies keys by comparison-zero equivalence, not equals; incorrect comparator design can silently overwrite distinct business mappings.**

# **Batch 4 — Consolidated interview revision guide**

## **1. Rapid-fire interview answers**

| ID   | Topic                 | One-line interview answer                                                            |
| ---- | --------------------- | ------------------------------------------------------------------------------------ |
| Q031 | EnumMap and Map.of    | EnumMap uses ordinal-indexed storage; Map.of rejects duplicate and null keys.        |
| Q032 | Treeification         | Collision count, insertion path and minimum table capacity determine treeification.  |
| Q033 | Recursive computation | Atomic computation does not permit arbitrary interfering or recursive map mutations. |
| Q034 | HashSet duplicates    | HashSet uniqueness depends on equals and hashCode, not implicit business identity.   |
| Q035 | BigDecimal            | equals considers scale, while compareTo compares numerical magnitude.                |
| Q036 | TreeSet duplicates    | Comparator-zero equivalence determines whether an element is already present.        |
| Q037 | Comparator overflow   | Subtraction can overflow and violate ordering; use safe comparison methods.          |
| Q038 | Mutable elements      | Mutating indexed fields can invalidate hashing or tree-ordering invariants.          |
| Q039 | Comparator contracts  | Invalid ordering relationships can cause incorrect sorting or TimSort exceptions.    |
| Q040 | TreeMap replacement   | Comparison-zero keys identify the same mapping even when equals returns false.       |

## **2. Equality and ordering cheat sheet**

| Mechanism                      | Meaning                                 | Used by                    |
| ------------------------------ | --------------------------------------- | -------------------------- |
| `a == b`                       | Reference identity                      | IdentityHashMap            |
| `a.equals(b)`                  | Logical equality                        | HashMap, HashSet, List     |
| `a.hashCode()`                 | Hash-based candidate selection          | HashMap, HashSet           |
| `a.compareTo(b) == 0`          | Natural-order equivalence               | TreeMap, TreeSet           |
| `comparator.compare(a,b) == 0` | Custom-order equivalence                | TreeMap, TreeSet           |
| Comparator result              | Relative ordering without deduplication | List.sort                  |
| Comparator result              | Heap-priority ordering                  | PriorityQueue              |
| `enum.ordinal()`               | Enum declaration position               | EnumMap, EnumSet internals |

### **Fundamental contract relationships**

**Hash-based equality:**

\\[ a.equals(b) \Rightarrow a.hashCode()=b.hashCode() \\]

**Ordering consistent with equals:**

\\[ compare(a,b)=0 \iff a.equals(b) \\]

**Reference identity:**

\\[ a==b \Rightarrow a.equals(b) \\]

The last implication assumes a correctly implemented reflexive equals method for non-null objects.

## **3. Collection complexity comparison**

| Operation          | HashSet         | LinkedHashSet   | TreeSet            | EnumSet                                                          |
| ------------------ | --------------- | --------------- | ------------------ | ---------------------------------------------------------------- |
| add                | Expected O(1)   | Expected O(1)   | O(log N)           | O(1)                                                             |
| contains           | Expected O(1)   | Expected O(1)   | O(log N)           | O(1)                                                             |
| remove             | Expected O(1)   | Expected O(1)   | O(log N)           | O(1)                                                             |
| Iteration          | O(M + N)        | O(N)            | O(N)               | Implementation-dependent on enum universe and populated elements |
| Ordering           | Unspecified     | Encounter order | Sorted             | Enum declaration order                                           |
| Equality mechanism | equals/hashCode | equals/hashCode | Comparison         | Enum identity                                                    |
| Null elements      | Allowed         | Allowed         | Ordering-dependent | Rejected                                                         |

M represents hash-table capacity. N represents collection size.

The expected hash-based costs assume suitable hash distribution.

## **4. HashMap collision-handling summary**

| Scenario                                               | Expected OpenJDK behavior                        |
| ------------------------------------------------------ | ------------------------------------------------ |
| Good hash distribution                                 | Short bins and expected constant-time operations |
| Collision bin below threshold                          | Linked-list representation                       |
| Treeification condition with capacity below 64         | Resize attempt                                   |
| Treeification condition with sufficient capacity       | Red-black tree conversion                        |
| Tree bin with suitable key ordering                    | Logarithmic search                               |
| Tree bin with identical hashes and unsuitable ordering | Linear search remains possible                   |
| Tree-bin split with small partition                    | Possible untreeification                         |
| Removal from tree bin                                  | May untreeify based on structural conditions     |

### **Mathematical collision-handling comparison**

The following chart compares theoretical worst-case linked-bin candidate counts with the red-black tree height bound.

Number of entries in a collision bin

Linked-bin maximum candidates

# **1,023**

O(k)

Red-black tree height bound

# **20**

O(log k)

The tree height bound is not a universal HashMap lookup bound. Identical hashes and unsuitable key comparison can require searching multiple branches.

## **5. Set and sorted-collection selection decision tree**

```mermaid
flowchart TD
    choose["Choose collection"] --> duplicates{"Must preserve duplicate elements?"}
    duplicates -->|Yes| sortedResults{"Need sorted results?"}
    sortedResults -->|Yes| sortedList["List with Comparator sorting"]
    sortedResults -->|No| arrayList["ArrayList"]

    duplicates -->|No| enumConstants{"Elements are enum constants?"}
    enumConstants -->|Yes| enumSet["EnumSet"]
    enumConstants -->|No| sortedOrder{"Need continuously maintained sorted order?"}
    sortedOrder -->|Yes| concurrentSorted{"Concurrent access required?"}
    concurrentSorted -->|Yes| skipList["ConcurrentSkipListSet"]
    concurrentSorted -->|No| treeSet["TreeSet"]
    skipList --> comparatorCheck["Validate comparator-zero equivalence"]
    treeSet --> comparatorCheck

    sortedOrder -->|No| encounterOrder{"Need encounter order?"}
    encounterOrder -->|Yes| linkedHashSet["LinkedHashSet"]
    encounterOrder -->|No| concurrentUnsorted{"Concurrent access required?"}
    concurrentUnsorted -->|Yes| concurrentKeySet["ConcurrentHashMap key set"]
    concurrentUnsorted -->|No| hashSet["HashSet"]
    linkedHashSet --> equalityCheck["Validate equals and hashCode"]
    concurrentKeySet --> equalityCheck
    hashSet --> equalityCheck
```

## **6. Comparator engineering checklist**

**Comparator production-readiness checklist**

0/10

Sign symmetry verified

Transitivity verified

Zero-equivalence consistency verified

Integer and long overflow avoided

Null handling explicitly defined

Tie-breakers match intended identity

Comparison inputs remain stable

Consistency with equals evaluated

Boundary-value tests included

Property-based tests included

&#x20;Copy checklist

## **7. Production failure-mode and mitigation matrix**

| Failure mode                            | Root cause                                      | Business impact                                 | Mitigation                                   |
| --------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | -------------------------------------------- |
| Excessive hash collisions               | Poor hashCode distribution                      | CPU and latency degradation                     | Improve hashing and bound input cardinality  |
| Incorrect treeification assumptions     | Reliance on implementation constants            | Incorrect capacity and performance expectations | Validate actual implementation behavior      |
| Recursive computation failure           | Interfering map callbacks                       | Exceptions and partial side effects             | Non-interfering functions                    |
| Duplicate domain entities               | Incorrect equals/hashCode                       | Duplicate processing                            | Stable business identity                     |
| Financial amount deduplication mismatch | BigDecimal scale semantics                      | Incorrect reconciliation                        | Explicit decimal equality policy             |
| Missing sorted-set records              | Comparator returns zero for distinct identities | Silent data loss                                | Correct tie-breakers or different collection |
| Incorrect priority ordering             | Integer overflow                                | Wrong execution order                           | Safe comparator methods                      |
| Unreachable collection elements         | Mutable indexed fields                          | Stale state and failed removal                  | Immutable keys and reindexing                |
| Sorting exceptions                      | Invalid comparator contract                     | Failed processing jobs                          | Contract and property-based tests            |
| Silent map overwrites                   | Comparison-based key equivalence                | State loss or isolation defects                 | Correct identity model                       |
| Inconsistent cross-collection equality  | Different equivalence rules                     | Unexpected equality results                     | Consistent collection contracts              |

## **8. Java version compatibility**

| Feature                                         | Introduced |
| ----------------------------------------------- | ---------- |
| HashMap, HashSet, TreeMap, TreeSet              | Java 1.2   |
| Comparable and Comparator                       | Java 1.2   |
| BigDecimal                                      | Java 1.1   |
| LinkedHashMap and LinkedHashSet                 | Java 1.4   |
| EnumMap and EnumSet                             | Java 5     |
| Integer.compare                                 | Java 7     |
| Long.compare                                    | Java 7     |
| HashMap balanced tree bins                      | Java 8     |
| Comparator.comparingInt                         | Java 8     |
| Comparator.thenComparing                        | Java 8     |
| Comparator.reversed                             | Java 8     |
| Map computation methods                         | Java 8     |
| List.sort                                       | Java 8     |
| Map.of                                          | Java 9     |
| Map.copyOf                                      | Java 10    |
| Records, finalized                              | Java 16    |
| Strong JDK encapsulation under JEP 403          | Java 17    |
| SequencedCollection, SequencedSet, SequencedMap | Java 21    |

# **Authoritative technical references**

## **1. Java SE 17/21 API documentation**

| Official reference                                                                                                                                             | Relevant questions |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| [EnumMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumMap.html?utm_source=chatgpt.com)                                | Q031               |
| [Map — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html?utm_source=chatgpt.com)                                        | Q031, Q033, Q040   |
| [HashMap — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com)                                | Q032, Q033         |
| [HashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com)                                | Q032–Q034, Q038    |
| [ConcurrentHashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com) | Q033               |
| [HashSet — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html?utm_source=chatgpt.com)                                | Q034, Q035, Q038   |
| [Set — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html?utm_source=chatgpt.com)                                        | Q034–Q036, Q038    |
| [Object — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html?utm_source=chatgpt.com)                                  | Q034, Q038         |
| [BigDecimal — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html?utm_source=chatgpt.com)                          | Q035               |
| [TreeSet — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html?utm_source=chatgpt.com)                                | Q035, Q036, Q038   |
| [Comparator — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html?utm_source=chatgpt.com)                          | Q035–Q040          |
| [Comparable — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html?utm_source=chatgpt.com)                          | Q035–Q040          |
| [Integer — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html?utm_source=chatgpt.com)                                | Q037               |
| [Long — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Long.html?utm_source=chatgpt.com)                                      | Q037               |
| [Arrays — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html?utm_source=chatgpt.com)                                  | Q039               |
| [List — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html?utm_source=chatgpt.com)                                      | Q036, Q039         |
| [TreeMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html?utm_source=chatgpt.com)                                | Q036, Q038, Q040   |
| [NavigableMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableMap.html?utm_source=chatgpt.com)                      | Q040               |

## **2. Java Language Specification**

| Specification                                                                                                                                            | Subject                         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [JLS §4.2.1 — Integral Types and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.2.1)                 | Integer representation          |
| [JLS §4.2.2 — Integer Operations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.2.2)                        | Integer overflow                |
| [JLS §8.9 — Enum Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.9)                                  | Enum semantics                  |
| [JLS §8.10 — Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.10)                              | Record equality                 |
| [JLS §15.18.2 — Additive Operators for Numeric Types](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.18.2) | Arithmetic overflow             |
| [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)                   | Publication and synchronization |
| [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)                      | Immutable state considerations  |

## **3. OpenJDK implementation source — Java 21 GA**

These links target the Java 21 GA source tag.

| Source file                                                                                                                                                              | Implementation focus                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- |
| [EnumMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/EnumMap.java?utm_source=chatgpt.com)                                | Ordinal-indexed storage                  |
| [ImmutableCollections.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/ImmutableCollections.java?utm_source=chatgpt.com)      | Unmodifiable collection implementations  |
| [HashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/HashMap.java?utm_source=chatgpt.com)                                | Treeification, resizing and computation  |
| [ConcurrentHashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com) | Reservation nodes and atomic computation |
| [HashSet.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/HashSet.java?utm_source=chatgpt.com)                                | HashMap-backed uniqueness                |
| [BigDecimal.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/math/BigDecimal.java?utm_source=chatgpt.com)                          | Equality and comparison                  |
| [TreeSet.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/TreeSet.java?utm_source=chatgpt.com)                                | NavigableMap-backed set                  |
| [TreeMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/TreeMap.java?utm_source=chatgpt.com)                                | Red-black trees and comparison           |
| [TimSort.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/TimSort.java?utm_source=chatgpt.com)                                | Adaptive sorting and merge checks        |
| [Comparator.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/Comparator.java?utm_source=chatgpt.com)                          | Comparator composition                   |

## **4. JEPs and testing resources**

| Reference                                                                                                               | Subject                        |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [JEP 180 — Handle Frequent HashMap Collisions with Balanced Trees](https://openjdk.org/jeps/180?utm_source=chatgpt.com) | HashMap tree bins              |
| [JEP 395 — Records](https://openjdk.org/jeps/395?utm_source=chatgpt.com)                                                | Immutable-style value carriers |
| [JEP 403 — Strongly Encapsulate JDK Internals](https://openjdk.org/jeps/403?utm_source=chatgpt.com)                     | Reflective access restrictions |
| [JEP 431 — Sequenced Collections](https://openjdk.org/jeps/431?utm_source=chatgpt.com)                                  | Java 21 ordering APIs          |
| [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)                                                    | JVM microbenchmarking          |
| [jqwik User Guide](https://jqwik.net/docs/current/user-guide.html?utm_source=chatgpt.com)                               | Property-based testing         |

# **Difficulty distribution and master index progress**

## **Batch 4 difficulty breakdown**

| Difficulty   | Questions              | Count  |
| ------------ | ---------------------- | ------ |
| Intermediate | Q034, Q035, Q037       | 3      |
| Advanced     | Q031, Q036, Q038, Q040 | 4      |
| Expert       | Q032, Q033, Q039       | 3      |
| **Total**    | **Q031–Q040**          | **10** |

The master-index target remains 25 intermediate, 50 advanced and 25 expert questions. No additional question reclassification has been introduced in this batch.

Master index completion

# **40 / 100**

Batch 4 complete

Collection fundamentals and API contracts

8/8

List internals and gotchas

10/10

HashMap and map internals

15/15

Set, sorting and comparators

7/10

Queue, Deque and PriorityQueue

0/7

Iterators and spliterators

0/8

Concurrent collections

0/12

Immutable collections and views

0/7

Generics fundamentals

0/8

Wildcards, PECS and variance

0/8

Type erasure and advanced generics

0/7

Completed

# **40**

Remaining

# **60**

Next question

# **Q041**

## **Batch 4 quality gates and verification**

| Acceptance criterion                         | Status                  |
| -------------------------------------------- | ----------------------- |
| Original Q031–Q040 numbering                 | Preserved               |
| Ten mandatory sections per question          | Included                |
| 60-second interview answers                  | 10 included             |
| Problematic Java examples                    | Included                |
| Corrected Java examples                      | Included                |
| Expected outputs and behavior                | Included                |
| HashMap collision and treeification analysis | Included                |
| Red-black tree invariants                    | Included                |
| Set equality and ordering contracts          | Included                |
| Comparator mathematical proofs               | Included                |
| Integer overflow analysis                    | Included                |
| Java Memory Model considerations             | Included where relevant |
| Time and space complexity                    | Included                |
| Editable fenced Mermaid diagrams             | Included                |
| Production trade-offs                        | Included                |
| Interviewer follow-up questions              | 20 included             |
| Authoritative reference links                | Included                |
| Java compilation and execution               | Not performed           |
| Live OpenJDK source verification             | Not performed           |
| Benchmark execution                          | Not performed           |

**Verification limitations and design decisions:** The code examples, expected outputs and implementation-specific behavior have been derived analytically rather than verified through Java execution. The reflective treeification diagnostic requires the documented `--add-opens` JVM argument. TimSort exception detection is explicitly treated as input-dependent rather than guaranteed. Performance advantages are explained through algorithmic and storage models, not fabricated benchmark measurements. The official reference links have not been independently retrieved during this response.

# **Next batch — Q041–Q050**

Batch 5 completes Set and comparator contracts before transitioning into Queue, Deque, PriorityQueue and bounded producer-consumer workloads.

| ID   | Interview question                                                                           | Difficulty   |
| ---- | -------------------------------------------------------------------------------------------- | ------------ |
| Q041 | Why does TreeSet sometimes accept null and sometimes reject it?                              | Advanced     |
| Q042 | Why is EnumSet often more memory-efficient than HashSet?                                     | Advanced     |
| Q043 | Why can equality become asymmetric between sets using incompatible equivalence rules?        | Expert       |
| Q044 | Why do remove, poll, element and peek behave differently on an empty queue?                  | Intermediate |
| Q045 | Why should ArrayDeque generally replace Stack for LIFO processing?                           | Intermediate |
| Q046 | Why does PriorityQueue iteration not return sorted elements?                                 | Intermediate |
| Q047 | Why does changing an object's priority not reorder PriorityQueue?                            | Advanced     |
| Q048 | Why does ArrayDeque reject null while LinkedList permits it?                                 | Advanced     |
| Q049 | Why can an unbounded BlockingQueue cause application failure under sustained load?           | Advanced     |
| Q050 | Why can a PriorityQueue comparator produce unexpected processing order for equal priorities? | Advanced     |

The next batch will cover bit-vector representation, binary heap internals, queue operation contracts, mutable priorities, deterministic tie-breaking, bounded queues, backpressure, Little's Law and production overload-management strategies.

Continue — Batch 5: Q041–Q050&#x20;
