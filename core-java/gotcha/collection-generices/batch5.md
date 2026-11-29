# **Java Collections & Generics — Batch 5**

## **Q041–Q050: Set Contracts, EnumSet, Queue, Deque, PriorityQueue and Backpressure**

**Target audience:** Senior Software Engineer, Staff Engineer, Principal Engineer, Technical Lead and Solution Architect.

**Technology baseline:** Java 17/21.

**Technical focus:** Set equality, null-handling contracts, bit-vector representation, circular arrays, binary heaps, mutable priorities, deterministic scheduling, bounded queues, producer-consumer coordination, Little's Law, overload protection and distributed-system backpressure.

## **Batch 5 question index**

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

The original question numbering and wording are preserved. Each question follows the established ten-section interview format.

# **Q041. Why does TreeSet sometimes accept null and sometimes reject it?**

## **1. Interview-style answer — 60 seconds**

TreeSet determines element ordering and uniqueness using natural ordering or a supplied comparator. Whether it accepts null therefore depends on the ordering strategy.

With natural ordering, null is not a valid comparable element, so inserting null throws NullPointerException, even when the set is empty.

A custom comparator can explicitly define how null should be ordered. Java provides Comparator.nullsFirst and Comparator.nullsLast for this purpose.

However, accepting null is not automatically a good domain-design decision. Null may represent missing information, invalid input or an unknown business value, and those meanings should not be conflated.

In production, I generally reject null at the domain boundary unless it has a deliberate semantic meaning. When null ordering is required, I define it explicitly and consistently across collection operations.

## **2. Gotcha / common misconception**

The following statements are both incomplete:

- TreeSet never accepts null.
- TreeSet accepts null because it implements Set.

The correct behavior depends on the comparator.

| Collection or ordering        | Null element |
| ----------------------------- | ------------ |
| HashSet                       | Permitted    |
| LinkedHashSet                 | Permitted    |
| TreeSet with natural ordering | Rejected     |
| TreeSet with nullsFirst       | Permitted    |
| TreeSet with nullsLast        | Permitted    |
| EnumSet                       | Rejected     |
| Set.of                        | Rejected     |
| ConcurrentSkipListSet         | Rejected     |

A comparator supporting null does not override an explicit null prohibition imposed by another collection implementation.

## **3. Problematic Java code**

```java
import java.util.Set;
import java.util.TreeSet;

public class TreeSetNullGotcha {

    public static void main(String[] args) {

        Set<String> names = new TreeSet<>();

        System.out.println(names.isEmpty());

        names.add(null);

        System.out.println(names);
    }
}
```

## **4. Expected output or behavior**

```
true
Exception in thread "main" java.lang.NullPointerException
```

The insertion fails even though there are no existing elements to compare against.

Modern OpenJDK TreeMap validates the first key through its comparison logic before installing the root node.

## **5. Corrected Java code**

### **Solution A: Explicitly support null ordering**

```java
import java.util.Comparator;
import java.util.Set;
import java.util.TreeSet;

public class NullFriendlyTreeSet {

    public static void main(String[] args) {

        Comparator<String> ordering =
                Comparator.nullsFirst(
                        Comparator.naturalOrder()
                );

        Set<String> names =
                new TreeSet<>(ordering);

        names.add("Charlie");
        names.add(null);
        names.add("Alice");
        names.add("Bob");

        System.out.println(names);

        System.out.println(names.contains(null));

        System.out.println(names.add(null));

        System.out.println(names.size());
    }
}
```

**Output:**

```
[null, Alice, Bob, Charlie]
true
false
4
```

The second null insertion returns false because the comparator considers two null references equivalent.

### **Solution B: Reject null at the domain boundary**

```java
import java.util.NavigableSet;
import java.util.Objects;
import java.util.TreeSet;

public class ValidatedNameRegistry {

    private final NavigableSet<String> names =
            new TreeSet<>();

    public boolean register(String name) {

        Objects.requireNonNull(
                name,
                "Name must not be null"
        );

        if (name.isBlank()) {

            throw new IllegalArgumentException(
                    "Name must not be blank"
            );
        }

        return names.add(name);
    }

    public static void main(String[] args) {

        var registry =
                new ValidatedNameRegistry();

        System.out.println(
                registry.register("Alice")
        );

        try {

            registry.register(null);

        } catch (NullPointerException exception) {

            System.out.println(
                    exception.getMessage()
            );
        }
    }
}
```

**Output:**

```
true
Name must not be null
```

This is preferable when null is invalid business data.

### **Solution C: Java 21 reversed sorted view**

```java
import java.util.Comparator;
import java.util.TreeSet;

public class ReversedNullOrdering {

    public static void main(String[] args) {

        var names = new TreeSet<String>(
                Comparator.nullsFirst(
                        Comparator.naturalOrder()
                )
        );

        names.add(null);
        names.add("Alice");
        names.add("Bob");

        System.out.println(names);

        System.out.println(names.reversed());
    }
}
```

**Java 21 output:**

```
[null, Alice, Bob]
[Bob, Alice, null]
```

The reversed view reverses the encounter order, including the position of null.

## **6. Why the solution works**

A null-friendly comparator establishes an explicit ordering relation for null and non-null values.

```mermaid
flowchart TD
    Compare["Compare values a and b"] --> BothNull{"Both null?"}
    BothNull -->|Yes| Equal["Return 0"]
    BothNull -->|No| FirstNull{"Only a is null?"}
    FirstNull -->|Yes| First["Return -1"]
    FirstNull -->|No| SecondNull{"Only b is null?"}
    SecondNull -->|Yes| Second["Return 1"]
    SecondNull -->|No| Delegate["Delegate to non-null comparator"]
```

For Comparator.nullsFirst:

\\[ null < A < B < C \\]

For Comparator.nullsLast:

\\[ A < B < C < null \\]

Both can define valid total orderings.

## **7. Internal implementation and complexity**

TreeSet ordinarily delegates its operations to a backing TreeMap.

Conceptually:

```java
public boolean add(E element) {

    return backingMap.put(element, PRESENT) == null;
}
```

For an empty tree, OpenJDK performs a comparison equivalent to:

```java
compare(key, key);
```

This validates whether the key is acceptable under the configured ordering.

### **Complexity**

Let N represent the number of elements and C represent comparison cost.

| Operation             | Complexity                          |
| --------------------- | ----------------------------------- |
| add                   | O(C log N)                          |
| contains              | O(C log N)                          |
| remove                | O(C log N)                          |
| first or last         | O(log N) worst case                 |
| Full iteration        | O(N)                                |
| Null-handling wrapper | O(1) additional work per comparison |

A null-friendly comparator does not change the underlying red-black tree complexity.

### **Additional expert gotcha**

```java
Comparator<String> comparator =
        Comparator.nullsFirst(null);
```

Passing a null delegate comparator is legal.

It causes all non-null elements to compare as equal.

```java
var set = new TreeSet<String>(
        Comparator.nullsFirst(null)
);

set.add("Alice");
set.add("Bob");
set.add(null);

System.out.println(set.size());
```

**Output:**

```
2
```

Only one non-null equivalence class and one null equivalence class exist.

## **8. Production best practices**

- Reject null explicitly when the domain does not support missing values.
- Use nullsFirst or nullsLast rather than manually implementing complex null comparisons.
- Keep Java ordering, database NULL ordering and API sorting semantics aligned where necessary.
- Do not assume that a null-friendly comparator makes every sorted collection null-compatible.

For enterprise search and reporting, define whether missing values appear first, last or are excluded entirely.

## **9. Interviewer follow-up questions**

**Q: Why does an empty TreeSet reject null when no comparison seems necessary?**

OpenJDK validates the initial key through its comparison logic. Natural ordering cannot compare null, so the insertion fails before the root is established.

**Q: Can a TreeSet contain multiple null elements with a null-friendly comparator?**

No. A valid comparator compares null with null as zero, so TreeSet treats subsequent null insertions as duplicates.

## **10. Key takeaway**

**TreeSet null support is determined by its ordering contract; define null semantics explicitly instead of assuming all Set implementations behave identically.**

# **Q042. Why is EnumSet often more memory-efficient than HashSet?**

## **1. Interview-style answer — 60 seconds**

EnumSet is a specialized Set implementation for constants belonging to a single enum type. Unlike HashSet, it does not need a hash table or a separate mapping node for each element.

OpenJDK represents membership using bit vectors indexed by enum ordinals.

For enum types containing up to sixty-four constants, RegularEnumSet uses a single long value. Larger enum types use JumboEnumSet, backed by a long array.

Adding, removing and checking membership involve bitwise operations rather than hashing and collision resolution. Bulk operations such as union and intersection can also operate directly on bit vectors.

This makes EnumSet compact and efficient for permissions, feature flags and finite-state domains. However, its internal representation is an implementation detail, and enum ordinals should not be persisted as stable external identifiers.

## **2. Gotcha / common misconception**

Developers frequently assume that all Set implementations store individual references to their members.

EnumSet instead represents membership through bits.

| Property                 | HashSet            | EnumSet                |
| ------------------------ | ------------------ | ---------------------- |
| Supported element types  | General objects    | One enum type          |
| Representation           | Hash table         | Bit vector             |
| Per-element mapping node | Typically required | Not required           |
| Hash collisions          | Possible           | Not applicable         |
| Null elements            | Permitted          | Rejected               |
| Iteration order          | Unspecified        | Enum declaration order |
| Thread-safe              | No                 | No                     |

## **3. Problematic Java code**

```java
import java.util.HashSet;
import java.util.Set;

public class GenericPermissionSet {

    enum Permission {
        READ,
        WRITE,
        DELETE,
        APPROVE,
        EXPORT
    }

    public static void main(String[] args) {

        Set<Permission> permissions =
                new HashSet<>();

        permissions.add(Permission.READ);
        permissions.add(Permission.WRITE);

        System.out.println(
                permissions.contains(
                        Permission.READ
                )
        );

        System.out.println(
                permissions.contains(
                        Permission.DELETE
                )
        );

        System.out.println(permissions.size());
    }
}
```

This implementation is functionally correct.

The gotcha is an unnecessary general-purpose hash-based representation for a known, finite enum domain.

## **4. Expected output or behavior**

```
true
false
2
```

There is no correctness failure.

The potential inefficiency comes from the hash table, mapping-node allocation and general-purpose hashing machinery.

Actual performance differences depend on workload, JVM configuration and allocation behavior.

## **5. Corrected Java code**

### **Solution A: Use EnumSet**

```java
import java.util.EnumSet;
import java.util.Set;

public class EnumPermissionSet {

    enum Permission {
        READ,
        WRITE,
        DELETE,
        APPROVE,
        EXPORT
    }

    public static void main(String[] args) {

        Set<Permission> permissions =
                EnumSet.of(
                        Permission.READ,
                        Permission.WRITE
                );

        System.out.println(
                permissions.contains(
                        Permission.READ
                )
        );

        System.out.println(
                permissions.contains(
                        Permission.DELETE
                )
        );

        System.out.println(permissions);

        System.out.println(permissions.size());
    }
}
```

**Output:**

```
true
false
[READ, WRITE]
2
```

### **Solution B: Efficient set algebra**

```java
import java.util.EnumSet;

public class EnumSetOperations {

    enum Permission {
        READ,
        WRITE,
        DELETE,
        APPROVE,
        EXPORT
    }

    public static void main(String[] args) {

        var first = EnumSet.of(
                Permission.READ,
                Permission.WRITE
        );

        var second = EnumSet.of(
                Permission.WRITE,
                Permission.DELETE
        );

        var union = EnumSet.copyOf(first);

        union.addAll(second);

        var intersection = EnumSet.copyOf(first);

        intersection.retainAll(second);

        var difference = EnumSet.copyOf(first);

        difference.removeAll(second);

        System.out.println("Union: " + union);

        System.out.println(
                "Intersection: " + intersection
        );

        System.out.println(
                "Difference: " + difference
        );
    }
}
```

**Output:**

```
Union: [READ, WRITE, DELETE]
Intersection: [WRITE]
Difference: [READ]
```

### **Solution C: Immutable permission snapshot**

```java
import java.util.Collections;
import java.util.EnumSet;
import java.util.Set;

public class PermissionPolicy {

    enum Permission {
        READ,
        WRITE,
        DELETE
    }

    private final Set<Permission> granted;

    PermissionPolicy(Set<Permission> permissions) {

        var copy =
                EnumSet.noneOf(Permission.class);

        copy.addAll(permissions);

        this.granted =
                Collections.unmodifiableSet(copy);
    }

    public boolean allows(Permission permission) {

        return granted.contains(permission);
    }

    public static void main(String[] args) {

        var source = EnumSet.of(Permission.READ);

        var policy = new PermissionPolicy(source);

        source.add(Permission.DELETE);

        System.out.println(
                policy.allows(Permission.READ)
        );

        System.out.println(
                policy.allows(Permission.DELETE)
        );
    }
}
```

**Output:**

```
true
false
```

The defensive copy prevents subsequent structural changes to the caller's set from modifying the policy.

## **6. Why the solution works**

Consider the following enum declaration:

```java
enum Permission {
    READ,       // ordinal 0
    WRITE,      // ordinal 1
    DELETE,     // ordinal 2
    APPROVE,    // ordinal 3
    EXPORT      // ordinal 4
}
```

Membership of READ and DELETE can be represented as:

```
Bit position:  4  3  2  1  0
Permission:    E  A  D  W  R
Bit value:     0  0  1  0  1
```

The bit-vector value is:

\\[ 2^0+2^2=5 \\]

```mermaid
flowchart TD
    Add["EnumSet.add DELETE"] --> Ordinal["DELETE.ordinal = 2"]
    Ordinal --> Shift["Create mask 1L shifted left by 2"]
    Shift --> Mask["Mask = binary 00100"]
    Mask --> Or["Bitwise OR"]
    Existing["Existing bits = 00001"] --> Or
    Or --> Update["Updated bits = 00101"]
    Update --> Members["READ and DELETE are present"]
```

No hash-bucket lookup is necessary.

## **7. Internal implementation and mathematical complexity**

### **RegularEnumSet**

For enum universes containing at most 64 constants, OpenJDK uses a representation conceptually equivalent to:

```java
class RegularEnumSetRepresentation {

    private long elements;
}
```

### **Add operation**

```java
elements |= 1L << ordinal;
```

### **Remove operation**

```java
elements &= ~(1L << ordinal);
```

### **Membership operation**

```java
boolean present =
        (elements & (1L << ordinal)) != 0;
```

### **Cardinality**

```java
int size = Long.bitCount(elements);
```

### **Set algebra**

Let A and B represent two bit vectors.

| Set operation        | Bitwise operation |
| -------------------- | ----------------- |
| Union                | `A \\| B`         |
| Intersection         | `A & B`           |
| Difference           | `A & ~B`          |
| Symmetric difference | `A ^ B`           |
| Subset test          | `(A & B) == A`    |

Complement operations must also mask out bits that do not correspond to valid enum constants.

### **JumboEnumSet**

When the enum contains more than 64 constants, OpenJDK uses an array of long values.

For U enum constants, the required word count is:

\\[ W=\left\lceil\frac{U}{64}\right\rceil \\]

For ordinal p:

\\[ wordIndex=\left\lfloor\frac{p}{64}\right\rfloor \\]

\\[ bitIndex=p\bmod64 \\]

Conceptually:

```java
int wordIndex = ordinal >>> 6;

int bitIndex = ordinal & 63;

elements[wordIndex] |= 1L << bitIndex;
```

```mermaid
flowchart TD
    Storage["JumboEnumSet long array"]
    Storage --> Word0["Word 0: ordinals 0 to 63"]
    Storage --> Word1["Word 1: ordinals 64 to 127"]
    Storage --> Word2["Word 2: ordinals 128 to 191"]
    Ordinal["Enum ordinal 130"] --> WordIndex["Word index = 130 / 64 = 2"]
    WordIndex --> Word2
    Ordinal --> BitIndex["Bit index = 130 mod 64 = 2"]
    BitIndex --> Word2
```

### **Theoretical backing-storage comparison**

| Enum universe   | Representation | Raw membership payload |
| --------------- | -------------- | ---------------------- |
| 16 constants    | RegularEnumSet | 8 bytes                |
| 64 constants    | RegularEnumSet | 8 bytes                |
| 65 constants    | JumboEnumSet   | 16 bytes               |
| 128 constants   | JumboEnumSet   | 16 bytes               |
| 256 constants   | JumboEnumSet   | 32 bytes               |
| 1,024 constants | JumboEnumSet   | 128 bytes              |

These figures represent only the membership bit-vector payload. They exclude object headers, array headers, alignment, references and shared enum metadata.

### **Complexity comparison**

Let N be the number of populated elements and W be the number of 64-bit words.

| Operation                            | RegularEnumSet | JumboEnumSet | HashSet                     |
| ------------------------------------ | -------------- | ------------ | --------------------------- |
| add                                  | O(1)           | O(1)         | Expected amortized O(1)     |
| remove                               | O(1)           | O(1)         | Expected O(1)               |
| contains                             | O(1)           | O(1)         | Expected O(1)               |
| size                                 | O(1)           | O(1)         | O(1)                        |
| Union with compatible EnumSet        | O(1)           | O(W)         | Generally element-dependent |
| Intersection with compatible EnumSet | O(1)           | O(W)         | Generally element-dependent |
| Iteration                            | O(N)           | O(W + N)     | O(capacity + N)             |

### **Empty collection gotcha**

```java
EnumSet.copyOf(
        java.util.Collections.emptySet()
);
```

Throws IllegalArgumentException because the enum type cannot be inferred from an empty ordinary collection.

Prefer:

```java
EnumSet.noneOf(Permission.class);
```

An empty EnumSet itself retains its enum type, so copying an existing empty EnumSet is supported.

## **8. Production best practices**

- Prefer EnumSet for permission groups, feature flags, workflow capabilities and finite-domain state.
- Do not persist internal ordinal-based bit masks as long-lived cross-service contracts unless the bit assignments are explicitly versioned.
- Use defensive copies when exposing permission sets.
- Do not confuse compact permission representation with a complete authorization mechanism.

For distributed RBAC systems, stable permission codes are preferable to relying on enum declaration positions.

## **9. Interviewer follow-up questions**

**Q: What happens when an enum grows from 64 to 65 constants?**

OpenJDK selects JumboEnumSet rather than RegularEnumSet for that enum universe. The public EnumSet API remains unchanged.

**Q: Why does EnumSet not need equals and hashCode for each membership lookup?**

Each enum constant has a unique ordinal within its enum type. Membership can therefore be represented directly by the corresponding bit.

## **10. Key takeaway**

**EnumSet exploits a finite enum domain to replace hash-based membership with compact bit-vector operations.**

# **Q043. Why can equality become asymmetric between sets using incompatible equivalence rules?**

## **1. Interview-style answer — 60 seconds**

The Set contract requires equality to be symmetric and based on both sets containing the same elements. Standard hash-based sets determine element membership using equals and hashCode, whereas sorted sets use comparison-zero equivalence.

If a TreeSet uses an ordering inconsistent with equals, the two sets can disagree about whether an element is present.

For example, a case-insensitive TreeSet containing `"ADMIN"` may consider `"admin"` present, while a HashSet containing `"admin"` does not consider `"ADMIN"` present.

Because AbstractSet.equals checks size and containsAll, the result can depend on which set receives the equals invocation.

This can also violate the equal-objects hash-code requirement. The solution is to use consistent equivalence rules, canonicalize domain values, or avoid comparing collections that intentionally implement incompatible notions of identity.

## **2. Gotcha / common misconception**

Developers assume that:

```java
a.equals(b) == b.equals(a)
```

must always be true because equals is defined as symmetric.

Symmetry is a contract that implementations must satisfy. It is not automatically enforced by the JVM.

When a sorted collection uses ordering inconsistent with equals, its behavior can violate the general Set contract.

## **3. Problematic Java code**

```java
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class SetEqualityAsymmetry {

    public static void main(String[] args) {

        Set<String> hashSet =
                new HashSet<>();

        hashSet.add("admin");

        Set<String> treeSet =
                new TreeSet<>(
                        String.CASE_INSENSITIVE_ORDER
                );

        treeSet.add("ADMIN");

        System.out.println(
                hashSet.equals(treeSet)
        );

        System.out.println(
                treeSet.equals(hashSet)
        );

        System.out.println(
                hashSet.hashCode()
                        == treeSet.hashCode()
        );
    }
}
```

## **4. Expected output or behavior**

```
false
true
false
```

The HashSet cannot find `"ADMIN"` using case-sensitive String equality.

The TreeSet can find `"admin"` using case-insensitive comparison.

The sets also produce different hash codes because their stored String elements have different hash codes.

This is a collection-contract interoperability problem, not a concurrency problem.

## **5. Corrected Java code**

### **Solution A: Canonicalize controlled identifiers**

```java
import java.util.HashSet;
import java.util.Locale;
import java.util.Set;
import java.util.TreeSet;

public class CanonicalSetEquality {

    static String normalize(String value) {

        return value.toLowerCase(Locale.ROOT);
    }

    public static void main(String[] args) {

        Set<String> hashSet =
                new HashSet<>();

        Set<String> treeSet =
                new TreeSet<>();

        hashSet.add(normalize("admin"));

        treeSet.add(normalize("ADMIN"));

        System.out.println(
                hashSet.equals(treeSet)
        );

        System.out.println(
                treeSet.equals(hashSet)
        );

        System.out.println(
                hashSet.hashCode()
                        == treeSet.hashCode()
        );
    }
}
```

**Output:**

```
true
true
true
```

Both sets now operate on the same canonical representation.

### **Solution B: Use a domain-specific value object**

```java
import java.util.HashSet;
import java.util.Locale;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;

public class RoleIdentitySolution {

    record RoleName(String value)
            implements Comparable<RoleName> {

        RoleName {

            Objects.requireNonNull(value);

            if (!value.matches("[A-Za-z0-9_]+")) {

                throw new IllegalArgumentException(
                        "Invalid role identifier"
                );
            }

            value = value.toLowerCase(Locale.ROOT);
        }

        @Override
        public int compareTo(RoleName other) {

            return value.compareTo(other.value);
        }
    }

    public static void main(String[] args) {

        Set<RoleName> hashSet =
                new HashSet<>();

        Set<RoleName> treeSet =
                new TreeSet<>();

        hashSet.add(new RoleName("ADMIN"));

        treeSet.add(new RoleName("admin"));

        System.out.println(
                hashSet.equals(treeSet)
        );

        System.out.println(
                treeSet.equals(hashSet)
        );

        System.out.println(
                hashSet.hashCode()
                        == treeSet.hashCode()
        );
    }
}
```

**Output:**

```
true
true
true
```

The value object centralizes validation, normalization, equality and ordering.

The restricted identifier alphabet is an explicit example policy, not a universal requirement for role names.

### **Solution C: Preserve case-sensitive identity with case-insensitive grouping**

```java
import java.util.Comparator;
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class ConsistentOrderingSolution {

    public static void main(String[] args) {

        Comparator<String> ordering =
                String.CASE_INSENSITIVE_ORDER
                        .thenComparing(
                                Comparator.naturalOrder()
                        );

        Set<String> hashSet =
                new HashSet<>();

        Set<String> treeSet =
                new TreeSet<>(ordering);

        hashSet.add("ADMIN");
        hashSet.add("admin");

        treeSet.add("ADMIN");
        treeSet.add("admin");

        System.out.println(hashSet.size());

        System.out.println(treeSet.size());

        System.out.println(
                hashSet.equals(treeSet)
        );

        System.out.println(
                treeSet.equals(hashSet)
        );
    }
}
```

**Output:**

```
2
2
true
true
```

The comparator distinguishes strings that are unequal according to String.equals.

## **6. Why the solution works**

AbstractSet.equals is conceptually implemented as:

```java
if (other == this) {
    return true;
}

if (!(other instanceof Set<?> set)) {
    return false;
}

if (set.size() != size()) {
    return false;
}

return containsAll(set);
```

The actual implementation also handles certain exceptions.

The crucial operation is containsAll, which uses the receiving set's membership semantics.

```mermaid
flowchart TD
    Forward["Compare HashSet with TreeSet"] --> HashLookup["HashSet.contains ADMIN"]
    HashLookup --> Sensitive["Case-sensitive equality"]
    Sensitive --> FalseResult["Return false"]
    Reverse["Compare TreeSet with HashSet"] --> TreeLookup["TreeSet.contains admin"]
    TreeLookup --> Insensitive["Case-insensitive comparison"]
    Insensitive --> TrueResult["Return true"]
    FalseResult --> Asymmetric["Symmetry violated"]
    TrueResult --> Asymmetric
```

Canonicalization ensures that both collections use compatible equivalence classes.

## **7. Internal implementation and mathematical analysis**

### **Equality relations**

Let:

\\[ E_h(a,b)=a.equals(b) \\]

represent logical equality.

Let:

\\[ E_t(a,b)=[compare(a,b)=0] \\]

represent comparison-based equivalence.

For compatible collection behavior:

\\[ E_h(a,b)\iff E_t(a,b) \\]

When this condition fails, membership queries can disagree.

### **Set equality definition**

For ordinary sets A and B:

\\[ A=B \iff |A|=|B|\land A\subseteq B \\]

This assumes both sets agree on element equivalence.

If they use incompatible relations, the mathematical assumption underlying the equality check no longer holds.

### **Set hash-code contract**

The Set API defines the hash code as the sum of the hash codes of its elements, with null contributing zero.

\\[ hash(S)=\sum\_{x\in S}hash(x) \\]

The Java int result may overflow according to ordinary integer arithmetic.

For the example:

```
"admin".hashCode() = 92668751
"ADMIN".hashCode() = 62130991
```

The TreeSet may report equality with the HashSet while producing a different hash code.

### **Production consequence: Sets used as map keys**

Consider:

```java
Map<Set<String>, String> cache =
        new HashMap<>();
```

If two sets report equality in one direction but produce different hashes, cache lookups and deduplication become unreliable.

Even with compatible equivalence rules, mutable sets are unsuitable as stable HashMap keys unless their equality-defining contents remain unchanged.

### **Complexity of set equality**

For equal-sized sets containing N elements:

| Receiving set      | Typical equality-check complexity         |
| ------------------ | ----------------------------------------- |
| HashSet            | Expected O(N), plus source iteration cost |
| LinkedHashSet      | Expected O(N), plus source iteration cost |
| TreeSet            | O(N log N), plus source iteration cost    |
| Compatible EnumSet | Can use specialized bit-vector comparison |

Comparison and hash-code calculation costs must also be considered.

## **8. Production best practices**

- Make business identity explicit in immutable value objects.
- Avoid cross-collection equality checks when collections intentionally use incompatible equivalence rules.
- Align equals, hashCode and comparator-zero semantics.
- Test equality symmetry, transitivity and hash-code consistency.
- Avoid using mutable collections as cache keys.

For distributed authorization, account identity and tenant identifiers, normalize according to an explicit, versioned identity policy rather than ad hoc case-insensitive comparisons.

## **9. Interviewer follow-up questions**

**Q: Does a comparator inconsistent with equals necessarily violate the Comparator contract?**

No. A comparator can define a valid ordering while remaining inconsistent with equals. The interoperability problem appears when it is used in a sorted Set or Map expected to satisfy the general equality contract.

**Q: Can converting a TreeSet to HashSet restore elements previously discarded by comparison-based deduplication?**

No. Copying only preserves the elements that remain in the source. Previously discarded elements cannot be recovered from that set.

## **10. Key takeaway**

**Set equality requires compatible element-equivalence rules; mixing hash-based and comparison-based identity can violate symmetry and hash-code consistency.**

# **Q044. Why do remove, poll, element and peek behave differently on an empty queue?**

## **1. Interview-style answer — 60 seconds**

The Queue interface provides paired operations that differ in how they report failure or an empty queue.

For removal, remove throws NoSuchElementException when the queue is empty, while poll returns null.

For examining the head without removing it, element throws NoSuchElementException, while peek returns null.

Insertion follows a similar distinction: add can throw IllegalStateException when capacity restrictions prevent insertion, whereas offer returns false for ordinary capacity rejection.

The choice should reflect whether an empty or full queue is an exceptional condition or an expected part of normal processing.

For producer-consumer systems, poll and offer are generally better suited to non-blocking control flow. BlockingQueue additionally provides put, take and timed operations when waiting or bounded admission is required.

## **2. Gotcha / common misconception**

Queue methods are not interchangeable aliases.

### **Queue operation contract matrix**

| Operation          | Exception-oriented     | Special-value-oriented |
| ------------------ | ---------------------- | ---------------------- |
| Insert             | `add(e)`               | `offer(e)`             |
| Remove head        | `remove()`             | `poll()`               |
| Examine head       | `element()`            | `peek()`               |
| Empty removal      | NoSuchElementException | null                   |
| Empty examination  | NoSuchElementException | null                   |
| Capacity rejection | IllegalStateException  | false                  |

Other invalid inputs, such as prohibited null values, may still cause exceptions in offer.

### **BlockingQueue extensions**

| Operation | Immediate | Blocking | Timed              |
| --------- | --------- | -------- | ------------------ |
| Insert    | offer     | put      | offer with timeout |
| Remove    | poll      | take     | poll with timeout  |

## **3. Problematic Java code**

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class EmptyQueueGotcha {

    public static void main(String[] args) {

        Queue<String> jobs =
                new ArrayDeque<>();

        jobs.offer("job-101");

        System.out.println(jobs.remove());

        System.out.println(jobs.remove());
    }
}
```

## **4. Expected output or behavior**

```
job-101
Exception in thread "main" java.util.NoSuchElementException
```

The second removal fails because the queue is empty.

Using remove is not inherently incorrect. It is incorrect when an empty queue is expected but not handled.

## **5. Corrected Java code**

### **Solution A: Handle an empty queue explicitly**

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class SafeQueueProcessing {

    public static void main(String[] args) {

        Queue<String> jobs =
                new ArrayDeque<>();

        jobs.offer("job-101");

        String job;

        while ((job = jobs.poll()) != null) {

            System.out.println(
                    "Processing: " + job
            );
        }

        System.out.println("Queue drained");
    }
}
```

**Output:**

```
Processing: job-101
Queue drained
```

This is safe for the demonstrated non-null, thread-confined queue.

It does not establish that a concurrently populated queue will remain empty.

### **Solution B: Handle bounded capacity without exceptions**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class BoundedQueueAdmission {

    public static void main(String[] args) {

        BlockingQueue<String> jobs =
                new ArrayBlockingQueue<>(2);

        System.out.println(jobs.offer("A"));

        System.out.println(jobs.offer("B"));

        System.out.println(jobs.offer("C"));

        System.out.println(jobs.poll());

        System.out.println(jobs.offer("C"));

        System.out.println(jobs);
    }
}
```

**Output:**

```
true
true
false
A
true
[B, C]
```

### **Solution C: Use timed admission**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.TimeUnit;

public class TimedQueueAdmission {

    public static void main(String[] args)
            throws InterruptedException {

        var queue =
                new ArrayBlockingQueue<String>(1);

        queue.put("existing-job");

        boolean accepted = queue.offer(
                "new-job",
                100,
                TimeUnit.MILLISECONDS
        );

        System.out.println(accepted);

        System.out.println(queue.take());
    }
}
```

**Output:**

```
false
existing-job
```

The new job is not accepted because the queue remains full.

The timeout is not a guarantee of exact wall-clock execution duration.

## **6. Why the solution works**

```mermaid
flowchart TD
    Request["Consumer requests next item"] --> Empty{"Queue empty?"}
    Empty -->|No| Head["Return head element"]
    Empty -->|Yes| Operation{"Selected operation"}
    Operation -->|remove or element| Throw["Throw NoSuchElementException"]
    Operation -->|poll or peek| NullResult["Return null"]
    Operation -->|take| Wait["Wait for an element"]
    Operation -->|Timed poll| TimedWait["Wait until available or timeout"]
```

The correct operation expresses the intended failure-handling policy directly.

### **Concurrent check-then-act gotcha**

The following is unsafe with multiple consumers:

```java
if (!queue.isEmpty()) {

    return queue.remove();
}
```

Another consumer can remove the final element between the two calls.

```mermaid
sequenceDiagram
    participant A as Consumer 1
    participant Q as Concurrent Queue
    participant B as Consumer 2
    A->>Q: isEmpty()
    Q-->>A: false
    B->>Q: poll()
    Q-->>B: Last element
    A->>Q: remove()
    Q-->>A: NoSuchElementException
```

Use a single poll or take operation instead of a compound emptiness check.

## **7. Internal implementation and complexity**

The Queue interface does not impose one underlying data structure.

| Implementation     | offer                | poll                 | peek                 |
| ------------------ | -------------------- | -------------------- | -------------------- |
| ArrayDeque         | Amortized O(1)       | O(1)                 | O(1)                 |
| LinkedList         | O(1)                 | O(1)                 | O(1)                 |
| PriorityQueue      | O(log N)             | O(log N)             | O(1)                 |
| ArrayBlockingQueue | O(1) structural work | O(1) structural work | O(1) structural work |

Concurrent queue operations additionally incur synchronization and possible waiting costs.

### **Queue ordering is implementation-specific**

Queue does not universally guarantee FIFO.

For example:

```java
Queue<Integer> queue =
        new java.util.PriorityQueue<>();
```

The head is selected by priority ordering, not necessarily insertion order.

### **BlockingQueue publication guarantee**

The BlockingQueue API establishes a happens-before relationship between actions before placing an object into the queue and actions after another thread accesses or removes that object.

```mermaid
flowchart LR
    Initialize["Producer initializes job"] -->|Program order| Enqueue["Producer enqueues job"]
    Enqueue -->|Happens-before| Retrieve["Consumer retrieves job"]
    Retrieve -->|Program order| Read["Consumer reads initialized state"]
```

This does not make subsequent unsynchronized mutations of the job safe.

## **8. Production best practices**

- Use poll and offer for expected empty/full states.
- Use take for consumers that should wait for work.
- Use timed offer when admission requires a bounded waiting budget.
- Avoid check-then-act sequences on shared queues.
- Handle InterruptedException according to the surrounding cancellation contract.

For HTTP services, queue rejection should map to a deliberate overload response rather than an unhandled IllegalStateException.

## **9. Interviewer follow-up questions**

**Q: What is the difference between remove() and remove(Object)?**

The no-argument remove removes the head and throws when empty. remove(Object) attempts to remove a matching element and returns a boolean indicating whether it was removed.

**Q: Does offer always return false rather than throw an exception?**

No. False represents ordinary insertion failure due to capacity restrictions. Invalid element types, prohibited null values or other contract violations can still cause exceptions.

## **10. Key takeaway**

**Queue operation pairs encode different failure-handling policies; choose the operation that matches expected empty, full and waiting conditions.**

# **Q045. Why should ArrayDeque generally replace Stack for LIFO processing?**

## **1. Interview-style answer — 60 seconds**

Stack is a legacy collection that extends Vector. Although it provides push, pop and peek, it also exposes unrelated indexed-list operations that can undermine the intended LIFO abstraction.

ArrayDeque implements Deque and provides a cleaner double-ended queue abstraction suitable for both stack and queue operations.

Internally, OpenJDK ArrayDeque uses a resizable circular array, avoiding per-element linked-node allocation. Push and pop are generally constant-time, with occasional array growth making insertion amortized constant-time.

Unlike Stack, ArrayDeque does not synchronize its operations and does not permit null elements.

For thread-confined stack processing, ArrayDeque is usually the preferred implementation. If shared concurrent access is required, use a suitable concurrent deque or explicit synchronization rather than assuming ArrayDeque is a thread-safe drop-in replacement.

## **2. Gotcha / common misconception**

The Stack class is not deprecated, but its documentation recommends using Deque implementations in preference to Stack.

| Property                           | Stack                     | ArrayDeque               |
| ---------------------------------- | ------------------------- | ------------------------ |
| Introduced                         | Java 1.0                  | Java 6                   |
| Inheritance                        | Extends Vector            | Implements Deque         |
| Indexed access                     | Exposed                   | Not exposed              |
| Null elements                      | Allowed                   | Rejected                 |
| Built-in synchronization           | Many inherited operations | No                       |
| Storage                            | Resizable array           | Resizable circular array |
| Preferred for thread-confined LIFO | Generally no              | Yes                      |

Stack's synchronized individual operations do not make arbitrary compound operations atomic.

## **3. Problematic Java code**

```java
import java.util.Stack;

public class LegacyStackGotcha {

    public static void main(String[] args) {

        Stack<String> stack =
                new Stack<>();

        stack.push("A");

        stack.push("B");

        stack.push("C");

        // Legal Vector operation,
        // but violates the intended LIFO abstraction.
        stack.remove(0);

        while (!stack.empty()) {

            System.out.println(stack.pop());
        }
    }
}
```

## **4. Expected output or behavior**

```
C
B
```

Element A disappears through indexed removal rather than ordinary LIFO processing.

The code is legal Java, but the collection exposes operations beyond the intended stack abstraction.

## **5. Corrected Java code**

### **Solution A: Program against Deque**

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class ArrayDequeStackSolution {

    public static void main(String[] args) {

        Deque<String> stack =
                new ArrayDeque<>();

        stack.push("A");

        stack.push("B");

        stack.push("C");

        while (!stack.isEmpty()) {

            System.out.println(stack.pop());
        }
    }
}
```

**Output:**

```
C
B
A
```

For Deque:

```java
push(element);
```

is equivalent to:

```java
addFirst(element);
```

and:

```java
pop();
```

is equivalent to:

```java
removeFirst();
```

Deque still exposes operations that can bypass strict LIFO discipline. Use encapsulation when that discipline must be enforced.

### **Solution B: Encapsulate a strict LIFO abstraction**

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class LifoStack<E> {

    private final Deque<E> elements =
            new ArrayDeque<>();

    public void push(E element) {

        elements.addFirst(element);
    }

    public E pop() {

        return elements.removeFirst();
    }

    public E peek() {

        return elements.peekFirst();
    }

    public boolean isEmpty() {

        return elements.isEmpty();
    }

    public static void main(String[] args) {

        var stack = new LifoStack<String>();

        stack.push("A");

        stack.push("B");

        System.out.println(stack.pop());

        System.out.println(stack.pop());

        System.out.println(stack.isEmpty());
    }
}
```

**Output:**

```
B
A
true
```

### **Solution C: Iterative graph traversal**

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class IterativeGraphTraversal {

    public static void main(String[] args) {

        Map<String, List<String>> graph =
                Map.of(
                        "A", List.of("B", "C"),
                        "B", List.of("D"),
                        "C", List.of("D"),
                        "D", List.of()
                );

        Deque<String> stack =
                new ArrayDeque<>();

        Set<String> visited =
                new HashSet<>();

        stack.push("A");

        while (!stack.isEmpty()) {

            String current = stack.pop();

            if (!visited.add(current)) {

                continue;
            }

            System.out.println(current);

            List<String> neighbours =
                    graph.getOrDefault(
                            current,
                            List.of()
                    );

            for (int i = neighbours.size() - 1;
                 i >= 0;
                 i--) {

                stack.push(neighbours.get(i));
            }
        }
    }
}
```

**Output:**

```
A
B
D
C
```

Iterative traversal avoids dependence on recursive call-stack depth.

For very large graphs, an explicit stack can still consume substantial heap memory; it does not eliminate resource limits.

## **6. Why the solution works**

ArrayDeque maintains logical head and tail positions in an array.

Elements can wrap around the end of the backing array.

```mermaid
flowchart LR
    subgraph Array["Illustrative circular array"]
        direction LR
        Index0["0: C"] --- Index1["1: D"] --- Index2["2: Empty"] --- Index3["3: Empty"]
        Index3 --- Index4["4: Empty"] --- Index5["5: Empty"] --- Index6["6: A"] --- Index7["7: B"]
    end
    Head["Head = 6"] --> Index6
    Tail["Tail = 2"] --> Index2
    Index7 -.->|Wrap around| Index0
```

Logical encounter order:

```
A -> B -> C -> D
```

The physical array positions do not need to be contiguous.

A push moves the head backward and inserts an element. A pop removes the head element and advances the head.

## **7. Internal implementation and mathematical complexity**

### **Conceptual OpenJDK representation**

```java
class ArrayDequeRepresentation {

    Object[] elements;

    int head;

    int tail;
}
```

A simplified index increment is:

```java
int increment(int index, int length) {

    index++;

    return index == length ? 0 : index;
}
```

A simplified decrement is:

```java
int decrement(int index, int length) {

    return index == 0
            ? length - 1
            : index - 1;
}
```

### **Important Java version distinction**

Older ArrayDeque implementations are frequently explained using power-of-two capacities and bit-mask indexing:

```java
index = (index + 1) & (capacity - 1);
```

That is not a universal ArrayDeque requirement.

OpenJDK 17/21 implementations use circular index helpers that support non-power-of-two backing-array lengths.

Do not apply HashMap's power-of-two table invariant indiscriminately to modern ArrayDeque.

### **Amortized insertion analysis**

When a resizable array becomes full, growth requires allocating a larger array and relocating existing elements.

An individual insertion can therefore cost:

\\[ O(N) \\]

With geometric growth by a factor g greater than one, the total copying cost across N insertions is bounded by a geometric series:

\\[ N+\frac{N}{g}+\frac{N}{g^2}+\cdots =O(N) \\]

Therefore:

\\[ T\_{amortized\ insertion}=O(1) \\]

This is an algorithmic argument, not a claim that every push has identical latency.

### **Complexity comparison**

| Operation                | ArrayDeque      | Stack                          | LinkedList      |
| ------------------------ | --------------- | ------------------------------ | --------------- |
| Push                     | Amortized O(1)  | Amortized O(1)                 | O(1)            |
| Pop                      | O(1)            | O(1)                           | O(1)            |
| Peek                     | O(1)            | O(1)                           | O(1)            |
| Search                   | O(N)            | O(N)                           | O(N)            |
| Per-element linked node  | No              | No                             | Yes             |
| Synchronization overhead | None internally | Present in relevant operations | None internally |

### **Empty-state difference**

```java
new java.util.Stack<>().pop();
```

Throws EmptyStackException.

```java
new java.util.ArrayDeque<>().pop();
```

Throws NoSuchElementException.

Migrating legacy code may therefore require updating exception handling.

## **8. Production best practices**

- Use ArrayDeque for thread-confined LIFO and FIFO workloads.
- Encapsulate the collection when strict stack semantics are part of the domain contract.
- Pre-size when expected peak cardinality is known and memory budgets permit.
- Use ConcurrentLinkedDeque or LinkedBlockingDeque when their concurrency and capacity semantics match the requirement.

For high-throughput graph traversal, parsing and request-local algorithms, ArrayDeque is a strong default. Benchmark representative workloads before making precise throughput claims.

## **9. Interviewer follow-up questions**

**Q: Is ArrayDeque always faster than Stack?**

No universal performance guarantee exists. ArrayDeque avoids Stack's synchronization and offers a suitable deque representation, but actual performance depends on workload, contention, allocation and JVM optimization.

**Q: Does ArrayDeque automatically shrink after removing elements?**

OpenJDK 17/21 does not ordinarily shrink the backing array on removal. A long-lived deque that experiences a large temporary peak can retain substantial backing-array capacity.

## **10. Key takeaway**

**Prefer ArrayDeque for ordinary thread-confined stack processing, but preserve concurrency, exception and null-handling requirements during migration.**

# **Q046. Why does PriorityQueue iteration not return sorted elements?**

## **1. Interview-style answer — 60 seconds**

PriorityQueue is implemented as a binary heap rather than a fully sorted collection.

A min-heap guarantees that every parent has priority no greater than its children. This ensures that the smallest element is available at the head, but it does not establish a complete ordering between siblings or different subtrees.

The iterator therefore traverses elements without guaranteeing sorted order.

If ordered processing is required, repeatedly call poll, which removes the current head and restores the heap invariant.

For a non-destructive sorted snapshot, copy the queue and drain the copy, or copy its elements into a list and sort using the same comparator.

The distinction is important because peek is constant-time and insertion and removal are logarithmic, while maintaining a completely sorted representation would impose different update costs.

## **2. Gotcha / common misconception**

A priority queue is not a sorted list.

```java
PriorityQueue<Integer> queue =
        new PriorityQueue<>();
```

It guarantees access to the least element according to its ordering.

It does not guarantee that:

```java
queue.iterator();
```

returns elements in priority order.

## **3. Problematic Java code**

```java
import java.util.PriorityQueue;

public class PriorityQueueIterationGotcha {

    public static void main(String[] args) {

        PriorityQueue<Integer> queue =
                new PriorityQueue<>();

        for (int value :
                new int[]{40, 10, 30, 20, 50}) {

            queue.offer(value);
        }

        System.out.println(queue);

        for (int value : queue) {

            System.out.print(value + " ");
        }
    }
}
```

## **4. Expected output or behavior**

A representative OpenJDK 17/21 output for this insertion sequence is:

```
[10, 20, 30, 40, 50]
10 20 30 40 50
```

This particular heap happens to look sorted.

That coincidence can conceal the bug.

Now use the insertion sequence:

```java
new int[]{10, 40, 20, 50, 60, 30}
```

A representative OpenJDK output becomes:

```
[10, 40, 20, 50, 60, 30]
10 40 20 50 60 30
```

The second sequence satisfies the heap invariant without being globally sorted.

The iterator order is unspecified by the PriorityQueue API.

## **5. Corrected Java code**

### **Solution A: Consume in priority order**

```java
import java.util.PriorityQueue;

public class OrderedPriorityProcessing {

    public static void main(String[] args) {

        PriorityQueue<Integer> queue =
                new PriorityQueue<>();

        for (int value :
                new int[]{10, 40, 20, 50, 60, 30}) {

            queue.offer(value);
        }

        while (!queue.isEmpty()) {

            System.out.print(
                    queue.poll() + " "
            );
        }
    }
}
```

**Output:**

```
10 20 30 40 50 60
```

The queue is empty afterward.

### **Solution B: Non-destructive ordered snapshot**

```java
import java.util.List;
import java.util.PriorityQueue;

public class PriorityQueueSnapshot {

    public static void main(String[] args) {

        var original =
                new PriorityQueue<Integer>();

        original.addAll(
                List.of(10, 40, 20, 50, 60, 30)
        );

        var snapshot =
                new PriorityQueue<>(original);

        while (!snapshot.isEmpty()) {

            System.out.print(
                    snapshot.poll() + " "
            );
        }

        System.out.println();

        System.out.println(
                "Original size: " + original.size()
        );
    }
}
```

**Output:**

```
10 20 30 40 50 60
Original size: 6
```

The PriorityQueue copy constructor preserves the source queue's ordering strategy.

### **Solution C: Sort a list using the queue's comparator**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class PriorityQueueSortedView {

    public static void main(String[] args) {

        var queue = new PriorityQueue<Integer>(
                Comparator.reverseOrder()
        );

        queue.addAll(
                List.of(10, 40, 20, 50, 60, 30)
        );

        List<Integer> sorted =
                new ArrayList<>(queue);

        sorted.sort(queue.comparator());

        System.out.println(sorted);

        System.out.println(queue.size());
    }
}
```

**Output:**

```
[60, 50, 40, 30, 20, 10]
6
```

List.sort accepts a null comparator to indicate natural ordering, so this approach also supports a naturally ordered PriorityQueue.

## **6. Why the solution works**

### **Binary min-heap**

```mermaid
flowchart TD
    Index0["10: index 0"] --> Index1["40: index 1"]
    Index0 --> Index2["20: index 2"]
    Index1 --> Index3["50: index 3"]
    Index1 --> Index4["60: index 4"]
    Index2 --> Index5["30: index 5"]
```

Array representation:

```
[10, 40, 20, 50, 60, 30]
```

Every parent is less than or equal to its children.

However:

```
40 > 20
```

There is no requirement that the left child be smaller than the right child.

### **Poll operation**

```mermaid
flowchart TD
    Read["Read minimum element at root"] --> Replace["Move final array element to root"]
    Replace --> Reduce["Reduce logical heap size"]
    Reduce --> Compare["Compare replacement with children"]
    Compare --> Satisfied{"Heap invariant satisfied?"}
    Satisfied -->|Yes| Return["Return removed minimum"]
    Satisfied -->|No| Move["Move smaller child upward"]
    Move --> Repeat["Continue sift-down"]
    Repeat --> Compare
```

Each poll exposes the next least element by repairing the heap.

## **7. Internal implementation and binary heap mathematics**

### **Conceptual representation**

```java
class PriorityQueueRepresentation<E> {

    Object[] queue;

    int size;

    java.util.Comparator<? super E> comparator;
}
```

The binary heap is represented in an array.

For a zero-based index i:

\\[ parent(i)=\left\lfloor\frac{i-1}{2}\right\rfloor \\]

for i greater than zero.

\\[ left(i)=2i+1 \\]

\\[ right(i)=2i+2 \\]

### **Heap invariant**

For every existing non-root element:

\\[ compare(heap[parent(i)],heap[i])\leq0 \\]

This establishes a partial structural ordering, not a globally sorted array.

### **Heap height**

For N elements:

\\[ h=\lfloor\log_2N\rfloor \\]

For one million elements:

\\[ \lfloor\log_2(1,000,000)\rfloor=19 \\]

Sift-up and sift-down traverse at most approximately the heap height, although each level may require multiple comparisons.

### **Complexity**

| Operation                            | Complexity                                       |
| ------------------------------------ | ------------------------------------------------ |
| peek                                 | O(1)                                             |
| offer                                | O(log N) heap work; occasional O(N) array growth |
| poll                                 | O(log N)                                         |
| contains                             | O(N)                                             |
| remove(Object)                       | O(N)                                             |
| size                                 | O(1)                                             |
| Full iteration                       | O(N), unspecified order                          |
| Bottom-up heap construction          | O(N)                                             |
| Drain all elements in priority order | O(N log N)                                       |

### **Why bottom-up heap construction is O(N)**

Most nodes are near the leaves and require little or no sift-down work.

A simplified upper-bound argument is:

\\[ T(N)\leq N\sum\_{h=0}^{\infty}\frac{h}{2^{h+1}} \\]

Since:

\\[ \sum\_{h=0}^{\infty}\frac{h}{2^{h+1}}=1 \\]

we obtain:

\\[ T(N)=O(N) \\]

Constructing a heap by repeated individual insertion instead has an O(N log N) worst-case bound.

### **Top-K optimization**

To retain the largest K values from N inputs, maintain a min-heap of at most K elements.

Time complexity:

\\[ O(N\log K) \\]

Additional storage:

\\[ O(K) \\]

This can be significantly more efficient than sorting all N inputs when K is small.

## **8. Production best practices**

- Use peek for inspecting the next highest-priority item.
- Use poll for ordered destructive processing.
- Use a sorted snapshot when exposing ordered diagnostic or reporting results.
- Never assume PriorityQueue.toString represents sorted order.
- Keep heap cardinality bounded when processing streaming top-K workloads.

For concurrent priority scheduling, PriorityBlockingQueue provides thread-safe operations but remains logically unbounded.

## **9. Interviewer follow-up questions**

**Q: Why is PriorityQueue.contains O(N) instead of O(log N)?**

A heap does not maintain the complete search-tree ordering needed to choose one subtree for arbitrary element lookup. Searching for an arbitrary object generally requires scanning elements.

**Q: Does PriorityQueue guarantee stable ordering for equal priorities?**

No. Equal-priority elements can be selected in arbitrary order unless the comparator includes an explicit tie-breaker.

## **10. Key takeaway**

**PriorityQueue maintains a heap invariant, not a fully sorted sequence; priority order is obtained through repeated head removal or explicit sorting.**

# **Q047. Why does changing an object's priority not reorder PriorityQueue?**

## **1. Interview-style answer — 60 seconds**

PriorityQueue establishes an element's position through heap operations performed during insertion and removal.

If an object's priority field changes after insertion, the queue does not receive a notification and does not automatically restore the heap invariant.

The object may remain at its original array position even though its new priority should place it closer to the head. Consequently, peek and poll can return an element that is no longer the highest-priority item.

The simplest solution is to use immutable queue entries and replace them when priorities change.

Removing and reinserting an element works, but Java PriorityQueue does not provide an efficient decrease-key operation, so arbitrary removal costs linear time. For frequent reprioritization, consider an indexed heap, an ordered index or versioned lazy invalidation with bounded stale-entry retention.

## **2. Gotcha / common misconception**

Developers assume that a comparator is continuously applied to every element in a PriorityQueue.

In reality, comparisons occur during specific heap operations.

```java
task.setPriority(newPriority);
```

does not trigger:

```java
queue.reheapify();
```

There is no public reheapify or decreaseKey operation on Java PriorityQueue.

## **3. Problematic Java code**

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class MutablePriorityGotcha {

    static final class Task {

        private final String id;

        private int priority;

        Task(String id, int priority) {

            this.id = id;
            this.priority = priority;
        }

        int priority() {
            return priority;
        }

        void changePriority(int priority) {

            this.priority = priority;
        }

        @Override
        public String toString() {

            return id + ":" + priority;
        }
    }

    public static void main(String[] args) {

        var queue = new PriorityQueue<Task>(
                Comparator.comparingInt(
                        Task::priority
                )
        );

        Task first = new Task("A", 10);

        Task second = new Task("B", 20);

        Task third = new Task("C", 30);

        queue.offer(first);
        queue.offer(second);
        queue.offer(third);

        // C should now have the highest priority.
        third.changePriority(1);

        System.out.println(queue.peek());

        System.out.println(queue.poll());

        System.out.println(queue.poll());
    }
}
```

## **4. Expected output or behavior**

For the demonstrated OpenJDK execution:

```
A:10
A:10
C:1
```

Task C has the smallest numerical priority but remains below the root until a later heap operation moves it.

The queue returns A before C, violating the application's intended current-priority ordering.

This is an illustration of invalidating the heap's comparison assumptions, not a portable guarantee for arbitrary mutation scenarios.

## **5. Corrected Java code**

### **Solution A: Immutable replacement**

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class ImmutablePrioritySolution {

    record Task(String id, int priority) {}

    public static void main(String[] args) {

        var queue = new PriorityQueue<Task>(
                Comparator
                        .comparingInt(Task::priority)
                        .thenComparing(Task::id)
        );

        Task first = new Task("A", 10);

        Task second = new Task("B", 20);

        Task third = new Task("C", 30);

        queue.offer(first);
        queue.offer(second);
        queue.offer(third);

        if (queue.remove(third)) {

            queue.offer(new Task("C", 1));
        }

        while (!queue.isEmpty()) {

            System.out.println(queue.poll());
        }
    }
}
```

**Output:**

```
Task[id=C, priority=1]
Task[id=A, priority=10]
Task[id=B, priority=20]
```

This solution is simple and correct for infrequent reprioritization under thread confinement.

### **Solution B: Versioned lazy invalidation**

For workloads with frequent priority updates, maintain immutable queue entries and an authoritative index of current entries.

```java
import java.util.Comparator;
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class VersionedTaskScheduler {

    record Entry(
            String taskId,
            int priority,
            long version
    ) {}

    private static final Comparator<Entry> ORDER =
            Comparator
                    .comparingInt(Entry::priority)
                    .thenComparingLong(Entry::version);

    private PriorityQueue<Entry> heap =
            new PriorityQueue<>(ORDER);

    private final Map<String, Entry> current =
            new HashMap<>();

    private long sequence;

    public synchronized void upsert(
            String taskId,
            int priority
    ) {

        sequence = Math.incrementExact(sequence);

        Entry entry = new Entry(
                taskId,
                priority,
                sequence
        );

        current.put(taskId, entry);

        heap.offer(entry);

        compactIfRequired();
    }

    public synchronized Entry poll() {

        Entry candidate;

        while ((candidate = heap.poll()) != null) {

            if (current.get(candidate.taskId())
                    == candidate) {

                current.remove(candidate.taskId());

                compactIfRequired();

                return candidate;
            }
        }

        return null;
    }

    private void compactIfRequired() {

        long threshold =
                Math.max(64L, 2L * current.size());

        if (heap.size() > threshold) {

            var replacement =
                    new PriorityQueue<Entry>(ORDER);

            replacement.addAll(current.values());

            heap = replacement;
        }
    }

    public static void main(String[] args) {

        var scheduler =
                new VersionedTaskScheduler();

        scheduler.upsert("A", 10);

        scheduler.upsert("B", 20);

        scheduler.upsert("C", 30);

        scheduler.upsert("C", 1);

        Entry entry;

        while ((entry = scheduler.poll()) != null) {

            System.out.println(
                    entry.taskId()
                            + ":" + entry.priority()
            );
        }
    }
}
```

**Output:**

```
C:1
A:10
B:20
```

The original C entry remains stale until it is discarded or removed during compaction.

The synchronized methods coordinate the authoritative map and heap within one JVM.

This example bounds stale-entry amplification relative to active entries, but it does not impose an absolute admission limit on the number of active tasks.

## **6. Why the solution works**

### **Heap invariant violation**

```mermaid
flowchart TD
    subgraph Before["Before priority change"]
        direction TB
        BeforeA["A:10"] --> BeforeB["B:20"]
        BeforeA --> BeforeC["C:30"]
    end
    subgraph After["After C changes to priority 1"]
        direction TB
        AfterA["A:10"] --> AfterB["B:20"]
        AfterA --> AfterC["C:1"]
    end
```

The root no longer represents the minimum priority.

### **Versioned lazy invalidation**

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant C as Current Entry Map
    participant H as Priority Heap
    S->>C: Store C version 1 priority 30
    S->>H: Insert C version 1
    S->>C: Replace with C version 2 priority 1
    S->>H: Insert C version 2
    S->>H: Poll minimum
    H-->>S: C version 2
    S->>C: Verify current entry
    C-->>S: Valid
    S->>C: Remove current C
    S->>H: Later poll stale C version 1
    H-->>S: C version 1
    S->>C: Verify current entry
    C-->>S: Missing
    Note over S: Discard stale entry
```

The heap entries remain immutable, so their ordering cannot change unexpectedly.

## **7. Internal implementation and complexity**

### **Why ordinary reprioritization is expensive**

Java PriorityQueue does not maintain a public element-to-array-index mapping.

Finding an arbitrary object requires a scan.

For remove-and-reinsert:

\\[ T(N)=O(N)+O(\log N)=O(N) \\]

### **Indexed heap alternative**

An indexed heap maintains:

```
Task ID -> Current heap array index
```

After updating a priority, the heap can perform sift-up or sift-down directly from the known position.

| Operation           | Standard PriorityQueue   | Indexed heap  |
| ------------------- | ------------------------ | ------------- |
| Insert              | O(log N) heap work       | O(log N)      |
| Peek                | O(1)                     | O(1)          |
| Poll                | O(log N)                 | O(log N)      |
| Find by ID          | O(N)                     | Expected O(1) |
| Change priority     | O(N) via remove/reinsert | O(log N)      |
| Extra index storage | None                     | O(N)          |

An indexed heap must update the index whenever elements move.

### **Lazy invalidation complexity**

Let:

- A = active tasks.
- H = total heap entries, including stale entries.
- S = stale entries discarded before returning a valid task.

| Operation                          | Complexity            |
| ---------------------------------- | --------------------- |
| Priority update without compaction | O(log H) heap work    |
| Poll valid head                    | O(log H)              |
| Poll after S stale entries         | O((S + 1) log H)      |
| Authoritative lookup               | Expected O(1)         |
| Compaction in the example          | O(A log A) worst case |
| Storage                            | O(H + A)              |

The compaction implementation uses repeated insertion into a custom-comparator queue. A specialized bottom-up heap builder could reduce rebuilding work to O(A).

Lazy invalidation shifts work from updates to later polling or compaction. It is not free.

### **Java Memory Model consideration**

Making priority volatile:

```java
private volatile int priority;
```

can improve visibility of priority changes across threads.

It cannot repair the heap structure.

Similarly, replacing PriorityQueue with PriorityBlockingQueue does not make mutable comparison fields safe.

## **8. Production best practices**

- Use immutable scheduling entries.
- Choose remove-and-reinsert for simple, infrequent reprioritization.
- Use indexed heaps or versioned lazy invalidation for frequent priority changes.
- Bound both active work and stale-entry retention.
- Monitor queue age, scheduling delay, stale-entry ratio and compaction cost.

For distributed job schedulers, priority updates require durable state, ownership coordination, retry semantics and potentially lease or fencing mechanisms. A local priority heap alone cannot provide distributed scheduling correctness.

## **9. Interviewer follow-up questions**

**Q: Why does Java PriorityQueue not provide decreaseKey?**

Its public API is a general-purpose queue abstraction and does not expose stable heap handles or element indexes. Efficient decrease-key requires additional indexing or handle management.

**Q: Can calling peek after modifying an element force the heap to reorder?**

No. Peek returns the current root without repairing arbitrary ordering violations elsewhere in the heap.

## **10. Key takeaway**

**PriorityQueue assumes stable comparison keys; reprioritization requires explicit structural updates or a data structure designed for efficient priority changes.**

# **Q048. Why does ArrayDeque reject null while LinkedList permits it?**

## **1. Interview-style answer — 60 seconds**

ArrayDeque prohibits null elements because null is used by deque operations such as poll and peek to indicate an empty collection. Its array-based implementation also uses null references to represent unused storage positions.

LinkedList implements both List and Deque and permits null as a legitimate stored element.

This creates ambiguity when LinkedList is used as a queue: poll returning null can mean either that the queue was empty or that a stored null element was removed.

The Queue API therefore discourages inserting null even into implementations that technically allow it.

In production, I prefer non-null queue entries and represent missing payloads, control messages or termination signals explicitly. That preserves unambiguous queue semantics and makes producer-consumer protocols easier to validate and maintain.

## **2. Gotcha / common misconception**

Both ArrayDeque and LinkedList implement Deque.

That does not imply identical null-handling behavior.

| Implementation        | Null insertion | Empty poll |
| --------------------- | -------------- | ---------- |
| ArrayDeque            | Rejected       | null       |
| LinkedList            | Permitted      | null       |
| PriorityQueue         | Rejected       | null       |
| ConcurrentLinkedQueue | Rejected       | null       |
| ArrayBlockingQueue    | Rejected       | null       |
| LinkedBlockingQueue   | Rejected       | null       |

## **3. Problematic Java code**

```java
import java.util.LinkedList;
import java.util.Queue;

public class NullQueueGotcha {

    public static void main(String[] args) {

        Queue<String> queue =
                new LinkedList<>();

        queue.offer("A");

        queue.offer(null);

        queue.offer("B");

        String value;

        while ((value = queue.poll()) != null) {

            System.out.println(
                    "Processed: " + value
            );
        }

        System.out.println(
                "Remaining: " + queue.size()
        );
    }
}
```

## **4. Expected output or behavior**

```
Processed: A
Remaining: 1
```

The null element is removed, but the consumer interprets it as an empty queue.

Element B remains unprocessed.

This can create silent work loss or indefinitely delayed processing in real applications.

### **ArrayDeque behavior**

```java
var queue =
        new java.util.ArrayDeque<String>();

queue.offer(null);
```

Throws:

```
java.lang.NullPointerException
```

ArrayDeque rejects the ambiguous representation at insertion time.

## **5. Corrected Java code**

### **Solution A: Use non-null queue entries**

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class NonNullQueueSolution {

    public static void main(String[] args) {

        Queue<String> queue =
                new ArrayDeque<>();

        queue.offer("A");

        queue.offer("B");

        String value;

        while ((value = queue.poll()) != null) {

            System.out.println(
                    "Processed: " + value
            );
        }

        System.out.println(
                "Remaining: " + queue.size()
        );
    }
}
```

**Output:**

```
Processed: A
Processed: B
Remaining: 0
```

### **Solution B: Explicit control-message protocol**

```java
import java.util.ArrayDeque;
import java.util.Objects;
import java.util.Queue;

public class ExplicitQueueMessages {

    sealed interface Message
            permits Work, Stop {}

    record Work(String payload)
            implements Message {

        Work {
            Objects.requireNonNull(payload);
        }
    }

    enum Stop implements Message {
        INSTANCE
    }

    public static void main(String[] args) {

        Queue<Message> queue =
                new ArrayDeque<>();

        queue.offer(new Work("A"));

        queue.offer(new Work("B"));

        queue.offer(Stop.INSTANCE);

        Message message;

        while ((message = queue.poll()) != null) {

            if (message == Stop.INSTANCE) {

                System.out.println("Stopping");

                break;
            }

            if (message instanceof Work work) {

                System.out.println(
                        "Processed: "
                                + work.payload()
                );
            }
        }
    }
}
```

**Output:**

```
Processed: A
Processed: B
Stopping
```

This uses Java 17 sealed interfaces and records.

The termination signal is represented explicitly instead of overloading null.

### **Solution C: Java 21 exhaustive pattern matching**

```java
public static void process(Message message) {

    switch (message) {

        case Work work ->
                System.out.println(
                        work.payload()
                );

        case Stop stop ->
                System.out.println("Stopping");
    }
}
```

This fragment uses Java 21 pattern matching for switch with the preceding sealed Message hierarchy.

The caller must still define whether and how processing terminates.

## **6. Why the solution works**

### **Ambiguous null representation**

```mermaid
flowchart TD
    Poll["LinkedList.poll returns null"] --> State{"Actual queue state"}
    State --> Empty["Queue was empty"]
    State --> Removed["Stored null was removed"]
    Empty --> Stop["Consumer stops"]
    Removed --> Stop
    Stop -.->|If a stored null was removed| Skipped["Remaining work may be skipped"]
```

### **Explicit message protocol**

```mermaid
flowchart TD
    Poll["Poll non-null message queue"] --> Value{"Returned value"}
    Value -->|null| Empty["No element available"]
    Value -->|Work| Process["Process payload"]
    Value -->|Stop| Terminate["Execute termination policy"]
```

Each state has a distinct representation.

## **7. Internal implementation and complexity**

### **ArrayDeque storage invariant**

OpenJDK ArrayDeque uses an array containing element references.

Unused positions contain null.

Conceptually:

```java
Object[] elements;

int head;

int tail;
```

A simplified poll operation:

```java
E value = elementAt(elements, head);

if (value != null) {

    elements[head] = null;

    head = increment(head, elements.length);
}

return value;
```

Allowing null as a stored element would conflict with this representation and its empty-state checks.

### **LinkedList representation**

Conceptually:

```java
class Node<E> {

    E item;

    Node<E> next;

    Node<E> previous;
}
```

A node can exist even when its item is null.

LinkedList can distinguish internally between:

```
No node exists
```

and:

```
Node exists with null payload
```

But poll exposes both cases as a null return value.

### **Complexity comparison**

| Operation                   | ArrayDeque     | LinkedList |
| --------------------------- | -------------- | ---------- |
| Add at either end           | Amortized O(1) | O(1)       |
| Remove from either end      | O(1)           | O(1)       |
| Peek                        | O(1)           | O(1)       |
| Search                      | O(N)           | O(N)       |
| Per-element node allocation | No             | Yes        |
| Null payload ambiguity      | Prevented      | Possible   |

### **Poison-pill limitation**

A termination message is not automatically a complete shutdown protocol.

With multiple consumers, one stop message may terminate only one consumer.

A robust shutdown design must coordinate:

- Producer admission closure.
- Outstanding work.
- Number of consumers.
- Ordering of termination messages.
- Interruptions and timeouts.
- Failed or abandoned tasks.

For priority queues, termination messages also require an explicit priority policy.

## **8. Production best practices**

- Prohibit null queue entries at the API boundary.
- Use explicit message types for work, control and termination.
- Prefer structured executor lifecycle management when managing worker pools.
- Avoid interpreting null simultaneously as missing payload, queue emptiness and shutdown.
- Do not use an isEmpty-plus-remove sequence to resolve ambiguity on a concurrent queue.

For Kafka, distinguish application-level missing payloads from protocol-specific null values such as tombstone records in compacted topics.

## **9. Interviewer follow-up questions**

**Q: Can LinkedList.remove distinguish an empty queue from a stored null element?**

Yes. remove throws NoSuchElementException when empty but can return null when removing a stored null element. Nevertheless, storing null in a queue is generally best avoided.

**Q: Why does BlockingQueue prohibit null elements?**

Its non-blocking and timed retrieval operations use null to represent unsuccessful retrieval. Prohibiting null keeps those results unambiguous.

## **10. Key takeaway**

**Null is an important queue control sentinel; explicit non-null messages prevent ambiguous empty-state and payload semantics.**

# **Q049. Why can an unbounded BlockingQueue cause application failure under sustained load?**

## **1. Interview-style answer — 60 seconds**

An unbounded BlockingQueue allows producers to continue submitting work even when consumers cannot process it fast enough.

If the sustained arrival rate exceeds processing capacity, queued work grows continuously. This increases heap consumption, garbage-collection pressure, queue waiting time and eventually timeout or OutOfMemoryError risk.

A common example is ThreadPoolExecutor configured with an unbounded LinkedBlockingQueue. Once core threads are busy, tasks are queued instead of creating additional workers up to maximumPoolSize, making the maximum size ineffective for ordinary saturation.

The solution is bounded admission, appropriately sized workers, explicit rejection policies and end-to-end backpressure.

Queue capacity should be derived from latency objectives, retained-memory budgets and expected burst characteristics. A queue absorbs temporary bursts; it cannot solve a permanent mismatch between incoming demand and downstream processing capacity.

## **2. Gotcha / common misconception**

Developers frequently assume:

> An unbounded queue improves reliability because it never rejects requests.

In reality, it often converts immediate overload rejection into delayed system-wide failure.

### **Typical failure progression**

```mermaid
flowchart TD
    Overload["Arrival rate exceeds processing capacity"] --> Backlog["Queue backlog grows"]
    Backlog --> Wait["Queue waiting time increases"]
    Backlog --> Heap["Retained heap increases"]
    Wait --> Expire["Request deadlines expire"]
    Expire --> Retry["Clients retry"]
    Retry --> Overload
    Heap --> GC["GC pressure increases"]
    GC --> Capacity["Effective processing capacity decreases"]
    Capacity --> Overload
    Heap --> Exhaustion["Possible heap exhaustion"]
    Exhaustion --> Failure["Application instability or failure"]
```

The dangerous feedback loop occurs when retries and GC pressure further increase the capacity mismatch.

## **3. Problematic Java code**

### **Example A: Unbounded executor queue**

```java
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public class UnboundedExecutorGotcha {

    public static void main(String[] args) {

        ThreadPoolExecutor executor =
                new ThreadPoolExecutor(
                        2,
                        20,
                        60,
                        TimeUnit.SECONDS,
                        new LinkedBlockingQueue<>()
                );

        for (int i = 0; i < 100_000; i++) {

            executor.execute(() -> {

                // Represents application work.
                processRequest();
            });
        }

        executor.shutdown();
    }

    static void processRequest() {

        // Business processing.
    }
}
```

The example does not deliberately create a slow downstream operation, so it is not a reproducible memory-exhaustion test.

The configuration is the gotcha: the queue has a default capacity of Integer.MAX_VALUE, and ordinary submission will generally enqueue work after the core threads are busy.

### **Example B: Deterministic executor-sizing demonstration**

```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public class ExecutorQueueSizingGotcha {

    public static void main(String[] args)
            throws InterruptedException {

        var workersStarted =
                new CountDownLatch(2);

        var releaseWorkers =
                new CountDownLatch(1);

        var executor =
                new ThreadPoolExecutor(
                        2,
                        20,
                        60,
                        TimeUnit.SECONDS,
                        new LinkedBlockingQueue<>()
                );

        try {

            for (int i = 0; i < 2; i++) {

                executor.execute(() -> {

                    workersStarted.countDown();

                    try {

                        releaseWorkers.await();

                    } catch (
                            InterruptedException exception
                    ) {

                        Thread.currentThread().interrupt();
                    }
                });
            }

            workersStarted.await();

            for (int i = 0; i < 100; i++) {

                executor.execute(() -> {});
            }

            System.out.println(
                    "Pool size: "
                            + executor.getPoolSize()
            );

            System.out.println(
                    "Queued tasks: "
                            + executor.getQueue().size()
            );

        } finally {

            releaseWorkers.countDown();

            executor.shutdown();

            executor.awaitTermination(
                    5,
                    TimeUnit.SECONDS
            );
        }
    }
}
```

## **4. Expected output or behavior**

**Example B:**

```
Pool size: 2
Queued tasks: 100
```

Even though maximumPoolSize is 20, the pool remains at two workers.

The queue accepts every additional task, so the executor has no ordinary reason to create non-core workers.

CountDownLatch establishes the required coordination without using Thread.sleep as a concurrency proof.

In a real workload, backlog growth and failure timing depend on arrival rates, processing times, retained task sizes, memory limits and retry behavior.

## **5. Corrected Java code**

### **Solution A: Bounded ThreadPoolExecutor with explicit rejection**

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public class BoundedExecutorSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var workersStarted =
                new CountDownLatch(2);

        var releaseWorkers =
                new CountDownLatch(1);

        var executor =
                new ThreadPoolExecutor(
                        2,
                        2,
                        0,
                        TimeUnit.SECONDS,
                        new ArrayBlockingQueue<>(3),
                        new ThreadPoolExecutor.AbortPolicy()
                );

        try {

            for (int i = 0; i < 2; i++) {

                executor.execute(() -> {

                    workersStarted.countDown();

                    try {

                        releaseWorkers.await();

                    } catch (
                            InterruptedException exception
                    ) {

                        Thread.currentThread().interrupt();
                    }
                });
            }

            workersStarted.await();

            int accepted = 0;

            int rejected = 0;

            for (int i = 0; i < 10; i++) {

                try {

                    executor.execute(() -> {});

                    accepted++;

                } catch (
                        RejectedExecutionException exception
                ) {

                    rejected++;
                }
            }

            System.out.println(
                    "Additional accepted: " + accepted
            );

            System.out.println(
                    "Rejected: " + rejected
            );

            System.out.println(
                    "Queue size: "
                            + executor.getQueue().size()
            );

        } finally {

            releaseWorkers.countDown();

            executor.shutdown();

            executor.awaitTermination(
                    5,
                    TimeUnit.SECONDS
            );
        }
    }
}
```

**Expected output:**

```
Additional accepted: 3
Rejected: 7
Queue size: 3
```

The executor admits at most two running tasks and three queued tasks in this configuration.

It fails excess admission explicitly rather than accumulating an effectively unlimited backlog.

### **Solution B: Spring Boot bounded executor**

The following Spring Boot 3.x example uses a bounded worker pool with explicit overload handling.

```java
import java.util.concurrent.ThreadPoolExecutor;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

@Configuration
public class WorkerConfiguration {

    @Bean("orderExecutor")
    public ThreadPoolTaskExecutor orderExecutor() {

        var executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(16);

        executor.setMaxPoolSize(16);

        executor.setQueueCapacity(100);

        executor.setThreadNamePrefix(
                "order-worker-"
        );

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

Spring manages initialization and lifecycle of the bean.

A fixed worker count makes the concurrency limit explicit. The values 16 and 100 are illustrative and must be validated against actual processing capacity and service objectives.

### **HTTP admission handling**

```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.core.task.TaskRejectedException;
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseEntity;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final ThreadPoolTaskExecutor executor;

    private final OrderService orderService;

    public OrderController(
            @Qualifier("orderExecutor")
            ThreadPoolTaskExecutor executor,
            OrderService orderService
    ) {

        this.executor = executor;

        this.orderService = orderService;
    }

    @PostMapping("/{orderId}/process")
    public ResponseEntity<Void> process(
            @PathVariable String orderId
    ) {

        try {

            executor.execute(
                    () -> orderService.process(orderId)
            );

            return ResponseEntity.accepted().build();

        } catch (TaskRejectedException exception) {

            return ResponseEntity
                    .status(503)
                    .header(
                            HttpHeaders.RETRY_AFTER,
                            "1"
                    )
                    .build();
        }
    }
}
```

**Expected HTTP behavior:**

| Condition                          | Response                     |
| ---------------------------------- | ---------------------------- |
| Executor admits work               | HTTP 202 Accepted            |
| Executor rejects due to saturation | HTTP 503 Service Unavailable |
| Executor rejects during shutdown   | HTTP 503 Service Unavailable |

This example assumes an application-defined OrderService and appropriate authentication, authorization and input validation.

**Important durability limitation:** HTTP 202 in this example means accepted into an in-memory executor, not durably committed. A process crash can lose accepted tasks.

For business-critical order processing, persist the job or transactional outbox record before acknowledging durable acceptance.

### **Solution C: Java 21 virtual threads with bounded admission**

Virtual threads reduce the cost of blocking concurrency, but do not eliminate the need for resource limits.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.Semaphore;
import java.util.concurrent.atomic.AtomicBoolean;

public class BoundedVirtualThreadExecutor
        implements AutoCloseable {

    private final ExecutorService executor =
            Executors.newVirtualThreadPerTaskExecutor();

    private final Semaphore permits =
            new Semaphore(100);

    private final AtomicBoolean closed =
            new AtomicBoolean();

    public boolean trySubmit(Runnable task) {

        java.util.Objects.requireNonNull(task);

        if (closed.get()) {

            return false;
        }

        if (!permits.tryAcquire()) {

            return false;
        }

        try {

            executor.execute(() -> {

                try {

                    task.run();

                } finally {

                    permits.release();
                }
            });

            return true;

        } catch (RejectedExecutionException exception) {

            permits.release();

            return false;

        } catch (RuntimeException | Error exception) {

            permits.release();

            throw exception;
        }
    }

    @Override
    public void close() {

        closed.set(true);

        executor.close();
    }
}
```

**Java 21 behavior:**

- Up to 100 admitted tasks can hold permits.
- Additional submissions are rejected immediately.
- Permits are released when tasks complete or submission fails.
- Virtual threads do not bypass downstream capacity limits.

This example uses graceful executor closure, which can wait for running tasks. A production service must also define task deadlines, interruption handling and a bounded shutdown strategy.

## **6. Why the solution works**

### **ThreadPoolExecutor admission algorithm**

```mermaid
flowchart TD
    Submit["Submit task"] --> CoreLimit{"Worker count below core size?"}
    CoreLimit -->|Yes| CoreWorker["Try to create core worker"]
    CoreWorker -->|Success| Execute["Execute task"]
    CoreWorker -->|Failure| QueueCheck{"Executor running and queue accepts task?"}
    CoreLimit -->|No| QueueCheck
    QueueCheck -->|Yes| Recheck["Queue task and recheck executor state"]
    Recheck --> Consume["Worker eventually consumes task"]
    QueueCheck -->|No| MaxLimit{"Worker count below maximum?"}
    MaxLimit -->|Yes| ExtraWorker["Try to create non-core worker"]
    ExtraWorker -->|Success| Execute
    ExtraWorker -->|Failure| Reject["Apply rejection policy"]
    MaxLimit -->|No| Reject
```

This is a simplified representation of the executor's admission logic, including its important queue-before-non-core-worker decision.

### **Bounded producer-consumer architecture**

```mermaid
flowchart LR
    Client["Client"] --> Gateway["API Gateway"]
    Gateway --> Admission["Admission Control"]
    Admission -->|Accepted| Queue["Bounded Work Queue"]
    Admission -->|Rejected| Response["503 or 429 Response"]
    Queue --> Workers["Bounded Worker Pool"]
    Workers --> Downstream["Downstream Dependency"]
    Admission -.-> Metrics["Metrics and Tracing"]
    Queue -.-> Metrics
    Workers -.-> Metrics
```

The admission boundary protects the downstream system instead of allowing unlimited local accumulation.

## **7. Internal implementation and mathematical complexity**

### **7.1 Arrival rate versus processing capacity**

Let:

- λ = incoming task arrival rate.
- μ = effective aggregate processing rate.
- Q(t) = queue backlog at time t.

Under a simplified sustained-overload fluid model:

\\[ \frac{dQ}{dt}=\lambda-\mu \\]

When λ exceeds μ:

\\[ Q(t)=Q(0)+(\lambda-\mu)t \\]

Assume:

```
Incoming rate:      1,200 tasks/second
Processing rate:   1,000 tasks/second
Backlog growth:       200 tasks/second
```

After 60 seconds:

\\[ Q(60)=200\times60=12,000 \\]

After 10 minutes:

\\[ Q(600)=200\times600=120,000 \\]

An unbounded queue cannot stabilize under this sustained mismatch.

### **Theoretical backlog growth**

| Elapsed time | Queued tasks |
| ------------ | ------------ |
| 0 seconds    | 0            |
| 10 seconds   | 2,000        |
| 30 seconds   | 6,000        |
| 60 seconds   | 12,000       |
| 300 seconds  | 60,000       |
| 600 seconds  | 120,000      |

These are modeled values, not measured application results.

### **7.2 Retained-memory growth**

Assume each queued task retains approximately 16 KiB of heap, including its captured payload and associated object graph.

\\[ M\_{queue}=Q\times M\_{task} \\]

For 120,000 tasks:

\\[ 120,000\times16,384 = 1,966,080,000\text{ bytes} \\]

Approximately:

\\[ 1.83\text{ GiB} \\]

This excludes queue-node overhead, active tasks and the rest of the application's heap.

A Runnable may retain substantially more memory than its shallow object size because of captured request bodies, domain objects, buffers or closures.

### **7.3 Little's Law**

For a stable system observed over a sufficiently long period:

\\[ L=\lambda W \\]

Where:

| Symbol | Meaning                               |
| ------ | ------------------------------------- |
| L      | Average number of items in the system |
| λ      | Effective average throughput          |
| W      | Average time spent in the system      |

For the queue alone:

\\[ L_q=\lambda W_q \\]

Assume:

```
Effective throughput:     800 tasks/second
Average queue-wait target: 100 milliseconds
```

Then:

\\[ L_q=800\times0.1=80 \\]

An average backlog of 80 corresponds to an average queue wait of 100 milliseconds under the stable-system assumptions.

**Critical distinction:** Little's Law estimates average relationships. It does not establish a hard queue capacity or guarantee a p99 latency target.

It also cannot be applied as a steady-state formula to a continuously growing, unstable queue.

### **7.4 Worker capacity estimation**

For c workers and average service time S:

\\[ \mu\approx\frac{c}{S} \\]

Assume:

```
Workers:             16
Average service time: 20 ms
```

Then:

\\[ \mu\approx\frac{16}{0.020}=800 \\]

The theoretical capacity is approximately 800 tasks per second.

If arrival rate is 600 tasks per second:

\\[ \rho=\frac{\lambda}{\mu} =\frac{600}{800} =0.75 \\]

The estimated utilization is 75%.

This assumes workers can execute independently without additional bottlenecks. Database connection pools, CPU saturation, locks and external rate limits may reduce actual throughput.

### **7.5 Queue sizing calculator**

The following calculator applies the preceding simplified capacity model. It is not a substitute for load testing or percentile-latency measurement.

### **Queue capacity and overload estimator**

Arrival rate (tasks/s)

Worker count

Mean service time (ms)

Queue capacity

Retained memory per queued task (KiB)

Estimated processing capacity

# **800/s**

Estimated utilization

# **75.0%**

Full-queue drain time

## **125.0 ms**

Queued payload memory

## **1.56 MiB**

Excess arrival rate

## **0.0/s**

Time to fill empty queue

## **No sustained growth**

Assumes constant arrival and processing rates, independent workers and no additional bottlenecks. Full-queue drain time assumes no new arrivals and is not a worst-case latency guarantee.

### **7.6 ArrayBlockingQueue versus LinkedBlockingQueue**

| Property                              | ArrayBlockingQueue    | LinkedBlockingQueue                      |
| ------------------------------------- | --------------------- | ---------------------------------------- |
| Storage                               | Fixed-size array      | Linked nodes                             |
| Capacity                              | Mandatory fixed bound | Optional bound                           |
| Default unbounded-style configuration | No                    | Integer.MAX_VALUE                        |
| Allocation per inserted node          | No                    | Yes                                      |
| OpenJDK coordination                  | One ReentrantLock     | Separate put/take locks and shared count |
| Fairness option                       | Supported             | No equivalent constructor option         |
| FIFO ordering                         | Yes                   | Yes                                      |

ArrayBlockingQueue uses conditions conceptually corresponding to:

```java
Condition notEmpty;

Condition notFull;
```

Producers waiting for capacity and consumers waiting for elements are coordinated through these conditions.

### **7.7 Rejection policies**

| Policy              | Behavior                                         | Production concern                         |
| ------------------- | ------------------------------------------------ | ------------------------------------------ |
| AbortPolicy         | Throws rejection exception                       | Caller must handle overload                |
| CallerRunsPolicy    | Executes in submitting thread when not shut down | Can block event loops or request threads   |
| DiscardPolicy       | Silently drops rejected task                     | Dangerous for business-critical work       |
| DiscardOldestPolicy | Removes queued head and retries submission       | Can silently lose previously accepted work |

CallerRunsPolicy can provide useful feedback in controlled producer workloads, but it is not universally safe backpressure.

For example, running blocking business logic on a Spring WebFlux event-loop thread can damage the responsiveness of unrelated requests.

### **7.8 Java Memory Model and queue publication**

For an immutable task:

```java
record Job(String id, String payload) {}
```

The queue's memory-consistency guarantee safely publishes state initialized before enqueueing.

```mermaid
flowchart LR
    Construct["Producer constructs Job"] -->|Program order| Insert["Successful queue insertion"]
    Insert -->|Happens-before| Access["Consumer accesses Job"]
    Access -->|Program order| Process["Consumer processes Job"]
```

This guarantee does not extend to arbitrary unsynchronized mutations performed after insertion.

## **8. Production best practices**

### **8.1 Distributed admission and backpressure strategy**

| Boundary               | Recommended control                                     |
| ---------------------- | ------------------------------------------------------- |
| API gateway            | Rate limits and request-size limits                     |
| Application admission  | Bounded queue or concurrency semaphore                  |
| Worker execution       | Bounded concurrency                                     |
| Database               | Connection-pool limits and query deadlines              |
| External HTTP services | Timeouts, bulkheads and circuit breakers                |
| Kafka consumers        | Bounded in-flight work and partition-aware pause/resume |
| Retry mechanism        | Bounded attempts, exponential backoff and jitter        |
| Durable processing     | Persistent jobs or transactional outbox                 |

### **8.2 Kafka consumer overload management**

```mermaid
sequenceDiagram
    participant K as Kafka Broker
    participant C as Consumer Poll Loop
    participant Q as Bounded Work Queue
    participant W as Worker Pool
    C->>K: poll records
    K-->>C: Record batch
    C->>Q: Admit work
    opt High watermark reached
        C->>K: Pause affected partitions
    end
    Q->>W: Dispatch bounded work
    Note over K,C: Continue polling for group coordination
    W-->>C: Processing completion
    Note over C: Track contiguous completed offsets
    C->>K: Commit eligible offsets
    opt Low watermark reached
        C->>K: Resume affected partitions
    end
```

Important design constraints:

- KafkaConsumer is not generally thread-safe; consumer API operations should remain coordinated through the consumer thread.
- Pausing partitions does not eliminate the need to continue polling within the applicable group-management requirements.
- Commit only offsets consistent with completed processing.
- Preserve partition ordering where required.
- Handle partition revocation and in-flight work during rebalances.
- Ensure downstream effects are idempotent when at-least-once delivery can cause reprocessing.

A bounded queue alone is not sufficient to establish correct Kafka offset management.

### **8.3 Durable asynchronous processing**

```mermaid
flowchart LR
    Client["Client"] --> API["Order API"]
    API --> Transaction["Database Transaction"]
    subgraph Storage["Transactional Storage"]
        Order["Order Record"]
        Outbox["Outbox Record"]
    end
    Transaction --> Order
    Transaction --> Outbox
    Outbox --> Publisher["Outbox Publisher"]
    Publisher --> Topic["Kafka Topic"]
    Topic --> Workers["Bounded Consumer Workers"]
    Workers --> Service["Downstream Service"]
```

This architecture is appropriate when accepted work must survive process failure.

The outbox publisher and consumer must still handle duplicate publication, retries and idempotent processing.

### **8.4 Overload observability**

| Metric                     | Why it matters                |
| -------------------------- | ----------------------------- |
| Arrival rate               | Incoming demand               |
| Completion rate            | Effective processing capacity |
| Queue depth                | Current backlog               |
| Queue utilization          | Proximity to capacity         |
| Oldest queued task age     | Backlog severity              |
| Queue waiting-time p95/p99 | Latency impact                |
| Active workers             | Worker saturation             |
| Rejected tasks             | Admission pressure            |
| Downstream timeout rate    | Dependency degradation        |
| Retained heap and GC pause | Memory-related overload       |
| Kafka consumer lag         | Distributed backlog           |
| Retry rate                 | Potential load amplification  |

Example PromQL for an application-defined queue utilization metric:

```
app_work_queue_size
/
app_work_queue_capacity
```

Example p99 queue waiting time using histogram instrumentation:

```
histogram_quantile(
  0.99,
  sum by (le) (
    rate(app_queue_wait_seconds_bucket[5m])
  )
)
```

These metric names are illustrative and require corresponding application instrumentation.

### **8.5 Operational response**

When a service is overloaded:

1. Protect the downstream bottleneck through admission control.
2. Reject or defer work according to business criticality.
3. Avoid unbounded retries.
4. Scale workers only when the downstream dependency can support additional concurrency.
5. Validate recovery using completion rate, queue age and latency rather than queue depth alone.

## **9. Interviewer follow-up questions**

**Q: Why does maximumPoolSize become ineffective with an unbounded LinkedBlockingQueue?**

ThreadPoolExecutor ordinarily attempts queue insertion after reaching corePoolSize. Because the unbounded-style queue continues accepting tasks, the executor does not reach the branch that creates additional non-core workers under normal saturation.

**Q: Do Java 21 virtual threads eliminate the need for bounded queues and backpressure?**

No. Virtual threads make blocking concurrency cheaper, but CPU, memory, database connections, downstream quotas and business deadlines remain finite. Admission control is still necessary.

## **10. Key takeaway**

**Queues absorb temporary bursts, not sustained capacity deficits; production reliability requires bounded admission, explicit overload handling and end-to-end backpressure.**

# **Q050. Why can a PriorityQueue comparator produce unexpected processing order for equal priorities?**

## **1. Interview-style answer — 60 seconds**

PriorityQueue guarantees that its head is a least element according to natural ordering or its comparator. However, when multiple elements compare as zero, the queue does not guarantee FIFO ordering among those elements.

Unlike stable sorting algorithms, a binary heap can rearrange equivalent elements during insertion and removal. Therefore, tasks with identical priorities may be processed in an order different from their arrival order.

The usual solution is to extend the comparator with a secondary ordering key, such as a monotonically increasing admission sequence.

In concurrent systems, the sequence must represent the intended ordering boundary, because sequence allocation and queue insertion are not automatically one atomic operation.

Deterministic tie-breaking also does not prevent starvation of lower-priority tasks. Fairness, aging and scheduling quotas are separate policy requirements.

## **2. Gotcha / common misconception**

Consider:

```java
Comparator<Task> comparator =
        Comparator.comparingInt(Task::priority);
```

When two tasks have identical priority:

```java
comparator.compare(taskA, taskB) == 0
```

PriorityQueue does not interpret this as:

```
Process whichever task arrived first.
```

It interprets both elements as equally eligible according to the supplied ordering.

### **Stability comparison**

| Operation or collection | Equal-key behavior                                    |
| ----------------------- | ----------------------------------------------------- |
| List.sort               | Stable sorting                                        |
| Collections.sort        | Stable sorting                                        |
| PriorityQueue           | No FIFO guarantee for ties                            |
| PriorityBlockingQueue   | No FIFO guarantee for ties                            |
| TreeSet                 | Comparator-equivalent element is not added            |
| TreeMap                 | Comparator-equivalent key identifies existing mapping |
| ArrayDeque              | FIFO when used with queue operations                  |

PriorityQueue permits multiple comparator-equivalent elements. TreeSet does not.

## **3. Problematic Java code**

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class EqualPriorityGotcha {

    record Task(
            String id,
            int priority
    ) {}

    public static void main(String[] args) {

        var queue = new PriorityQueue<Task>(
                Comparator.comparingInt(
                        Task::priority
                )
        );

        queue.offer(new Task("A", 10));

        queue.offer(new Task("B", 10));

        queue.offer(new Task("C", 10));

        queue.offer(new Task("D", 10));

        while (!queue.isEmpty()) {

            System.out.println(
                    queue.poll().id()
            );
        }
    }
}
```

## **4. Expected output or behavior**

A representative OpenJDK 17/21 result for this exact insertion sequence is:

```
A
D
C
B
```

The expected FIFO order might have been:

```
A
B
C
D
```

However, FIFO ordering among equal-priority elements is not part of the PriorityQueue contract.

The actual tie order must not be relied upon across implementations or versions.

## **5. Corrected Java code**

### **Solution A: Explicit sequence-based tie-breaking**

```java
import java.util.Comparator;
import java.util.PriorityQueue;

public class StablePriorityQueue {

    record Task(
            String id,
            int priority,
            long sequence
    ) {}

    public static void main(String[] args) {

        Comparator<Task> ordering =
                Comparator
                        .comparingInt(Task::priority)
                        .thenComparingLong(Task::sequence);

        var queue =
                new PriorityQueue<>(ordering);

        long sequence = 0;

        queue.offer(
                new Task("A", 10, sequence++)
        );

        queue.offer(
                new Task("B", 10, sequence++)
        );

        queue.offer(
                new Task("C", 10, sequence++)
        );

        queue.offer(
                new Task("D", 10, sequence++)
        );

        while (!queue.isEmpty()) {

            System.out.println(
                    queue.poll().id()
            );
        }
    }
}
```

**Output:**

```
A
B
C
D
```

The comparator now defines a deterministic ordering for equal-priority tasks.

### **Solution B: Concurrent bounded priority scheduler**

The following implementation coordinates sequence allocation and admission using one lock.

```java
import java.util.Comparator;
import java.util.Objects;
import java.util.PriorityQueue;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class BoundedPriorityScheduler {

    record Task(
            String id,
            int priority,
            long sequence
    ) {}

    private static final Comparator<Task> ORDER =
            Comparator
                    .comparingInt(Task::priority)
                    .thenComparingLong(Task::sequence);

    private final ReentrantLock lock =
            new ReentrantLock();

    private final Condition notEmpty =
            lock.newCondition();

    private final PriorityQueue<Task> queue =
            new PriorityQueue<>(ORDER);

    private final int capacity;

    private long sequence;

    private boolean closed;

    public BoundedPriorityScheduler(int capacity) {

        if (capacity <= 0) {

            throw new IllegalArgumentException(
                    "Capacity must be positive"
            );
        }

        this.capacity = capacity;
    }

    public boolean offer(
            String taskId,
            int priority
    ) {

        Objects.requireNonNull(taskId);

        lock.lock();

        try {

            if (closed || queue.size() >= capacity) {

                return false;
            }

            long next =
                    Math.incrementExact(sequence);

            Task task = new Task(
                    taskId,
                    priority,
                    next
            );

            queue.offer(task);

            sequence = next;

            notEmpty.signal();

            return true;

        } finally {

            lock.unlock();
        }
    }

    public Task take()
            throws InterruptedException {

        lock.lockInterruptibly();

        try {

            while (queue.isEmpty() && !closed) {

                notEmpty.await();
            }

            return queue.poll();

        } finally {

            lock.unlock();
        }
    }

    public void close() {

        lock.lock();

        try {

            closed = true;

            notEmpty.signalAll();

        } finally {

            lock.unlock();
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        var scheduler =
                new BoundedPriorityScheduler(3);

        System.out.println(
                scheduler.offer("A", 10)
        );

        System.out.println(
                scheduler.offer("B", 10)
        );

        System.out.println(
                scheduler.offer("C", 5)
        );

        System.out.println(
                scheduler.offer("D", 10)
        );

        scheduler.close();

        Task task;

        while ((task = scheduler.take()) != null) {

            System.out.println(task.id());
        }
    }
}
```

**Output:**

```
true
true
true
false
C
A
B
```

This scheduler provides:

- Bounded queued-task capacity.
- Priority-based ordering.
- FIFO tie-breaking according to successful admission order.
- Interruptible consumer waiting.
- Graceful admission closure.
- Draining of already accepted tasks after closure.

It does not bound the number of tasks already removed and executing outside the scheduler. That requires a separate worker-concurrency limit.

It also does not provide durable task storage or distributed scheduling guarantees.

### **Solution C: FIFO queues per priority level**

When the priority domain is small and fixed, a separate FIFO queue for each priority level may be simpler than a general-purpose heap.

```java
import java.util.ArrayDeque;
import java.util.EnumMap;
import java.util.Map;

public class PriorityBucketScheduler {

    enum Priority {
        HIGH,
        NORMAL,
        LOW
    }

    private final Map<Priority, ArrayDeque<String>>
            queues = new EnumMap<>(Priority.class);

    public PriorityBucketScheduler() {

        for (Priority priority : Priority.values()) {

            queues.put(
                    priority,
                    new ArrayDeque<>()
            );
        }
    }

    public void offer(
            Priority priority,
            String task
    ) {

        queues.get(priority).offerLast(task);
    }

    public String poll() {

        for (Priority priority : Priority.values()) {

            String task =
                    queues.get(priority).pollFirst();

            if (task != null) {

                return task;
            }
        }

        return null;
    }

    public static void main(String[] args) {

        var scheduler =
                new PriorityBucketScheduler();

        scheduler.offer(Priority.NORMAL, "A");

        scheduler.offer(Priority.HIGH, "B");

        scheduler.offer(Priority.NORMAL, "C");

        scheduler.offer(Priority.LOW, "D");

        String task;

        while ((task = scheduler.poll()) != null) {

            System.out.println(task);
        }
    }
}
```

**Output:**

```
B
A
C
D
```

This example assumes thread confinement. A production version must enforce bounded capacity and coordinate concurrent access.

## **6. Why the solution works**

### **Unstable equal-priority heap**

Consider four equal-priority tasks.

```mermaid
flowchart TD
    A["A: priority 10"] --> B["B: priority 10"]
    A --> C["C: priority 10"]
    B --> D["D: priority 10"]
```

When A is removed, the final element D can move to the root.

Because D compares as equal to its children, it may remain there.

```mermaid
flowchart TD
    D["D: priority 10"] --> B["B: priority 10"]
    D --> C["C: priority 10"]
```

The heap invariant is still satisfied.

The queue has no comparator-based reason to move B ahead of D.

### **Deterministic lexicographic ordering**

With a sequence tie-breaker:

```mermaid
flowchart TD
    Tasks["Compare task X and task Y"] --> Priority["Compare priority"]
    Priority --> Equal{"Priorities equal?"}
    Equal -->|No| Result["Return priority comparison"]
    Equal -->|Yes| Sequence["Compare admission sequence"]
    Sequence --> Precedence["Earlier sequence receives precedence"]
```

For tasks A and B:

\\[ priority(A)=priority(B) \\]

\\[ sequence(A)\<sequence(B) \\]

Therefore:

\\[ compare(A,B)<0 \\]

The heap now has sufficient ordering information to preserve the intended tie-breaking policy.

### **Priority-bucket alternative**

```mermaid
flowchart LR
    Incoming["Incoming Tasks"] --> Router["Priority Router"]
    Router --> High["HIGH FIFO Queue"]
    Router --> Normal["NORMAL FIFO Queue"]
    Router --> Low["LOW FIFO Queue"]
    High --> Scheduler["Scheduler"]
    Normal --> Scheduler
    Low --> Scheduler
    Scheduler --> Workers["Bounded Worker Pool"]
```

FIFO ordering is maintained within each priority bucket.

The scheduler determines how competing priority levels are serviced.

## **7. Internal implementation and mathematical complexity**

### **7.1 Lexicographic comparator**

The scheduling key is:

\\[ K(task)=(priority,sequence) \\]

For tasks A and B:

\\[ A\<B \\]

when either:

\\[ priority(A)\<priority(B) \\]

or:

\\[ priority(A)=priority(B) \land sequence(A)\<sequence(B) \\]

This defines a deterministic ordering provided sequence values are unique and do not overflow.

### **7.2 Sequence allocation is not admission ordering**

A common implementation is:

```java
long sequence =
        counter.getAndIncrement();

queue.offer(
        new Task(id, priority, sequence)
);
```

AtomicLong makes sequence allocation atomic, but it does not make allocation and queue insertion one atomic operation.

Consider this interleaving:

```mermaid
sequenceDiagram
    participant A as Producer 1
    participant S as Atomic Sequence
    participant B as Producer 2
    participant Q as Priority Queue
    participant C as Consumer
    A->>S: Allocate sequence 1
    Note over A: Producer delayed
    B->>S: Allocate sequence 2
    B->>Q: Insert task B with sequence 2
    C->>Q: poll
    Q-->>C: Task B
    A->>Q: Insert task A with sequence 1
```

Task B can be processed before task A because A was not yet admitted when B was retrieved.

An atomic sequence counter alone cannot guarantee ordering by sequence allocation across unavailable tasks.

The corrected bounded scheduler coordinates allocation and insertion under the same lock.

Its ordering guarantee is defined by successful admission, not by the time an external caller first attempted submission.

### **7.3 Sequence overflow**

The maximum signed long value is:

\\[ 2^{63}-1 \\]

Approximately:

\\[ 9.22\times10^{18} \\]

At one million sequence allocations per second, reaching that limit from zero would take roughly 292,000 years.

Overflow is practically unlikely for many process-local schedulers, but correctness should not depend on silently wrapping the counter.

```java
sequence = Math.incrementExact(sequence);
```

fails explicitly rather than reversing signed sequence ordering.

Distributed sequence generation has additional concerns involving restarts, ownership and coordination.

### **7.4 Complexity comparison**

Let N represent queued tasks and P represent priority levels.

| Operation              | Binary heap        | Priority buckets             |
| ---------------------- | ------------------ | ---------------------------- |
| Insert                 | O(log N) heap work | Amortized O(1)               |
| Peek highest priority  | O(1)               | O(P) with linear bucket scan |
| Poll                   | O(log N)           | O(P) with linear bucket scan |
| FIFO tie-breaking      | Secondary sequence | Natural within each bucket   |
| Arbitrary task removal | O(N)               | Generally O(N)               |
| Storage                | O(N)               | O(N + P)                     |

For a small fixed P, bucket scanning can be treated as constant-time relative to N.

An additional non-empty-bucket bit mask can optimize selection for suitable finite priority domains.

### **7.5 Priority ordering does not imply fairness**

Suppose:

```
High-priority arrival rate: 1,000 tasks/s
Total processing capacity: 1,000 tasks/s
Low-priority arrival rate:     10 tasks/s
```

Under strict priority scheduling, high-priority tasks can consume all processing capacity.

Low-priority tasks may experience indefinite starvation.

### **Scheduling policy comparison**

| Policy                    | Advantage                        | Trade-off                                          |
| ------------------------- | -------------------------------- | -------------------------------------------------- |
| Strict priority           | Predictable precedence           | Starvation risk                                    |
| Priority plus FIFO        | Deterministic ties               | Starvation still possible                          |
| Weighted round-robin      | Allocates service across classes | Less strict priority                               |
| Aging                     | Improves waiting-task precedence | Requires explicit reprioritization                 |
| Deadline-based scheduling | Aligns work with deadlines       | Requires accurate deadline semantics               |
| Reserved capacity         | Protects critical classes        | Can reduce utilization if not shared appropriately |

### **Aging gotcha**

An apparently convenient comparator is:

```java
Comparator<Task> comparator =
        Comparator.comparingLong(
                task -> effectivePriority(
                        task,
                        System.nanoTime()
                )
        );
```

If the aging calculation changes relative task ordering over time, the heap can become invalid without structural modification.

Time-dependent comparison logic should not be introduced into a heap without a mechanism to maintain the ordering invariant.

Safer approaches include explicit promotion between priority buckets, periodic heap rebuilding or a scheduling structure designed for dynamic priorities.

### **7.6 Java Memory Model considerations**

The bounded scheduler uses ReentrantLock.

An unlock operation happens-before a subsequent successful lock operation on the same lock.

```mermaid
flowchart LR
    AcquireProducer["Producer acquires lock"] --> Insert["Allocate sequence and insert immutable task"]
    Insert --> Release["Producer unlocks"]
    Release -->|Happens-before| AcquireConsumer["Consumer acquires same lock"]
    AcquireConsumer --> Poll["Consumer polls task"]
    Poll --> Observe["Consumer observes initialized task state"]
```

Condition.await releases the associated lock while waiting and reacquires it before returning.

The while loop around await is necessary to handle spurious wakeups and changes in the queue condition before the consumer reacquires the lock.

## **8. Production best practices**

### **Scheduling requirements should be explicit**

| Requirement          | Design consideration                                        |
| -------------------- | ----------------------------------------------------------- |
| Priority direction   | Define whether lower or higher number means higher priority |
| Equal-priority order | Use admission sequence or another explicit tie-breaker      |
| Fairness             | Define starvation prevention                                |
| Capacity             | Bound queued and executing work separately                  |
| Cancellation         | Define task removal and cancellation semantics              |
| Deadlines            | Reject or expire work that can no longer meet its objective |
| Retry                | Define whether retries retain original priority             |
| Durability           | Persist accepted critical work                              |
| Multi-tenancy        | Enforce tenant quotas and isolation                         |
| Distributed ordering | Define the scope of ordering and ownership                  |

### **Distributed scheduling architecture**

```mermaid
flowchart LR
    Clients["Clients"] --> Admission["Admission and Tenant Quotas"]
    Admission --> Store["Durable Job Store"]
    Store --> High["High Priority Work"]
    Store --> Normal["Normal Priority Work"]
    Store --> Low["Low Priority Work"]
    High --> Schedule["Fair Scheduling Policy"]
    Normal --> Schedule
    Low --> Schedule
    Schedule --> Workers["Bounded Worker Concurrency"]
    Workers --> Execution["Idempotent Business Execution"]
    Execution --> Completion["Result and Completion State"]
```

For distributed execution, distinguish the following ordering boundaries:

- Submission order.
- Durable acceptance order.
- Dispatch order.
- Execution start order.
- Execution completion order.

These are not automatically equivalent.

Even if a priority queue dispatches A before B, multiple workers may complete B before A.

Kafka similarly guarantees ordering within a partition, not a universal total order across all partitions.

## **9. Interviewer follow-up questions**

**Q: Does PriorityBlockingQueue guarantee FIFO processing for equal-priority tasks?**

No. It provides thread-safe priority-queue operations but does not guarantee tie ordering. Its documentation discusses secondary sequence-based ordering as a way to define FIFO ties.

**Q: Does adding a sequence tie-breaker solve starvation?**

No. It only defines the order among tasks with equal primary priority. Preventing starvation across priority levels requires a separate fairness or scheduling policy.

## **10. Key takeaway**

**PriorityQueue does not provide stable ordering for equal priorities; deterministic scheduling requires explicit tie-breakers, coordinated admission and an independently defined fairness policy.**

# **Batch 5 — Consolidated interview revision guide**

## **1. Rapid-fire interview answers**

| ID   | Topic                   | One-line interview answer                                                                              |
| ---- | ----------------------- | ------------------------------------------------------------------------------------------------------ |
| Q041 | TreeSet null handling   | Null support depends on the configured ordering and collection contract.                               |
| Q042 | EnumSet                 | EnumSet represents membership through ordinal-indexed bit vectors rather than hash-table nodes.        |
| Q043 | Set equality            | Incompatible element-equivalence rules can violate equality symmetry and hash-code consistency.        |
| Q044 | Queue operations        | Exception-oriented and special-value-oriented methods encode different empty/full-state policies.      |
| Q045 | ArrayDeque versus Stack | ArrayDeque provides a cleaner deque abstraction and efficient thread-confined LIFO operations.         |
| Q046 | PriorityQueue iteration | A binary heap maintains parent-child ordering, not globally sorted iteration.                          |
| Q047 | Mutable priorities      | Changing comparison fields does not automatically restore the heap invariant.                          |
| Q048 | Null queue elements     | Null payloads conflict with the empty-state sentinel used by poll and peek.                            |
| Q049 | Unbounded queues        | Sustained arrival rates above processing capacity create growing backlog, latency and memory pressure. |
| Q050 | Equal priorities        | PriorityQueue requires explicit tie-breakers for deterministic ordering among equivalent priorities.   |

## **2. Queue and Deque API cheat sheet**

### **Queue operations**

| Intent       | Method  | Empty/full behavior                          |
| ------------ | ------- | -------------------------------------------- |
| Insert       | add     | Throws on ordinary capacity rejection        |
| Insert       | offer   | Returns false on ordinary capacity rejection |
| Remove head  | remove  | Throws when empty                            |
| Remove head  | poll    | Returns null when empty                      |
| Inspect head | element | Throws when empty                            |
| Inspect head | peek    | Returns null when empty                      |

### **Deque operations**

| Intent                      | First end   | Last end   |
| --------------------------- | ----------- | ---------- |
| Insert, exception-oriented  | addFirst    | addLast    |
| Insert, special value       | offerFirst  | offerLast  |
| Remove, exception-oriented  | removeFirst | removeLast |
| Remove, special value       | pollFirst   | pollLast   |
| Inspect, exception-oriented | getFirst    | getLast    |
| Inspect, special value      | peekFirst   | peekLast   |

### **Stack-to-Deque migration**

| Legacy Stack | Deque equivalent                                       |
| ------------ | ------------------------------------------------------ |
| push         | push or addFirst                                       |
| pop          | pop or removeFirst                                     |
| peek         | peekFirst, or getFirst for exception-oriented behavior |
| empty        | isEmpty                                                |
| search       | No direct equivalent with identical semantics          |

Note that Stack.peek throws EmptyStackException when empty, whereas Deque.peek returns null.

## **3. Queue implementation selection matrix**

| Implementation        | Ordering       | Thread-safe | Capacity policy     | Primary use case                    |
| --------------------- | -------------- | ----------- | ------------------- | ----------------------------------- |
| ArrayDeque            | FIFO/LIFO      | No          | Resizable           | Local queues and stacks             |
| LinkedList            | FIFO/LIFO      | No          | Resizable           | Combined list/deque requirements    |
| PriorityQueue         | Priority       | No          | Resizable           | Local priority scheduling           |
| ConcurrentLinkedQueue | FIFO           | Yes         | Unbounded           | Concurrent non-blocking queue       |
| ConcurrentLinkedDeque | Double-ended   | Yes         | Unbounded           | Concurrent deque operations         |
| ArrayBlockingQueue    | FIFO           | Yes         | Fixed bound         | Bounded producer-consumer workloads |
| LinkedBlockingQueue   | FIFO           | Yes         | Optional bound      | Concurrent worker queues            |
| LinkedBlockingDeque   | Double-ended   | Yes         | Optional bound      | Bounded concurrent deque            |
| PriorityBlockingQueue | Priority       | Yes         | Unbounded           | Concurrent priority scheduling      |
| DelayQueue            | Delay-based    | Yes         | Unbounded           | Delayed task availability           |
| SynchronousQueue      | Direct handoff | Yes         | No storage capacity | Producer-consumer rendezvous        |

### **Important capacity gotcha**

The initial capacity passed to PriorityBlockingQueue is not a maximum capacity.

```java
new java.util.concurrent.PriorityBlockingQueue<>(100);
```

This creates a queue with an initial capacity hint, not a queue bounded to 100 elements.

Similarly, PriorityQueue's initial capacity is not a hard admission limit.

## **4. Complexity cheat sheet**

| Operation                | ArrayDeque     | LinkedList   | PriorityQueue      | TreeSet                       |
| ------------------------ | -------------- | ------------ | ------------------ | ----------------------------- |
| Insert                   | Amortized O(1) | O(1) at ends | O(log N) heap work | O(log N)                      |
| Remove head/minimum      | O(1)           | O(1) at ends | O(log N)           | O(log N)                      |
| Peek head/minimum        | O(1)           | O(1)         | O(1)               | O(log N) worst case           |
| Search arbitrary element | O(N)           | O(N)         | O(N)               | O(log N)                      |
| Remove arbitrary element | O(N)           | O(N)         | O(N)               | O(log N)                      |
| Full iteration           | O(N)           | O(N)         | O(N)               | O(N)                          |
| Sorted iteration         | No             | No           | No                 | Yes                           |
| Duplicate elements       | Yes            | Yes          | Yes                | No, by comparison equivalence |

These costs assume constant-time element comparisons and exclude synchronization or blocking delays.

## **5. Queue selection decision tree**

```mermaid
flowchart TD
    Select["Select Queue or Deque"] --> Concurrent{"Concurrent access required?"}
    Concurrent -->|No| Priority{"Priority ordering required?"}
    Priority -->|Yes| PQ["PriorityQueue"]
    Priority -->|No| AD["ArrayDeque"]
    Concurrent -->|Yes| ConcurrentPriority{"Priority ordering required?"}
    ConcurrentPriority -->|Yes| Capacity{"Hard capacity limit required?"}
    Capacity -->|Yes| BoundedPriority["Bounded priority scheduler"]
    Capacity -->|No| PBQ["PriorityBlockingQueue"]
    ConcurrentPriority -->|No| Blocking{"Blocking operations required?"}
    Blocking -->|No| NonblockingDeque{"Double-ended operations?"}
    NonblockingDeque -->|Yes| CLD["ConcurrentLinkedDeque"]
    NonblockingDeque -->|No| CLQ["ConcurrentLinkedQueue"]
    Blocking -->|Yes| Handoff{"Direct handoff required?"}
    Handoff -->|Yes| SQ["SynchronousQueue"]
    Handoff -->|No| BlockingDeque{"Double-ended operations?"}
    BlockingDeque -->|Yes| LBD["Bounded LinkedBlockingDeque"]
    BlockingDeque -->|No| ArrayStorage{"Fixed array storage preferred?"}
    ArrayStorage -->|Yes| ABQ["ArrayBlockingQueue"]
    ArrayStorage -->|No| LBQ["Bounded LinkedBlockingQueue"]
```

## **6. Principal Engineer production failure-mode matrix**

| Failure mode                         | Root cause                          | Business impact                      | Mitigation                           |
| ------------------------------------ | ----------------------------------- | ------------------------------------ | ------------------------------------ |
| Unexpected NullPointerException      | Unsupported null element            | Failed processing                    | Explicit validation                  |
| Asymmetric collection equality       | Incompatible equivalence rules      | Incorrect deduplication              | Consistent domain identity           |
| Excessive permission-set allocation  | General-purpose set for enum domain | Heap overhead                        | EnumSet                              |
| Empty-queue exception                | Wrong retrieval operation           | Unnecessary request failure          | poll or take                         |
| Compound queue race                  | isEmpty followed by remove          | Intermittent failures                | Single atomic queue operation        |
| Incorrect sorted output              | Iterating PriorityQueue             | Incorrect report or processing order | Poll or sort snapshot                |
| Priority inversion in heap           | Mutable comparison fields           | Incorrect scheduling                 | Immutable entries and reindexing     |
| Premature consumer termination       | Null payload ambiguity              | Unprocessed work                     | Explicit message protocol            |
| Executor never scales past core size | Unbounded work queue                | Excessive backlog                    | Bounded queue configuration          |
| Heap exhaustion                      | Unbounded task retention            | Application failure                  | Admission and memory limits          |
| Retry amplification                  | Uncontrolled retries                | Cascading overload                   | Backoff, jitter and retry budgets    |
| Unstable equal-priority order        | Missing tie-breaker                 | Non-deterministic processing         | Admission sequence                   |
| Low-priority starvation              | Strict priority scheduling          | SLA violation                        | Aging, quotas or weighted scheduling |
| Lost accepted tasks                  | In-memory-only asynchronous work    | Business data loss                   | Durable acceptance and idempotency   |

## **7. Queue capacity engineering formulas**

| Formula                                | Purpose                                                                |
| -------------------------------------- | ---------------------------------------------------------------------- |
| \\(\mu\approx c/S\\)                   | Estimate aggregate worker processing capacity                          |
| \\(\rho=\lambda/\mu\\)                 | Estimate utilization                                                   |
| \\(Q(t)=Q(0)+(\lambda-\mu)t\\)         | Model sustained overload backlog                                       |
| \\(L=\lambda W\\)                      | Little's Law for stable systems                                        |
| \\(L_q=\lambda W_q\\)                  | Relate average queue backlog to average queue waiting time             |
| \\(M=Q\times M\_{task}\\)              | Estimate retained queued-task memory                                   |
| \\(T\_{fill}\approx C/(\lambda-\mu)\\) | Estimate time to fill an initially empty queue under constant overload |

The final formula applies when arrival rate exceeds processing capacity and C represents available queue capacity.

These equations are capacity-planning models. They do not replace empirical measurements, burst analysis, tail-latency testing or downstream bottleneck analysis.

## **8. Java version compatibility**

| Feature                                  | Introduced |
| ---------------------------------------- | ---------- |
| Stack                                    | Java 1.0   |
| LinkedList                               | Java 1.2   |
| Queue                                    | Java 5     |
| PriorityQueue                            | Java 5     |
| EnumSet                                  | Java 5     |
| BlockingQueue                            | Java 5     |
| ThreadPoolExecutor                       | Java 5     |
| Semaphore                                | Java 5     |
| CountDownLatch                           | Java 5     |
| Deque                                    | Java 6     |
| ArrayDeque                               | Java 6     |
| BlockingDeque                            | Java 6     |
| Comparator.nullsFirst/nullsLast          | Java 8     |
| Comparator.thenComparingLong             | Java 8     |
| Math.incrementExact                      | Java 8     |
| Records, finalized                       | Java 16    |
| Sealed classes and interfaces, finalized | Java 17    |
| Virtual threads, finalized               | Java 21    |
| Pattern matching for switch, finalized   | Java 21    |
| Sequenced Collections                    | Java 21    |

# **Authoritative technical references**

## **1. Java SE 17/21 API documentation**

| Official reference                                                                                                                                                     | Relevant questions           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [TreeSet — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html?utm_source=chatgpt.com)                                        | Q041, Q043                   |
| [Comparator — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html?utm_source=chatgpt.com)                                  | Q041, Q043, Q046, Q047, Q050 |
| [EnumSet — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumSet.html?utm_source=chatgpt.com)                                        | Q042                         |
| [Enum — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html?utm_source=chatgpt.com)                                              | Q042                         |
| [Set — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html?utm_source=chatgpt.com)                                                | Q042, Q043                   |
| [AbstractSet — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/AbstractSet.html?utm_source=chatgpt.com)                                | Q043                         |
| [Queue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html?utm_source=chatgpt.com)                                            | Q044, Q048                   |
| [Deque — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html?utm_source=chatgpt.com)                                            | Q044, Q045, Q048             |
| [ArrayDeque — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayDeque.html?utm_source=chatgpt.com)                                  | Q045, Q048                   |
| [ArrayDeque — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html?utm_source=chatgpt.com)                                  | Q045, Q048                   |
| [Stack — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html?utm_source=chatgpt.com)                                            | Q045                         |
| [LinkedList — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html?utm_source=chatgpt.com)                                  | Q045, Q048                   |
| [PriorityQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html?utm_source=chatgpt.com)                            | Q046, Q047, Q050             |
| [BlockingQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)                 | Q044, Q048, Q049             |
| [ArrayBlockingQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ArrayBlockingQueue.html?utm_source=chatgpt.com)       | Q049                         |
| [LinkedBlockingQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/LinkedBlockingQueue.html?utm_source=chatgpt.com)     | Q049                         |
| [ThreadPoolExecutor — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html?utm_source=chatgpt.com)       | Q049                         |
| [PriorityBlockingQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/PriorityBlockingQueue.html?utm_source=chatgpt.com) | Q047, Q049, Q050             |
| [Semaphore — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html?utm_source=chatgpt.com)                         | Q049                         |
| [ReentrantLock — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html?utm_source=chatgpt.com)           | Q050                         |
| [Condition — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html?utm_source=chatgpt.com)                   | Q050                         |

## **2. OpenJDK implementation source — Java 21 GA**

| Source file                                                                                                                                                                      | Implementation focus                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| [TreeMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/TreeMap.java?utm_source=chatgpt.com)                                        | Comparison and null validation           |
| [EnumSet.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/EnumSet.java?utm_source=chatgpt.com)                                        | Representation selection                 |
| [RegularEnumSet.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/RegularEnumSet.java?utm_source=chatgpt.com)                          | Single-word bit vector                   |
| [JumboEnumSet.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/JumboEnumSet.java?utm_source=chatgpt.com)                              | Multi-word bit vector                    |
| [AbstractSet.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/AbstractSet.java?utm_source=chatgpt.com)                                | Set equality and hashing                 |
| [ArrayDeque.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/ArrayDeque.java?utm_source=chatgpt.com)                                  | Circular array representation            |
| [LinkedList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/LinkedList.java?utm_source=chatgpt.com)                                  | Linked-node representation               |
| [PriorityQueue.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/PriorityQueue.java?utm_source=chatgpt.com)                            | Heapify, sift-up and sift-down           |
| [ArrayBlockingQueue.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ArrayBlockingQueue.java?utm_source=chatgpt.com)       | Bounded array and condition coordination |
| [LinkedBlockingQueue.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/LinkedBlockingQueue.java?utm_source=chatgpt.com)     | Linked queue and lock coordination       |
| [ThreadPoolExecutor.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java?utm_source=chatgpt.com)       | Worker admission and rejection           |
| [PriorityBlockingQueue.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/PriorityBlockingQueue.java?utm_source=chatgpt.com) | Concurrent heap coordination             |

## **3. Java Language Specification and JEPs**

| Reference                                                                                                                                     | Subject                               |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| [JLS §4.2.2 — Integer Operations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.2.2)             | Integer arithmetic and overflow       |
| [JLS §8.9 — Enum Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.9)                       | Enum semantics                        |
| [JLS §15.19 — Shift Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.19)               | Bit-vector operations                 |
| [JLS §15.22.1 — Integer Bitwise Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.22.1) | Membership and set algebra            |
| [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)        | Queue publication and synchronization |
| [JEP 395 — Records](https://openjdk.org/jeps/395?utm_source=chatgpt.com)                                                                      | Immutable-style queue entries         |
| [JEP 409 — Sealed Classes](https://openjdk.org/jeps/409?utm_source=chatgpt.com)                                                               | Explicit message protocols            |
| [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444?utm_source=chatgpt.com)                                                              | Java 21 concurrency                   |
| [JEP 441 — Pattern Matching for switch](https://openjdk.org/jeps/441?utm_source=chatgpt.com)                                                  | Exhaustive message processing         |
| [JEP 431 — Sequenced Collections](https://openjdk.org/jeps/431?utm_source=chatgpt.com)                                                        | Reversed collection views             |

## **4. Spring, distributed systems and reliability references**

| Reference                                                                                                                                                                                       | Subject                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [Spring Framework — Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html?utm_source=chatgpt.com)                                        | Executor configuration and lifecycle                       |
| [ThreadPoolTaskExecutor Javadoc](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.html?utm_source=chatgpt.com) | Queue capacity and task rejection                          |
| [Spring Boot — Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html?utm_source=chatgpt.com)                                  | Boot executor integration                                  |
| [Apache Kafka Documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com)                                                                                                    | Consumer polling, partition ordering and offset management |
| [AWS Builders' Library — Avoiding Insurmountable Queue Backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/?utm_source=chatgpt.com)                        | Distributed backlog management                             |
| [Google SRE — Handling Overload](https://sre.google/sre-book/handling-overload/?utm_source=chatgpt.com)                                                                                         | Admission control and overload protection                  |
| [Google SRE — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/?utm_source=chatgpt.com)                                                                 | Retry amplification and failure containment                |
| [Little, J. D. C. — A Proof for the Queuing Formula L = λW](https://doi.org/10.1287/opre.9.3.383?utm_source=chatgpt.com)                                                                        | Mathematical foundation of Little's Law                    |
| [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)                                                                                                                            | JVM performance benchmarking                               |

# **Difficulty distribution reconciliation**

## **Batch 5 difficulty breakdown**

| Difficulty   | Questions                          | Count  |
| ------------ | ---------------------------------- | ------ |
| Intermediate | Q044, Q045, Q046                   | 3      |
| Advanced     | Q041, Q042, Q047, Q048, Q049, Q050 | 6      |
| Expert       | Q043                               | 1      |
| **Total**    | **Q041–Q050**                      | **10** |

### **Master-index accounting correction**

A recount of the original 100-question index reveals that the earlier difficulty reconciliation was off by one advanced/expert classification.

To preserve the required final distribution without changing any question wording or numbering:

| Question                                           | Original | Reconciled   |
| -------------------------------------------------- | -------- | ------------ |
| Q068 — ConcurrentLinkedQueue.size and flow control | Expert   | Advanced     |
| Q086 — Unbounded wildcard versus List of Object    | Advanced | Intermediate |
| Q094 — Runtime generic class and type erasure      | Expert   | Advanced     |

The Q086 and Q094 adjustments preserve the earlier decisions. Q068 is the additional accounting correction.

Its classification as advanced does not reduce the required technical depth of its eventual answer.

| Difficulty   | Original index | Reconciled index |
| ------------ | -------------- | ---------------- |
| Intermediate | 24             | 25               |
| Advanced     | 49             | 50               |
| Expert       | 27             | 25               |
| **Total**    | **100**        | **100**          |

# **Master index progress**

Completed questions

# **50 / 100**

# **50%**

| Category                                  | Completed | Total   | Status           |
| ----------------------------------------- | --------- | ------- | ---------------- |
| Collection fundamentals and API contracts | 8         | 8       | Complete         |
| List internals and gotchas                | 10        | 10      | Complete         |
| HashMap and map internals                 | 15        | 15      | Complete         |
| Set, sorting and comparators              | 10        | 10      | Complete         |
| Queue, Deque and PriorityQueue            | 7         | 7       | Complete         |
| Iterators and Spliterators                | 0         | 8       | Pending          |
| Concurrent collections                    | 0         | 12      | Pending          |
| Immutable collections and views           | 0         | 7       | Pending          |
| Generics fundamentals                     | 0         | 8       | Pending          |
| Wildcards, PECS and variance              | 0         | 8       | Pending          |
| Type erasure and advanced generics        | 0         | 7       | Pending          |
| **Total**                                 | **50**    | **100** | **50% complete** |

## **Batch 5 quality gates and verification**

| Acceptance criterion                      | Status                  |
| ----------------------------------------- | ----------------------- |
| Original Q041–Q050 numbering              | Preserved               |
| Ten mandatory sections per question       | Included                |
| 60-second interview answers               | 10 included             |
| Problematic Java examples                 | Included                |
| Corrected Java 17/21 examples             | Included                |
| Expected outputs and behavior             | Included                |
| EnumSet bit-vector mathematics            | Included                |
| Set equality contract analysis            | Included                |
| ArrayDeque circular-array internals       | Included                |
| Binary heap mathematics                   | Included                |
| Mutable priority analysis                 | Included                |
| Deterministic scheduling and tie-breaking | Included                |
| BlockingQueue and executor admission      | Included                |
| Little's Law and capacity modeling        | Included                |
| Backpressure and overload management      | Included                |
| Spring Boot and Kafka examples            | Included                |
| Java Memory Model analysis                | Included where relevant |
| Editable fenced Mermaid diagrams          | Included                |
| Interviewer follow-up questions           | 20 included             |
| Authoritative reference links             | Included                |
| Difficulty distribution                   | Reconciled to 25/50/25  |
| Java compilation and execution            | Not performed           |
| Live reference verification               | Not performed           |
| JMH or load-test execution                | Not performed           |

**Verification limitations and design decisions:** All Java outputs and implementation-specific examples have been derived analytically rather than compiled or executed. The Spring Boot examples are integration-oriented snippets, not a complete deployable application. Worker counts, queue capacities, retry intervals and memory estimates are illustrative assumptions requiring workload validation. OpenJDK implementation details are distinguished from public API contracts. Reference links have not been independently retrieved during this response.

# **Next batch — Q051–Q060**

Batch 6 covers iterator contracts, structural modification, fail-fast behavior, Spliterator characteristics, stream interference and the introduction to concurrent collections.

| ID   | Interview question                                                                                | Difficulty   |
| ---- | ------------------------------------------------------------------------------------------------- | ------------ |
| Q051 | Why can ConcurrentModificationException occur in single-threaded code?                            | Intermediate |
| Q052 | Why can an iterator fail to detect an illegal collection modification?                            | Advanced     |
| Q053 | Why does ArrayList.set not normally invalidate an iterator while add does?                        | Advanced     |
| Q054 | Why can Iterator.remove throw IllegalStateException?                                              | Intermediate |
| Q055 | How can ListIterator safely insert, replace and remove elements during traversal?                 | Advanced     |
| Q056 | Why do snapshot and weakly consistent iterators return different results under concurrent writes? | Expert       |
| Q057 | How can incorrect Spliterator characteristics produce incorrect stream results?                   | Expert       |
| Q058 | Why is modifying a stream's source during traversal unsafe?                                       | Advanced     |
| Q059 | Why does ConcurrentHashMap reject null keys and values?                                           | Intermediate |
| Q060 | Why is containsKey followed by put unsafe even with ConcurrentHashMap?                            | Advanced     |

### **Upcoming technical deep dive**

The next batch will examine `modCount`, `expectedModCount`, cursor state, iterator removal contracts, best-effort fail-fast detection, CopyOnWriteArrayList snapshots, weakly consistent iteration, Spliterator splitting and characteristics, stream non-interference, ConcurrentHashMap null semantics, check-then-act races and atomic compound operations.

Continue — Batch 6: Q051–Q060&#x20;