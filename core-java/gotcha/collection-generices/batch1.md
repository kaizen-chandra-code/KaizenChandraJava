# **Top 100 Java Collections & Generics Interview Gotcha Questions**

**Senior | Staff | Principal Software Engineer | Technical Lead | Solution Architect**

Java 17 and Java 21 · JVM Internals · Type Safety · Concurrency · Performance Engineering · Production Best Practices

This interview preparation series focuses on understanding why Java behaves the way it does, rather than memorizing API definitions. Each detailed question includes a 60-second interview answer, problematic code, corrected code, expected behavior, implementation details, production recommendations, and interviewer follow-ups.

# **Part 1: Master index**

## **Category and difficulty distribution**

Questions

# **100**

Categories

# **11**

Code examples

# **200+**

Collection fundamentals

8

List internals

10

HashMap and Map internals

15

Set and Comparator

10

Queue and Deque

7

Iterators and Spliterators

8

Concurrent collections

12

Immutable collections

7

Generics fundamentals

8

Wildcards and PECS

8

Type erasure and advanced generics

7

**Difficulty distribution**

Intermediate: 25Advanced: 50Expert: 25

Difficulty abbreviations: **I** — Intermediate, **A** — Advanced, **E** — Expert.

## **Category 1: Collection fundamentals and API contracts**

| # | Interview question                                                                                           | Level | Primary gotcha            | Java |
| - | ------------------------------------------------------------------------------------------------------------ | ----- | ------------------------- | ---- |
| 1 | Why is Map not a subtype of Collection, and how can its entries be processed using collection algorithms?    | I     | Interface contracts       | 8+   |
| 2 | Why can a Collection reference not guarantee indexed access or mutability?                                   | I     | Abstraction limitations   | 8+   |
| 3 | Why does a method accepting Iterable not necessarily accept collection-specific operations?                  | I     | Iterable vs Collection    | 8+   |
| 4 | Why does insertion order not imply sorted order?                                                             | I     | Ordering contracts        | 8+   |
| 5 | Why can a List and Set containing identical elements never be equal under their standard equality contracts? | I     | Equality semantics        | 8+   |
| 6 | Why can a valid Collection operation throw UnsupportedOperationException?                                    | A     | Optional operations       | 8+   |
| 7 | Why can replacing one collection implementation with another introduce NullPointerException?                 | A     | Null policies             | 8+   |
| 8 | Why can default collection methods introduce partial updates or concurrency problems?                        | A     | Default method guarantees | 8+   |

## **Category 2: List internals and gotchas**

| #  | Interview question                                                                | Level | Primary gotcha               | Java |
| -- | --------------------------------------------------------------------------------- | ----- | ---------------------------- | ---- |
| 9  | Why does ArrayList initial capacity not allow immediate indexed insertion?        | I     | Capacity vs size             | 8+   |
| 10 | Why does remove(1) on a List of Integer remove the wrong element?                 | I     | Overload resolution          | 8+   |
| 11 | Why does Arrays.asList allow set but reject add and remove?                       | I     | Fixed-size backed list       | 8+   |
| 12 | Why does Arrays.asList on an int array produce a list containing one element?     | I     | Primitive arrays and varargs | 8+   |
| 13 | Why can List.of reject elements accepted by ArrayList?                            | I     | Nulls and mutability         | 9+   |
| 14 | Why can modifying a parent list invalidate its subList?                           | A     | Backed views                 | 8+   |
| 15 | Why is ArrayList insertion amortized O(1), but an individual append may be O(n)?  | A     | Dynamic resizing             | 8+   |
| 16 | Why is LinkedList often slower than ArrayList despite O(1) node insertion?        | A     | Traversal and locality       | 8+   |
| 17 | How can ignoring RandomAccess turn a linear algorithm into a quadratic algorithm? | A     | Indexed traversal            | 8+   |
| 18 | Why does copying a list not isolate its mutable elements?                         | A     | Shallow copying              | 8+   |

## **Category 3: HashMap, hashing and Map internals**

| #  | Interview question                                                                                                 | Level | Primary gotcha               | Java |
| -- | ------------------------------------------------------------------------------------------------------------------ | ----- | ---------------------------- | ---- |
| 19 | Why can equal objects become separate HashMap keys?                                                                | I     | equals/hashCode contract     | 8+   |
| 20 | Why can a HashMap key become unreachable after mutation?                                                           | I     | Mutable keys                 | 8+   |
| 21 | Why does HashMap.get returning null not prove the key is absent?                                                   | I     | Null ambiguity               | 8+   |
| 22 | How does HashMap calculate bucket indexes, and why does it spread hash bits?                                       | A     | Power-of-two capacity        | 8+   |
| 23 | Why does HashMap resize before reaching its bucket capacity?                                                       | A     | Load factor                  | 8+   |
| 24 | Why can an oversized HashMap degrade iteration performance?                                                        | A     | Capacity-dependent traversal | 8+   |
| 25 | Why does computeIfAbsent repeatedly execute when its mapping function returns null?                                | A     | Null computation result      | 8+   |
| 26 | How do putIfAbsent, compute, and merge differ when null values are involved?                                       | A     | Map update semantics         | 8+   |
| 27 | Why does removing an element from keySet modify the original map?                                                  | A     | Backed map views             | 8+   |
| 28 | Why can reading a LinkedHashMap modify its iteration order and affect an LRU cache?                                | A     | Access-order mutation        | 8+   |
| 29 | Why does IdentityHashMap treat logically equal objects as different keys?                                          | A     | Reference identity           | 8+   |
| 30 | Why can WeakHashMap entries disappear unexpectedly or fail to disappear?                                           | E     | Reachability and GC          | 8+   |
| 31 | Why does EnumMap outperform general-purpose maps in suitable workloads, and how does Map.of handle duplicate keys? | A     | Specialized map contracts    | 9+   |
| 32 | Why does a HashMap bucket not always become a tree after eight collisions?                                         | E     | Treeification thresholds     | 8+   |
| 33 | Why can recursive or interfering updates inside map computation functions fail?                                    | E     | Reentrant modification       | 8+   |

## **Category 4: Set, sorting and Comparator gotchas**

| #  | Interview question                                                                      | Level | Primary gotcha            | Java |
| -- | --------------------------------------------------------------------------------------- | ----- | ------------------------- | ---- |
| 34 | Why can HashSet contain logically duplicate domain objects?                             | I     | Equality implementation   | 8+   |
| 35 | Why does BigDecimal behave differently in HashSet and TreeSet?                          | I     | equals vs compareTo       | 8+   |
| 36 | Why can TreeSet silently discard distinct objects?                                      | A     | Comparator equivalence    | 8+   |
| 37 | Why is subtraction unsafe inside an integer comparator?                                 | I     | Integer overflow          | 8+   |
| 38 | Why can mutating an element break HashSet or TreeSet lookup?                            | A     | Mutable set elements      | 8+   |
| 39 | Why can sorting fail with a comparator contract violation?                              | E     | Transitivity              | 8+   |
| 40 | Why does TreeMap replace a value even when its new key is not equal to an existing key? | A     | Comparison-based identity | 8+   |
| 41 | Why does TreeSet sometimes accept null and sometimes reject it?                         | A     | Comparator null handling  | 8+   |
| 42 | Why is EnumSet often more memory-efficient than HashSet?                                | A     | Bit-vector representation | 8+   |
| 43 | Why can equality become asymmetric between sets using incompatible equivalence rules?   | E     | Set contract violation    | 8+   |

## **Category 5: Queue, Deque and PriorityQueue**

| #  | Interview question                                                                           | Level | Primary gotcha           | Java |
| -- | -------------------------------------------------------------------------------------------- | ----- | ------------------------ | ---- |
| 44 | Why do remove, poll, element and peek behave differently on an empty queue?                  | I     | Exception vs sentinel    | 8+   |
| 45 | Why should ArrayDeque generally replace Stack for LIFO processing?                           | I     | Legacy synchronization   | 8+   |
| 46 | Why does PriorityQueue iteration not return sorted elements?                                 | I     | Heap ordering            | 8+   |
| 47 | Why does changing an object's priority not reorder PriorityQueue?                            | A     | Heap invariant           | 8+   |
| 48 | Why does ArrayDeque reject null while LinkedList permits it?                                 | A     | Queue sentinel semantics | 8+   |
| 49 | Why can an unbounded BlockingQueue cause application failure under sustained load?           | A     | Missing backpressure     | 8+   |
| 50 | Why can a PriorityQueue comparator produce unexpected processing order for equal priorities? | A     | Unstable tie ordering    | 8+   |

## **Category 6: Iterators, Spliterators and structural modification**

| #  | Interview question                                                                                | Level | Primary gotcha                | Java |
| -- | ------------------------------------------------------------------------------------------------- | ----- | ----------------------------- | ---- |
| 51 | Why can ConcurrentModificationException occur in single-threaded code?                            | I     | Structural modification       | 8+   |
| 52 | Why can an iterator fail to detect an illegal collection modification?                            | A     | Best-effort fail-fast         | 8+   |
| 53 | Why does ArrayList.set not normally invalidate an iterator while add does?                        | A     | Structural vs nonstructural   | 8+   |
| 54 | Why can Iterator.remove throw IllegalStateException?                                              | I     | Iterator state contract       | 8+   |
| 55 | How can ListIterator safely insert, replace and remove elements during traversal?                 | A     | Cursor semantics              | 8+   |
| 56 | Why do snapshot and weakly consistent iterators return different results under concurrent writes? | E     | Iteration consistency         | 8+   |
| 57 | How can incorrect Spliterator characteristics produce incorrect stream results?                   | E     | Stream optimization contracts | 8+   |
| 58 | Why is modifying a stream's source during traversal unsafe?                                       | A     | Non-interference              | 8+   |

## **Category 7: Concurrent collections and thread safety**

| #  | Interview question                                                                                     | Level | Primary gotcha                   | Java |
| -- | ------------------------------------------------------------------------------------------------------ | ----- | -------------------------------- | ---- |
| 59 | Why does ConcurrentHashMap reject null keys and values?                                                | I     | Concurrent absence semantics     | 8+   |
| 60 | Why is containsKey followed by put unsafe even with ConcurrentHashMap?                                 | A     | Check-then-act race              | 8+   |
| 61 | How does modern ConcurrentHashMap achieve concurrency without segment-based locking?                   | E     | CAS and bin synchronization      | 8+   |
| 62 | Why does ConcurrentHashMap.computeIfAbsent not guarantee exactly-once business execution?              | E     | Atomic mapping scope             | 8+   |
| 63 | Why does storing ArrayList inside ConcurrentHashMap not make the list thread-safe?                     | A     | Mutable value safety             | 8+   |
| 64 | Why can ConcurrentHashMap with LongAdder still produce an inconsistent aggregate snapshot?             | E     | Non-atomic aggregation           | 8+   |
| 65 | Why must synchronized collections be externally synchronized during iteration?                         | A     | Synchronization scope            | 8+   |
| 66 | Why can compound operations on Collections.synchronizedMap still race?                                 | A     | Multi-operation atomicity        | 8+   |
| 67 | Why can CopyOnWriteArrayList cause excessive allocation and retain old elements?                       | A     | Write amplification              | 8+   |
| 68 | Why is ConcurrentLinkedQueue.size unsuitable for frequent flow-control decisions?                      | E     | Traversal and concurrent changes | 8+   |
| 69 | Why can BlockingQueue consumers observe inconsistent state when objects are mutated after publication? | E     | Happens-before boundaries        | 8+   |
| 70 | Why is ConcurrentSkipListMap not a drop-in replacement for ConcurrentHashMap in every workload?        | E     | Ordering and concurrency costs   | 8+   |

## **Category 8: Immutable collections, views and defensive copying**

| #  | Interview question                                                                   | Level | Primary gotcha             | Java |
| -- | ------------------------------------------------------------------------------------ | ----- | -------------------------- | ---- |
| 71 | Why does Collections.unmodifiableList reflect changes in its backing list?           | I     | Read-only view             | 8+   |
| 72 | Why does List.copyOf not guarantee deep immutability?                                | A     | Mutable element references | 10+  |
| 73 | Why can List.copyOf return the original collection instance?                         | A     | Copy identity assumptions  | 10+  |
| 74 | Why can returning a private collection from a getter violate encapsulation?          | A     | Reference aliasing         | 8+   |
| 75 | Why does an unmodifiable collection not automatically guarantee safe publication?    | E     | Java Memory Model          | 8+   |
| 76 | Why can Stream.toList behave differently from Collectors.toList?                     | A     | Mutability guarantees      | 16+  |
| 77 | Why can modifying a Java 21 reversed collection view modify the original collection? | A     | Sequenced views            | 21+  |

## **Category 9: Generics fundamentals and type safety**

| #  | Interview question                                                                        | Level | Primary gotcha          | Java |
| -- | ----------------------------------------------------------------------------------------- | ----- | ----------------------- | ---- |
| 78 | Why is List of String not a subtype of List of Object?                                    | I     | Generic invariance      | 8+   |
| 79 | Why can raw types cause ClassCastException far from the original mistake?                 | A     | Heap pollution          | 8+   |
| 80 | Why can a static method not directly use its class's generic type parameter?              | A     | Static generic context  | 8+   |
| 81 | Why can generic type inference fail even when the intended type appears obvious?          | E     | Inference constraints   | 8+   |
| 82 | Why must a class bound appear first in a multiple-bound type parameter?                   | A     | Intersection type rules | 8+   |
| 83 | Why can generic method overloading select an unexpected method?                           | E     | Overload resolution     | 8+   |
| 84 | Why can an unchecked cast to a parameterized collection succeed initially but fail later? | E     | Erased runtime checks   | 8+   |
| 85 | How can a generic constructor declare type parameters independent of its class?           | A     | Type parameter scope    | 8+   |

## **Category 10: Wildcards, PECS and variance**

| #  | Interview question                                                                                 | Level | Primary gotcha                 | Java |
| -- | -------------------------------------------------------------------------------------------------- | ----- | ------------------------------ | ---- |
| 86 | Why can List of unknown type accept more list types than List of Object?                           | A     | Existential types              | 8+   |
| 87 | Why can an upper-bounded wildcard list be read but not safely accept arbitrary non-null elements?  | A     | Unknown concrete subtype       | 8+   |
| 88 | Why does reading from a lower-bounded wildcard list normally return Object?                        | A     | Lower-bound semantics          | 8+   |
| 89 | How does PECS enable a type-safe generic copy API?                                                 | A     | Producer and consumer variance | 8+   |
| 90 | Why can writing an element back into the same wildcard list fail to compile?                       | E     | Wildcard capture               | 8+   |
| 91 | When should an API use a named type parameter instead of a wildcard?                               | E     | Type relationships             | 8+   |
| 92 | Why does Collections.copy fail when the destination has sufficient capacity but insufficient size? | A     | Copy contract and PECS         | 8+   |
| 93 | Why can nested wildcards make a generic API unexpectedly restrictive?                              | E     | Nested invariance              | 8+   |

## **Category 11: Type erasure and advanced generics**

| #   | Interview question                                                                                         | Level | Primary gotcha                    | Java |
| --- | ---------------------------------------------------------------------------------------------------------- | ----- | --------------------------------- | ---- |
| 94  | Why do differently parameterized instances share the same runtime class, and how do bounds affect erasure? | E     | Type erasure                      | 8+   |
| 95  | Why does the Java compiler generate synthetic bridge methods?                                              | E     | Erased polymorphism               | 8+   |
| 96  | Why can Java create an array of unbounded wildcard lists but not an array of parameterized String lists?   | E     | Reifiable types                   | 8+   |
| 97  | Why does @SafeVarargs not make an unsafe generic varargs method safe?                                      | E     | Array aliasing and heap pollution | 8+   |
| 98  | Why can two generic method overloads produce the same erased signature?                                    | E     | Signature clash                   | 8+   |
| 99  | Why are some parameterized instanceof checks and generic exception declarations illegal?                   | E     | Runtime type restrictions         | 8+   |
| 100 | How do type tokens recover generic type metadata, and where do they fail?                                  | E     | Reflective type information       | 8+   |

# **Part 2: Batch 1 — Questions 1–10**

**Batch 1 of 10**

Questions 1–10

Collection fundamentals, API contracts and List internals

# **Q1. Why is Map not a subtype of Collection, and how can its entries be processed using collection algorithms?**

### **1. Interview-style answer — 60 seconds**

The Collection interface represents a group of individual elements, whereas Map represents associations between keys and values. Their fundamental contracts are different. For example, Collection.add accepts one element, while Map.put accepts a key-value pair and may replace an existing mapping.

Making Map extend Collection would introduce ambiguous semantics around adding, removing, iterating, and checking membership.

Instead, Java provides three collection views: keySet, values, and entrySet. These expose keys, values, and key-value entries through standard collection interfaces.

An important gotcha is that these views are generally backed by the original map. Removing an entry through a supported view operation also removes the corresponding mapping. Use defensive copies when independent collection ownership is required.

### **2. Gotcha / common misconception**

Developers assume every Java Collections Framework data structure implements Collection.

Map belongs to the Collections Framework but does not extend the Collection interface.

```mermaid
classDiagram
    class Iterable {
        <<interface>>
        +iterator()
    }
    class Collection {
        <<interface>>
        +add()
        +remove()
        +contains()
    }
    class List {
        <<interface>>
    }
    class Set {
        <<interface>>
    }
    class Queue {
        <<interface>>
    }
    class Map {
        <<interface>>
        +put()
        +get()
        +keySet()
        +values()
        +entrySet()
    }
    Iterable <|-- Collection
    Collection <|-- List
    Collection <|-- Set
    Collection <|-- Queue
    Map ..> Set : keySet and entrySet
    Map ..> Collection : values
```

### **3. Problematic Java code**

```java
import java.util.Collection;
import java.util.HashMap;
import java.util.Map;

public class MapGotcha {

    public static void main(String[] args) {

        Map<String, Integer> inventory = new HashMap<>();

        inventory.put("Laptop", 10);
        inventory.put("Monitor", 20);

        // Compilation error
        Collection<?> collection = inventory;

        System.out.println(collection.size());
    }
}
```

### **4. Expected behavior**

Compilation failure:

```
Map<String, Integer> cannot be converted
to Collection<?>
```

The exact compiler diagnostic may vary.

### **5. Corrected Java code**

```java
import java.util.Collection;
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

public class MapSolution {

    public static void main(String[] args) {

        Map<String, Integer> inventory = new HashMap<>();

        inventory.put("Laptop", 10);
        inventory.put("Monitor", 20);

        Set<String> keys = inventory.keySet();

        Collection<Integer> values = inventory.values();

        Set<Map.Entry<String, Integer>> entries =
                inventory.entrySet();

        int total = values.stream()
                .mapToInt(Integer::intValue)
                .sum();

        System.out.println("Keys: " + keys.size());
        System.out.println("Entries: " + entries.size());
        System.out.println("Total inventory: " + total);
    }
}
```

**Output:**

```
Keys: 2
Entries: 2
Total inventory: 30
```

### **6. Why the solution works**

Map exposes collection-compatible views without violating its key-value association contract.

| Map operation | Return type      | Semantics                    |
| ------------- | ---------------- | ---------------------------- |
| keySet()      | Set of K         | Unique keys                  |
| values()      | Collection of V  | Potentially duplicate values |
| entrySet()    | Set of Map.Entry | Key-value mappings           |

The values view is not a Set because multiple keys may map to equal values.

### **7. Internal implementation and complexity**

For OpenJDK HashMap:

- Creating or retrieving collection views does not require copying all entries.
- Traversing a view takes O(n + c), where n is the number of mappings and c is the table capacity.
- Key lookup is expected O(1) under suitable hash distribution.
- Views share the underlying map's storage.

### **8. Production best practices**

Use Map when the domain represents key-based associations rather than individual elements. Prefer entrySet when both keys and values are required, and create independent copies when passing collection data across ownership boundaries.

```java
var independentKeys = new java.util.HashSet<>(
        inventory.keySet()
);
```

### **9. Interviewer follow-up questions**

**Q: Why does Map.values return Collection rather than Set?**

Because duplicate values are allowed, while keys must be unique according to the map's key-equivalence rules.

**Q: Can removing an element from keySet modify the original map?**

Yes. For a mutable HashMap, removing a key through its keySet view removes the corresponding mapping.

### **10. Key takeaway**

**Map models associations; Collection models individual elements. Collection views bridge the two abstractions.**

# **Q2. Why can a Collection reference not guarantee indexed access or mutability?**

### **1. Interview-style answer — 60 seconds**

Collection is a general-purpose abstraction representing a group of elements. It does not guarantee indexed access, ordering, duplicate handling, or support for mutation. Those characteristics depend on the specific subinterface and implementation.

For example, ArrayList supports indexed access, while HashSet does not. Similarly, both a mutable ArrayList and an unmodifiable collection can be assigned to a Collection reference.

A common mistake is accepting Collection in a method and then casting it to List or assuming add will always succeed. That violates the method's declared contract and can cause runtime exceptions.

The correct approach is to declare the narrowest interface that expresses the required behavior and explicitly document mutation requirements. If independent mutable storage is needed, create a defensive copy.

### **2. Gotcha / common misconception**

A Collection reference does not guarantee that its runtime object is a List or that it supports mutation.

### **3. Problematic Java code**

```java
import java.util.Collection;
import java.util.HashSet;
import java.util.List;

public class CollectionGotcha {

    static String first(Collection<String> items) {

        // Unsafe assumption
        return ((List<String>) items).get(0);
    }

    public static void main(String[] args) {

        Collection<String> items =
                new HashSet<>(List.of("Java", "Go"));

        System.out.println(first(items));
    }
}
```

### **4. Expected behavior**

```
java.lang.ClassCastException
```

HashSet cannot be cast to List.

### **5. Corrected Java code**

```java
import java.util.Collection;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.NoSuchElementException;

public class CollectionSolution {

    static String firstEncountered(
            Collection<String> items) {

        var iterator = items.iterator();

        if (!iterator.hasNext()) {
            throw new NoSuchElementException(
                    "Collection is empty"
            );
        }

        return iterator.next();
    }

    static String firstByIndex(List<String> items) {

        if (items.isEmpty()) {
            throw new NoSuchElementException(
                    "List is empty"
            );
        }

        return items.get(0);
    }

    public static void main(String[] args) {

        var items = new LinkedHashSet<>(
                List.of("Java", "Go")
        );

        System.out.println(firstEncountered(items));

        System.out.println(
                firstByIndex(List.of("Java", "Go"))
        );
    }
}
```

**Output:**

```
Java
Java
```

### **6. Why the solution works**

The first method uses only operations guaranteed by Collection. The second explicitly requires List because positional access is part of its contract.

For collections without a defined encounter order, `firstEncountered()` returns an arbitrary encountered element rather than a meaningful business-defined first element.

### **7. Internal implementation and complexity**

| Operation               | ArrayList | LinkedList      | HashSet                |
| ----------------------- | --------- | --------------- | ---------------------- |
| Indexed get             | O(1)      | O(n) worst case | Unsupported            |
| contains                | O(n)      | O(n)            | Expected O(1)          |
| Defined encounter order | Yes       | Yes             | No                     |
| Iterator creation       | O(1)      | O(1)            | May scan empty buckets |

Complexities refer to typical OpenJDK implementations.

### **8. Production best practices**

Choose method parameter types based on actual requirements.

```java
void process(Iterable<String> items) {}

void validate(Collection<String> items) {}

void processByIndex(List<String> items) {}

void deduplicate(Set<String> items) {}
```

Avoid unnecessarily requiring ArrayList or HashSet as method parameters.

### **9. Interviewer follow-up questions**

**Q: Does accepting List guarantee that add is supported?**

No. List mutation operations can be optional. An unmodifiable or fixed-size list may reject them.

**Q: What Java 21 interface expresses first and last element access?**

SequencedCollection provides a defined encounter order and operations such as getFirst, getLast, and reversed. Its mutation operations can still be optional.

### **10. Key takeaway**

**Program against the interface that guarantees the behavior you need, not the implementation you expect.**

# **Q3. Why does a method accepting Iterable not necessarily accept collection-specific operations?**

### **1. Interview-style answer — 60 seconds**

Iterable is a traversal abstraction, while Collection represents a group of elements with additional operations such as size, contains, and isEmpty. Every Collection is Iterable, but not every Iterable is a Collection.

An Iterable may represent lazily generated values, database-backed traversal, a custom sequence, or even a source that does not support repeated traversal. Therefore, its size may be unknown or expensive to calculate.

Casting Iterable to Collection introduces an invalid assumption about the runtime implementation. If a method only needs traversal, accepting Iterable is more flexible and avoids unnecessary materialization.

If size or membership is genuinely required, accept Collection explicitly. For lazy or potentially unbounded sources, process elements incrementally rather than collecting everything into memory.

### **2. Gotcha / common misconception**

Developers frequently assume that any object usable in an enhanced for-loop is a Collection.

Iterable only provides a traversal contract; it does not require size or membership operations.

### **3. Problematic Java code**

```java
import java.util.Collection;
import java.util.List;

public class IterableGotcha {

    static int count(Iterable<String> source) {

        return ((Collection<?>) source).size();
    }

    public static void main(String[] args) {

        Iterable<String> source =
                () -> List.of("Java", "Go").iterator();

        System.out.println(count(source));
    }
}
```

### **4. Expected behavior**

```
java.lang.ClassCastException
```

The lambda implements Iterable, not Collection.

### **5. Corrected Java code**

```java
import java.util.Collection;
import java.util.List;

public class IterableSolution {

    static long count(Iterable<?> source) {

        if (source instanceof Collection<?> collection) {
            return collection.size();
        }

        long count = 0;

        for (Object ignored : source) {
            count++;
        }

        return count;
    }

    public static void main(String[] args) {

        Iterable<String> source =
                () -> List.of("Java", "Go").iterator();

        System.out.println(count(source));
    }
}
```

**Output:**

```
2
```

### **6. Why the solution works**

The implementation checks whether the source supports Collection operations before using size.

Otherwise, it falls back to traversal through the Iterable contract.

The pattern-matching `instanceof` syntax used here became final in Java 16.

### **7. Internal implementation and complexity**

```mermaid
flowchart TD
    start["Receive Iterable"] --> collection{"Implements Collection?"}
    collection -->|Yes| size["Call size()"]
    size --> result["Return count"]
    collection -->|No| iterator["Obtain iterator"]
    iterator --> more{"More elements?"}
    more -->|Yes| increment["Consume element and increment count"]
    increment --> more
    more -->|No| result
```

| Approach                     | Time | Additional space |
| ---------------------------- | ---- | ---------------- |
| ArrayList.size()             | O(1) | O(1)             |
| Generic Iterable traversal   | O(n) | O(1)             |
| Materializing into ArrayList | O(n) | O(n)             |

Collection.size is not universally guaranteed to be O(1). For example, ConcurrentLinkedQueue.size requires traversal.

### **8. Production best practices**

Accept Iterable when traversal is sufficient. Avoid materializing large data sources solely to count or process them. Explicitly document whether an API consumes its input, requires repeated traversal, or assumes a finite source.

### **9. Interviewer follow-up questions**

**Q: Can an Iterable represent an infinite sequence?**

Yes. A custom Iterable may generate elements indefinitely, so counting every element may never terminate.

**Q: Does implementing Iterable automatically enable stream operations?**

No. Iterable provides spliterator(), which can be passed to StreamSupport.stream() to create a stream.

### **10. Key takeaway**

**Iterable guarantees traversal, not size, storage, finiteness, or repeatability.**

# **Q4. Why does insertion order not imply sorted order?**

### **1. Interview-style answer — 60 seconds**

Insertion order describes the sequence in which elements were added, whereas sorted order describes their arrangement according to natural ordering or a Comparator.

LinkedHashSet preserves insertion order but does not automatically sort elements. TreeSet maintains sorted order using its comparison rules. HashSet provides no encounter-order guarantee.

A common production mistake is using LinkedHashSet or LinkedHashMap and assuming the resulting data is sorted because iteration is predictable. This can produce incorrect reports, pagination, ranking, or processing sequences.

The appropriate implementation depends on the business requirement. Use LinkedHashSet for deterministic insertion-order deduplication, TreeSet for continuously sorted unique elements, or sort a List when ordering is only required at a particular processing boundary.

### **2. Gotcha / common misconception**

Predictable iteration order is not necessarily ascending, descending, or comparator-defined order.

Input sequence

**30**

**10**

**20**

**10**

LinkedHashSet — insertion order

**30**

**10**

**20**

TreeSet — natural sorted order

**10**

**20**

**30**

HashSet — no guaranteed encounter order

### **3. Problematic Java code**

```java
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class OrderingGotcha {

    public static void main(String[] args) {

        Set<Integer> priorities =
                new LinkedHashSet<>(
                        List.of(30, 10, 20, 10)
                );

        // Incorrect assumption: values are sorted
        System.out.println(priorities);
    }
}
```

### **4. Expected output**

```
[30, 10, 20]
```

Duplicates are removed, but the values are not sorted.

### **5. Corrected Java code**

```java
import java.util.List;
import java.util.NavigableSet;
import java.util.TreeSet;

public class OrderingSolution {

    public static void main(String[] args) {

        NavigableSet<Integer> priorities =
                new TreeSet<>(
                        List.of(30, 10, 20, 10)
                );

        System.out.println(priorities);

        System.out.println(
                "Lowest: " + priorities.first()
        );

        System.out.println(
                "Highest: " + priorities.last()
        );
    }
}
```

**Output:**

```
[10, 20, 30]
Lowest: 10
Highest: 30
```

### **6. Why the solution works**

TreeSet uses a NavigableMap internally and determines ordering through natural comparison or a supplied Comparator.

LinkedHashSet instead maintains linked encounter-order information alongside its hash-based storage.

### **7. Internal implementation and complexity**

| Characteristic | HashSet         | LinkedHashSet               | TreeSet        |
| -------------- | --------------- | --------------------------- | -------------- |
| Data structure | Hash table      | Hash table + linked entries | Red-black tree |
| Add            | Expected O(1)   | Expected O(1)               | O(log n)       |
| Contains       | Expected O(1)   | Expected O(1)               | O(log n)       |
| Remove         | Expected O(1)   | Expected O(1)               | O(log n)       |
| Iteration      | O(n + capacity) | O(n)                        | O(n)           |
| Order          | Unspecified     | Insertion by default        | Sorted         |
| Range queries  | No              | No                          | Yes            |

### **8. Production best practices**

Select the collection according to business ordering requirements. Avoid relying on observed HashSet iteration order. For database pagination, explicitly define ordering at the database query level rather than sorting individual pages in memory.

### **9. Interviewer follow-up questions**

**Q: Does TreeSet use equals to determine duplicates?**

TreeSet uses natural comparison or its Comparator. A comparison result of zero identifies equivalent elements for set operations.

**Q: Can LinkedHashSet encounter order be explicitly changed in Java 21?**

Yes. SequencedSet operations such as addFirst and addLast can reposition existing elements in a LinkedHashSet.

### **10. Key takeaway**

**Insertion order preserves history; sorted order enforces a comparison rule.**

# **Q5. Why can a List and Set containing identical elements never be equal under their standard equality contracts?**

### **1. Interview-style answer — 60 seconds**

List and Set define different equality contracts. Two lists are equal when both are lists, contain the same number of elements, and have corresponding equal elements in the same order.

Two sets are equal when both are sets, have the same size, and contain equivalent members, regardless of encounter order, assuming implementations obey the Set contract.

Therefore, a List and Set containing the same values are not equal. Comparing them directly does not express content equivalence across collection types.

The correct solution depends on the domain requirement. Convert both to sets if only unique membership matters, compare lists if order and multiplicity matter, or use frequency maps when duplicates matter but order does not.

### **2. Gotcha / common misconception**

Developers assume that Collection.equals performs a universal content comparison.

In reality, equality semantics depend on the collection abstraction.

### **3. Problematic Java code**

```java
import java.util.List;
import java.util.Set;

public class EqualityGotcha {

    public static void main(String[] args) {

        List<String> expected =
                List.of("READ", "WRITE");

        Set<String> actual =
                Set.of("READ", "WRITE");

        System.out.println(expected.equals(actual));

        System.out.println(actual.equals(expected));
    }
}
```

### **4. Expected output**

```
false
false
```

### **5. Corrected Java code**

```java
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class EqualitySolution {

    public static void main(String[] args) {

        List<String> expected =
                List.of("READ", "WRITE");

        Set<String> actual =
                Set.of("READ", "WRITE");

        boolean sameMembership =
                new HashSet<>(expected).equals(actual);

        System.out.println(sameMembership);
    }
}
```

**Output:**

```
true
```

### **6. Why the solution works**

Converting the List to a Set aligns the comparison with the intended business semantics: unique permission membership.

However, this conversion deliberately discards duplicate counts and encounter order.

For order-independent comparison that preserves duplicate counts, use frequency maps.

```java
import java.util.Collection;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

class FrequencyComparison {

    static <T> Map<T, Long> frequencies(
            Collection<T> values) {

        return values.stream()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()
                ));
    }
}
```

This implementation assumes non-null elements.

### **7. Internal implementation and complexity**

| Comparison             | Order matters | Duplicates matter |
| ---------------------- | ------------- | ----------------- |
| List.equals            | Yes           | Yes               |
| Set.equals             | No            | No                |
| Frequency-map equality | No            | Yes               |

For lists of sizes n and m, building two hash-based frequency maps and comparing them typically requires expected O(n + m) time and O(k) additional space, where k represents the total number of distinct elements stored.

### **8. Production best practices**

Use explicit equality semantics in authorization checks, reconciliation logic, event deduplication, and automated tests. Do not convert to Set if duplicate records represent meaningful business information.

### **9. Interviewer follow-up questions**

**Q: Are ArrayList and LinkedList equal if their elements match in the same order?**

Yes. Both implement List and follow the same equality contract.

**Q: Are HashSet and LinkedHashSet equal if they contain the same elements?**

Yes, assuming their elements obey the equality and hashing contracts. Encounter order does not affect Set equality.

### **10. Key takeaway**

**Choose the equality contract that matches the business meaning of the data.**

# **Q6. Why can a valid Collection operation throw UnsupportedOperationException?**

### **1. Interview-style answer — 60 seconds**

Java collection interfaces define several mutation methods as optional operations. An implementation can expose add, remove, or clear through its interface while legitimately rejecting those operations with UnsupportedOperationException.

For example, List.of creates an unmodifiable list, Arrays.asList creates a fixed-size list backed by an array, and ArrayList supports structural modifications.

The compiler checks whether a method exists on the declared interface, not whether the runtime collection supports that operation.

A production failure commonly occurs when a service receives a List and assumes it owns mutable storage. The appropriate solution is to document mutation requirements, avoid modifying caller-owned collections, or create a mutable defensive copy before making changes. Catching UnsupportedOperationException should not be the normal mutation strategy.

### **2. Gotcha / common misconception**

A method being available at compile time does not imply that the operation is supported by every implementation.

### **3. Problematic Java code**

```java
import java.util.List;

public class OptionalOperationGotcha {

    static void appendRole(List<String> roles) {

        roles.add("ADMIN");
    }

    public static void main(String[] args) {

        List<String> roles = List.of("USER");

        appendRole(roles);
    }
}
```

### **4. Expected behavior**

```
java.lang.UnsupportedOperationException
```

The list returned by List.of does not support mutation.

### **5. Corrected Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class OptionalOperationSolution {

    static List<String> appendRole(
            List<String> roles) {

        List<String> updated =
                new ArrayList<>(roles);

        updated.add("ADMIN");

        return List.copyOf(updated);
    }

    public static void main(String[] args) {

        List<String> original = List.of("USER");

        List<String> updated = appendRole(original);

        System.out.println(original);
        System.out.println(updated);
    }
}
```

**Output:**

```
[USER]
[USER, ADMIN]
```

### **6. Why the solution works**

The method creates its own mutable working collection, performs the update, and returns an unmodifiable result.

It does not depend on the mutability of the caller's collection.

The example assumes role values are non-null because List.copyOf rejects null elements.

### **7. Internal implementation and complexity**

| Implementation               | add | set | remove | Reflects backing changes    |
| ---------------------------- | --- | --- | ------ | --------------------------- |
| ArrayList                    | Yes | Yes | Yes    | Not applicable              |
| Arrays.asList                | No  | Yes | No     | Yes                         |
| List.of                      | No  | No  | No     | No backing input collection |
| List.copyOf                  | No  | No  | No     | No structural changes       |
| Collections.unmodifiableList | No  | No  | No     | Yes                         |

The corrected implementation requires O(n) time and O(n) additional space for a list containing n elements.

### **8. Production best practices**

- Make ownership and mutation requirements explicit in service contracts.
- Use mutable working copies for local transformations.
- Return unmodifiable snapshots when consumers should not change the result.

### **9. Interviewer follow-up questions**

**Q: Can we reliably check whether a List is mutable using a standard isMutable method?**

No. Java does not expose a universal collection mutability inspection method.

**Q: Does an unsupported optional operation always throw an exception when it would have no effect?**

Not universally. Some collection contracts allow implementations to throw or do nothing for unsupported operations that would otherwise have no effect.

### **10. Key takeaway**

**Interface availability is a compile-time guarantee; operation support is an implementation contract.**

# **Q7. Why can replacing one collection implementation with another introduce NullPointerException?**

### **1. Interview-style answer — 60 seconds**

Java collection interfaces do not impose a universal null-handling policy. Different implementations permit or reject null depending on their contracts and operational semantics.

For example, HashMap supports one null key and multiple null values, while ConcurrentHashMap rejects both. ArrayList accepts null elements, whereas List.of and ArrayDeque reject them.

Consequently, replacing an implementation for performance, concurrency, or immutability reasons can introduce runtime failures even when the declared interface remains unchanged.

A common migration issue is replacing HashMap with ConcurrentHashMap without examining whether null represents a missing value, an uninitialized state, or a negative cache result.

The correct approach is to define explicit domain-level absence semantics, validate input at boundaries, and select a collection whose null policy matches those semantics.

### **2. Gotcha / common misconception**

Developers assume that two implementations of Map are interchangeable in every respect.

They share the interface but may differ in supported keys, values, ordering, mutation, and concurrency guarantees.

### **3. Problematic Java code**

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class NullPolicyGotcha {

    public static void main(String[] args) {

        Map<String, String> cache =
                new ConcurrentHashMap<>();

        // Null represents a negative cache result
        cache.put("customer-101", null);

        System.out.println(cache);
    }
}
```

### **4. Expected behavior**

```
java.lang.NullPointerException
```

ConcurrentHashMap rejects null keys and values.

### **5. Corrected Java code**

```java
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

public class NullPolicySolution {

    public static void main(String[] args) {

        Map<String, Optional<String>> cache =
                new ConcurrentHashMap<>();

        cache.put(
                "customer-101",
                Optional.empty()
        );

        cache.put(
                "customer-102",
                Optional.of("ACTIVE")
        );

        System.out.println(
                cache.containsKey("customer-101")
        );

        System.out.println(
                cache.get("customer-101")
        );

        System.out.println(
                cache.get("customer-102")
        );
    }
}
```

**Output:**

```
true
Optional.empty
Optional[ACTIVE]
```

### **6. Why the solution works**

The cache now distinguishes three states explicitly.

| State                  | Representation     |
| ---------------------- | ------------------ |
| Not cached             | No mapping         |
| Cached negative result | Optional.empty()   |
| Cached positive result | Optional.of(value) |

The stored values are non-null, satisfying the ConcurrentHashMap contract.

For more complex cache states, a dedicated domain type may be preferable to Optional.

### **7. Internal implementation and complexity**

| Collection        | Null keys            | Null values/elements |
| ----------------- | -------------------- | -------------------- |
| HashMap           | One                  | Yes                  |
| ConcurrentHashMap | No                   | No                   |
| LinkedHashMap     | One                  | Yes                  |
| TreeMap           | Comparator-dependent | Yes                  |
| ArrayList         | N/A                  | Yes                  |
| HashSet           | N/A                  | One                  |
| ArrayDeque        | N/A                  | No                   |
| PriorityQueue     | N/A                  | No                   |
| List.of           | N/A                  | No                   |
| Map.of            | No                   | No                   |

ConcurrentHashMap can use null as an unambiguous indication that a retrieval produced no mapping at that operation's observation point.

It does not imply that the key remains absent after the operation returns.

### **8. Production best practices**

Audit null semantics before migrating collection implementations. Use explicit representations for negative cache results, and distinguish permanent absence from transient upstream failures. Apply bounded capacity and expiration policies to production caches.

### **9. Interviewer follow-up questions**

**Q: Does TreeMap always reject null keys?**

No. A TreeMap using natural ordering rejects null keys, but a supplied Comparator may explicitly support them.

**Q: Can Optional itself be null?**

A reference of type Optional can technically be null, but that violates its intended usage. Use Optional.empty to represent absence.

### **10. Key takeaway**

**Null handling is part of a collection's behavioral contract, not a universal property of its interface.**

# **Q8. Why can default collection methods introduce partial updates or concurrency problems?**

### **1. Interview-style answer — 60 seconds**

Java 8 introduced default methods such as removeIf, replaceAll, computeIfAbsent, and merge to evolve collection interfaces without breaking existing implementations.

However, a default method does not automatically provide transactional behavior, atomicity, or thread safety. Its implementation may execute multiple underlying operations, invoke user-provided functions, or modify elements incrementally.

For example, the default List.replaceAll implementation traverses the list and replaces elements individually. If the transformation throws an exception halfway through, earlier replacements may remain.

Similarly, the default Map.computeIfAbsent contract does not guarantee atomic computation unless the implementation explicitly provides that guarantee.

The correct approach is to examine the concrete implementation's documented behavior and use isolated transformations, appropriate synchronization, or atomic collection operations according to the required consistency boundary.

### **2. Gotcha / common misconception**

A single Java method invocation is not necessarily an atomic operation.

```mermaid
sequenceDiagram
    participant Caller
    participant List as List.replaceAll
    participant Transformation
    Caller->>List: replaceAll(function)
    List->>Transformation: Transform first element
    Transformation-->>List: Updated value
    Note over List: First element replaced
    List->>Transformation: Transform second element
    Transformation-->>List: Exception
    Note over List: Earlier update remains
    List-->>Caller: Propagate exception
```

### **3. Problematic Java code**

```java
import java.util.LinkedList;
import java.util.List;

public class PartialUpdateGotcha {

    public static void main(String[] args) {

        List<Integer> values =
                new LinkedList<>(List.of(10, 0, 5));

        try {

            values.replaceAll(value -> 100 / value);

        } catch (ArithmeticException exception) {

            System.out.println(
                    exception.getClass().getSimpleName()
            );
        }

        System.out.println(values);
    }
}
```

### **4. Expected output**

For the standard OpenJDK LinkedList implementation using the default List.replaceAll behavior:

```
ArithmeticException
[10, 0, 5]
```

There is a subtle issue with this particular input: the first transformation produces `100 / 10 = 10`, which happens to equal the original value.

Change the initial values to make the partial update observable:

```java
List<Integer> values =
        new LinkedList<>(List.of(20, 0, 5));
```

The resulting output is:

```
ArithmeticException
[5, 0, 5]
```

The first element was modified before the second transformation failed.

### **5. Corrected Java code**

```java
import java.util.List;

public class PartialUpdateSolution {

    static List<Integer> transform(
            List<Integer> values) {

        return values.stream()
                .map(value -> 100 / value)
                .toList();
    }

    public static void main(String[] args) {

        List<Integer> original =
                List.of(20, 0, 5);

        try {

            List<Integer> updated =
                    transform(original);

            System.out.println(updated);

        } catch (ArithmeticException exception) {

            System.out.println(
                    exception.getClass().getSimpleName()
            );
        }

        System.out.println(original);

        System.out.println(
                transform(List.of(20, 10, 5))
        );
    }
}
```

**Output:**

```
ArithmeticException
[20, 0, 5]
[5, 10, 20]
```

### **6. Why the solution works**

The transformation builds a separate result instead of mutating the original list.

If the transformation fails, the original collection remains unchanged.

This provides failure isolation for the collection contents, assuming the transformation itself does not mutate shared objects or perform external side effects.

It does not provide a general transaction across databases, external services, or concurrent application state.

### **7. Internal implementation and complexity**

The default List.replaceAll implementation is conceptually similar to:

```java
var iterator = list.listIterator();

while (iterator.hasNext()) {

    var oldValue = iterator.next();

    var newValue = operator.apply(oldValue);

    iterator.set(newValue);
}
```

For a standard LinkedList and constant-time transformation:

| Approach                | Time | Additional space | Failure isolation       |
| ----------------------- | ---- | ---------------- | ----------------------- |
| In-place replaceAll     | O(n) | O(1)             | No                      |
| Separate transformation | O(n) | O(n)             | Original list preserved |

ConcurrentHashMap overrides several Map default methods to provide stronger atomicity guarantees for individual mapping operations.

### **8. Production best practices**

Keep transformation functions free of external side effects where practical. Use immutable snapshots for all-or-nothing configuration replacement. Do not assume a collection method provides transaction semantics merely because it has a single method signature.

### **9. Interviewer follow-up questions**

**Q: Is HashMap.computeIfAbsent thread-safe?**

No. HashMap is not a concurrent collection, and its computeIfAbsent operation must not be treated as a thread-safe atomic update.

**Q: Does ConcurrentHashMap.compute make an update involving multiple keys atomic?**

No. Its per-mapping atomicity does not establish a transaction across multiple keys.

### **10. Key takeaway**

**A single method call is not a transaction; atomicity and failure isolation require explicit guarantees.**

# **Q9. Why does ArrayList initial capacity not allow immediate indexed insertion?**

### **1. Interview-style answer — 60 seconds**

ArrayList capacity represents the available storage in its internal array, while size represents the number of logical elements currently present.

Creating an ArrayList with an initial capacity of ten reserves storage for elements but does not create ten logical elements. Its size remains zero.

The set method replaces an existing element and therefore requires an index between zero and size minus one. Indexed add allows insertion only between zero and the current size, inclusive.

A common mistake is preallocating capacity and then using set to populate arbitrary positions. This causes IndexOutOfBoundsException.

Use add for sequential population, or initialize the list with actual placeholder elements when random-position replacement is required. Use ensureCapacity only as a storage optimization.

### **2. Gotcha / common misconception**

`new ArrayList<>(10)` does not behave like `new String[10]` in terms of accessible logical indexes.

### **Interactive ArrayList storage model**

Logical size

# **3**

Allocated capacity

# **10**

Remove lastAdd element

Capacity remains 10 in this simplified model. Only populated logical positions can be accessed using get or set.

### **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class CapacityGotcha {

    public static void main(String[] args) {

        List<String> items = new ArrayList<>(10);

        System.out.println(items.size());

        items.set(0, "Java");
    }
}
```

### **4. Expected behavior**

```
0
java.lang.IndexOutOfBoundsException
```

Index zero is invalid for set because the logical size is zero.

### **5. Corrected Java code**

**Solution A: Sequential population**

```java
import java.util.ArrayList;
import java.util.List;

public class CapacitySolution {

    public static void main(String[] args) {

        List<String> items = new ArrayList<>(10);

        items.add("Java");
        items.add("Go");

        items.set(0, "Java 21");

        System.out.println(items);
        System.out.println(items.size());
    }
}
```

**Output:**

```
[Java 21, Go]
2
```

**Solution B: Initialize actual logical positions**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class IndexedPopulation {

    public static void main(String[] args) {

        List<String> items = new ArrayList<>(
                Collections.nCopies(10, null)
        );

        items.set(5, "Java");

        System.out.println(items.size());
        System.out.println(items.get(5));
    }
}
```

**Output:**

```
10
Java
```

### **6. Why the solution works**

The first solution adds actual logical elements before replacing them.

The second creates a list containing ten logical elements, initially null, so index five is valid.

ArrayList tracks size independently of its internal array length.

```mermaid
flowchart LR
    initial["new ArrayList(10)<br/>size = 0, capacity = 10"]
    initial --> firstAdd["add(Java)<br/>size = 1, capacity = 10"]
    firstAdd --> replace["set(0, Java 21)<br/>size = 1, capacity = 10"]
    replace --> secondAdd["add(Go)<br/>size = 2, capacity = 10"]
```

### **7. Internal implementation and complexity**

Conceptually, OpenJDK ArrayList maintains:

```java
// Simplified representation
Object[] elementData;

int size;
```

The internal array length determines capacity. The size field determines logical element count.

| Operation         | Complexity      |
| ----------------- | --------------- |
| size()            | O(1)            |
| get(index)        | O(1)            |
| set(index, value) | O(1)            |
| add(value)        | Amortized O(1)  |
| add(index, value) | O(n) worst case |
| Resize            | O(n) worst case |

Capacity growth policies are implementation details, not universal List guarantees.

### **8. Production best practices**

Pre-size ArrayList when the expected element count is reasonably known. Avoid excessive capacity reservations for small or unpredictable workloads. Prefer arrays or primitive-specialized structures when fixed-size indexed storage is the actual requirement.

### **9. Interviewer follow-up questions**

**Q: Does ensureCapacity increase the list's logical size?**

No. It ensures sufficient internal storage without adding elements.

**Q: Does clear release the entire internal array?**

In OpenJDK ArrayList, clear removes logical elements and clears their references but generally retains the allocated backing array. trimToSize can reduce excess capacity.

### **10. Key takeaway**

**Capacity is allocated storage; size is the number of accessible logical elements.**

# **Q10. Why does remove(1) on a List of Integer remove the wrong element?**

### **1. Interview-style answer — 60 seconds**

The List interface provides two overloaded remove methods: remove(int index) and remove(Object object).

When we call remove(1) on a List of Integer, the compiler selects remove(int) because the argument is a primitive int and matches that overload without boxing. Consequently, Java removes the element at index one rather than the Integer value one.

This can silently delete incorrect data or throw IndexOutOfBoundsException.

To remove a particular Integer value, explicitly pass Integer.valueOf(1), which selects remove(Object) through reference-type conversion without requiring unboxing.

The important distinction is that overload resolution occurs at compile time based on declared argument types and applicable conversion rules, not on the programmer's intended business meaning.

### **2. Gotcha / common misconception**

Developers assume the generic element type determines which remove overload is selected.

However, the argument's compile-time type determines overload resolution.

### **Explore overloaded remove behavior**

remove(1)remove(Integer.valueOf(1))

Original List of Integer

# **1**

Index 0

# **2**

Index 1

# **3**

Index 2

# **4**

Index 3

Selected overload

**remove(int index)**

Result after removal

## **1**

## **3**

## **4**

Returns the removed Integer value: 2

### **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class RemoveGotcha {

    public static void main(String[] args) {

        List<Integer> numbers =
                new ArrayList<>(
                        List.of(1, 2, 3, 4)
                );

        numbers.remove(1);

        System.out.println(numbers);
    }
}
```

### **4. Expected output**

```
[1, 3, 4]
```

The value two at index one is removed.

### **5. Corrected Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class RemoveSolution {

    public static void main(String[] args) {

        List<Integer> numbers =
                new ArrayList<>(
                        List.of(1, 2, 3, 4)
                );

        boolean removed =
                numbers.remove(Integer.valueOf(1));

        System.out.println(removed);
        System.out.println(numbers);
    }
}
```

**Output:**

```
true
[2, 3, 4]
```

### **6. Why the solution works**

The relevant List method signatures are:

```java
E remove(int index);

boolean remove(Object object);
```

Java resolves overloaded methods in phases. Methods applicable without boxing or unboxing are considered before methods requiring those conversions.

| Argument             | Selected overload | Behavior       |
| -------------------- | ----------------- | -------------- |
| `1`                  | remove(int)       | Remove index 1 |
| `Integer.valueOf(1)` | remove(Object)    | Remove value 1 |
| `(Object) 1`         | remove(Object)    | Remove value 1 |
| `int index = 1`      | remove(int)       | Remove index 1 |
| `Integer value = 1`  | remove(Object)    | Remove value 1 |

The Integer reference can be widened to Object without unboxing, so the object-based overload is selected.

```mermaid
flowchart TD
    call["List.remove(argument)"] --> argument{"Compile-time argument type"}
    argument -->|Primitive int| byIndex["remove(int index)"]
    byIndex --> position["Remove positional element"]
    position --> removed["Return removed element"]
    argument -->|Integer reference| byValue["remove(Object object)"]
    byValue --> search["Find first equal element"]
    search --> removal["Remove matching element if present"]
    removal --> result["Return boolean"]
```

### **7. Internal implementation and complexity**

For OpenJDK ArrayList, index-based removal conceptually performs:

```java
// Simplified implementation
E oldValue = elementData(index);

int moved = size - index - 1;

if (moved > 0) {

    System.arraycopy(
            elementData,
            index + 1,
            elementData,
            index,
            moved
    );
}

elementData[--size] = null;

return oldValue;
```

Object-based removal first searches for the matching element and then performs the necessary shifting.

| Operation      | Best case                                                        | Worst case                     |
| -------------- | ---------------------------------------------------------------- | ------------------------------ |
| remove(int)    | O(1), final element                                              | O(n)                           |
| remove(Object) | O(1) in special cases, such as an empty list                     | O(n)                           |
| removeIf       | O(n) for standard OpenJDK ArrayList with constant-time predicate | O(n) under the same assumption |

Both removal overloads use O(1) auxiliary space in the usual OpenJDK ArrayList implementation.

### **8. Production best practices**

Use explicit value-based removal for numeric wrapper collections.

```java
numbers.remove(Integer.valueOf(customerId));
```

Use removeIf when every matching occurrence should be removed.

```java
numbers.removeIf(
        number -> Integer.valueOf(1).equals(number)
);
```

For domain-critical identifiers, consider stronger domain types rather than relying exclusively on primitive or wrapper values.

```java
record CustomerId(long value) {}
```

### **9. Interviewer follow-up questions**

**Q: Does remove(Object) remove every duplicate occurrence?**

No. It removes only the first matching occurrence and returns whether a removal occurred.

**Q: What happens if remove(int) receives an invalid index?**

It throws IndexOutOfBoundsException. In contrast, remove(Object) normally returns false when no matching element exists in a mutable ArrayList.

### **10. Key takeaway**

**With List of Integer, primitive int means positional removal; an Integer reference means value-based removal.**

# **Batch 1: Rapid-fire revision**

| #  | Interview question                        | One-line answer                                                           |
| -- | ----------------------------------------- | ------------------------------------------------------------------------- |
| 1  | Why is Map not Collection?                | Map represents key-value associations rather than individual elements.    |
| 2  | Does Collection guarantee indexed access? | No; indexed access belongs to the List contract.                          |
| 3  | Is every Iterable a Collection?           | No; Iterable guarantees traversal only.                                   |
| 4  | Insertion order vs sorted order?          | Insertion order preserves history; sorted order follows comparison rules. |
| 5  | Can List equal Set?                       | No, under their standard equality contracts.                              |
| 6  | Why UnsupportedOperationException?        | Collection mutation methods may be optional.                              |
| 7  | Do all collections accept null?           | No; null policies depend on implementation contracts.                     |
| 8  | Are default methods atomic?               | Not unless the implementation explicitly guarantees atomicity.            |
| 9  | Capacity vs size?                         | Capacity is allocated storage; size is logical element count.             |
| 10 | Why does remove(1) remove index 1?        | Primitive int selects the positional overload.                            |

## **Official technical references**

The following are relevant authoritative references for the concepts covered in this batch:

| Reference                                                                                                                                                        | Applicable questions   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| [Java 21 Collection API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html?utm_source=chatgpt.com)                          | Q1–Q8                  |
| [Java 21 Map API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html?utm_source=chatgpt.com)                                        | Q1, Q7, Q8             |
| [Java 21 Iterable API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Iterable.html?utm_source=chatgpt.com)                              | Q2, Q3                 |
| [Java 21 List API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html?utm_source=chatgpt.com)                                      | Q2, Q5, Q6, Q8–Q10     |
| [Java 21 Set API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html?utm_source=chatgpt.com)                                        | Q4, Q5                 |
| [Java 21 ArrayList API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html?utm_source=chatgpt.com)                            | Q9, Q10                |
| [Java 21 ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com) | Q7, Q8                 |
| [JLS 15.12 — Method Invocation Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.12)                     | Q10                    |
| [JEP 431 — Sequenced Collections](https://openjdk.org/jeps/431?utm_source=chatgpt.com)                                                                           | Q2, Q4                 |
| [OpenJDK 21 source code](https://github.com/openjdk/jdk21u/tree/master/src/java.base/share/classes/java/util?utm_source=chatgpt.com)                             | Implementation details |

## **Batch completion and verification**

# **10 / 100**

Batch 1 complete

Batch 1 — Questions 1–10

Completed

Batch 2 — Questions 11–20

Pending

Batch 3 — Questions 21–30

Pending

Batch 4 — Questions 31–40

Pending

Batch 5 — Questions 41–50

Pending

Batch 6 — Questions 51–60

Pending

Batch 7 — Questions 61–70

Pending

Batch 8 — Questions 71–80

Pending

Batch 9 — Questions 81–90

Pending

Batch 10 — Questions 91–100

Pending

Questions remaining

**90**

Next question

**Q11**

**Verification and limitations:** The master index contains 100 questions across the requested 11 categories. The examples and expected outputs have been reasoned through but have not been compiled or executed. The official reference links are provided for further verification and were not independently retrieved during this response. Interview-frequency prioritization is qualitative, not based on measured interview statistics. The master index also requires a difficulty-distribution adjustment: it currently contains 24 intermediate, 50 advanced, and 26 expert questions rather than the requested 25/50/25; reclassifying Q94 as intermediate would satisfy the numerical target, but its technical depth makes retaining its expert classification preferable until a more appropriate question is adjusted.

## **Next batch preview — Questions 11–20**

| #  | Topic                                       |
| -- | ------------------------------------------- |
| 11 | Arrays.asList fixed-size list               |
| 12 | Primitive arrays and varargs                |
| 13 | List.of restrictions                        |
| 14 | subList backed-view invalidation            |
| 15 | ArrayList resizing and amortized complexity |
| 16 | ArrayList vs LinkedList performance         |
| 17 | RandomAccess and quadratic traversal        |
| 18 | Shallow copying and mutable elements        |
| 19 | HashMap equals/hashCode violations          |
| 20 | Mutable HashMap keys                        |

Continue — Batch 2: Questions 11–20&#x20;