# **Java Collections & Generics — Batch 3**

## **Q021–Q030: HashMap, Hashing Internals and Specialized Maps**

**Target audience:** Senior Software Engineer, Staff Engineer, Principal Engineer, Technical Lead and Solution Architect.

**Technology baseline:** Java 17/21.

**Technical focus:** Hash distribution, bucket indexing, collision handling, resizing, null semantics, backed collection views, LRU caching, reference equality, garbage collection and production failure modes.

Batch

# **03 / 10**

Questions

# **21–30**

Cumulative coverage

# **30%**

## **Batch 3 question index**

| ID   | Interview question                                                                  | Difficulty   |
| ---- | ----------------------------------------------------------------------------------- | ------------ |
| Q021 | Why does HashMap.get returning null not prove the key is absent?                    | Intermediate |
| Q022 | How does HashMap calculate bucket indexes, and why does it spread hash bits?        | Advanced     |
| Q023 | Why does HashMap resize before reaching its bucket capacity?                        | Advanced     |
| Q024 | Why can an oversized HashMap degrade iteration performance?                         | Advanced     |
| Q025 | Why does computeIfAbsent repeatedly execute when its mapping function returns null? | Advanced     |
| Q026 | How do putIfAbsent, compute, and merge differ when null values are involved?        | Advanced     |
| Q027 | Why does removing an element from keySet modify the original map?                   | Advanced     |
| Q028 | Why can reading a LinkedHashMap modify its iteration order and affect an LRU cache? | Advanced     |
| Q029 | Why does IdentityHashMap treat logically equal objects as different keys?           | Advanced     |
| Q030 | Why can WeakHashMap entries disappear unexpectedly or fail to disappear?            | Expert       |

The established numbering and difficulty classifications are retained, together with the reconciled overall target of **25 intermediate, 50 advanced and 25 expert questions**.

# **Q021. Why does HashMap.get returning null not prove the key is absent?**

## **1. Interview-style answer — 60 seconds**

HashMap permits null values, so get returning null has two possible meanings: either the key does not exist, or the key exists and is explicitly mapped to null.

Therefore, checking `map.get(key) == null` is insufficient when the application needs to distinguish absence from a present-null mapping.

The containsKey method resolves this ambiguity because it checks whether a mapping exists independently of its value.

Another common misconception is that getOrDefault replaces null values with the supplied default. It only returns the default when the mapping is absent.

In production, define explicit null semantics. Prefer non-null values, Optional-based representations, or dedicated domain result types when absence and null carry different business meanings. ConcurrentHashMap avoids this particular ambiguity by rejecting null keys and values.

## **2. Gotcha / common misconception**

The following condition is not equivalent to checking key absence:

```java
map.get(key) == null
```

The correct distinction is:

| Mapping state        | get(key) | containsKey(key) | getOrDefault(key, "DEFAULT") |
| -------------------- | -------- | ---------------- | ---------------------------- |
| Key absent           | null     | false            | DEFAULT                      |
| Key mapped to null   | null     | true             | null                         |
| Key mapped to "Java" | Java     | true             | Java                         |

There are three logical states, not two.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class NullMappingGotcha {

    public static void main(String[] args) {

        Map<String, String> cache = new HashMap<>();

        cache.put("customer-101", null);

        String key = "customer-101";

        if (cache.get(key) == null) {

            System.out.println("Cache miss");

            cache.put(key, "Reloaded customer");
        }

        System.out.println(cache.get(key));
    }
}
```

The application treats a cached null result as a cache miss.

This can be incorrect when null intentionally represents a previously evaluated negative lookup.

## **4. Expected output or behavior**

```
Cache miss
Reloaded customer
```

The existing mapping is overwritten even though the key was already present.

In a real application, this pattern could trigger unnecessary database queries or downstream service calls.

## **5. Corrected Java code**

### **Solution A: Distinguish absence from present-null**

```java
import java.util.HashMap;
import java.util.Map;

public class NullMappingSolution {

    public static void main(String[] args) {

        Map<String, String> cache = new HashMap<>();

        cache.put("customer-101", null);

        String key = "customer-101";

        if (!cache.containsKey(key)) {

            System.out.println("Cache miss");

            cache.put(key, "Reloaded customer");

        } else {

            System.out.println("Cache hit");
        }

        System.out.println(cache.get(key));
    }
}
```

**Output:**

```
Cache hit
null
```

### **Solution B: Explicit negative caching using Optional**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

public class NegativeCacheSolution {

    public static void main(String[] args) {

        Map<String, Optional<String>> cache =
                new HashMap<>();

        cache.put(
                "customer-101",
                Optional.empty()
        );

        Optional<String> result =
                cache.computeIfAbsent(
                        "customer-101",
                        NegativeCacheSolution::loadCustomer
                );

        System.out.println(result);

        System.out.println(cache.size());
    }

    private static Optional<String> loadCustomer(String id) {

        System.out.println("Loading customer: " + id);

        return Optional.of("Alice");
    }
}
```

**Output:**

```
Optional.empty
1
```

The loader is not invoked because Optional.empty is itself a non-null cached value.

This solution assumes that null Optional references are never inserted.

## **6. Why the solution works**

The map must distinguish mapping existence from mapping value.

```mermaid
flowchart TD
    Lookup["Lookup key"] --> Exists{"containsKey(key)?"}
    Exists -->|False| Absent["Mapping absent"]
    Absent --> Load["Load if required"]
    Exists -->|True| Get["get(key)"]
    Get --> Null{"Value is null?"}
    Null -->|Yes| PresentNull["Present-null mapping"]
    PresentNull --> HandleNull["Handle explicit null semantics"]
    Null -->|No| PresentValue["Present non-null mapping"]
    PresentValue --> Return["Return existing value"]
```

An Optional-based cache makes the three states explicit:

- No mapping: lookup has not been cached.
- Optional.empty: lookup completed with no result.
- Non-empty Optional: lookup completed with a result.

## **7. Internal implementation and complexity**

A simplified representation of OpenJDK HashMap lookup is:

```java
public V get(Object key) {

    Node<K, V> node = getNode(key);

    return node == null ? null : node.value;
}

public boolean containsKey(Object key) {

    return getNode(key) != null;
}
```

The important distinction is whether the internal node exists.

A node can exist while its value is null.

Similarly, getOrDefault conceptually behaves as:

```java
public V getOrDefault(Object key, V defaultValue) {

    Node<K, V> node = getNode(key);

    return node == null ? defaultValue : node.value;
}
```

| Operation                   | Expected time                 | Additional space |
| --------------------------- | ----------------------------- | ---------------- |
| get                         | O(1)                          | O(1)             |
| containsKey                 | O(1)                          | O(1)             |
| getOrDefault                | O(1)                          | O(1)             |
| containsKey followed by get | O(1), potentially two lookups | O(1)             |

These expected complexities assume reasonable hash distribution and constant-time key hashing and equality.

### **Concurrency implications**

The following is a compound operation:

```java
if (map.containsKey(key)) {

    return map.get(key);
}
```

Even if individual operations are thread-safe, another thread may remove the mapping between them.

For concurrent workflows, use an appropriate atomic operation or coordinate the complete operation.

## **8. Production best practices**

- Define whether null means absent, unknown, unavailable or an explicitly empty result.
- Use explicit result types for negative caching, particularly when integrating with ConcurrentHashMap.
- Apply expiration policies to negative cache entries so newly created records do not remain incorrectly hidden.

## **9. Interviewer follow-up questions**

**Q: Does HashMap.getOrDefault return the default for an explicitly null value?**

No. A present-null mapping returns null. The default applies to an absent mapping.

**Q: Why does ConcurrentHashMap prohibit null values?**

It provides unambiguous absence semantics for concurrent retrieval operations. A null retrieval result indicates that no mapping was observed, although another thread may subsequently insert one.

## **10. Key takeaway**

**A null value and an absent mapping are different states; get alone cannot distinguish them in a null-permitting map.**

# **Q022. How does HashMap calculate bucket indexes, and why does it spread hash bits?**

## **1. Interview-style answer — 60 seconds**

OpenJDK HashMap uses a power-of-two table capacity and calculates the bucket index using a bitwise AND between the spread hash and capacity minus one.

For a capacity of sixteen, only the lowest four bits determine the bucket. If key hash codes differ primarily in their higher bits, directly masking the raw hash would produce unnecessary collisions.

HashMap therefore applies a lightweight spreading function that XORs the original hash with its unsigned right shift by sixteen bits. This mixes information from the upper sixteen bits into the lower sixteen bits.

The operation improves distribution for some common poor hash patterns while remaining inexpensive. It does not eliminate collisions or provide cryptographic hashing. Correct, stable and reasonably distributed key hash codes remain essential for predictable HashMap performance.

## **2. Gotcha / common misconception**

HashMap does not simply calculate its bucket index using:

```java
key.hashCode() % capacity
```

OpenJDK uses:

```java
int hash = h ^ (h >>> 16);

int index = (capacity - 1) & hash;
```

A negative hash is also handled naturally by the bitmask.

The bitmask is equivalent to a non-negative mathematical modulo when capacity is a power of two.

## **3. Problematic Java code**

Consider a simplified hash-table implementation that masks raw hash codes without spreading them.

```java
public class RawHashIndexGotcha {

    static int bucketIndex(int hash, int capacity) {

        return hash & (capacity - 1);
    }

    public static void main(String[] args) {

        int capacity = 16;

        int[] hashes = {
                0x00010000,
                0x00020000,
                0x00030000,
                0x00040000
        };

        for (int hash : hashes) {

            System.out.printf(
                    "Hash: 0x%08X, Bucket: %d%n",
                    hash,
                    bucketIndex(hash, capacity)
            );
        }
    }
}
```

## **4. Expected output or behavior**

```
Hash: 0x00010000, Bucket: 0
Hash: 0x00020000, Bucket: 0
Hash: 0x00030000, Bucket: 0
Hash: 0x00040000, Bucket: 0
```

All four hash codes are different, but their lowest four bits are identical.

Consequently, every key is assigned to bucket zero.

## **5. Corrected Java code**

### **Solution A: Apply OpenJDK-style hash spreading**

```java
public class SpreadHashSolution {

    static int spread(int hash) {

        return hash ^ (hash >>> 16);
    }

    static int bucketIndex(int hash, int capacity) {

        if (capacity <= 0
                || (capacity & (capacity - 1)) != 0) {

            throw new IllegalArgumentException(
                    "Capacity must be a positive power of two"
            );
        }

        return spread(hash) & (capacity - 1);
    }

    public static void main(String[] args) {

        int capacity = 16;

        int[] hashes = {
                0x00010000,
                0x00020000,
                0x00030000,
                0x00040000
        };

        for (int hash : hashes) {

            System.out.printf(
                    "Hash: 0x%08X, Spread: 0x%08X, Bucket: %d%n",
                    hash,
                    spread(hash),
                    bucketIndex(hash, capacity)
            );
        }
    }
}
```

**Output:**

```
Hash: 0x00010000, Spread: 0x00010001, Bucket: 1
Hash: 0x00020000, Spread: 0x00020002, Bucket: 2
Hash: 0x00030000, Spread: 0x00030003, Bucket: 3
Hash: 0x00040000, Spread: 0x00040004, Bucket: 4
```

### **Solution B: Use standard HashMap with stable composite keys**

```java
import java.util.HashMap;
import java.util.Map;

public class CompositeKeySolution {

    record CustomerKey(
            String tenantId,
            long customerId
    ) {}

    public static void main(String[] args) {

        Map<CustomerKey, String> customers =
                new HashMap<>();

        customers.put(
                new CustomerKey("tenant-a", 101),
                "Alice"
        );

        customers.put(
                new CustomerKey("tenant-b", 101),
                "Bob"
        );

        System.out.println(
                customers.get(
                        new CustomerKey("tenant-a", 101)
                )
        );

        System.out.println(customers.size());
    }
}
```

**Output:**

```
Alice
2
```

Application code normally should not implement its own HashMap bucket-indexing algorithm.

## **6. Why the solution works**

For the raw hash:

```
Original hash:  0x00030000
Unsigned shift: 0x00000003
XOR result:     0x00030003
Capacity mask:  0x0000000F
Bucket index:   0x00000003
```

The upper bits now influence the lower bits used for indexing.

```mermaid
flowchart TD
    Key["key.hashCode()"] --> Hash["Original 32-bit hash h"]
    Hash --> Shift["Unsigned shift: h >>> 16"]
    Hash --> Xor["XOR operation"]
    Shift --> Xor
    Xor --> Spread["Spread hash"]
    Capacity["Capacity n is a power of two"] --> Mask["Mask n - 1"]
    Spread --> And["Bitwise AND"]
    Mask --> And
    And --> Index["Bucket index"]
    Index --> Candidates["Inspect candidate entries"]
    Candidates --> Compare["Compare stored hash and key equality"]
```

## **7. Internal implementation and mathematical analysis**

### **OpenJDK hash-spreading function**

```java
static final int hash(Object key) {

    int h;

    return key == null
            ? 0
            : (h = key.hashCode()) ^ (h >>> 16);
}
```

### **Why power-of-two capacities?**

Let the capacity be:

\\[ n=2^k \\]

Then:

\\[ n-1=2^k-1 \\]

The binary representation of the mask contains k low-order one bits.

Therefore:

\\[ index=h\ \&\ (2^k-1) \\]

This selects the lowest k bits and guarantees:

\\[ 0\leq index\<n \\]

For example:

| Capacity | Binary mask | Index bits |
| -------- | ----------- | ---------- |
| 4        | 00000011    | 2          |
| 8        | 00000111    | 3          |
| 16       | 00001111    | 4          |
| 32       | 00011111    | 5          |
| 64       | 00111111    | 6          |

### **Hash spreading does not eliminate collisions**

The transformation:

\\[ s(h)=h\oplus(h\ggg16) \\]

is reversible over 32-bit values. Applying it twice restores the original value.

Consequently, it does not create additional hash information or distinguish keys that already have identical hash codes.

Bucket collisions remain unavoidable because a large hash space is mapped into a smaller table.

### **Collision probability**

Assuming independent, uniformly distributed bucket assignments, the probability that two keys select the same bucket is:

\\[ P(\text{collision})=\frac{1}{m} \\]

Where m is the number of buckets.

For n keys, the expected number of colliding key pairs is:

\\[ E[C]=\frac{n(n-1)}{2m} \\]

For 12 keys and 16 buckets:

\\[ E[C]=\frac{12\times11}{32}=4.125 \\]

This is the expected number of colliding pairs, not the number of occupied buckets or collided entries.

### **Complexity**

| Operation                                             | Complexity    |
| ----------------------------------------------------- | ------------- |
| Hash spreading                                        | O(1)          |
| Bucket index calculation                              | O(1)          |
| Well-distributed lookup                               | Expected O(1) |
| Linked collision-bin lookup                           | O(k)          |
| Suitable tree-bin lookup                              | O(log k)      |
| Worst-case lookup with problematic collision patterns | O(n) possible |

The total cost must also include the application's hashCode and equals implementations.

## **8. Production best practices**

- Use stable, reasonably distributed hashCode implementations.
- Avoid unnecessarily expensive hashing of large mutable object graphs.
- Validate custom composite keys against realistic key distributions rather than relying on theoretical uniformity alone.

For externally controlled keys, do not treat HashMap's spreading function as a security boundary against collision-based resource exhaustion.

## **9. Interviewer follow-up questions**

**Q: Why not use&#x20;**`Math.abs(hash) % capacity`**?**

Apart from being unnecessary for power-of-two masking, Math.abs has an edge case: `Math.abs(Integer.MIN_VALUE)` remains negative.

**Q: Does HashMap's spreading function guarantee uniform bucket distribution?**

No. It improves some distributions but cannot compensate for every poor hashCode implementation or identical input hashes.

## **10. Key takeaway**

**HashMap combines lightweight hash spreading with power-of-two bitmask indexing; good key hashing remains fundamental.**

# **Q023. Why does HashMap resize before reaching its bucket capacity?**

## **1. Interview-style answer — 60 seconds**

HashMap resizes based on a threshold derived from its capacity and load factor, rather than waiting until every bucket is occupied.

The default load factor is 0.75, which balances memory consumption against expected collision costs. With a capacity of sixteen, the normal resize threshold is twelve mappings. Inserting the thirteenth distinct mapping typically triggers expansion to thirty-two buckets.

Because HashMap uses separate chaining, multiple mappings can occupy the same bucket, so bucket capacity is not a hard limit on entry count.

During resizing, OpenJDK uses stored hashes to redistribute existing entries. Power-of-two capacities allow efficient redistribution using a single additional hash bit.

For predictable bulk workloads, pre-size the map appropriately. On Java 21, HashMap.newHashMap is preferable when the expected number of mappings is known.

## **2. Gotcha / common misconception**

Developers often assume:

```java
new HashMap<>(1000)
```

guarantees that 1,000 mappings can be inserted without resizing.

The constructor argument represents an initial capacity request, not the expected number of mappings.

The ordinary threshold is approximately:

\\[ threshold=\lfloor capacity\times loadFactor\rfloor \\]

For the default load factor:

\\[ threshold=\lfloor capacity\times0.75\rfloor \\]

OpenJDK also rounds table capacities to powers of two.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapCapacityGotcha {

    public static void main(String[] args) {

        int expectedMappings = 1_000;

        // Incorrect assumption:
        // Capacity 1000 means room for 1000 mappings
        // without load-factor-driven resizing.
        Map<Integer, String> map =
                new HashMap<>(expectedMappings);

        for (int i = 0; i < expectedMappings; i++) {

            map.put(i, "Value-" + i);
        }

        System.out.println("Size: " + map.size());
    }
}
```

## **4. Expected output or behavior**

```
Size: 1000
```

The program is functionally correct.

However, for this workload, standard OpenJDK 17/21 HashMap behaves approximately as follows:

| Stage           | Table capacity      | Resize threshold              |
| --------------- | ------------------- | ----------------------------- |
| Constructor     | Table not allocated | Initial capacity target: 1024 |
| First insertion | 1024                | 768                           |
| Insertion 769   | 2048                | 1536                          |
| Insertion 1000  | 2048                | 1536                          |

The internal table is normally allocated lazily.

The capacity values above are derived from implementation behavior, not printed or measured by the program.

## **5. Corrected Java code**

### **Solution A: Java 17-compatible capacity calculation**

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapPresizingSolution {

    public static void main(String[] args) {

        int expectedMappings = 1_000;

        float loadFactor = 0.75f;

        int initialCapacity = (int) Math.ceil(
                expectedMappings / (double) loadFactor
        );

        Map<Integer, String> map =
                new HashMap<>(
                        initialCapacity,
                        loadFactor
                );

        for (int i = 0; i < expectedMappings; i++) {

            map.put(i, "Value-" + i);
        }

        System.out.println(
                "Requested capacity: " + initialCapacity
        );

        System.out.println("Size: " + map.size());
    }
}
```

**Output:**

```
Requested capacity: 1334
Size: 1000
```

OpenJDK rounds the requested capacity to 2048, producing a normal threshold of 1536.

This avoids load-factor-driven resizing for the demonstrated workload.

### **Solution B: Java 21 expected-mapping factory**

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapFactorySolution {

    public static void main(String[] args) {

        int expectedMappings = 1_000;

        Map<Integer, String> map =
                HashMap.newHashMap(expectedMappings);

        for (int i = 0; i < expectedMappings; i++) {

            map.put(i, "Value-" + i);
        }

        System.out.println(map.size());
    }
}
```

**Output:**

```
1000
```

HashMap.newHashMap was introduced in Java 19 and is available in Java 21, but not Java 17.

Its argument expresses the expected number of mappings directly.

## **6. Why the solution works**

To accommodate N mappings at load factor α without ordinary threshold-driven expansion, the required capacity should satisfy:

\\[ capacity\geq\left\lceil\frac{N}{\alpha}\right\rceil \\]

OpenJDK rounds the requested capacity to a supported power of two.

```mermaid
flowchart TD
    Start["Insert new mapping"] --> Bucket["Calculate hash and bucket"]
    Bucket --> Existing{"Equivalent key already exists?"}
    Existing -->|Yes| Replace["Replace existing value"]
    Existing -->|No| Insert["Insert new node"]
    Insert --> Increment["Increment size"]
    Increment --> Threshold{"Size exceeds threshold?"}
    Replace --> Return["Return"]
    Threshold -->|No| Return
    Threshold -->|Yes| Allocate["Allocate larger table"]
    Allocate --> Redistribute["Redistribute existing nodes"]
    Redistribute --> Update["Update threshold"]
    Update --> Return
```

This diagram describes the normal load-factor-driven resize path. Collision-triggered resizing and maximum-capacity handling are additional implementation paths.

## **7. Internal implementation and mathematical analysis**

### **Load factor**

Let:

- N = number of mappings.
- M = number of buckets.
- α = current load factor.

Then:

\\[ \alpha=\frac{N}{M} \\]

For uniformly distributed hashing, α represents the expected number of entries per bucket.

A load factor of 0.75 does **not** mean that exactly 75% of buckets are occupied.

Under independent uniform bucket assignment, the expected number of occupied buckets is:

\\[ E[B]=M\left(1-\left(1-\frac{1}{M}\right)^N\right) \\]

For 12 mappings and 16 buckets:

\\[ E[B]\approx8.63 \\]

Thus, at a load factor of 0.75, the expected occupied-bucket percentage in this example is approximately 54%, not 75%.

### **Default capacity growth**

| Capacity | Normal threshold | Distinct insertion triggering resize |
| -------- | ---------------- | ------------------------------------ |
| 16       | 12               | 13                                   |
| 32       | 24               | 25                                   |
| 64       | 48               | 49                                   |
| 128      | 96               | 97                                   |
| 256      | 192              | 193                                  |
| 512      | 384              | 385                                  |
| 1024     | 768              | 769                                  |
| 2048     | 1536             | 1537                                 |

These values describe the ordinary default-load-factor growth path below maximum capacity.

### **Efficient redistribution during resizing**

When capacity doubles from M to 2M:

\\[ oldIndex=h\ \&\ (M-1) \\]

\\[ newIndex=h\ \&\ (2M-1) \\]

Only one additional hash bit becomes relevant.

Therefore:

\\[ newIndex= \begin{cases} oldIndex,& h\ \&\ M=0\\\ oldIndex+M,& h\ \&\ M\neq0 \end{cases} \\]

For example, when resizing from 16 to 32:

| Stored hash | Old bucket | New bucket |
| ----------- | ---------- | ---------- |
| 1           | 1          | 1          |
| 17          | 1          | 17         |
| 33          | 1          | 1          |
| 49          | 1          | 17         |

```mermaid
flowchart LR
    subgraph OldTable["Old table: capacity 16"]
        OldBucket["Bucket 1: hashes 1, 17, 33, 49"]
    end
    subgraph NewTable["New table: capacity 32"]
        Low["Bucket 1: hashes 1, 33"]
        High["Bucket 17: hashes 17, 49"]
    end
    OldBucket -->|"hash AND 16 equals 0"| Low
    OldBucket -->|"hash AND 16 does not equal 0"| High
```

OpenJDK can split ordinary linked bins into low and high partitions without recalculating the original keys' hashCode values.

### **Complexity**

| Operation                                            | Complexity                            |
| ---------------------------------------------------- | ------------------------------------- |
| Ordinary insertion                                   | Expected O(1)                         |
| Resize-triggering insertion                          | O(M + N) for ordinary bins            |
| Sequence of insertions under normal geometric growth | Expected amortized O(1) per insertion |
| New table allocation                                 | O(M) reference slots                  |
| Lookup with reasonable distribution                  | Expected O(1)                         |

Tree-bin redistribution can involve additional work, so the ordinary-bin resize analysis should not be interpreted as an unconditional bound for every pathological collision pattern.

### **Capacity planning calculator**

The following calculator estimates ordinary OpenJDK capacity requirements under a selected load factor.

Expected number of mappings

Load factor

0.50

0.75

1.00

Requested initial capacity

# **1,334**

Rounded table capacity

# **2,048**

Estimated threshold

# **1,536**

Actual load at expected size

# **0.488**

Mathematical sizing estimate, not a runtime inspection. Lazy allocation, small-table edge cases, collision-triggered growth and maximum-capacity handling are excluded.

## **8. Production best practices**

- Use HashMap.newHashMap(expectedMappings) on Java 21 when expected cardinality is known.
- Avoid extreme preallocation for sparse or unpredictable workloads.
- Evaluate resize-related allocation and tail latency using workload-specific benchmarks.

## **9. Interviewer follow-up questions**

**Q: Does replacing an existing key's value normally trigger a resize?**

No. Replacing a value does not increase the mapping count.

**Q: Can HashMap resize before the load-factor threshold is exceeded?**

Yes. OpenJDK can resize when attempting to treeify a heavily collided bin if the table capacity is below its minimum treeification capacity, normally 64.

## **10. Key takeaway**

**HashMap capacity controls bucket count, while the load-factor threshold controls ordinary growth based on mapping count.**

# **Q024. Why can an oversized HashMap degrade iteration performance?**

## **1. Interview-style answer — 60 seconds**

HashMap provides expected constant-time key lookup under reasonable hash distribution, but iteration has a different complexity.

The Java API documents iteration cost as proportional to the map's capacity plus its number of mappings. This happens because HashMap iterators traverse the backing bucket array and then visit entries in occupied buckets.

An excessively large table therefore increases the number of empty buckets that must be inspected, even when the map contains relatively few entries.

Another gotcha is that removing entries or calling clear does not normally shrink the backing table in OpenJDK.

For iteration-heavy workloads, size the map according to realistic cardinality. LinkedHashMap can be useful because iteration follows its linked entry order and is proportional to the number of mappings, although it requires additional per-entry bookkeeping and memory.

## **2. Gotcha / common misconception**

A common assumption is:

> If HashMap contains N entries, iterating it always costs O(N).

The documented iteration complexity is:

\\[ T\_{iteration}=\Theta(M+N) \\]

Where:

- M = bucket capacity.
- N = number of mappings.

For a highly sparse map, M can be much larger than N.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class OversizedHashMapGotcha {

    public static void main(String[] args) {

        Map<Integer, Integer> map =
                new HashMap<>(1 << 20);

        for (int i = 0; i < 1_000; i++) {

            map.put(i, i);
        }

        long sum = 0;

        for (int value : map.values()) {

            sum += value;
        }

        System.out.println("Size: " + map.size());
        System.out.println("Sum: " + sum);
    }
}
```

## **4. Expected output or behavior**

```
Size: 1000
Sum: 499500
```

The result is correct, but the map is substantially overallocated.

For this example, OpenJDK allocates a table with 1,048,576 bucket slots upon insertion.

Only 1,000 buckets are occupied because the demonstrated integer hashes select distinct indexes.

The iterator can therefore encounter a very large number of empty buckets.

## **5. Corrected Java code**

### **Solution A: Right-size the map**

```java
import java.util.HashMap;
import java.util.Map;

public class RightSizedHashMapSolution {

    public static void main(String[] args) {

        int expectedMappings = 1_000;

        // Java 19+
        Map<Integer, Integer> map =
                HashMap.newHashMap(expectedMappings);

        for (int i = 0; i < expectedMappings; i++) {

            map.put(i, i);
        }

        long sum = 0;

        for (int value : map.values()) {

            sum += value;
        }

        System.out.println("Size: " + map.size());
        System.out.println("Sum: " + sum);
    }
}
```

**Output:**

```
Size: 1000
Sum: 499500
```

For Java 17, use:

```java
Map<Integer, Integer> map =
        new HashMap<>(
                (int) Math.ceil(1_000 / 0.75)
        );
```

### **Solution B: LinkedHashMap for frequent ordered iteration**

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapIterationSolution {

    public static void main(String[] args) {

        Map<Integer, Integer> map =
                new LinkedHashMap<>();

        map.put(3, 30);
        map.put(1, 10);
        map.put(2, 20);

        for (var entry : map.entrySet()) {

            System.out.println(
                    entry.getKey() + "=" + entry.getValue()
            );
        }
    }
}
```

**Output:**

```
3=30
1=10
2=20
```

The default LinkedHashMap preserves insertion order.

### **Solution C: Rebuild a previously large map**

```java
Map<Integer, Integer> compact =
        HashMap.newHashMap(original.size());

compact.putAll(original);

original = compact;
```

Rebuilding can release the old oversized table when it becomes unreachable.

This changes the map instance, so existing aliases and backed views still refer to the old map.

## **6. Why the solution works**

HashMap iteration follows bucket storage. LinkedHashMap maintains an additional doubly linked entry sequence.

```mermaid
flowchart TD
    subgraph HashMapOrder["HashMap iteration"]
        Bucket0["Bucket 0: empty"] --> Bucket1["Bucket 1: Entry A"]
        Bucket1 --> Bucket2["Bucket 2: empty"] --> Bucket3["Bucket 3: empty"]
        Bucket3 --> Bucket4["Bucket 4: Entry B"] --> Bucket5["Bucket 5: empty"]
        Bucket5 --> Bucket6["Bucket 6: Entry C"]
    end
    subgraph LinkedHashMapOrder["LinkedHashMap iteration"]
        Head["Head"] --> A["Entry A"] --> B["Entry B"] --> C["Entry C"] --> Tail["Tail"]
    end
```

LinkedHashMap does not need to scan every empty bucket during ordinary iteration.

## **7. Internal implementation and complexity**

A simplified HashMap iterator advances through nodes and scans for the next occupied bucket.

```java
// Illustrative iterator logic

while (next == null && index < table.length) {

    next = table[index++];
}
```

LinkedHashMap instead follows its encounter-order links.

```java
// Illustrative iterator logic

next = current.after;
```

### **Mathematical comparison**

For N = 1,000 mappings:

| Metric             | Oversized HashMap | Right-sized HashMap |
| ------------------ | ----------------- | ------------------- |
| Capacity M         | 1,048,576         | 2,048               |
| Mapping count N    | 1,000             | 1,000               |
| Actual load factor | 0.000954          | 0.488281            |
| M + N              | 1,049,576         | 3,048               |

### **Relative iteration work model**

Capacity plus mapping count; logarithmic scale for readability.

Oversized HashMap

**1,049,576**

Right-sized HashMap

**3,048**

LinkedHashMap

**1,000**

Algorithmic work proxies, not actual instruction counts or benchmark timings.

The ratio of the two HashMap work proxies is approximately:

\\[ \frac{1,049,576}{3,048}\approx344.35 \\]

This does not establish a 344× runtime improvement. CPU caches, memory layout, branch prediction, iterator overhead and JVM optimizations influence actual performance.

### **Backing table memory estimate**

Assuming four-byte compressed references:

\\[ tableMemory\approx M\times4 \\]

For the oversized map:

\\[ 1,048,576\times4=4,194,304\ bytes \\]

Approximately 4 MiB of reference slots alone.

For the right-sized map:

\\[ 2048\times4=8192\ bytes \\]

Approximately 8 KiB of reference slots.

These estimates exclude array headers, alignment, entry nodes, keys and values.

### **Complexity comparison**

| Operation                         | HashMap                 | LinkedHashMap           |
| --------------------------------- | ----------------------- | ----------------------- |
| get                               | Expected O(1)           | Expected O(1)           |
| put                               | Expected amortized O(1) | Expected amortized O(1) |
| Iteration                         | O(M + N)                | O(N)                    |
| Additional encounter-order links  | None                    | Two links per entry     |
| Automatic shrinking after removal | No, in OpenJDK          | No, in OpenJDK          |

### **JMH benchmark harness**

```java
import org.openjdk.jmh.annotations.*;

import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.concurrent.TimeUnit;

@State(Scope.Thread)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 3)
@Measurement(iterations = 5)
@Fork(2)
public class MapIterationBenchmark {

    private Map<Integer, Integer> oversized;
    private Map<Integer, Integer> rightSized;
    private Map<Integer, Integer> linked;

    @Setup(Level.Trial)
    public void setup() {

        oversized = new HashMap<>(1 << 20);

        rightSized = new HashMap<>(2048);

        linked = new LinkedHashMap<>(2048);

        for (int i = 0; i < 1000; i++) {

            oversized.put(i, i);
            rightSized.put(i, i);
            linked.put(i, i);
        }
    }

    @Benchmark
    public long oversizedIteration() {
        return sum(oversized);
    }

    @Benchmark
    public long rightSizedIteration() {
        return sum(rightSized);
    }

    @Benchmark
    public long linkedIteration() {
        return sum(linked);
    }

    private static long sum(
            Map<Integer, Integer> map
    ) {

        long result = 0;

        for (int value : map.values()) {
            result += value;
        }

        return result;
    }
}
```

This harness requires JMH dependencies and annotation processing. It has not been executed.

## **8. Production best practices**

- Avoid sizing collections for unrealistic peak cardinality.
- Rebuild long-lived maps when a major permanent reduction in cardinality justifies the copy cost.
- Consider LinkedHashMap for iteration-heavy workloads, but measure its additional memory and pointer-traversal costs.

## **9. Interviewer follow-up questions**

**Q: Does HashMap.clear release the backing bucket array?**

No, not normally in OpenJDK. It removes mappings but retains the allocated table.

**Q: Is LinkedHashMap always faster to iterate?**

No. Its complexity is independent of table capacity, but actual performance depends on density, memory locality and workload characteristics.

## **10. Key takeaway**

**HashMap iteration depends on capacity as well as size; excessive preallocation can harm both memory efficiency and traversal performance.**

# **Q025. Why does computeIfAbsent repeatedly execute when its mapping function returns null?**

## **1. Interview-style answer — 60 seconds**

computeIfAbsent invokes its mapping function when the key has no mapping or is explicitly mapped to null.

If the mapping function returns a non-null value, the map associates that value with the key. If it returns null, no new non-null mapping is established.

Consequently, subsequent calls may execute the mapping function again. This is especially problematic when the function performs an expensive database lookup and null represents a legitimate not-found result.

A common solution is to store Optional.empty or another explicit negative-cache value instead of returning null.

ConcurrentHashMap provides atomic computeIfAbsent behavior for the key, but it does not permanently memoize null results or exceptions. Mapping functions should also avoid recursive or interfering modifications to the same map and should remain short enough to avoid unnecessary contention.

## **2. Gotcha / common misconception**

The method name computeIfAbsent does not mean:

> Compute exactly once for this key during the map's entire lifetime.

Its behavior depends on the current mapping and the computation result.

| Existing mapping | Function invoked? | Function result | Resulting mapping             |
| ---------------- | ----------------- | --------------- | ----------------------------- |
| Absent           | Yes               | Non-null V      | V                             |
| Absent           | Yes               | null            | Absent                        |
| Present-null     | Yes               | Non-null V      | V                             |
| Present-null     | Yes               | null            | Existing null mapping remains |
| Present non-null | No                | Not applicable  | Unchanged                     |

The present-null case applies to null-permitting maps such as HashMap.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.atomic.AtomicInteger;

public class ComputeIfAbsentGotcha {

    private static final AtomicInteger LOAD_COUNT =
            new AtomicInteger();

    static String loadCustomer(String id) {

        LOAD_COUNT.incrementAndGet();

        System.out.println("Database lookup: " + id);

        // Customer does not exist
        return null;
    }

    public static void main(String[] args) {

        Map<String, String> cache = new HashMap<>();

        for (int i = 0; i < 3; i++) {

            cache.computeIfAbsent(
                    "customer-404",
                    ComputeIfAbsentGotcha::loadCustomer
            );
        }

        System.out.println("Cache size: " + cache.size());

        System.out.println(
                "Load count: " + LOAD_COUNT.get()
        );
    }
}
```

## **4. Expected output or behavior**

```
Database lookup: customer-404
Database lookup: customer-404
Database lookup: customer-404
Cache size: 0
Load count: 3
```

Every invocation observes an absent mapping because the loader never returns a cacheable non-null value.

## **5. Corrected Java code**

### **Solution A: Cache negative results explicitly**

```java
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public class NegativeCachingSolution {

    private static final AtomicInteger LOAD_COUNT =
            new AtomicInteger();

    static Optional<String> loadCustomer(String id) {

        LOAD_COUNT.incrementAndGet();

        System.out.println("Database lookup: " + id);

        return Optional.empty();
    }

    public static void main(String[] args) {

        Map<String, Optional<String>> cache =
                new ConcurrentHashMap<>();

        for (int i = 0; i < 3; i++) {

            Optional<String> result =
                    cache.computeIfAbsent(
                            "customer-404",
                            NegativeCachingSolution::loadCustomer
                    );

            System.out.println(result);
        }

        System.out.println("Cache size: " + cache.size());

        System.out.println(
                "Load count: " + LOAD_COUNT.get()
        );
    }
}
```

**Output:**

```
Database lookup: customer-404
Optional.empty
Optional.empty
Optional.empty
Cache size: 1
Load count: 1
```

### **Solution B: Explicit result type for domain semantics**

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class DomainCacheResultSolution {

    sealed interface LookupResult
            permits Found, NotFound {}

    record Found(String customerName)
            implements LookupResult {}

    record NotFound()
            implements LookupResult {}

    private final Map<String, LookupResult> cache =
            new ConcurrentHashMap<>();

    public LookupResult find(String customerId) {

        return cache.computeIfAbsent(
                customerId,
                this::loadCustomer
        );
    }

    private LookupResult loadCustomer(String customerId) {

        if ("101".equals(customerId)) {
            return new Found("Alice");
        }

        return new NotFound();
    }

    public static void main(String[] args) {

        var service = new DomainCacheResultSolution();

        System.out.println(service.find("101"));
        System.out.println(service.find("404"));
        System.out.println(service.find("404"));
    }
}
```

**Output:**

```
Found[customerName=Alice]
NotFound[]
NotFound[]
```

This design can be extended with explicit result metadata such as expiration time or data version.

Transient failures should generally not be conflated with authoritative not-found results.

## **6. Why the solution works**

Optional.empty and NotFound are actual non-null objects. They can therefore be stored as successful computation results.

```mermaid
flowchart TD
    Start["computeIfAbsent(key, loader)"] --> Cached{"Non-null mapping exists?"}
    Cached -->|Yes| ReturnCached["Return cached value"]
    Cached -->|No| Call["Invoke mapping function"]
    Call --> Result{"Function result"}
    Result -->|Non-null value| Store["Store mapping"]
    Store --> ReturnValue["Return computed value"]
    Result -->|Null| Skip["Do not establish new mapping"]
    Skip --> Future["Future call may recompute"]
    Result -->|Exception| Propagate["Propagate exception"]
```

### **Negative-cache sequence**

```mermaid
sequenceDiagram
    participant Caller
    participant Cache
    participant Repository
    Caller->>Cache: computeIfAbsent(customer-404)
    Cache->>Repository: Load customer
    Repository-->>Cache: Optional.empty
    Note over Cache: Store non-null negative result
    Cache-->>Caller: Optional.empty
    Caller->>Cache: computeIfAbsent(customer-404)
    Note over Cache: Existing non-null mapping
    Cache-->>Caller: Optional.empty
```

## **7. Internal implementation and complexity**

### **Conceptual Map default implementation**

```java
V value = map.get(key);

if (value == null) {

    V computed = mappingFunction.apply(key);

    if (computed != null) {

        map.put(key, computed);

        return computed;
    }
}

return value;
```

This is a conceptual representation of the default behavior, not the optimized HashMap or ConcurrentHashMap implementation.

### **Implementation differences**

| Implementation     | Atomic computation guarantee  | Null values              |
| ------------------ | ----------------------------- | ------------------------ |
| Map default method | No general guarantee          | Implementation-dependent |
| HashMap            | Not thread-safe               | Allowed                  |
| ConcurrentHashMap  | Atomic invocation for the key | Prohibited               |

ConcurrentHashMap can prevent competing successful computations for the same absent key within its documented atomic operation semantics.

However, a null result, exception, removal or subsequent expiration can allow future computations.

### **Interfering mapping functions**

This pattern is invalid:

```java
map.computeIfAbsent("A", key -> {

    map.put("B", "another mapping");

    return "value";
});
```

The mapping function modifies the same map during computation.

Depending on the implementation and modification:

- HashMap may detect interference and throw ConcurrentModificationException on a best-effort basis.
- ConcurrentHashMap may detect recursive updates and throw IllegalStateException.
- Other implementations may have different detection behavior.

Neither exception should be treated as a reliable validation mechanism for arbitrary interfering code.

### **Complexity**

Let L be the cost of the mapping function.

| Scenario                                 | Expected cost  |
| ---------------------------------------- | -------------- |
| Existing non-null mapping                | O(1)           |
| Absent mapping with loader               | O(1 + L)       |
| Repeated null results over N calls       | O(N × (1 + L)) |
| Successful negative caching over N calls | O(N + L)       |

These expressions exclude resizing, contention and pathological collision costs.

### **Production failure scenario**

Suppose a nonexistent customer receives 1,000 lookups per second.

Without negative caching, a loader returning null can cause up to 1,000 database lookups per second.

With a successfully cached negative result and a 60-second expiration policy, the same key might require only one lookup per cache lifetime, assuming suitable load coordination and no eviction.

This is an illustrative workload model, not a measured result.

## **8. Production best practices**

- Cache authoritative negative results with a bounded TTL.
- Avoid long-running blocking I/O inside ConcurrentHashMap computation functions when contention is significant.
- For production caching, consider a bounded loading cache such as Caffeine with expiration, eviction and statistics rather than implementing those policies manually.

## **9. Interviewer follow-up questions**

**Q: What happens if computeIfAbsent's mapping function throws an exception?**

The exception is propagated, and the failed computation does not establish a new mapping. A later invocation may retry.

**Q: Does ConcurrentHashMap.computeIfAbsent guarantee exactly-once execution across the lifetime of a key?**

No. It provides atomic computation semantics for an invocation, not permanent exactly-once memoization across failures, null results, removals or cache expiration.

## **10. Key takeaway**

**computeIfAbsent caches non-null computation results, not the fact that a computation was attempted.**

# **Q026. How do putIfAbsent, compute, and merge differ when null values are involved?**

## **1. Interview-style answer — 60 seconds**

putIfAbsent, computeIfAbsent, computeIfPresent, compute and merge have different rules for absent mappings, present-null values and null computation results.

putIfAbsent treats a present-null mapping as eligible for replacement. computeIfAbsent invokes its function for absent or null-valued mappings, but a null result does not establish a new mapping.

computeIfPresent only invokes its function when the existing value is non-null. Both compute and computeIfPresent remove an existing mapping when their remapping function returns null.

merge requires a non-null incoming value. It inserts that value for an absent or null-valued mapping and invokes the remapping function otherwise. A null remapping result removes the entry.

These distinctions matter when implementing counters, aggregations, caches and conditional updates, particularly with ConcurrentHashMap, where the corresponding operations provide atomic mapping updates.

## **2. Gotcha / common misconception**

These methods are not interchangeable.

A particularly dangerous assumption is that returning null from a remapping function means:

> Leave the existing value unchanged.

For compute, computeIfPresent and merge, a null remapping result generally means removal of an existing mapping.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class MergeNullGotcha {

    public static void main(String[] args) {

        Map<String, Integer> inventory =
                new HashMap<>();

        inventory.put("SKU-101", 10);

        int adjustment = -20;

        inventory.merge(
                "SKU-101",
                adjustment,
                (existing, delta) -> {

                    int updated = existing + delta;

                    // Incorrect assumption:
                    // Returning null rejects the update.
                    return updated < 0 ? null : updated;
                }
        );

        System.out.println(inventory);

        System.out.println(
                inventory.containsKey("SKU-101")
        );
    }
}
```

## **4. Expected output or behavior**

```
{}
false
```

Instead of rejecting the invalid adjustment, the remapping function removes the inventory entry.

This can produce a significant data-integrity problem when map values represent domain state.

## **5. Corrected Java code**

### **Solution A: Reject invalid state transitions explicitly**

```java
import java.util.HashMap;
import java.util.Map;

public class InventoryMergeSolution {

    public static void main(String[] args) {

        Map<String, Integer> inventory =
                new HashMap<>();

        inventory.put("SKU-101", 10);

        try {

            inventory.merge(
                    "SKU-101",
                    -20,
                    (existing, delta) -> {

                        int updated = Math.addExact(
                                existing,
                                delta
                        );

                        if (updated < 0) {

                            throw new IllegalArgumentException(
                                    "Insufficient inventory"
                            );
                        }

                        return updated;
                    }
            );

        } catch (IllegalArgumentException exception) {

            System.out.println(exception.getMessage());
        }

        System.out.println(inventory.get("SKU-101"));
    }
}
```

**Output:**

```
Insufficient inventory
10
```

When the remapping function throws, the existing mapping remains unchanged, assuming the function has not independently mutated the map or its value.

**Important limitation:** merge does not invoke the remapping function for an absent or present-null mapping. Therefore, this solution alone does not validate a negative adjustment for a previously unknown SKU.

### **Solution B: Use compute for complete state-transition validation**

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class InventoryComputeSolution {

    private final Map<String, Integer> inventory =
            new ConcurrentHashMap<>();

    public int adjust(String sku, int delta) {

        return inventory.compute(
                sku,
                (key, existing) -> {

                    int current =
                            existing == null ? 0 : existing;

                    int updated = Math.addExact(
                            current,
                            delta
                    );

                    if (updated < 0) {

                        throw new IllegalArgumentException(
                                "Insufficient inventory"
                        );
                    }

                    return updated;
                }
        );
    }

    public static void main(String[] args) {

        var service = new InventoryComputeSolution();

        System.out.println(
                service.adjust("SKU-101", 10)
        );

        System.out.println(
                service.adjust("SKU-101", -3)
        );

        try {

            service.adjust("SKU-101", -20);

        } catch (IllegalArgumentException exception) {

            System.out.println(exception.getMessage());
        }

        System.out.println(
                service.inventory.get("SKU-101")
        );
    }
}
```

**Output:**

```
10
7
Insufficient inventory
7
```

ConcurrentHashMap makes this single-key update atomic.

This is not a distributed inventory reservation system. Cross-SKU transactions, persistence and multi-instance coordination require additional mechanisms.

### **Solution C: Frequency counting with merge**

```java
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class FrequencyCountSolution {

    public static void main(String[] args) {

        List<String> events = List.of(
                "CREATED",
                "UPDATED",
                "CREATED"
        );

        Map<String, Integer> counts =
                new HashMap<>();

        for (String event : events) {

            counts.merge(
                    event,
                    1,
                    Math::addExact
            );
        }

        System.out.println(counts.get("CREATED"));
        System.out.println(counts.get("UPDATED"));
    }
}
```

**Output:**

```
2
1
```

## **6. Why the solution works**

### **Complete mapping-state comparison**

Assume the supplied value V is non-null, and R is the result returned by a mapping or remapping function.

| Operation                | Absent key         | Present-null       | Present non-null             |
| ------------------------ | ------------------ | ------------------ | ---------------------------- |
| putIfAbsent(key, V)      | Store V            | Store V            | Retain existing              |
| computeIfAbsent(key, f)  | Invoke f           | Invoke f           | Retain existing              |
| computeIfPresent(key, f) | No action          | No action          | Invoke f                     |
| compute(key, f)          | Invoke f with null | Invoke f with null | Invoke f with existing       |
| merge(key, V, f)         | Store V            | Store V            | Invoke f with existing and V |

### **Null computation result**

| Operation        | Function returns null                         |
| ---------------- | --------------------------------------------- |
| computeIfAbsent  | No new mapping; existing null mapping remains |
| computeIfPresent | Remove existing mapping                       |
| compute          | Remove existing mapping, if present           |
| merge            | Remove existing mapping                       |

For merge, the incoming value itself must be non-null.

```mermaid
flowchart TD
    Start["merge(key, incoming, remapper)"] --> Null{"Incoming value is null?"}
    Null -->|Yes| Error["NullPointerException"]
    Null -->|No| Existing{"Existing non-null value?"}
    Existing -->|No| StoreIncoming["Store incoming value"]
    Existing -->|Yes| Invoke["Invoke remapper"]
    Invoke --> Result{"Remapping result"}
    Result -->|Non-null| StoreUpdated["Store updated value"]
    Result -->|Null| Remove["Remove mapping"]
    Result -->|Exception| Propagate["Propagate exception"]
```

## **7. Internal implementation and complexity**

### **Conceptual merge implementation**

```java
V oldValue = map.get(key);

V newValue = oldValue == null
        ? incomingValue
        : remappingFunction.apply(
                oldValue,
                incomingValue
        );

if (newValue == null) {

    map.remove(key);

} else {

    map.put(key, newValue);
}

return newValue;
```

Null argument validation and implementation-specific optimizations are omitted.

### **Lost-update problem**

The following is unsafe when multiple threads update the same counter:

```java
Integer current = map.get("events");

map.put(
        "events",
        current == null ? 1 : current + 1
);
```

Even if map is a ConcurrentHashMap, the read-modify-write sequence is not atomic.

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant Map as ConcurrentHashMap
    participant T2 as Thread 2
    Note over Map: events = 10
    T1->>Map: get(events)
    Map-->>T1: 10
    T2->>Map: get(events)
    Map-->>T2: 10
    T1->>Map: put(events, 11)
    T2->>Map: put(events, 11)
    Note over Map: Final value 11 instead of 12
```

Correct atomic operation:

```java
map.merge("events", 1, Integer::sum);
```

### **High-contention frequency counting**

For heavily updated counters, the ConcurrentHashMap API documents a LongAdder-based frequency-map pattern.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

public class ConcurrentFrequencyMap {

    private final ConcurrentHashMap<String, LongAdder>
            counters = new ConcurrentHashMap<>();

    public void increment(String eventType) {

        counters.computeIfAbsent(
                eventType,
                ignored -> new LongAdder()
        ).increment();
    }

    public long count(String eventType) {

        LongAdder counter = counters.get(eventType);

        return counter == null ? 0 : counter.sum();
    }
}
```

LongAdder can reduce contention compared with repeatedly updating a single boxed integer.

However:

- sum is not an atomic snapshot during concurrent updates.
- Concurrent removal or replacement of an adder can detach an in-flight increment from the map.
- It is suitable for many metrics workloads, not strict transactional counters.

### **Complexity**

| Operation                   | Expected complexity               |
| --------------------------- | --------------------------------- |
| putIfAbsent                 | O(1)                              |
| computeIfAbsent, cache hit  | O(1)                              |
| computeIfAbsent, cache miss | O(1 + function cost)              |
| computeIfPresent            | O(1 + function cost)              |
| compute                     | O(1 + function cost)              |
| merge                       | O(1 + function cost when invoked) |

Concurrent execution may introduce additional waiting or contention.

## **8. Production best practices**

- Use merge for straightforward accumulation and compute for complete state-transition validation.
- Keep remapping functions short, deterministic where practical, and free from interfering map modifications.
- Do not assume a single-key atomic update provides multi-key or distributed transaction guarantees.

## **9. Interviewer follow-up questions**

**Q: Does merge invoke its remapping function for an absent key?**

No. It directly associates the supplied non-null value with the key.

**Q: Does computeIfPresent invoke its function for a key mapped to null?**

No. It requires an existing non-null value.

## **10. Key takeaway**

**Choose functional Map operations according to their exact absence, null-result and atomicity contracts—not merely their method names.**

# **Q027. Why does removing an element from keySet modify the original map?**

## **1. Interview-style answer — 60 seconds**

The keySet, values and entrySet methods return collection views backed by the original map rather than independent snapshots.

Removing an element from keySet removes the corresponding mapping. Removing a value from values removes a mapping containing that value. Removing an entry from entrySet removes the matching key-value mapping.

These views also reflect subsequent modifications to the underlying map.

A common bug occurs when a service exposes map.keySet to another component, assuming it is an independent set. The receiving component can unintentionally modify the original map.

To establish independent ownership, copy the view into a new HashSet or another appropriate collection. For an unmodifiable snapshot, use Set.copyOf when null restrictions are acceptable. Wrapping a view with an unmodifiable wrapper prevents direct mutation but still exposes subsequent changes to the underlying map.

## **2. Gotcha / common misconception**

The following is not a defensive copy:

```java
Set<String> keys = map.keySet();
```

It is a live backed view.

| View operation           | Effect on backing HashMap                           |
| ------------------------ | --------------------------------------------------- |
| keySet.remove(key)       | Removes mapping for key                             |
| values.remove(value)     | Removes one matching mapping, if present            |
| entrySet.remove(entry)   | Removes matching key-value mapping                  |
| entrySet iterator remove | Removes current mapping                             |
| Entry.setValue(value)    | Updates associated mapping for a valid backed entry |
| View\.clear()            | Clears backing map                                  |
| keySet.add(key)          | Unsupported                                         |

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class MapViewGotcha {

    private final Map<String, String> users =
            new HashMap<>();

    public MapViewGotcha() {

        users.put("101", "Alice");
        users.put("102", "Bob");
    }

    public Set<String> getUserIds() {

        // Leaks mutable internal state
        return users.keySet();
    }

    public static void main(String[] args) {

        var service = new MapViewGotcha();

        Set<String> ids = service.getUserIds();

        ids.remove("101");

        System.out.println(
                service.users.containsKey("101")
        );

        System.out.println(service.users.size());
    }
}
```

## **4. Expected output or behavior**

```
false
1
```

Removing a user ID from the returned set also removes the corresponding user mapping from the service's internal map.

This is an encapsulation and ownership violation.

## **5. Corrected Java code**

### **Solution A: Independent mutable snapshot**

```java
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class MapViewSnapshotSolution {

    private final Map<String, String> users =
            new HashMap<>();

    public MapViewSnapshotSolution() {

        users.put("101", "Alice");
        users.put("102", "Bob");
    }

    public Set<String> getUserIds() {

        return new HashSet<>(users.keySet());
    }

    public static void main(String[] args) {

        var service = new MapViewSnapshotSolution();

        Set<String> ids = service.getUserIds();

        ids.remove("101");

        System.out.println(
                service.users.containsKey("101")
        );

        System.out.println(service.users.size());
        System.out.println(ids.size());
    }
}
```

**Output:**

```
true
2
1
```

### **Solution B: Unmodifiable snapshot**

```java
public Set<String> getUserIds() {

    return Set.copyOf(users.keySet());
}
```

Set.copyOf rejects null elements.

If null keys are legitimate and an unmodifiable snapshot is required:

```java
return java.util.Collections.unmodifiableSet(
        new java.util.HashSet<>(users.keySet())
);
```

### **Solution C: Intentionally modify the backing map**

```java
import java.util.HashMap;
import java.util.Map;

public class IntentionalViewMutation {

    public static void main(String[] args) {

        Map<String, Integer> scores =
                new HashMap<>();

        scores.put("Alice", 90);
        scores.put("Bob", 30);
        scores.put("Charlie", 75);

        scores.entrySet().removeIf(
                entry -> entry.getValue() < 50
        );

        System.out.println(scores.containsKey("Bob"));

        System.out.println(scores.size());
    }
}
```

**Output:**

```
false
2
```

Backed views are useful when their mutation behavior is intentional.

## **6. Why the solution works**

The collection views delegate storage and mutation to the underlying map.

```mermaid
flowchart TD
    Backing["Backing HashMap"] --> Alice["Mapping: 101 to Alice"]
    Backing --> Bob["Mapping: 102 to Bob"]
    Backing --> Keys["keySet view"]
    Backing --> Values["values view"]
    Backing --> Entries["entrySet view"]
    Keys --> Remove["keySet.remove(101)"]
    Remove --> Removal["Remove mapping 101 from backing map"]
    Keys --> Copy["new HashSet(keySet)"]
    Copy --> Independent["Independent set"]
    Independent --> LocalRemoval["Removing from copy does not remove map entry"]
```

### **View versus snapshot**

| Construction                              | Direct mutation   | Reflects future map changes |
| ----------------------------------------- | ----------------- | --------------------------- |
| map.keySet()                              | Supported removal | Yes                         |
| Collections.unmodifiableSet(map.keySet()) | No                | Yes                         |

\| new HashSet

(map.keySet()) | Yes | No |\
\| Set.copyOf(map.keySet()) | No | No |

These snapshots copy references to keys. They do not deep-copy mutable key objects.

## **7. Internal implementation and complexity**

OpenJDK HashMap maintains collection-view implementations conceptually similar to:

```java
final class KeySet extends AbstractSet<K> {

    public int size() {

        return HashMap.this.size();
    }

    public void clear() {

        HashMap.this.clear();
    }

    public boolean contains(Object key) {

        return HashMap.this.containsKey(key);
    }

    public boolean remove(Object key) {

        // Conceptually delegate to map node removal
        // and report whether a mapping existed.
        return removeNodeForKey(key);
    }
}
```

This is illustrative pseudocode, not a complete compilable JDK class.

### **Why keySet.remove cannot simply test map.remove's return value**

Consider:

```java
Map<String, String> map = new HashMap<>();

map.put("A", null);

boolean removed = map.keySet().remove("A");
```

The correct result is true.

However:

```java
map.remove("A") != null
```

would incorrectly report false when the removed value was null.

The view implementation must distinguish whether a mapping was removed from the removed mapping's value.

### **Complexity**

Let M be table capacity and N be mapping count.

| Operation                   | Complexity          |
| --------------------------- | ------------------- |
| Obtain keySet view          | O(1) in OpenJDK     |
| keySet.contains             | Expected O(1)       |
| keySet.remove               | Expected O(1)       |
| values.contains             | O(M + N) worst case |
| values.remove               | O(M + N) worst case |
| entrySet iteration          | O(M + N)            |
| Copy keys into HashSet      | Expected O(M + N)   |
| Additional snapshot storage | O(N)                |

### **Iterator invalidation**

```java
for (String key : map.keySet()) {

    map.remove(key);
}
```

This can invalidate the active iterator and cause ConcurrentModificationException.

Use iterator.remove or an appropriate view operation:

```java
map.keySet().removeIf(
        key -> key.startsWith("temporary-")
);
```

Fail-fast detection is best-effort, not a thread-safety guarantee.

### **Map.Entry lifetime**

An entry obtained from entrySet iteration may be backed by the original map.

```java
Map.Entry<String, Integer> entry =
        map.entrySet().iterator().next();
```

For an independent entry representation:

```java
Map.Entry<String, Integer> snapshot =
        new java.util.AbstractMap.SimpleImmutableEntry<>(
                entry
        );
```

The behavior of a backed entry is subject to its documented lifetime and modification restrictions.

## **8. Production best practices**

- Return defensive snapshots from APIs when callers should not own internal collection state.
- Use backed views intentionally for efficient filtering and removal.
- Do not treat copying a ConcurrentHashMap view as an automatically consistent point-in-time snapshot; weakly consistent traversal can observe concurrent changes.

## **9. Interviewer follow-up questions**

**Q: If two keys map to the same value, does values.remove(value) remove both mappings?**

No. It removes one matching mapping. Use an appropriate removeIf operation to remove every matching mapping.

**Q: Does Collections.unmodifiableMap prevent modifications through the original map reference?**

No. It creates an unmodifiable view. Changes through the original map remain visible.

## **10. Key takeaway**

**Map collection views share the backing map's state; defensive copying is required when ownership must be isolated.**

# **Q028. Why can reading a LinkedHashMap modify its iteration order and affect an LRU cache?**

## **1. Interview-style answer — 60 seconds**

LinkedHashMap combines a hash table with a doubly linked encounter-order list. By default, it maintains insertion order, but its constructor can enable access order.

In access-order mode, successful accesses through methods such as get move the accessed entry to the most-recently-used end of the linked sequence.

This means that a seemingly read-only operation can structurally modify encounter order, invalidate an iterator and require synchronization.

Access order makes LinkedHashMap suitable for implementing a simple LRU cache using removeEldestEntry to evict the least-recently-used entry after insertion.

However, LinkedHashMap is not thread-safe, and its eviction mechanism does not provide expiration, weight-based capacity or sophisticated admission policies. For high-throughput production caching, a dedicated caching library is generally preferable.

## **2. Gotcha / common misconception**

Developers frequently assume:

```java
map.get(key);
```

is always a read-only operation.

For an access-ordered LinkedHashMap, get can modify the linked encounter-order structure.

| Operation         | Insertion-order map | Access-order map           |
| ----------------- | ------------------- | -------------------------- |
| get(existing key) | Order unchanged     | Moves entry toward MRU end |
| get(absent key)   | Order unchanged     | Order unchanged            |
| put(new key)      | Appends entry       | Appends entry              |
| put(existing key) | Order unchanged     | Counts as access           |
| containsKey       | Order unchanged     | Order unchanged            |
| Iterating keySet  | Order unchanged     | Order unchanged            |

A successful get on an entry that is already last does not need to relink it in OpenJDK.

## **3. Problematic Java code**

```java
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.Map;

public class AccessOrderGotcha {

    public static void main(String[] args) {

        Map<String, Integer> map =
                new LinkedHashMap<>(
                        16,
                        0.75f,
                        true
                );

        map.put("A", 1);
        map.put("B", 2);
        map.put("C", 3);

        Iterator<String> iterator =
                map.keySet().iterator();

        System.out.println(iterator.next());

        // Access A and move it to the end.
        map.get("A");

        System.out.println(map.keySet());

        // Existing iterator has been invalidated.
        System.out.println(iterator.next());
    }
}
```

## **4. Expected output or behavior**

For standard OpenJDK 17/21:

```
A
[B, C, A]
Exception in thread "main" java.util.ConcurrentModificationException
```

The get operation changes the encounter order and invalidates the existing iterator.

No additional thread is required to trigger this failure.

## **5. Corrected Java code**

### **Solution A: Iterate over an independent snapshot**

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class AccessOrderIterationSolution {

    public static void main(String[] args) {

        Map<String, Integer> map =
                new LinkedHashMap<>(
                        16,
                        0.75f,
                        true
                );

        map.put("A", 1);
        map.put("B", 2);
        map.put("C", 3);

        List<String> snapshot =
                new ArrayList<>(map.keySet());

        for (String key : snapshot) {

            System.out.println(
                    key + "=" + map.get(key)
            );
        }

        System.out.println(map.keySet());
    }
}
```

**Output:**

```
A=1
B=2
C=3
[A, B, C]
```

Each access moves the corresponding key toward the end. After accessing A, B and C in that order, the final order matches the initial order.

The snapshot prevents iterator invalidation but does not prevent changes to the cache's access order.

### **Solution B: Implement a bounded LRU cache**

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LruCache<K, V>
        extends LinkedHashMap<K, V> {

    private final int maxEntries;

    public LruCache(int maxEntries) {

        super(16, 0.75f, true);

        if (maxEntries <= 0) {

            throw new IllegalArgumentException(
                    "Capacity must be positive"
            );
        }

        this.maxEntries = maxEntries;
    }

    @Override
    protected boolean removeEldestEntry(
            Map.Entry<K, V> eldest
    ) {

        return size() > maxEntries;
    }

    public static void main(String[] args) {

        LruCache<String, Integer> cache =
                new LruCache<>(3);

        cache.put("A", 1);
        cache.put("B", 2);
        cache.put("C", 3);

        cache.get("A");

        cache.put("D", 4);

        System.out.println(cache.keySet());

        System.out.println(cache.containsKey("B"));
    }
}
```

**Output:**

```
[C, A, D]
false
```

B is evicted because it is the least recently accessed entry.

### **Solution C: Encapsulate a synchronized bounded cache**

For a small shared cache, composition provides stronger ownership boundaries than exposing the entire Map API.

```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public final class SynchronizedLruCache<K, V> {

    private final Map<K, V> cache;

    public SynchronizedLruCache(int maxEntries) {

        if (maxEntries <= 0) {

            throw new IllegalArgumentException(
                    "Capacity must be positive"
            );
        }

        cache = new LinkedHashMap<>(
                16,
                0.75f,
                true
        ) {

            @Override
            protected boolean removeEldestEntry(
                    Map.Entry<K, V> eldest
            ) {

                return size() > maxEntries;
            }
        };
    }

    public synchronized V get(K key) {

        return cache.get(key);
    }

    public synchronized void put(K key, V value) {

        cache.put(key, value);
    }

    public synchronized int size() {

        return cache.size();
    }

    public synchronized List<K> keysInLruOrder() {

        return new java.util.ArrayList<>(
                cache.keySet()
        );
    }
}
```

All exposed map operations are coordinated using the same monitor.

Mutable values still require their own appropriate ownership or synchronization strategy.

## **6. Why the solution works**

An access-ordered LinkedHashMap maintains entries from least recently used to most recently used.

```mermaid
flowchart TD
    subgraph Initial["Step 1: Initial cache"]
        A1["A: LRU"] --> B1["B"] --> C1["C: MRU"]
    end
    subgraph Access["Step 2: get(A)"]
        B2["B: LRU"] --> C2["C"] --> A2["A: MRU"]
    end
    subgraph Insert["Step 3: put(D)"]
        B3["B: Eviction candidate"] --> C3["C"] --> A3["A"] --> D3["D: MRU"]
    end
    subgraph Evict["Step 4: After eviction"]
        C4["C: LRU"] --> A4["A"] --> D4["D: MRU"]
    end
    Initial --> Access --> Insert --> Evict
```

### **Interactive LRU walkthrough**

### **LRU cache simulator**

Capacity: 3 entries. Select a key to access it if present, or insert it if absent.

Least recently usedMost recently used

# **A**

LRU

# **B**

Cached

# **C**

MRU

Get A

Get B

Get C

Put D

Put E

Put F

Put G

Put H

Last operation

**Initial state**

Evicted entry

**None**

Reset cache

## **7. Internal implementation and complexity**

LinkedHashMap extends HashMap and maintains additional links for encounter order.

Conceptually:

```java
static class Entry<K, V>
        extends HashMap.Node<K, V> {

    Entry<K, V> before;

    Entry<K, V> after;
}
```

It also maintains head and tail references.

### **Access-order relinking**

A simplified conceptual implementation is:

```java
void afterNodeAccess(Node<K, V> node) {

    if (accessOrder && node != tail) {

        unlinkFromCurrentPosition(node);

        appendToTail(node);

        modCount++;
    }
}
```

The actual OpenJDK implementation handles head, tail and neighboring-node updates explicitly.

### **Eviction callback**

After insertion, LinkedHashMap can invoke removeEldestEntry with the eldest entry.

```java
return size() > maxEntries;
```

This allows the cache to temporarily contain maxEntries + 1 mappings before eviction.

### **Complexity**

| Operation                | Expected complexity |
| ------------------------ | ------------------- |
| get                      | O(1)                |
| put                      | Amortized O(1)      |
| Move entry to MRU end    | O(1)                |
| Remove eldest entry      | O(1) expected       |
| Iterate all entries      | O(N)                |
| Snapshot encounter order | O(N)                |

These complexities assume suitable hash distribution and constant-time eviction logic.

### **ReadWriteLock gotcha**

The following design is unsafe:

```java
readLock.lock();

try {

    return accessOrderedMap.get(key);

} finally {

    readLock.unlock();
}
```

Multiple threads can hold the read lock simultaneously, but get may mutate encounter-order links.

Access-order get must be coordinated as a potentially mutating operation.

### **Java 21 SequencedMap**

Java 21 introduces explicit encounter-order operations through SequencedMap.

```java
import java.util.LinkedHashMap;
import java.util.SequencedMap;

public class SequencedMapExample {

    public static void main(String[] args) {

        SequencedMap<String, Integer> map =
                new LinkedHashMap<>();

        map.put("A", 1);
        map.put("B", 2);
        map.put("C", 3);

        System.out.println(map.firstEntry());
        System.out.println(map.lastEntry());

        System.out.println(
                map.reversed().keySet()
        );
    }
}
```

**Output:**

```
A=1
C=3
[C, B, A]
```

The reversed map is a reverse-ordered view, not an independent snapshot.

## **8. Production best practices**

- Use access-ordered LinkedHashMap for simple, bounded, low-contention LRU requirements.
- Avoid exposing mutable cache views or treating access-order get as a read-only operation.
- Prefer a dedicated caching library for concurrent loading, TTL, weight-based eviction, statistics and more sophisticated admission policies.

### **Production cache selection**

| Capability                  | LinkedHashMap LRU                              | Caffeine                                  |
| --------------------------- | ---------------------------------------------- | ----------------------------------------- |
| Basic size-bounded eviction | Yes                                            | Yes                                       |
| Thread-safe by default      | No                                             | Yes                                       |
| Expiration                  | Manual                                         | Built-in                                  |
| Weight-based eviction       | Manual                                         | Built-in                                  |
| Asynchronous loading        | Manual                                         | Supported                                 |
| Cache statistics            | Manual                                         | Supported                                 |
| Eviction policy             | Strict access-order LRU in this implementation | More sophisticated admission and eviction |

Caffeine should not be described as simply a concurrent implementation of strict LRU.

## **9. Interviewer follow-up questions**

**Q: Does containsKey update access order?**

No. containsKey checks mapping existence without counting as an access for LinkedHashMap encounter-order purposes.

**Q: Is wrapping LinkedHashMap with Collections.synchronizedMap sufficient for iteration?**

Individual operations are synchronized, but traversal of its collection views requires synchronization on the returned synchronized map for the entire iteration, as documented by the API.

## **10. Key takeaway**

**An access-ordered LinkedHashMap turns some reads into structural ordering updates, which fundamentally changes iteration and concurrency requirements.**

# **Q029. Why does IdentityHashMap treat logically equal objects as different keys?**

## **1. Interview-style answer — 60 seconds**

IdentityHashMap deliberately uses reference equality instead of logical equality. It compares keys using the double-equals operator rather than equals and uses System.identityHashCode instead of the key's overridden hashCode.

Consequently, two distinct objects with identical business state can be stored as separate keys, even when equals returns true.

IdentityHashMap is not a general-purpose replacement for HashMap. Its reference-equality semantics intentionally differ from the ordinary Map equality contract.

It is useful for specialized algorithms such as object-graph traversal, cycle detection, topology-preserving deep copies and serialization, where distinct object instances must remain distinguishable.

OpenJDK also implements IdentityHashMap differently from HashMap, using an open-addressed table with linear probing and alternating key-value slots instead of ordinary linked collision bins.

## **2. Gotcha / common misconception**

Consider:

```java
String first = new String("Java");

String second = new String("Java");
```

The results are:

```java
first.equals(second); // true

first == second;      // false
```

HashMap uses logical equality.

IdentityHashMap uses reference equality.

| Property                       | HashMap              | IdentityHashMap         |
| ------------------------------ | -------------------- | ----------------------- |
| Key comparison                 | equals               | Reference identity      |
| Hash source                    | key.hashCode()       | System.identityHashCode |
| Equal but distinct objects     | Same logical key     | Separate keys           |
| Null key                       | Supported            | Supported               |
| Null values                    | Supported            | Supported               |
| General business-key mapping   | Suitable             | Usually unsuitable      |
| Object-graph identity tracking | May conflate objects | Suitable                |

## **3. Problematic Java code**

```java
import java.util.IdentityHashMap;
import java.util.Map;

public class IdentityHashMapGotcha {

    record CustomerKey(long id) {}

    public static void main(String[] args) {

        CustomerKey first = new CustomerKey(101);

        CustomerKey second = new CustomerKey(101);

        Map<CustomerKey, String> customers =
                new IdentityHashMap<>();

        customers.put(first, "Alice");

        customers.put(second, "Bob");

        System.out.println(first.equals(second));

        System.out.println(first == second);

        System.out.println(customers.size());

        System.out.println(
                customers.get(new CustomerKey(101))
        );
    }
}
```

## **4. Expected output or behavior**

```
true
false
2
null
```

The third CustomerKey object is logically equal to both stored keys but is not the same reference as either.

Therefore, the lookup returns null.

## **5. Corrected Java code**

### **Solution A: Use HashMap for business-key equality**

```java
import java.util.HashMap;
import java.util.Map;

public class LogicalEqualitySolution {

    record CustomerKey(long id) {}

    public static void main(String[] args) {

        Map<CustomerKey, String> customers =
                new HashMap<>();

        customers.put(
                new CustomerKey(101),
                "Alice"
        );

        customers.put(
                new CustomerKey(101),
                "Bob"
        );

        System.out.println(customers.size());

        System.out.println(
                customers.get(new CustomerKey(101))
        );
    }
}
```

**Output:**

```
1
Bob
```

### **Solution B: Use IdentityHashMap for topology-preserving graph copying**

This is a legitimate use case where reference identity matters.

```java
import java.util.ArrayList;
import java.util.IdentityHashMap;
import java.util.List;
import java.util.Map;

public class IdentityGraphCopy {

    static final class Node {

        private final String name;

        private final List<Node> edges =
                new ArrayList<>();

        Node(String name) {
            this.name = name;
        }

        void connect(Node other) {
            edges.add(other);
        }

        @Override
        public boolean equals(Object other) {

            return other instanceof Node node
                    && name.equals(node.name);
        }

        @Override
        public int hashCode() {

            return name.hashCode();
        }
    }

    static Node copy(
            Node original,
            Map<Node, Node> visited
    ) {

        Node existing = visited.get(original);

        if (existing != null) {
            return existing;
        }

        Node clone = new Node(original.name);

        // Register before recursive traversal.
        visited.put(original, clone);

        for (Node edge : original.edges) {

            clone.connect(copy(edge, visited));
        }

        return clone;
    }

    public static void main(String[] args) {

        Node root = new Node("root");

        Node first = new Node("child");

        Node second = new Node("child");

        root.connect(first);
        root.connect(second);

        // Introduce a cycle.
        first.connect(root);

        Node clone = copy(
                root,
                new IdentityHashMap<>()
        );

        System.out.println(
                clone.edges.get(0).equals(
                        clone.edges.get(1)
                )
        );

        System.out.println(
                clone.edges.get(0) == clone.edges.get(1)
        );

        System.out.println(
                clone.edges.get(0).edges.get(0) == clone
        );

        System.out.println(clone != root);
    }
}
```

**Output:**

```
true
false
true
true
```

The copied graph preserves distinct logically equal nodes and correctly reconstructs the cycle.

Using an ordinary HashMap for the visited registry would incorrectly conflate the two equal child nodes in this example.

## **6. Why the solution works**

Logical equality and object identity answer different questions.

```mermaid
flowchart TD
    A["Object A: Customer ID 101"] --> Equals["equals comparison"]
    B["Object B: Customer ID 101"] --> Equals
    A --> Identity["Reference comparison"]
    B --> Identity
    Equals -->|True| HashMap["HashMap: one logical mapping"]
    Identity -->|False| IdentityHashMap["IdentityHashMap: two distinct mappings"]
```

### **Graph topology preservation**

```mermaid
flowchart LR
    subgraph Original["Original object graph"]
        Root["Root instance"] --> First["Child instance A"]
        Root --> Second["Child instance B"]
        First --> Root
    end
    subgraph Copy["Copied object graph"]
        Clone["Root clone"] --> FirstClone["Child clone A"]
        Clone --> SecondClone["Child clone B"]
        FirstClone --> Clone
    end
    Root -.-> Clone
    First -.-> FirstClone
    Second -.-> SecondClone
```

The registry must preserve a one-to-one mapping between original object identities and their cloned identities.

Registering each clone before traversing outgoing edges prevents infinite recursion on cyclic graphs.

## **7. Internal implementation and complexity**

### **Open-addressed storage**

OpenJDK IdentityHashMap uses an Object array with alternating key and value positions.

```mermaid
flowchart LR
    KeyA["Slot 0: Key A"] --- ValueA["Slot 1: Value A"]
    ValueA --- KeyB["Slot 2: Key B"] --- ValueB["Slot 3: Value B"]
    ValueB --- EmptyKey["Slot 4: Empty"] --- EmptyValue["Slot 5: Empty"]
    EmptyValue --- KeyC["Slot 6: Key C"] --- ValueC["Slot 7: Value C"]
```

The initial position is derived from the identity hash. If the position is occupied by a different reference, the implementation probes subsequent key positions.

### **Conceptual lookup**

```java
Object key = maskNull(requestedKey);

int index = identityHashIndex(key, table.length);

while (true) {

    Object candidate = table[index];

    if (candidate == key) {

        return table[index + 1];
    }

    if (candidate == null) {

        return null;
    }

    index = nextKeyIndex(index, table.length);
}
```

This is illustrative pseudocode. The actual implementation also handles wraparound, deletion repair and null-key masking.

### **Identity hash misconceptions**

```java
System.identityHashCode(object)
```

does not guarantee:

- A unique value for every object.
- A physical memory address.
- A collision-free identifier.
- A stable identifier across JVM executions.

IdentityHashMap resolves identity-hash collisions using reference comparisons and probing.

### **Mathematical probing analysis**

Under classical linear-probing assumptions, with uniformly distributed initial positions and load factor α, approximate expected probe counts are:

Successful search:

\\[ E[P_s]\approx\frac{1}{2} \left(1+\frac{1}{1-\alpha}\right) \\]

Unsuccessful search:

\\[ E[P_u]\approx\frac{1}{2} \left(1+\frac{1}{(1-\alpha)^2}\right) \\]

| Load factor | Successful probes | Unsuccessful probes |
| ----------- | ----------------- | ------------------- |
| 0.25        | 1.17              | 1.39                |
| 0.50        | 1.50              | 2.50                |
| 0.67        | 2.02              | 5.09                |
| 0.75        | 2.50              | 8.50                |
| 0.90        | 5.50              | 50.50               |

These are theoretical estimates for linear probing, not measurements of OpenJDK IdentityHashMap. Its actual growth policy and identity-hash distribution determine observed behavior.

### **Complexity**

| Operation                          | IdentityHashMap         |
| ---------------------------------- | ----------------------- |
| get                                | Expected O(1)           |
| put                                | Expected amortized O(1) |
| remove                             | Expected O(1)           |
| Pathological probing               | O(N) possible           |
| Iteration                          | O(table capacity)       |
| Graph copy using identity registry | Expected O(V + E)       |

For graph copying, V represents the number of reachable object instances and E the number of edges.

Additional graph-copy storage is O(V + E) for the cloned graph, O(V) for the identity registry and up to O(V) for recursive call-stack depth.

Very deep graphs may require iterative traversal to avoid StackOverflowError.

## **8. Production best practices**

- Use HashMap with stable value-based keys for normal business data.
- Restrict IdentityHashMap to algorithms that explicitly require reference identity.
- Avoid exposing IdentityHashMap through APIs that expect ordinary Map equality and interoperability semantics.

## **9. Interviewer follow-up questions**

**Q: Can two distinct objects have the same identity hash code?**

Yes. Identity hash codes are not unique. Reference equality is still required to identify the correct key.

**Q: How can you create an identity-based Set?**

Use:

```java
Set<Object> identitySet =
        java.util.Collections.newSetFromMap(
                new java.util.IdentityHashMap<>()
        );
```

The supplied map must initially be empty.

## **10. Key takeaway**

**IdentityHashMap preserves object-instance identity rather than logical value equality; it is a specialized algorithmic tool, not a general business map.**

# **Q030. Why can WeakHashMap entries disappear unexpectedly or fail to disappear?**

## **1. Interview-style answer — 60 seconds**

WeakHashMap stores ordinary keys using weak references, allowing a mapping to become eligible for automatic removal when its key is no longer strongly or softly reachable elsewhere.

The garbage collector determines when weak references are cleared, and WeakHashMap processes stale entries through a reference queue. Consequently, its size and contents can change without explicit application-level removal.

A critical gotcha is that values are held strongly. If a value directly or indirectly references its own key, the map can keep that key strongly reachable, preventing automatic removal.

WeakHashMap therefore does not guarantee deterministic eviction, bounded memory, expiration or predictable cleanup timing.

It is suitable for specialized object-lifecycle associations, but not as a general-purpose production cache. Explicitly bounded caches with well-defined expiration and eviction policies are usually more appropriate.

## **2. Gotcha / common misconception**

Developers frequently assume:

> WeakHashMap automatically removes every mapping when the application stops using its key.

This is only true when the relevant key becomes weakly reachable, its weak reference is cleared, and the stale mapping is subsequently processed.

WeakHashMap holds:

- Ordinary keys through weak references.
- Values through strong references.
- Internal entry structures through strong references.

A strong reference from a value back to its key can defeat weak-key cleanup.

## **3. Problematic Java code**

```java
import java.util.Map;
import java.util.WeakHashMap;

public class WeakHashMapRetentionGotcha {

    static final class Session {

        private final String id;

        Session(String id) {
            this.id = id;
        }
    }

    static final class Metadata {

        // Strong reference back to the map key
        private final Session session;

        Metadata(Session session) {

            this.session = session;
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        Map<Session, Metadata> registry =
                new WeakHashMap<>();

        Session session = new Session("S-101");

        registry.put(
                session,
                new Metadata(session)
        );

        // Remove the local strong reference.
        session = null;

        System.gc();

        Thread.sleep(100);

        System.out.println(registry.size());
    }
}
```

## **4. Expected output or behavior**

The expected result is:

```
1
```

The map strongly references Metadata, and Metadata strongly references Session.

As long as the map remains reachable, this strong-reference path prevents the key from becoming weakly reachable.

The important point is not whether System.gc actually initiates garbage collection. Even if garbage collection occurs, the strongly reachable key is not eligible for weak-reference clearing.

Thread.sleep is included only to illustrate a common but ineffective testing pattern. It does not establish a garbage-collection or reference-processing guarantee.

## **5. Corrected Java code**

### **Solution A: Remove the value-to-key strong-reference path**

```java
import java.util.Map;
import java.util.WeakHashMap;

public class WeakKeyAssociationSolution {

    static final class Session {

        private final String id;

        Session(String id) {

            this.id = id;
        }
    }

    record Metadata(String sessionId) {}

    public static void main(String[] args) {

        Map<Session, Metadata> registry =
                new WeakHashMap<>();

        Session session = new Session("S-101");

        registry.put(
                session,
                new Metadata(session.id)
        );

        System.out.println(
                "Before release: " + registry.size()
        );

        session = null;

        System.gc();

        System.out.println(
                "After GC request: " + registry.size()
        );
    }
}
```

**Possible output A:**

```
Before release: 1
After GC request: 0
```

**Possible output B:**

```
Before release: 1
After GC request: 1
```

Both outcomes are valid.

The corrected design removes the strong-reference retention problem, but it does not make garbage collection deterministic.

### **Solution B: Use weak values when appropriate**

If the associated value must reference its key, another option is to store a weak reference to the value.

```java
import java.lang.ref.WeakReference;
import java.util.Map;
import java.util.WeakHashMap;

public class WeakKeyAndValueRegistry {

    static final class Session {}

    static final class Metadata {

        private final Session session;

        Metadata(Session session) {

            this.session = session;
        }
    }

    private final Map<
            Session,
            WeakReference<Metadata>
            > registry = new WeakHashMap<>();

    public void register(
            Session session,
            Metadata metadata
    ) {

        registry.put(
                session,
                new WeakReference<>(metadata)
        );
    }

    public Metadata lookup(Session session) {

        WeakReference<Metadata> reference =
                registry.get(session);

        if (reference == null) {
            return null;
        }

        Metadata metadata = reference.get();

        if (metadata == null) {

            registry.remove(session);
        }

        return metadata;
    }
}
```

**Behavior:**

- The registry does not strongly retain Metadata.
- Metadata may be collected even while its Session key remains strongly reachable.
- A lookup can return null after value collection.
- External strong ownership of Metadata can still retain its Session.

This is a different lifecycle contract, not a universal replacement for strong values.

The example assumes thread confinement or external synchronization.

### **Solution C: Explicit lifecycle management**

When application-level cleanup must be predictable, manage registration and removal explicitly.

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class ExplicitSessionRegistry {

    record Metadata(String sessionId) {}

    private final Map<String, Metadata> registry =
            new ConcurrentHashMap<>();

    public void register(String sessionId) {

        registry.put(
                sessionId,
                new Metadata(sessionId)
        );
    }

    public Metadata lookup(String sessionId) {

        return registry.get(sessionId);
    }

    public void unregister(String sessionId) {

        registry.remove(sessionId);
    }

    public int size() {

        return registry.size();
    }

    public static void main(String[] args) {

        var registry = new ExplicitSessionRegistry();

        registry.register("S-101");

        System.out.println(registry.size());

        registry.unregister("S-101");

        System.out.println(registry.size());
    }
}
```

**Output:**

```
1
0
```

This makes removal deterministic for the demonstrated sequential workflow, independently of garbage collection.

Production implementations must also address missed cleanup events, expiration, bounded capacity and concurrent lifecycle transitions.

## **6. Why the solution works**

### **Problematic strong-reference cycle**

```mermaid
flowchart LR
    Root["GC Root"] -->|Strong reference| Map["WeakHashMap"]
    Map -->|Strong reference| Entry["Map Entry"]
    Entry -.->|Weak reference| Key["Session key"]
    Entry -->|Strong reference| Value["Metadata value"]
    Value -->|Strong reference| Key
```

Although the entry references the key weakly, another strong path exists:

```
GC Root
  -> WeakHashMap
  -> Map Entry
  -> Metadata
  -> Session
```

The weak reference does not make the Session collectible while this strong path remains.

### **Corrected reference topology**

```mermaid
flowchart LR
    Root["GC Root"] -->|Strong reference| Map["WeakHashMap"]
    Map -->|Strong reference| Entry["Map Entry"]
    Entry -.->|Weak reference| Key["Session key"]
    Entry -->|Strong reference| Value["Metadata value"]
    Value --> ID["Independent session ID"]
    Owner["Application owner"] -.->|Reference released| Key
```

Once the application releases the key and no other strong or soft reference path exists, the Session can become weakly reachable.

### **Garbage-collection and cleanup sequence**

```mermaid
sequenceDiagram
    participant App as Application
    participant Map as WeakHashMap
    participant Key as Weak Key
    participant GC as Garbage Collector
    participant Queue as ReferenceQueue
    App->>Map: put(key, value)
    Note over Map,Key: Entry holds weak key reference
    Note over App: Release external strong key reference
    Note over GC: Determine key is weakly reachable
    GC->>Key: Clear weak reference
    GC->>Queue: Enqueue cleared reference
    App->>Map: Subsequent map operation
    Map->>Queue: Poll stale references
    Queue-->>Map: Stale entry
    Note over Map: Unlink stale entry
    Note over Map: Release retained value reference
    Map-->>App: Return operation result
```

The clearing and enqueueing steps need not happen immediately or synchronously with the application's release of its key reference.

## **7. Internal implementation and complexity**

### **Java reference-strength comparison**

| Reference type   | Typical reachability behavior                | Common purpose                |
| ---------------- | -------------------------------------------- | ----------------------------- |
| Strong reference | Keeps object strongly reachable              | Normal object ownership       |
| SoftReference    | May be cleared according to GC memory policy | Memory-sensitive associations |
| WeakReference    | Cleared when GC determines weak reachability | Weak-key associations         |
| PhantomReference | Supports post-reachability notification      | Resource-cleanup coordination |

SoftReference and WeakReference are not substitutes for explicit capacity and expiration policies.

### **OpenJDK WeakHashMap entry structure**

Conceptually:

```java
private static class Entry<K, V>
        extends java.lang.ref.WeakReference<Object>
        implements Map.Entry<K, V> {

    V value;

    final int hash;

    Entry<K, V> next;
}
```

The key is stored as the referent of a weak reference, while the value remains strongly referenced.

The map maintains a ReferenceQueue for stale key references.

### **Conceptual stale-entry cleanup**

```java
void expungeStaleEntries() {

    Reference<?> reference;

    while ((reference = queue.poll()) != null) {

        // Locate the stale entry.
        // Unlink it from the bucket chain.
        // Clear its retained value.
        // Decrement the mapping count.
    }
}
```

This is illustrative pseudocode rather than the complete OpenJDK implementation.

Cleanup work can be triggered during ordinary map operations, including operations that appear read-only.

### **Why cleanup timing is nondeterministic**

The complete cleanup delay can be represented conceptually as:

\\[ T\_{cleanup} = T\_{reachability} + T\_{GC} + T\_{enqueue} + T\_{drain} \\]

Where:

| Component      | Meaning                                                |
| -------------- | ------------------------------------------------------ |
| T reachability | Time until all relevant retaining references disappear |
| T GC           | Time until GC determines weak reachability             |
| T enqueue      | Delay before the cleared reference is enqueued         |
| T drain        | Time until stale entries are processed                 |

These components are conceptual and may overlap in actual implementations.

There is no general upper-bound guarantee for total cleanup latency.

### **Complexity**

Let:

- N = mapping count.
- M = table capacity.
- S = stale entries processed during an operation.

| Operation                             | Complexity                                      |
| ------------------------------------- | ----------------------------------------------- |
| get without cleanup backlog           | Expected O(1)                                   |
| put without resize or cleanup backlog | Expected O(1)                                   |
| remove without cleanup backlog        | Expected O(1)                                   |
| Operation processing S stale entries  | Expected O(1 + S), assuming short bucket chains |
| Iteration                             | O(M + N), excluding additional cleanup work     |
| Resize                                | Typically O(M + N)                              |
| Pathological collision handling       | O(N) possible for individual searches           |

Stale-entry removal can require bucket-chain traversal. Therefore, cleanup cost is not unconditionally linear in the number of queued references.

### **Additional expert-level gotchas**

**1. Null keys do not behave like ordinary weak keys.**

WeakHashMap permits a null key. OpenJDK represents it internally using a strongly retained sentinel.

Consequently, the null-key mapping is not automatically removed through normal weak-key collection.

**2. Equal keys are not necessarily the same retained object.**

```java
Map<String, String> map = new WeakHashMap<>();

String original = new String("customer-101");

map.put(original, "Alice");

String equivalent = new String("customer-101");

original = null;
```

Keeping equivalent strongly reachable does not necessarily keep the original stored key object alive.

The two strings are logically equal but represent distinct instances.

The mapping can disappear after the original stored key is collected, even though an equivalent key exists elsewhere.

**3. Interned strings and cached wrapper objects may remain reachable.**

Using string literals, interned strings or cached boxed values can produce unexpectedly long-lived keys because other JVM or application structures may retain those objects.

**4. WeakHashMap is not thread-safe.**

Concurrent access requires appropriate external synchronization.

Synchronization does not prevent the garbage collector from clearing weak references.

**5. WeakHashMap is not an ephemeron table.**

A value-to-key strong-reference relationship can keep a key alive.

The map does not automatically interpret the value's reachability as conditional on the key's independent reachability.

This distinction explains many weak-key registry memory-retention failures.

### **Testing reference behavior correctly**

Avoid tests such as:

```java
System.gc();

Thread.sleep(100);

assertEquals(0, map.size());
```

They can be flaky because System.gc is a request, not a deterministic collection guarantee.

A diagnostic harness can observe reference clearing without treating failure to collect within a timeout as proof of a memory leak.

```java
import java.lang.ref.ReferenceQueue;
import java.lang.ref.WeakReference;
import java.util.WeakHashMap;

public class WeakReferenceDiagnostic {

    public static void main(String[] args)
            throws InterruptedException {

        var queue = new ReferenceQueue<Object>();

        var map = new WeakHashMap<Object, String>();

        Object key = new Object();

        var observer = new WeakReference<>(key, queue);

        map.put(key, "metadata");

        key = null;

        System.gc();

        boolean observed =
                queue.remove(2_000) != null;

        System.out.println(
                "Reference enqueue observed: " + observed
        );

        System.out.println(
                "Reference cleared: "
                        + (observer.get() == null)
        );

        System.out.println(
                "Current map size: " + map.size()
        );
    }
}
```

The output is intentionally nondeterministic.

The observer's reference queue and WeakHashMap's internal reference queue are distinct, so observing one enqueue event does not guarantee that the map has already processed its own stale entry.

## **8. Production best practices**

- Use WeakHashMap only when the association should follow the lifecycle of an independently owned key object.
- Audit direct and indirect value-to-key strong-reference paths using heap dumps and retained-object analysis.
- Prefer explicit size limits, TTL, eviction and lifecycle management for production caches and registries.

### **Memory-leak investigation workflow**

```mermaid
flowchart TD
    Start["Unexpected WeakHashMap growth"] --> Dump["Capture heap dump"]
    Dump --> Inspect["Inspect retained map entries"]
    Inspect --> Analyze["Analyze paths to GC roots"]
    Analyze --> Strong{"Strong path to key exists?"}
    Strong -->|Yes| Owner["Identify retaining owner"]
    Owner --> BackRef{"Value references key?"}
    BackRef -->|Yes| Remove["Remove or redesign back-reference"]
    BackRef -->|No| Ownership["Correct external ownership"]
    Strong -->|No| GC["Inspect GC and reference processing"]
    GC --> Cleanup["Check stale-entry cleanup activity"]
    Remove --> Repeat["Repeat controlled workload"]
    Ownership --> Repeat
    Cleanup --> Repeat
    Repeat --> Validate["Validate retained heap and cardinality"]
```

Useful diagnostic tools include Java Flight Recorder, Eclipse Memory Analyzer, heap dumps, GC logs and reference-processing metrics where available.

## **9. Interviewer follow-up questions**

**Q: Can WeakHashMap be used as an LRU cache?**

Not reliably. Its removal behavior depends on object reachability and garbage collection, not recency of access. It provides neither deterministic capacity-based eviction nor TTL semantics.

**Q: Why can WeakHashMap.get return null even when the application has an equivalent key?**

The original stored key instance may have been collected. A distinct but equal object does not necessarily keep that original key strongly reachable.

## **10. Key takeaway**

**WeakHashMap follows object reachability, not application-defined cache policy; strong value-to-key reference paths can prevent automatic cleanup entirely.**

# **Batch 3 — Consolidated interview revision guide**

## **1. Rapid-fire 60-second answer revision**

| ID   | Topic                      | Core interview answer                                                                 |
| ---- | -------------------------- | ------------------------------------------------------------------------------------- |
| Q021 | Null ambiguity             | get returning null cannot distinguish absence from a present-null mapping.            |
| Q022 | Hash spreading             | XOR mixes upper hash bits into lower bits before power-of-two bucket masking.         |
| Q023 | Load factor                | HashMap resizes according to mapping count and threshold, not occupied bucket count.  |
| Q024 | Iteration complexity       | HashMap traversal depends on capacity plus mapping count.                             |
| Q025 | computeIfAbsent            | Null computation results do not establish new cached mappings.                        |
| Q026 | Functional Map APIs        | Null results have operation-specific semantics, including mapping removal.            |
| Q027 | Backed views               | keySet, values and entrySet share the backing map's state.                            |
| Q028 | Access-order LinkedHashMap | Successful accesses can mutate encounter order and invalidate iterators.              |
| Q029 | IdentityHashMap            | Reference identity replaces logical equality for specialized object-graph operations. |
| Q030 | WeakHashMap                | Weak-key cleanup depends on reachability, GC and reference processing.                |

## **2. HashMap internals cheat sheet**

| Internal property                  | OpenJDK 17/21 behavior            |
| ---------------------------------- | --------------------------------- |
| Default initial capacity           | 16 upon ordinary first allocation |
| Default load factor                | 0.75                              |
| Maximum table capacity             | 2³⁰                               |
| Capacity strategy                  | Powers of two                     |
| Initial table allocation           | Normally lazy                     |
| Hash spreading                     | `h ^ (h >>> 16)`                  |
| Bucket indexing                    | `(capacity - 1) & hash`           |
| Normal resize condition            | Size exceeds threshold            |
| Normal growth strategy             | Capacity doubling                 |
| Treeification threshold constant   | 8                                 |
| Untreeification threshold constant | 6                                 |
| Minimum treeification capacity     | 64                                |
| Null keys                          | One permitted                     |
| Null values                        | Permitted                         |
| Entry ordering                     | Unspecified                       |
| Thread safety                      | Not thread-safe                   |
| Iterator behavior                  | Fail-fast, best-effort            |
| Automatic shrinking                | Not normally performed            |

**Important treeification nuance:** The threshold constant of 8 does not mean every bucket becomes a tree immediately when its eighth entry is inserted. The exact conversion path depends on insertion logic, existing bin length and table capacity. Similarly, the untreeification constant does not define every possible tree-to-list conversion condition.

These are implementation details, not universal requirements for every Java Map implementation.

## **3. Map implementation comparison matrix**

| Property                  | HashMap                  | LinkedHashMap            | IdentityHashMap          | WeakHashMap                       | ConcurrentHashMap         |
| ------------------------- | ------------------------ | ------------------------ | ------------------------ | --------------------------------- | ------------------------- |
| Key equality              | Logical                  | Logical                  | Identity                 | Logical                           | Logical                   |
| Null keys                 | Yes                      | Yes                      | Yes                      | Yes                               | No                        |
| Null values               | Yes                      | Yes                      | Yes                      | Yes                               | No                        |
| Encounter order           | Unspecified              | Insertion/access         | Unspecified              | Unspecified                       | Unspecified               |
| Key retention             | Strong                   | Strong                   | Strong                   | Weak for ordinary keys            | Strong                    |
| Value retention           | Strong                   | Strong                   | Strong                   | Strong                            | Strong                    |
| Thread-safe               | No                       | No                       | No                       | No                                | Yes                       |
| Atomic compute operations | No concurrency guarantee | No concurrency guarantee | No concurrency guarantee | No concurrency guarantee          | Yes                       |
| Typical lookup            | O(1)                     | O(1)                     | O(1)                     | O(1), excluding cleanup           | O(1) expected             |
| Iterator semantics        | Fail-fast                | Fail-fast                | Fail-fast                | Fail-fast with GC-related nuances | Weakly consistent         |
| Primary use case          | General mapping          | Ordered mapping/LRU      | Object identity          | Lifecycle association             | Shared concurrent mapping |

Complexity entries describe expected behavior under suitable hash distributions, not unconditional worst-case guarantees.

## **4. Functional Map operations decision tree**

```mermaid
flowchart TD
    Start["Choose Map update operation"] --> Replace{"Need unconditional replacement?"}
    Replace -->|Yes| Put["put"]
    Replace -->|No| Initialize{"Only initialize absent or null mapping?"}
    Initialize -->|Yes| Available{"Value already available?"}
    Available -->|Yes| PutAbsent["putIfAbsent"]
    Available -->|No| ComputeAbsent["computeIfAbsent"]
    Initialize -->|No| Present{"Update only existing non-null mapping?"}
    Present -->|Yes| ComputePresent["computeIfPresent"]
    Present -->|No| Accumulate{"Simple accumulation with incoming value?"}
    Accumulate -->|Yes| Merge["merge"]
    Accumulate -->|No| Compute["compute"]
    Put --> Check["Check concurrency requirements"]
    PutAbsent --> Check
    ComputeAbsent --> Check
    ComputePresent --> Check
    Merge --> Check
    Compute --> Check
    Check --> Shared{"Shared mutable map?"}
    Shared -->|Yes| Concurrent["Use appropriate concurrent map or locking"]
    Shared -->|No| Ordinary["Use ordinary map if suitable"]
```

## **5. Production Map selection decision tree**

```mermaid
flowchart TD
    Start["Select Map implementation"] --> Identity{"Reference identity required?"}
    Identity -->|Yes| IdentityMap["IdentityHashMap"]
    Identity -->|No| Lifetime{"Key lifecycle follows object reachability?"}
    Lifetime -->|Yes| WeakMap["WeakHashMap"]
    Lifetime -->|No| Cache{"Production caching requirements?"}
    Cache -->|Yes| Advanced{"TTL, high concurrency or advanced eviction?"}
    Advanced -->|Yes| Library["Dedicated caching library"]
    Advanced -->|No| LRU["Bounded access-order LinkedHashMap with coordination"]
    Cache -->|No| Concurrent{"Concurrent mutable access?"}
    Concurrent -->|Yes| ConcurrentSorted{"Sorted keys required?"}
    ConcurrentSorted -->|Yes| SkipList["ConcurrentSkipListMap"]
    ConcurrentSorted -->|No| ConcurrentHash["ConcurrentHashMap"]
    Concurrent -->|No| Enum{"Enum keys?"}
    Enum -->|Yes| EnumMap["EnumMap"]
    Enum -->|No| Sorted{"Sorted keys required?"}
    Sorted -->|Yes| Tree["TreeMap"]
    Sorted -->|No| Order{"Encounter order required?"}
    Order -->|Yes| Linked["LinkedHashMap"]
    Order -->|No| Hash["HashMap"]
```

This decision tree assumes the selected implementation's null, ordering, equality and ownership contracts satisfy the application requirements.

## **6. Principal Engineer production failure-mode matrix**

| Failure mode                 | Root cause                   | Production impact                  | Recommended mitigation           |
| ---------------------------- | ---------------------------- | ---------------------------------- | -------------------------------- |
| False cache miss             | Null-value ambiguity         | Repeated downstream calls          | Explicit result representation   |
| Hash collision concentration | Poor hash distribution       | Increased CPU and latency          | Stable, distributed hashCode     |
| Resize-related latency       | Incorrect initial sizing     | Allocation and tail-latency spikes | Expected-cardinality sizing      |
| Slow iteration               | Excessive table capacity     | CPU and memory overhead            | Right-size or rebuild map        |
| Repeated negative lookup     | Loader returns null          | Database amplification             | Negative caching with TTL        |
| Accidental mapping deletion  | Null remapping result        | State loss                         | Explicit transition validation   |
| Lost update                  | Non-atomic read-modify-write | Incorrect counters or state        | Atomic map operations            |
| Encapsulation violation      | Exposed backed view          | Unauthorized internal mutation     | Defensive snapshots              |
| LRU concurrency corruption   | Treating get as read-only    | Inconsistent cache ordering        | Exclusive coordination           |
| Duplicate logical identities | IdentityHashMap misuse       | Incorrect deduplication            | Value-based keys and HashMap     |
| Weak-key retention           | Strong value-to-key path     | Retained heap growth               | Correct reference ownership      |
| Unpredictable eviction       | GC-dependent cache policy    | Inconsistent cache behavior        | Explicit expiration and capacity |

## **7. Java version compatibility**

| Feature                          | Introduced |
| -------------------------------- | ---------- |
| HashMap                          | Java 1.2   |
| WeakHashMap                      | Java 1.2   |
| WeakReference and ReferenceQueue | Java 1.2   |
| IdentityHashMap                  | Java 1.4   |
| LinkedHashMap                    | Java 1.4   |
| ConcurrentHashMap                | Java 5     |
| Optional                         | Java 8     |
| computeIfAbsent                  | Java 8     |
| computeIfPresent                 | Java 8     |
| compute                          | Java 8     |
| merge                            | Java 8     |
| putIfAbsent on Map               | Java 8     |
| LongAdder                        | Java 8     |
| Set.copyOf                       | Java 10    |
| Records, finalized               | Java 16    |
| Sealed classes, finalized        | Java 17    |
| HashMap.newHashMap               | Java 19    |
| SequencedMap                     | Java 21    |

The primary examples target Java 17, with Java 19+ and Java 21-specific examples explicitly identified.

# **Authoritative technical references**

## **Java SE 17/21 API documentation**

| Official reference                                                                                                                                                        | Relevant questions |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| [Map — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html?utm_source=chatgpt.com)                                                   | Q021, Q025–Q027    |
| [HashMap — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com)                                           | Q021–Q027          |
| [HashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com)                                           | Q021–Q027          |
| [LinkedHashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html?utm_source=chatgpt.com)                               | Q024, Q028         |
| [IdentityHashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/IdentityHashMap.html?utm_source=chatgpt.com)                           | Q029               |
| [WeakHashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/WeakHashMap.html?utm_source=chatgpt.com)                                   | Q030               |
| [ConcurrentHashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)            | Q021, Q025, Q026   |
| [Optional — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html?utm_source=chatgpt.com)                                         | Q021, Q025         |
| [LongAdder — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)                     | Q026               |
| [WeakReference — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/WeakReference.html?utm_source=chatgpt.com)                           | Q030               |
| [ReferenceQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/ReferenceQueue.html?utm_source=chatgpt.com)                         | Q030               |
| [Java Reference Objects Package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/package-summary.html?utm_source=chatgpt.com)                  | Q030               |
| [System.identityHashCode](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/System.html?utm_source=chatgpt.com#identityHashCode\(java.lang.Object\)) | Q029               |

## **Java Language Specification**

| Specification                                                                                                                                    | Subject                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| [JLS §15.19 — Shift Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.19)                  | Unsigned hash shifting                |
| [JLS §15.21.3 — Reference Equality Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.21.3) | Object identity                       |
| [JLS §15.22.1 — Integer Bitwise Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.22.1)    | Hash spreading and masking            |
| [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)           | Concurrent access and synchronization |
| [JLS §12.6.1 — Implementing Finalization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html?utm_source=chatgpt.com#jls-12.6.1)      | Object reachability considerations    |

## **OpenJDK source code — Java 21 GA**

The following source references are pinned to the Java 21 GA tag.

- [HashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/HashMap.java?utm_source=chatgpt.com)
- [LinkedHashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/LinkedHashMap.java?utm_source=chatgpt.com)
- [IdentityHashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/IdentityHashMap.java?utm_source=chatgpt.com)
- [WeakHashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/WeakHashMap.java?utm_source=chatgpt.com)
- [Map.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/Map.java?utm_source=chatgpt.com)
- [ConcurrentHashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com)

## **JEPs and performance engineering**

| Reference                                                                                                               | Subject                                         |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| [JEP 180 — Handle Frequent HashMap Collisions with Balanced Trees](https://openjdk.org/jeps/180?utm_source=chatgpt.com) | HashMap collision-bin improvements              |
| [JEP 431 — Sequenced Collections](https://openjdk.org/jeps/431?utm_source=chatgpt.com)                                  | Java 21 encounter-order APIs                    |
| [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)                                                    | JVM microbenchmarking                           |
| [Caffeine Documentation](https://github.com/ben-manes/caffeine/wiki?utm_source=chatgpt.com)                             | Production caching policies                     |
| [Eclipse Memory Analyzer](https://eclipse.dev/mat/?utm_source=chatgpt.com)                                              | Heap analysis and retained-object investigation |

# **Difficulty distribution reconciliation**

The overall master-index distribution remains unchanged from Batch 2.

### **Master index — 100 questions**

Intermediate

**25 questions**

Advanced

**50 questions**

Expert

**25 questions**

### **Batch 3 difficulty breakdown**

| Difficulty   | Questions     | Count  |
| ------------ | ------------- | ------ |
| Intermediate | Q021          | 1      |
| Advanced     | Q022–Q029     | 8      |
| Expert       | Q030          | 1      |
| **Total**    | **Q021–Q030** | **10** |

No additional reclassification has been made. The previously established Q086 and Q094 adjustments remain in effect.

# **Master index progress**

Completed questions

# **30 / 100**

Batch 3 complete

Collection fundamentals and API contracts

8/8

List internals and gotchas

10/10

HashMap and map internals

12/15

Set, sorting and comparators

0/10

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

Remaining questions

# **70**

Next question

# **Q031**

## **Batch 3 quality gates and verification**

| Acceptance criterion                    | Status        |
| --------------------------------------- | ------------- |
| Original Q021–Q030 numbering            | Preserved     |
| Ten mandatory sections per question     | Included      |
| 60-second interview answers             | 10 included   |
| Problematic Java examples               | Included      |
| Corrected Java examples                 | Included      |
| Expected outputs and behavior           | Included      |
| Mathematical hashing analysis           | Included      |
| Internal implementation details         | Included      |
| Time and space complexity analysis      | Included      |
| Standard editable Mermaid diagrams      | Included      |
| Production trade-offs and failure modes | Included      |
| Interviewer follow-up questions         | 20 included   |
| Authoritative reference links           | Included      |
| Reconciled difficulty distribution      | Preserved     |
| Java compilation and execution          | Not performed |
| JMH benchmark execution                 | Not performed |
| Live reference verification             | Not performed |

**Verification limitations:** Code and deterministic expected outputs have been reviewed analytically but have not been compiled or executed. Garbage-collection examples intentionally identify nondeterministic outcomes. Performance calculations are theoretical models rather than benchmark results. OpenJDK implementation details are distinguished from public Java API contracts, and the supplied reference links have not been independently retrieved during this response.

# **Next batch — Q031–Q040**

Batch 4 completes the remaining three HashMap and map-internals questions before transitioning into Set, sorting, Comparable and Comparator contracts.

The next batch will continue with the same mandatory ten-section format, Java 17/21 examples, editable Mermaid source, mathematical complexity analysis, production failure modes and interviewer follow-up questions.Continue — Batch 4: Q031–Q040&#x20;