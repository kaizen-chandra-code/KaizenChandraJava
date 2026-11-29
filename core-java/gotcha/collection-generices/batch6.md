# **Java Collections & Generics — Batch 6 of 10**

## **Q051–Q060: Iterators, Spliterators, Stream Interference and Concurrent Collections**

**Target audience:** Senior Software Engineer, Staff Engineer, Principal Engineer and Solution Architect.

**Java baseline:** Java 17 LTS and Java 21 LTS.

**Technical focus:** Collection contracts, structural modification, iterator state machines, concurrency correctness, Java Memory Model, parallel stream execution and production-grade atomic operations.

### **Batch 6 question index**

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

The established master index and reconciled difficulty distribution of 25 intermediate, 50 advanced and 25 expert questions remain unchanged.

# **Q051. Why can ConcurrentModificationException occur in single-threaded code?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Intermediate\
**Interview type:** Iterator Contracts / Fail-Fast Behavior / Collection Internals\
**Java version:** Java 8+; OpenJDK 17/21 implementation focus

## **1. Interview-style answer — 60 seconds**

ConcurrentModificationException does not necessarily indicate multiple threads accessing a collection. It indicates that a collection has detected a modification incompatible with an ongoing traversal.

For example, an enhanced for loop over an ArrayList internally uses an Iterator. If the same thread directly removes an element from the list, the iterator's expected modification count can become inconsistent with the collection's actual modification count.

When the iterator subsequently performs a modification check, it may throw ConcurrentModificationException.

The correct approach is to remove elements using Iterator.remove, use removeIf for predicate-based removal, or construct a separate result collection.

Fail-fast detection is a best-effort diagnostic mechanism, not a synchronization guarantee. Catching ConcurrentModificationException or relying on its occurrence is not a valid concurrency-control strategy.

## **2. Gotcha / common misconception**

The exception name is misleading.

Developers frequently associate the word concurrent exclusively with multithreading.

However, two logically overlapping operations can occur within the same thread:

- An iterator traverses a collection.
- Application code structurally modifies that collection outside the iterator.

The collection may detect the resulting iterator inconsistency.

```java
for (String value : values) {
    values.remove(value);
}
```

The enhanced for loop hides the iterator, but the iterator still exists.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class SingleThreadedCmeGotcha {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        try {

            for (String value : values) {

                System.out.println("Visiting: " + value);

                if ("B".equals(value)) {

                    values.remove(value);
                }
            }

        } catch (
                java.util.ConcurrentModificationException ex
        ) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }

        System.out.println(values);
    }
}
```

## **4. Expected output or behavior**

For OpenJDK 17/21:

```
Visiting: A
Visiting: B
ConcurrentModificationException
[A, C, D]
```

Important observations:

- Only one thread is involved.
- The removal of B succeeds.
- The exception occurs during subsequent iterator traversal.
- The exception does not roll back the modification.

ConcurrentModificationException is not a transaction rollback mechanism.

## **5. Corrected Java code**

### **Solution A: Iterator.remove**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class IteratorRemovalSolution {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        Iterator<String> iterator =
                values.iterator();

        while (iterator.hasNext()) {

            String value = iterator.next();

            if ("B".equals(value)) {

                iterator.remove();
            }
        }

        System.out.println(values);
    }
}
```

**Output:**

```
[A, C, D]
```

### **Solution B: Predicate-based bulk removal**

```java
import java.util.ArrayList;
import java.util.List;

public class RemoveIfSolution {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        boolean modified =
                values.removeIf("B"::equals);

        System.out.println(modified);

        System.out.println(values);
    }
}
```

**Output:**

```
true
[A, C, D]
```

For ArrayList, removeIf is generally preferable when removing many matching elements.

### **Solution C: Non-mutating transformation**

```java
import java.util.ArrayList;
import java.util.List;

public class NonMutatingFilter {

    public static void main(String[] args) {

        List<String> original =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        List<String> filtered =
                original.stream()
                        .filter(value -> !"B".equals(value))
                        .toList();

        System.out.println(original);

        System.out.println(filtered);
    }
}
```

**Output:**

```
[A, B, C, D]
[A, C, D]
```

The source remains unchanged.

`Stream.toList()` returns an unmodifiable list in Java 17/21.

## **6. Why the solution works**

### **Enhanced for loop desugaring**

The following:

```java
for (String value : values) {

    process(value);
}
```

is conceptually equivalent to:

```java
Iterator<String> iterator =
        values.iterator();

while (iterator.hasNext()) {

    String value = iterator.next();

    process(value);
}
```

### **Modification detection**

```mermaid
sequenceDiagram
    participant App as Application thread
    participant List as ArrayList
    participant Iter as Iterator
    App->>List: iterator()
    List-->>App: Iterator with expectedModCount
    App->>Iter: next()
    Iter-->>App: A
    App->>Iter: next()
    Iter-->>App: B
    App->>List: remove B
    Note over List: modCount changes
    App->>Iter: next()
    Note over List,Iter: Compare modCount and expectedModCount
    Iter-->>App: ConcurrentModificationException
```

Iterator.remove coordinates the collection modification with the iterator's internal state.

Direct collection removal does not.

## **7. Internal implementation and complexity**

### **7.1 AbstractList modification count**

OpenJDK ArrayList inherits a modification counter from AbstractList:

```java
protected transient int modCount = 0;
```

An ArrayList iterator maintains state conceptually equivalent to:

```java
private class Itr implements Iterator<E> {

    int cursor;

    int lastRet = -1;

    int expectedModCount = modCount;
}
```

| Field              | Responsibility                     |
| ------------------ | ---------------------------------- |
| `modCount`         | Collection modification counter    |
| `expectedModCount` | Iterator's expected counter        |
| `cursor`           | Index of the next element          |
| `lastRet`          | Index of the last returned element |

### **7.2 Fail-fast check**

A simplified representation of the OpenJDK implementation:

```java
final void checkForComodification() {

    if (modCount != expectedModCount) {

        throw new ConcurrentModificationException();
    }
}
```

The condition is:

\\[ modCount\neq expectedModCount \\]

### **7.3 Iterator.remove synchronization of internal state**

Conceptually:

```java
public void remove() {

    if (lastRet < 0) {

        throw new IllegalStateException();
    }

    checkForComodification();

    ArrayList.this.remove(lastRet);

    cursor = lastRet;

    lastRet = -1;

    expectedModCount = modCount;
}
```

Here, synchronization refers to updating related iterator state, not Java thread synchronization.

### **7.4 Complexity of repeated ArrayList removal**

Removing an element from an ArrayList can shift all subsequent elements.

For N elements, repeatedly removing the first element requires approximately:

\\[ (N-1)+(N-2)+\cdots+1 \\]

Using the arithmetic-series formula:

\\[ \frac{N(N-1)}{2} \\]

Therefore:

\\[ T(N)=O(N^2) \\]

For 100,000 elements, repeatedly removing the first element entails approximately 4,999,950,000 reference-position shifts.

This is a theoretical operation count, not a benchmark.

### **Removal strategy comparison**

| Strategy                      | Time complexity  | Additional space                                | Source mutation |
| ----------------------------- | ---------------- | ----------------------------------------------- | --------------- |
| Iterator.remove on ArrayList  | O(N²) worst case | O(1)                                            | Yes             |
| Iterator.remove on LinkedList | O(N) traversal   | O(1)                                            | Yes             |
| ArrayList.removeIf            | O(N)             | O(N) bits in OpenJDK implementation when needed | Yes             |
| Stream.filter().toList()      | O(N)             | O(N)                                            | No              |

Assumes constant-time predicates and ordinary collection implementations.

## **8. Production best practices**

- Prefer `removeIf` for bulk predicate-based removal.
- Use Iterator.remove for traversal-dependent removal.
- Prefer non-mutating transformations when source ownership is shared.
- Never use ConcurrentModificationException as a concurrency-control mechanism.
- Avoid predicates that modify the same collection being filtered.

For Spring Boot applications, remember that singleton service beans may be accessed by multiple request threads. A mutable ArrayList stored as a service field requires an explicit ownership and synchronization strategy.

## **9. Interviewer follow-up questions**

**Q: Does Iterator.remove always work for every collection?**

No. Iterator.remove is an optional operation. Iterators over immutable collections and CopyOnWriteArrayList snapshots can throw UnsupportedOperationException.

**Q: Does catching ConcurrentModificationException and retrying make traversal thread-safe?**

No. Retrying does not establish atomicity, visibility or a consistent snapshot. It may also repeat side effects from the failed traversal.

## **10. Key takeaway**

**ConcurrentModificationException detects certain invalid traversal modifications, including modifications performed by the same thread. It is not proof of multithreading or a substitute for synchronization.**

# **Q052. Why can an iterator fail to detect an illegal collection modification?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Advanced\
**Interview type:** Fail-Fast Internals / Best-Effort Detection / Java Memory Model\
**Java version:** OpenJDK 17/21

## **1. Interview-style answer — 60 seconds**

Fail-fast iterators detect structural modifications on a best-effort basis. They are not required to detect every invalid modification.

For example, ArrayList's iterator compares its expected modification count with the collection's modification count during operations such as next. However, its hasNext method ordinarily compares only the cursor with the current list size.

If a direct removal causes the cursor to equal the new size, hasNext can return false and terminate traversal without executing another modification check.

In multithreaded scenarios, modification counters also do not provide the synchronization required for reliable cross-thread visibility.

Therefore, the absence of ConcurrentModificationException does not establish correctness. Applications must follow iterator modification contracts and use appropriate synchronization, snapshots or concurrent collections when sharing mutable state.

## **2. Gotcha / common misconception**

The incorrect assumption is:

```
Illegal structural modification
    always results in ConcurrentModificationException.
```

The actual relationship is:

```
Illegal structural modification
    may be detected by a fail-fast iterator.
```

A program can silently skip elements without throwing an exception.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class UndetectedModificationGotcha {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        for (String value : values) {

            System.out.println("Visiting: " + value);

            if ("B".equals(value)) {

                values.remove(value);
            }
        }

        System.out.println("Traversal completed");

        System.out.println(values);
    }
}
```

## **4. Expected output or behavior**

For OpenJDK 17/21 ArrayList:

```
Visiting: A
Visiting: B
Traversal completed
[A, C]
```

No ConcurrentModificationException occurs.

However, C is never visited.

The absence of an exception conceals the incorrect traversal.

## **5. Corrected Java code**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class CorrectTraversalSolution {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        Iterator<String> iterator =
                values.iterator();

        while (iterator.hasNext()) {

            String value = iterator.next();

            System.out.println("Visiting: " + value);

            if ("B".equals(value)) {

                iterator.remove();
            }
        }

        System.out.println("Traversal completed");

        System.out.println(values);
    }
}
```

**Output:**

```
Visiting: A
Visiting: B
Visiting: C
Traversal completed
[A, C]
```

Iterator.remove adjusts both the cursor and expected modification count.

## **6. Why the solution works**

### **Problematic iterator state transition**

| Operation         | Cursor | List size | List contents |
| ----------------- | ------ | --------- | ------------- |
| Create iterator   | 0      | 3         | A, B, C       |
| Return A          | 1      | 3         | A, B, C       |
| Return B          | 2      | 3         | A, B, C       |
| Directly remove B | 2      | 2         | A, C          |
| Call hasNext      | 2      | 2         | A, C          |

The iterator now evaluates:

```java
cursor != size
```

as false.

```mermaid
flowchart TD
    next["Iterator returns B"] --> cursor["Cursor becomes 2"]
    cursor --> remove["Application removes B directly"]
    remove --> size["List size becomes 2"]
    size --> check["hasNext compares cursor and size"]
    check --> differs{"Cursor differs from size?"}
    differs -->|No| stopped["Return false and terminate traversal"]
    stopped --> skipped["C is silently skipped"]
    differs -->|Yes| another["next may detect modification"]
```

With Iterator.remove, the cursor moves back to index 1, allowing C to be visited.

## **7. Internal implementation and complexity**

### **7.1 OpenJDK ArrayList.hasNext**

Conceptually:

```java
public boolean hasNext() {

    return cursor != size;
}
```

It does not perform the same modification-count check as next.

### **7.2 OpenJDK ArrayList.next**

Simplified implementation:

```java
public E next() {

    checkForComodification();

    int index = cursor;

    if (index >= size) {

        throw new NoSuchElementException();
    }

    cursor = index + 1;

    lastRet = index;

    return elementAt(index);
}
```

The modification check occurs only when execution reaches the relevant operation.

### **7.3 Modification counter overflow**

`modCount` is an int.

Java integer arithmetic wraps modulo:

\\[ 2^{32} \\]

Consequently, a counter that experiences exactly \\(2^{32}\\) increments can return to its previous bit pattern.

This is another theoretical limitation of counter-based detection.

It does not imply that every collection operation increments modCount exactly once.

### **7.4 Java Memory Model limitation**

The ArrayList modification counter is not a volatile synchronization mechanism.

Consider:

```mermaid
flowchart LR
    writer["Thread A modifies ArrayList"] --> update["Updates collection state and modCount"]
    reader["Thread B traverses ArrayList"] --> read["Reads collection state and modCount"]
    update -.->|No established happens-before relationship| read
```

Without appropriate synchronization, the reader is not guaranteed to observe the relevant writes consistently.

Even changing modCount to volatile would not, by itself, make the complete ArrayList representation thread-safe.

Multiple fields and operations participate in collection invariants.

### **7.5 Correct shared-list traversal**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class SynchronizedTraversal {

    public static void main(String[] args) {

        List<String> values =
                Collections.synchronizedList(
                        new ArrayList<>(
                                List.of("A", "B", "C")
                        )
                );

        synchronized (values) {

            for (String value : values) {

                System.out.println(value);
            }
        }
    }
}
```

**Output:**

```
A
B
C
```

All participating threads must follow the same synchronization policy and avoid accessing the unwrapped backing list.

### **Complexity and operational trade-offs**

| Approach                          | Traversal cost             | Main trade-off                              |
| --------------------------------- | -------------------------- | ------------------------------------------- |
| Ordinary ArrayList iterator       | O(N)                       | No concurrent mutation safety               |
| Externally synchronized traversal | O(N)                       | Writers can be blocked for entire traversal |
| Snapshot copy                     | O(N) copying and traversal | Additional memory                           |
| CopyOnWriteArrayList iterator     | O(N)                       | Expensive writes                            |
| Weakly consistent iterator        | Implementation-dependent   | No fixed point-in-time snapshot             |

## **8. Production best practices**

Never treat successful traversal as evidence that shared mutable collection access is safe.

For configuration refresh, routing rules and feature-flag registries, an immutable snapshot published through an AtomicReference is often simpler than holding locks throughout traversal.

For high-write registries, ConcurrentHashMap may be more appropriate when weakly consistent traversal satisfies the business requirement.

## **9. Interviewer follow-up questions**

**Q: Why not add checkForComodification to hasNext?**

That could detect additional cases, but it would not transform fail-fast iteration into a comprehensive concurrency-control mechanism. Application correctness must not depend on a particular detection point.

**Q: Is an iterator safe if the collection is only read by multiple threads?**

Concurrent read-only access can be safe when the collection and its relevant contents are safely published and no participating thread mutates them. Iterator instances themselves should not be shared without appropriate coordination.

## **10. Key takeaway**

**Fail-fast does not mean guaranteed failure. Invalid traversal can silently produce incorrect results, so correctness must follow the collection contract rather than exception detection.**

# **Q053. Why does ArrayList.set not normally invalidate an iterator while add does?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Advanced\
**Interview type:** Structural Modification / Iterator Internals / Collection Semantics\
**Java version:** OpenJDK 17/21

## **1. Interview-style answer — 60 seconds**

ArrayList distinguishes structural modifications from ordinary element replacement.

A structural modification adds or removes elements, or otherwise changes the list in a way that can invalidate an ongoing traversal. Adding an element can change the list size and shift indexes, so ArrayList updates its modification counter.

By contrast, set replaces the element at an existing index without changing the list size or shifting other elements. It normally does not increment modCount, so an existing iterator remains usable.

However, this does not mean set is thread-safe or that every size-preserving operation is non-structural. OpenJDK ArrayList operations such as sort and replaceAll can invalidate iterators.

The important distinction is the operation's documented and implemented traversal semantics, not simply whether the collection size changes.

## **2. Gotcha / common misconception**

The following rule is incomplete:

```
Size changes = structural modification
Size unchanged = non-structural modification
```

A collection can invalidate an iterator even when its size remains unchanged.

For example, sorting can reorder elements and invalidate traversal assumptions.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class StructuralModificationGotcha {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        Iterator<String> iterator =
                values.iterator();

        System.out.println(iterator.next());

        values.set(1, "X");

        System.out.println(iterator.next());

        values.add("D");

        try {

            System.out.println(iterator.next());

        } catch (
                java.util.ConcurrentModificationException ex
        ) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }

        System.out.println(values);
    }
}
```

## **4. Expected output or behavior**

```
A
X
ConcurrentModificationException
[A, X, C, D]
```

The iterator observes X because it reads the current element at index 1.

Adding D changes modCount, causing the next traversal operation to detect the modification.

## **5. Corrected Java code**

### **Solution A: Use ListIterator for coordinated replacement and insertion**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class CoordinatedListModification {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        ListIterator<String> iterator =
                values.listIterator();

        while (iterator.hasNext()) {

            String value = iterator.next();

            if ("B".equals(value)) {

                iterator.set("X");

                iterator.add("Y");
            }
        }

        System.out.println(values);
    }
}
```

**Output:**

```
[A, X, Y, C]
```

The newly inserted Y is positioned before the iterator's next element, C.

### **Solution B: Separate traversal from structural updates**

```java
import java.util.ArrayList;
import java.util.List;

public class DeferredModificationSolution {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        List<String> additions =
                new ArrayList<>();

        for (String value : values) {

            if ("B".equals(value)) {

                additions.add("D");
            }
        }

        values.addAll(additions);

        System.out.println(values);
    }
}
```

**Output:**

```
[A, B, C, D]
```

The structural update occurs after traversal completes.

## **6. Why the solution works**

```mermaid
flowchart TD
    operation["ArrayList operation"] --> kind{"Operation type"}
    kind -->|Set existing index| replace["Replace reference"]
    replace --> same["No index shift and modCount unchanged"]
    kind -->|Add or remove| structural["Change list structure"]
    structural --> update["Update modCount"]
    update --> check["Existing iterator may fail fast"]
    kind -->|Sort or replaceAll| bulk["Bulk traversal-affecting operation"]
    bulk --> bulkUpdate["OpenJDK ArrayList updates modCount"]
    bulkUpdate --> check
```

ListIterator performs supported modifications while maintaining its expected modification count and cursor.

## **7. Internal implementation and complexity**

### **7.1 ArrayList.set**

Simplified OpenJDK representation:

```java
public E set(int index, E element) {

    Objects.checkIndex(index, size);

    E oldValue = elementAt(index);

    elementData[index] = element;

    return oldValue;
}
```

There is no ordinary modCount increment.

### **7.2 ArrayList.add**

Conceptually:

```java
public boolean add(E element) {

    modCount++;

    ensureCapacityForInsertion();

    elementData[size] = element;

    size++;

    return true;
}
```

This is explanatory pseudocode rather than a verbatim implementation.

### **7.3 Modification behavior matrix**

For OpenJDK 17/21 ArrayList:

| Operation                       | Size changes? | Can change modCount?    |
| ------------------------------- | ------------- | ----------------------- |
| set                             | No            | No                      |
| add                             | Yes           | Yes                     |
| remove existing element         | Yes           | Yes                     |
| clear                           | Usually       | Yes                     |
| sort                            | No            | Yes                     |
| replaceAll                      | No            | Yes                     |
| ensureCapacity                  | No            | Yes, when growth occurs |
| trimToSize                      | No            | Yes                     |
| removeIf with matching elements | Yes           | Yes                     |

Some operations can increment modCount even when their logical effect is small or absent.

Do not use modCount as a business-level collection version.

### **7.4 Complexity**

| Operation         | Time complexity                                       |
| ----------------- | ----------------------------------------------------- |
| set by index      | O(1)                                                  |
| get by index      | O(1)                                                  |
| Append            | Amortized O(1)                                        |
| Indexed insertion | O(N) worst case                                       |
| Indexed removal   | O(N) worst case                                       |
| replaceAll        | O(N)                                                  |
| sort              | O(N log N) worst case for ordinary comparison sorting |

### **7.5 ArrayList.set is not a safe-publication mechanism**

```java
sharedList.set(0, new Configuration("v2"));
```

An existing iterator might not throw ConcurrentModificationException.

That does not guarantee another thread sees the replacement.

The collection's element array is not a collection-wide volatile publication mechanism.

Use an appropriate lock, concurrent data structure or immutable snapshot publication strategy.

## **8. Production best practices**

For batch transformations, distinguish:

- Replacing element references.
- Mutating objects stored in the collection.
- Changing collection structure.
- Publishing new state to other threads.

These are separate correctness concerns.

In JPA-managed collections, collection mutation can also interact with dirty checking, orphan removal and relationship ownership. Do not assume that a Hibernate persistent collection behaves identically to a plain ArrayList.

## **9. Interviewer follow-up questions**

**Q: Does changing a field of an object inside ArrayList increment modCount?**

No. The list is not notified of arbitrary object-field changes. Such changes may still introduce data races or violate domain invariants.

**Q: Can an iterator be invalidated by an operation that does not change the list size?**

Yes. OpenJDK ArrayList.sort, replaceAll and certain backing-array management operations can change modCount without changing logical size.

## **10. Key takeaway**

**ArrayList.set normally preserves iterator structure, but size preservation alone does not guarantee iterator validity or thread safety.**

# **Q054. Why can Iterator.remove throw IllegalStateException?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Intermediate\
**Interview type:** Iterator State Machine / API Preconditions\
**Java version:** Java 8+

## **1. Interview-style answer — 60 seconds**

Iterator.remove removes the element most recently returned by next, not an arbitrary element or the element at the iterator's current cursor.

The Iterator contract permits remove only once for each successful next invocation. Calling remove before next, or calling remove twice after a single next, violates the iterator's state contract and can produce IllegalStateException.

Internally, ArrayList's iterator maintains a last-returned index. It initializes that index to an invalid value and resets it after removal.

This state tracking prevents repeated or ambiguous removal operations.

The correct usage is to call next, evaluate the returned element and invoke remove at most once for that element. Removal is also optional, so some iterator implementations reject it with UnsupportedOperationException instead.

## **2. Gotcha / common misconception**

Iterator.remove does not mean:

```
Remove the next element.
```

It means:

```
Remove the last element successfully returned by next.
```

The iterator must have a valid removal target.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class IteratorStateGotcha {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        Iterator<String> iterator =
                values.iterator();

        try {

            iterator.remove();

        } catch (IllegalStateException ex) {

            System.out.println(
                    "Remove before next: "
                            + ex.getClass().getSimpleName()
            );
        }

        System.out.println(iterator.next());

        iterator.remove();

        try {

            iterator.remove();

        } catch (IllegalStateException ex) {

            System.out.println(
                    "Repeated remove: "
                            + ex.getClass().getSimpleName()
            );
        }

        System.out.println(values);
    }
}
```

## **4. Expected output or behavior**

```
Remove before next: IllegalStateException
A
Repeated remove: IllegalStateException
[B, C]
```

The first removal is illegal because no element has been returned.

The second repeated removal is illegal because A has already been removed through the iterator.

## **5. Corrected Java code**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class IteratorStateSolution {

    public static void main(String[] args) {

        List<Integer> values =
                new ArrayList<>(
                        List.of(1, 2, 3, 4, 5, 6)
                );

        Iterator<Integer> iterator =
                values.iterator();

        while (iterator.hasNext()) {

            int value = iterator.next();

            if (value % 2 == 0) {

                iterator.remove();
            }
        }

        System.out.println(values);
    }
}
```

**Output:**

```
[1, 3, 5]
```

Each successful removal follows a successful next invocation.

## **6. Why the solution works**

### **Iterator state machine**

```mermaid
stateDiagram-v2
    [*] --> NoRemovalTarget
    NoRemovalTarget --> RemovalAllowed: next succeeds
    RemovalAllowed --> RemovalAllowed: next succeeds
    RemovalAllowed --> NoRemovalTarget: remove succeeds
    NoRemovalTarget --> NoRemovalTarget: remove throws IllegalStateException
    NoRemovalTarget --> NoRemovalTarget: hasNext
    RemovalAllowed --> RemovalAllowed: hasNext
```

The state machine models an iterator that supports removal and has not otherwise been invalidated.

Calling hasNext does not create or consume a removal target.

## **7. Internal implementation and complexity**

### **7.1 Cursor versus last-returned index**

```java
int cursor = 0;

int lastRet = -1;
```

After a successful next:

```java
lastRet = cursor;

cursor++;
```

After a successful remove:

```java
cursor = lastRet;

lastRet = -1;
```

### **7.2 State transition example**

| Operation      | Cursor | lastRet | List    |
| -------------- | ------ | ------- | ------- |
| Initialize     | 0      | -1      | A, B, C |
| next returns A | 1      | 0       | A, B, C |
| remove         | 0      | -1      | B, C    |
| next returns B | 1      | 0       | B, C    |
| next returns C | 2      | 1       | B, C    |
| remove         | 1      | -1      | B       |

Resetting the cursor after removal prevents the iterator from skipping the element shifted into the removed element's position.

### **7.3 Exception taxonomy**

| Exception                       | Meaning                                       |
| ------------------------------- | --------------------------------------------- |
| IllegalStateException           | Invalid iterator operation state              |
| NoSuchElementException          | No next element exists                        |
| UnsupportedOperationException   | Iterator does not support removal             |
| ConcurrentModificationException | Detected incompatible collection modification |

These exceptions represent different failure conditions.

The order of validation when multiple conditions are violated can depend on the implementation.

### **7.4 Complexity**

Iterator.remove is not universally constant-time.

| Collection           | Removal through iterator                                  |
| -------------------- | --------------------------------------------------------- |
| ArrayList            | O(N) worst case due to shifting                           |
| LinkedList           | O(1) node unlinking                                       |
| HashSet              | Expected O(1) under suitable hashing; collision-dependent |
| CopyOnWriteArrayList | Unsupported                                               |
| List.of              | Unsupported                                               |

For bulk removal from ArrayList, prefer removeIf when applicable.

## **8. Production best practices**

- Keep iterator ownership local to a traversal.
- Avoid passing mutable iterators across asynchronous boundaries.
- Do not expose iterators as long-lived application session state.
- Prefer declarative bulk operations when traversal state is unnecessary.

For persistence-backed collections, also account for transaction boundaries and the behavior of the persistence provider.

## **9. Interviewer follow-up questions**

**Q: Can remove be called after hasNext returns false?**

Potentially yes. If next previously returned an element and remove has not yet been called for that element, reaching the end does not itself invalidate the removal target.

**Q: Can remove be called after forEachRemaining?**

The Iterator API states that behavior is unspecified if remove is called after forEachRemaining. Do not rely on a particular implementation's behavior.

## **10. Key takeaway**

**Iterator.remove is a stateful operation that removes the last returned element at most once, provided removal is supported.**

# **Q055. How can ListIterator safely insert, replace and remove elements during traversal?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Advanced\
**Interview type:** Bidirectional Traversal / Cursor Semantics / State Machines\
**Java version:** Java 8+

## **1. Interview-style answer — 60 seconds**

ListIterator extends Iterator with bidirectional traversal and additional mutation operations. It supports next, previous, add, set and remove, subject to the underlying list's capabilities.

Unlike a simple element pointer, a ListIterator cursor conceptually sits between elements. Calling next returns the element after the cursor, while previous returns the element before it.

The add operation inserts an element immediately before the next element and after the previous element. The set and remove operations target the element most recently returned by next or previous.

Both set and remove have state preconditions. In particular, add invalidates the previous modification target.

ListIterator coordinates supported structural changes with its internal cursor and modification count, but it does not make concurrent access thread-safe.

## **2. Gotcha / common misconception**

Developers often confuse three distinct concepts:

- The cursor position.
- The element returned by next or previous.
- The element eligible for set or remove.

ListIterator has no current element in the conventional sense.

Its cursor is positioned between elements.

For a list containing N elements, there are:

\\[ N+1 \\]

possible cursor positions.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class ListIteratorStateGotcha {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        ListIterator<String> iterator =
                values.listIterator();

        System.out.println(iterator.next());

        iterator.add("X");

        try {

            iterator.set("Y");

        } catch (IllegalStateException ex) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }

        System.out.println(values);

        System.out.println(iterator.next());
    }
}
```

## **4. Expected output or behavior**

```
A
IllegalStateException
[A, X, B, C]
B
```

Calling add invalidates the previously returned element as a target for set or remove.

The inserted X is not returned by the next invocation of next because it is placed before the iterator's new cursor position.

## **5. Corrected Java code**

### **Solution A: Coordinated insertion, replacement and removal**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class ListIteratorMutationSolution {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        ListIterator<String> iterator =
                values.listIterator();

        while (iterator.hasNext()) {

            String value = iterator.next();

            switch (value) {

                case "B" -> {

                    iterator.set("B2");

                    iterator.add("X");
                }

                case "C" -> iterator.remove();

                default -> {
                    // Preserve other elements.
                }
            }
        }

        System.out.println(values);
    }
}
```

**Output:**

```
[A, B2, X, D]
```

### **Solution B: Bidirectional traversal**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class BidirectionalTraversal {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C")
                );

        ListIterator<String> iterator =
                values.listIterator(values.size());

        while (iterator.hasPrevious()) {

            String value = iterator.previous();

            System.out.println(value);

            if ("B".equals(value)) {

                iterator.set("B2");
            }
        }

        System.out.println(values);
    }
}
```

**Output:**

```
C
B
A
[A, B2, C]
```

### **Solution C: Modify the newly inserted element**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.ListIterator;

public class InsertThenReplace {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B")
                );

        ListIterator<String> iterator =
                values.listIterator();

        iterator.next();

        iterator.add("X");

        System.out.println(iterator.previous());

        iterator.set("Y");

        System.out.println(values);
    }
}
```

**Output:**

```
X
[A, Y, B]
```

Calling previous establishes the inserted element as a valid modification target.

## **6. Why the solution works**

### **Cursor movement**

```mermaid
flowchart TD
    initial["Initial: | A B C"] -->|next returns A| a["A | B C"]
    a -->|add X| added["A X | B C"]
    added -->|previous returns X| beforeX["A | X B C"]
    beforeX -->|set Y| beforeY["A | Y B C"]
    beforeY -->|next returns Y| afterY["A Y | B C"]
```

The vertical separator represents the conceptual cursor.

### **ListIterator mutation state machine**

```mermaid
stateDiagram-v2
    [*] --> NoTarget
    NoTarget --> ValidTarget: next or previous succeeds
    ValidTarget --> ValidTarget: next or previous succeeds
    ValidTarget --> ValidTarget: set succeeds
    ValidTarget --> NoTarget: remove succeeds
    ValidTarget --> NoTarget: add succeeds
    NoTarget --> NoTarget: add succeeds
    NoTarget --> NoTarget: set or remove throws IllegalStateException
```

Unlike remove, a successful set does not consume the modification target. Repeated set calls are allowed when no intervening operation invalidates it.

## **7. Internal implementation and complexity**

### **7.1 Cursor arithmetic**

For cursor position c and list size N:

\\[ 0\leq c\leq N \\]

When a next element exists:

\\[ nextIndex=c \\]

When a previous element exists:

\\[ previousIndex=c-1 \\]

At the boundaries, nextIndex returns N and previousIndex returns -1, respectively.

### **7.2 Simplified ArrayList ListIterator.add**

```java
public void add(E element) {

    checkForComodification();

    int index = cursor;

    ArrayList.this.add(index, element);

    cursor = index + 1;

    lastRet = -1;

    expectedModCount = modCount;
}
```

### **7.3 Simplified previous operation**

```java
public E previous() {

    checkForComodification();

    int index = cursor - 1;

    if (index < 0) {

        throw new NoSuchElementException();
    }

    cursor = index;

    lastRet = index;

    return elementAt(index);
}
```

### **7.4 Operation contract matrix**

| Operation     | Valid modification target required? | Cursor effect                |
| ------------- | ----------------------------------- | ---------------------------- |
| next          | No                                  | Advances                     |
| previous      | No                                  | Moves backward               |
| set           | Yes                                 | Unchanged                    |
| remove        | Yes                                 | Adjusted as necessary        |
| add           | No                                  | Moves after inserted element |
| nextIndex     | No                                  | Unchanged                    |
| previousIndex | No                                  | Unchanged                    |

### **7.5 ArrayList versus LinkedList**

| Operation                 | ArrayList ListIterator | LinkedList ListIterator |
| ------------------------- | ---------------------- | ----------------------- |
| Create at arbitrary index | O(1)                   | O(min(i, N-i))          |
| next                      | O(1)                   | O(1)                    |
| previous                  | O(1)                   | O(1)                    |
| set                       | O(1)                   | O(1)                    |
| add at cursor             | O(N) worst case        | O(1)                    |
| remove                    | O(N) worst case        | O(1)                    |
| Memory locality           | Generally better       | Generally poorer        |

LinkedList can be algorithmically advantageous when many insertions or removals occur through an already-positioned iterator.

However, linked-node allocation, pointer chasing and cache locality can offset that advantage in practical workloads.

Benchmark representative data before selecting LinkedList solely on asymptotic complexity.

## **8. Production best practices**

ListIterator is useful for ordered transformations involving neighboring elements, token sequences and mutable processing pipelines.

For example, a request-local transformation of a workflow definition:

```java
record Step(String name, boolean enabled) {}
```

A ListIterator can remove disabled steps and insert required validation steps while preserving sequence.

For shared workflow configuration, build a new immutable list and publish it atomically instead of exposing concurrent in-place ListIterator mutations.

## **9. Interviewer follow-up questions**

**Q: What happens if next is immediately followed by previous?**

Both calls return the same element, assuming no intervening modification. The cursor moves forward and then backward.

**Q: Why is ListIterator.add legal before next but set is not?**

Add operates at the cursor position. Set operates on the last element returned by next or previous, which does not exist before traversal begins.

## **10. Key takeaway**

**ListIterator safely coordinates supported bidirectional traversal mutations through cursor and last-returned-element state, but does not provide concurrent-access safety.**

# **Q056. Why do snapshot and weakly consistent iterators return different results under concurrent writes?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Expert\
**Interview type:** Concurrent Collections / Consistency Models / Java Memory Model / Read-Write Trade-offs\
**Java version:** Java 8+; OpenJDK 17/21

## **1. Interview-style answer — 60 seconds**

Snapshot iterators and weakly consistent iterators provide different traversal consistency guarantees.

CopyOnWriteArrayList creates iterators over the backing-array reference that existed when the iterator was created. Subsequent writes publish a replacement array, so an existing iterator continues traversing its original structural snapshot.

ConcurrentHashMap and ConcurrentLinkedQueue instead provide weakly consistent iterators. These can traverse concurrently with modifications without throwing ConcurrentModificationException, but they do not necessarily represent one atomic point-in-time view.

They may observe some changes occurring during traversal while missing others.

Snapshot iteration is useful for read-heavy workloads requiring stable membership during traversal, whereas weak consistency is suitable for frequently updated concurrent registries and monitoring.

Neither model automatically creates deep snapshots of mutable elements or establishes multi-operation business consistency.

## **2. Gotcha / common misconception**

Developers often interpret:

```
Thread-safe collection
```

as:

```
Every traversal returns an atomic snapshot.
```

That is incorrect.

Thread safety and snapshot consistency are separate properties.

### **Iterator consistency models**

| Model                   | Example                      | Concurrent modification behavior                  |
| ----------------------- | ---------------------------- | ------------------------------------------------- |
| Fail-fast               | ArrayList                    | May throw ConcurrentModificationException         |
| Snapshot                | CopyOnWriteArrayList         | Traverses captured backing array                  |
| Weakly consistent       | ConcurrentHashMap            | May observe concurrent changes                    |
| Weakly consistent       | ConcurrentLinkedQueue        | Traverses safely without a fixed global snapshot  |
| Externally synchronized | Synchronized list under lock | Stable structure while all writers honor the lock |

## **3. Problematic Java code**

The following example assumes a ConcurrentHashMap iterator behaves like a frozen snapshot.

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

public class WeakConsistencyGotcha {

    public static void main(String[] args)
            throws InterruptedException {

        var map =
                new ConcurrentHashMap<String, Integer>();

        map.put("A", 1);
        map.put("B", 2);

        Iterator<String> iterator =
                map.keySet().iterator();

        var completed = new CountDownLatch(1);

        Thread writer = new Thread(() -> {

            try {

                map.remove("B");

                map.put("C", 3);

            } finally {

                completed.countDown();
            }
        });

        writer.start();

        completed.await();

        List<String> observed =
                new ArrayList<>();

        iterator.forEachRemaining(observed::add);

        observed.sort(String::compareTo);

        System.out.println(
                "Iterator observed: " + observed
        );

        System.out.println(
                "Current map: "
                        + new java.util.TreeMap<>(map)
        );

        writer.join();
    }
}
```

## **4. Expected output or behavior**

A possible OpenJDK 17/21 result is:

```
Iterator observed: [A, C]
Current map: {A=1, C=3}
```

The exact iterator contents are not a portable snapshot guarantee.

The latch ensures that the writer completes its updates before the main thread continues consuming the iterator. It does not convert the previously created iterator into a snapshot iterator.

The final map is deterministically:

```
{A=1, C=3}
```

because the writer has completed and no other mutations occur.

## **5. Corrected Java code**

### **Solution A: CopyOnWriteArrayList snapshot traversal**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.CountDownLatch;

public class SnapshotIteratorSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var values =
                new CopyOnWriteArrayList<>(
                        List.of("A", "B")
                );

        var iterator = values.iterator();

        var completed = new CountDownLatch(1);

        Thread writer = new Thread(() -> {

            try {

                values.remove("B");

                values.add("C");

            } finally {

                completed.countDown();
            }
        });

        writer.start();

        completed.await();

        List<String> observed =
                new ArrayList<>();

        iterator.forEachRemaining(observed::add);

        System.out.println(
                "Snapshot: " + observed
        );

        System.out.println(
                "Current list: " + values
        );

        writer.join();
    }
}
```

**Output:**

```
Snapshot: [A, B]
Current list: [A, C]
```

The iterator continues reading the original backing array.

### **Solution B: Atomic immutable registry snapshots**

For read-heavy configuration and routing registries, publish a complete immutable state object.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.atomic.AtomicReference;

public class ImmutableRegistry {

    private final AtomicReference<Map<String, String>>
            state = new AtomicReference<>(Map.of());

    public void register(
            String service,
            String endpoint
    ) {

        state.updateAndGet(previous -> {

            var replacement =
                    new HashMap<>(previous);

            replacement.put(service, endpoint);

            return Map.copyOf(replacement);
        });
    }

    public Map<String, String> snapshot() {

        return state.get();
    }

    public static void main(String[] args) {

        var registry = new ImmutableRegistry();

        registry.register(
                "orders",
                "orders-v1"
        );

        Map<String, String> snapshot =
                registry.snapshot();

        registry.register(
                "orders",
                "orders-v2"
        );

        registry.register(
                "payments",
                "payments-v1"
        );

        System.out.println(
                new java.util.TreeMap<>(snapshot)
        );

        System.out.println(
                new java.util.TreeMap<>(
                        registry.snapshot()
                )
        );
    }
}
```

**Output:**

```
{orders=orders-v1}
{orders=orders-v2, payments=payments-v1}
```

The update function must remain side-effect-free because AtomicReference.updateAndGet may invoke it repeatedly during CAS contention.

### **Solution C: Atomic multi-entry configuration replacement**

If multiple configuration entries must change together, publish them together rather than performing separate register calls.

```java
import java.util.Map;
import java.util.concurrent.atomic.AtomicReference;

public class RoutingConfiguration {

    record Snapshot(
            long version,
            Map<String, String> routes
    ) {

        Snapshot {

            routes = Map.copyOf(routes);
        }
    }

    private final AtomicReference<Snapshot> current =
            new AtomicReference<>(
                    new Snapshot(0, Map.of())
            );

    public void publish(Snapshot candidate) {

        current.updateAndGet(existing ->
                candidate.version() > existing.version()
                        ? candidate
                        : existing
        );
    }

    public Snapshot snapshot() {

        return current.get();
    }

    public static void main(String[] args) {

        var configuration =
                new RoutingConfiguration();

        configuration.publish(
                new Snapshot(
                        1,
                        Map.of(
                                "orders", "orders-v1",
                                "payments", "payments-v1"
                        )
                )
        );

        Snapshot old =
                configuration.snapshot();

        configuration.publish(
                new Snapshot(
                        2,
                        Map.of(
                                "orders", "orders-v2",
                                "payments", "payments-v2"
                        )
                )
        );

        System.out.println(old.version());

        System.out.println(
                configuration.snapshot().version()
        );
    }
}
```

**Output:**

```
1
2
```

This example assumes versions are authoritative, globally comparable within the configuration domain and assigned consistently by the configuration source.

## **6. Why the solution works**

### **Copy-on-write structural snapshot**

```mermaid
flowchart LR
    existing["Existing iterator"] --> original["Backing array V1: A, B"]
    writer["Writer"] --> copy["Copy and modify array"]
    original --> copy --> replacement["Backing array V2: A, C"]
    list["CopyOnWriteArrayList"] -->|Current| replacement
    latest["New iterator"] --> replacement
```

The original iterator retains its reference to V1.

### **Weakly consistent traversal**

```mermaid
sequenceDiagram
    participant Writer
    participant Map as ConcurrentHashMap
    participant Reader
    Reader->>Map: Create iterator
    Reader->>Map: Traverse first region
    Writer->>Map: Remove existing mapping
    Writer->>Map: Insert new mapping
    Reader->>Map: Traverse remaining regions
    Note over Map,Reader: Reader may observe some concurrent changes
    Note over Map,Reader: No global atomic snapshot is guaranteed
```

## **7. Internal implementation and complexity**

### **7.1 CopyOnWriteArrayList internals**

OpenJDK 17/21 uses a volatile backing-array reference and coordinates mutations through a lock.

Conceptually:

```java
private transient volatile Object[] array;
```

A mutation follows this general pattern:

```java
synchronized (lock) {

    Object[] previous = getArray();

    Object[] replacement =
            Arrays.copyOf(
                    previous,
                    previous.length + 1
            );

    replacement[previous.length] = element;

    setArray(replacement);
}
```

An iterator captures the current array:

```java
public Iterator<E> iterator() {

    return new COWIterator<>(
            getArray(),
            0
    );
}
```

These are simplified implementation excerpts.

### **7.2 Java Memory Model proof**

```mermaid
flowchart LR
    init["Writer initializes replacement array"]
    init -->|Program order| publish["Volatile write of array reference"]
    publish -->|Synchronizes with| load["Subsequent volatile read"]
    load -->|Program order| access["Reader accesses initialized array"]
```

By transitivity:

\\[ Initialization \\;\xrightarrow{hb}\\; ReaderAccess \\]

This safely publishes the replacement array and writes preceding publication.

It does not automatically make later mutations of objects referenced by the array thread-safe.

### **7.3 Shallow snapshot gotcha**

```java
import java.util.concurrent.CopyOnWriteArrayList;

public class ShallowSnapshotGotcha {

    static final class Task {

        String status = "PENDING";
    }

    public static void main(String[] args) {

        var values =
                new CopyOnWriteArrayList<Task>();

        Task task = new Task();

        values.add(task);

        var iterator = values.iterator();

        task.status = "COMPLETED";

        System.out.println(
                iterator.next().status
        );
    }
}
```

**Output:**

```
COMPLETED
```

The snapshot freezes the array's element references, not the internal state of the referenced objects.

This example is single-threaded. Cross-thread mutation of status would require its own synchronization.

### **7.4 ConcurrentHashMap traversal internals**

Modern ConcurrentHashMap uses a hash table containing bins, with implementation-specific coordination for updates.

Its traversal machinery can follow forwarding nodes during resizing and traverse the appropriate old and new table regions.

Important implementation components include:

- Traverser.
- BaseIterator.
- ForwardingNode.
- TableStack.

This allows traversal to coexist with resizing without locking the entire map.

It does not imply that every visited mapping existed simultaneously.

### **7.5 Write amplification mathematics**

Let:

- N = number of references in a CopyOnWriteArrayList.
- W = mutations per second that copy the backing array.
- R = reference width in bytes.

Approximate reference-copy traffic:

\\[ B=NWR \\]

Assume:

```
List size:              100,000 elements
Copy-producing writes:  1,000 per second
Reference width:        4 bytes
```

Then:

\\[ B=100,000\times1,000\times4 \\]

\\[ B=400,000,000\text{ bytes/second} \\]

Approximately 381.5 MiB/s of reference-copy traffic.

This excludes object headers, allocation overhead, garbage collection and other memory accesses.

Four-byte references are an illustrative compressed-reference assumption, not a universal JVM property.

### **7.6 Snapshot retention**

If K distinct historical arrays remain reachable through long-lived iterators, approximate retained reference storage can approach:

\\[ O(KN) \\]

assuming similar array sizes.

Historical arrays can also retain elements removed from the current collection.

### **Complexity comparison**

| Operation             | CopyOnWriteArrayList | ConcurrentHashMap                             |
| --------------------- | -------------------- | --------------------------------------------- |
| Read                  | O(1) indexed access  | Expected O(1) key lookup                      |
| Insert                | O(N)                 | Expected O(1), collision and resize dependent |
| Remove                | O(N)                 | Expected O(1), collision dependent            |
| Create iterator       | O(1)                 | Typically O(1)                                |
| Traverse              | O(N)                 | Depends on mappings and table traversal       |
| Traversal consistency | Structural snapshot  | Weakly consistent                             |
| Iterator removal      | Unsupported          | Supported by applicable map-view iterators    |

## **8. Production best practices**

### **Spring Boot configuration registry design**

For routing configuration, feature flags or authorization policy snapshots, prefer immutable versioned state when multiple entries must be observed consistently.

```mermaid
flowchart TD
    source["Configuration source"] --> validate["Validate candidate version"]
    validate --> snapshot["Build immutable snapshot"]
    snapshot --> publish["AtomicReference publication"]
    publish --> first["Request thread 1"]
    publish --> second["Request thread 2"]
    publish --> third["Request thread 3"]
```

Each request should capture the snapshot once and use that same reference throughout the operation.

Repeatedly reading the AtomicReference during one business operation can mix configuration versions.

For distributed configuration:

- Use authoritative versioning.
- Reject stale updates.
- Validate complete candidate state before publication.
- Track applied version and propagation delay.
- Define rollback and recovery semantics.

AtomicReference guarantees local publication, not simultaneous activation across all service instances.

### **Collection selection**

| Requirement                            | Preferred approach                            |
| -------------------------------------- | --------------------------------------------- |
| Rare writes, frequent stable traversal | CopyOnWriteArrayList                          |
| Frequently updated key-value registry  | ConcurrentHashMap                             |
| Atomic multi-entry configuration       | Immutable state with AtomicReference          |
| Exact snapshot of mutable shared state | Coordinated locking or transactional snapshot |
| Approximate operational metrics        | Weakly consistent traversal where acceptable  |

## **9. Interviewer follow-up questions**

\*\*Q: Does new HashMap

(concurrentHashMap) produce an atomic snapshot?\*\*

No. Copying a concurrently modified map generally traverses its weakly consistent view. The resulting copy may combine mappings observed at different times.

**Q: Does CopyOnWriteArrayList make its elements immutable?**

No. It provides structural snapshot semantics for the array of references. Referenced objects require independent immutability or synchronization.

## **10. Key takeaway**

**Snapshot iteration freezes collection membership at iterator creation; weakly consistent iteration tolerates concurrent updates without promising a single point-in-time view. Choose according to business consistency requirements.**

# **Q057. How can incorrect Spliterator characteristics produce incorrect stream results?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Expert\
**Interview type:** Stream Internals / Parallel Decomposition / Optimization Contracts / Algorithm Mathematics\
**Java version:** Java 8+; Java 17/21 implementation focus

## **1. Interview-style answer — 60 seconds**

A Spliterator describes both how a data source is traversed and how it can be partitioned for parallel processing.

Its characteristics, such as SIZED, SUBSIZED, SORTED and DISTINCT, are semantic promises rather than optional performance suggestions.

The Stream implementation can use these promises to eliminate redundant operations or preallocate storage. For example, if a source falsely advertises DISTINCT, a distinct operation may be optimized away. If it falsely advertises SIZED, count may return an incorrect estimated size without traversing the source.

Incorrect splitting can also lose or duplicate elements.

A custom Spliterator must accurately describe its source, maintain valid size estimates, produce non-overlapping partitions and preserve encounter order when required. Correctness takes precedence over advertising additional optimization characteristics.

## **2. Gotcha / common misconception**

Developers sometimes add every apparently beneficial characteristic:

```java
Spliterator.ORDERED
        | Spliterator.SIZED
        | Spliterator.SUBSIZED
        | Spliterator.DISTINCT
        | Spliterator.SORTED
```

without proving that the source satisfies those contracts.

Characteristics are assertions consumed by the stream framework.

A false assertion can change the computed result.

### **Characteristic contract matrix**

| Characteristic | Hex value | Meaning                                                                  |
| -------------- | --------- | ------------------------------------------------------------------------ |
| DISTINCT       | `0x0001`  | Encountered elements are pairwise distinct according to equals           |
| SORTED         | `0x0004`  | Encounter order follows a defined sorting order                          |
| ORDERED        | `0x0010`  | Encounter order is defined                                               |
| SIZED          | `0x0040`  | Size estimate is exact under the applicable traversal assumptions        |
| NONNULL        | `0x0100`  | Encountered elements are non-null                                        |
| IMMUTABLE      | `0x0400`  | Source cannot be structurally modified                                   |
| CONCURRENT     | `0x1000`  | Source supports safe concurrent modification under its documented policy |
| SUBSIZED       | `0x4000`  | Spliterators produced by splitting are SIZED and SUBSIZED                |

A SORTED spliterator must also report ORDERED.

A top-level spliterator should not report both CONCURRENT and SIZED because concurrent structural changes can invalidate a fixed size.

## **3. Problematic Java code**

### **Example A: Falsely advertising DISTINCT**

```java
import java.util.List;
import java.util.Spliterator;
import java.util.Spliterators;
import java.util.stream.StreamSupport;

public class FalseDistinctGotcha {

    public static void main(String[] args) {

        List<Integer> values =
                List.of(1, 1, 2, 2, 3);

        Spliterator<Integer> spliterator =
                Spliterators.spliterator(
                        values,
                        Spliterator.ORDERED
                                | Spliterator.DISTINCT
                );

        List<Integer> result =
                StreamSupport.stream(
                                spliterator,
                                false
                        )
                        .distinct()
                        .toList();

        System.out.println(result);
    }
}
```

### **Example B: Falsely advertising SIZED**

```java
import java.util.List;
import java.util.Spliterator;
import java.util.Spliterators;
import java.util.stream.StreamSupport;

public class FalseSizeGotcha {

    public static void main(String[] args) {

        List<Integer> values =
                List.of(10, 20, 30);

        Spliterator<Integer> spliterator =
                Spliterators.spliterator(
                        values.iterator(),
                        100,
                        Spliterator.ORDERED
                                | Spliterator.SIZED
                );

        long count =
                StreamSupport.stream(
                                spliterator,
                                false
                        )
                        .count();

        System.out.println(count);
    }
}
```

The second example supplies an intentionally incorrect exact size.

## **4. Expected output or behavior**

For the relevant OpenJDK 17/21 stream optimizations:

**Example A:**

```
[1, 1, 2, 2, 3]
```

Expected business result:

```
[1, 2, 3]
```

The stream implementation can treat distinct as redundant because the source already claims to be distinct.

**Example B:**

```
100
```

Actual element count:

```
3
```

The count optimization can use the declared exact size without traversing the elements.

These are consequences of violating the Spliterator contract, not guarantees for arbitrary incorrect implementations.

Other pipelines may instead fail with exceptions or produce different incorrect behavior.

## **5. Corrected Java code**

### **Solution A: Use truthful source characteristics**

```java
import java.util.List;
import java.util.Spliterator;
import java.util.Spliterators;
import java.util.stream.StreamSupport;

public class CorrectCharacteristics {

    public static void main(String[] args) {

        List<Integer> values =
                List.of(1, 1, 2, 2, 3);

        Spliterator<Integer> spliterator =
                Spliterators.spliterator(
                        values,
                        Spliterator.ORDERED
                );

        List<Integer> result =
                StreamSupport.stream(
                                spliterator,
                                false
                        )
                        .distinct()
                        .toList();

        System.out.println(result);
    }
}
```

**Output:**

```
[1, 2, 3]
```

### **Solution B: Use unknown-size traversal when exact size is unavailable**

```java
import java.util.List;
import java.util.Spliterator;
import java.util.Spliterators;
import java.util.stream.StreamSupport;

public class UnknownSizeSolution {

    public static void main(String[] args) {

        var iterator =
                List.of(10, 20, 30).iterator();

        var spliterator =
                Spliterators.spliteratorUnknownSize(
                        iterator,
                        Spliterator.ORDERED
                );

        long count =
                StreamSupport.stream(
                                spliterator,
                                false
                        )
                        .count();

        System.out.println(count);
    }
}
```

**Output:**

```
3
```

### **Solution C: Implement a correctly partitioned primitive range Spliterator**

```java
import java.util.Objects;
import java.util.Spliterator;
import java.util.function.IntConsumer;
import java.util.stream.StreamSupport;

public final class IntRangeSpliterator
        implements Spliterator.OfInt {

    private int current;

    private final int fence;

    public IntRangeSpliterator(
            int startInclusive,
            int endExclusive
    ) {

        if (startInclusive > endExclusive) {

            throw new IllegalArgumentException(
                    "Invalid range"
            );
        }

        this.current = startInclusive;

        this.fence = endExclusive;
    }

    @Override
    public boolean tryAdvance(IntConsumer action) {

        Objects.requireNonNull(action);

        if (current >= fence) {

            return false;
        }

        int value = current++;

        action.accept(value);

        return true;
    }

    @Override
    public OfInt trySplit() {

        long remaining =
                (long) fence - current;

        if (remaining <= 1) {

            return null;
        }

        int start = current;

        int midpoint = (int) (
                (long) current + remaining / 2
        );

        current = midpoint;

        return new IntRangeSpliterator(
                start,
                midpoint
        );
    }

    @Override
    public long estimateSize() {

        return (long) fence - current;
    }

    @Override
    public int characteristics() {

        return ORDERED
                | SIZED
                | SUBSIZED
                | DISTINCT
                | SORTED
                | NONNULL
                | IMMUTABLE;
    }

    @Override
    public java.util.Comparator<? super Integer>
    getComparator() {

        // null denotes natural ordering.
        return null;
    }

    public static void main(String[] args) {

        int[] values =
                StreamSupport.intStream(
                                new IntRangeSpliterator(
                                        0,
                                        10
                                ),
                                true
                        )
                        .toArray();

        long sum =
                StreamSupport.intStream(
                                new IntRangeSpliterator(
                                        0,
                                        1_000_000
                                ),
                                true
                        )
                        .asLongStream()
                        .sum();

        System.out.println(
                java.util.Arrays.toString(values)
        );

        System.out.println(sum);
    }
}
```

**Output:**

```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
499999500000
```

The use of long arithmetic avoids overflow when calculating the size of a range spanning negative and positive int values.

In production, prefer `IntStream.range` for ordinary integer ranges. The custom implementation is provided to demonstrate the Spliterator contract.

## **6. Why the solution works**

### **Spliterator decomposition**

```mermaid
flowchart TD
    range["Range 0 to 16, exclusive"]
    range --> firstHalf["0 to 8"] & secondHalf["8 to 16"]
    firstHalf --> first["0 to 4"] & second["4 to 8"]
    secondHalf --> third["8 to 12"] & fourth["12 to 16"]
    first --> processFirst["Process partition"]
    second --> processSecond["Process partition"]
    third --> processThird["Process partition"]
    fourth --> processFourth["Process partition"]
    processFirst & processSecond & processThird & processFourth --> combine["Combine results"]
```

Each split returns a strict prefix of the remaining encounter-ordered range.

The original spliterator retains the suffix.

### **Stream optimization using characteristics**

```mermaid
flowchart TD
    stream["Create stream from Spliterator"] --> flags["Read source characteristics"]
    flags --> distinct{"Source DISTINCT?"}
    distinct -->|Yes| skip["Distinct operation may be eliminated"]
    distinct -->|No| dedupe["Perform deduplication"]
    skip & dedupe --> sized{"Exact output size known?"}
    sized -->|Yes| exact["Count may use exact size directly"]
    sized -->|No| traverse["Traverse to determine count"]
```

A truthful characteristic enables optimization without changing the result.

A false characteristic invalidates that assumption.

## **7. Internal implementation and splitting mathematics**

### **7.1 Partition correctness**

For a source interval:

\\[ [a,b) \\]

choose midpoint:

\\[ m=a+\left\lfloor\frac{b-a}{2}\right\rfloor \\]

The two partitions are:

\\[ L=[a,m) \\]

\\[ R=[m,b) \\]

Required invariants:

\\[ L\cap R=\varnothing \\]

\\[ L\cup R=[a,b) \\]

\\[ |L|+|R|=b-a \\]

These ensure that splitting neither duplicates nor loses elements.

### **7.2 SUBSIZED invariant**

For an exact-size spliterator:

\\[ S\_{before}=S\_{prefix}+S\_{remaining} \\]

For example:

```
Before split:  100 elements
Returned split: 50 elements
Remaining:      50 elements
```

Every child must continue satisfying the applicable exact-size contract.

### **7.3 Splitting depth**

For N elements and a target leaf size B, balanced splitting requires approximately:

\\[ d=\max\left(0,\left\lceil\log_2\frac{N}{B}\right\rceil\right) \\]

Assume:

```
N = 1,048,576
B = 16,384
```

Then:

\\[ d=\log_2 64=6 \\]

A complete balanced decomposition at this granularity produces:

\\[ 2^6=64 \\]

leaf partitions and 63 internal split nodes.

The stream framework does not necessarily use this exact target size or task count.

### **7.4 Work and span**

For a parallelizable operation with total work W, critical-path span S and P processors:

\\[ T_P\geq\max\left(\frac{W}{P},S\right) \\]

For a balanced reduction with constant-time element processing and combination:

\\[ W=O(N) \\]

An idealized decomposition down to individual elements can have:

\\[ S=O(\log N) \\]

Real execution adds scheduling, synchronization, memory-bandwidth and partition-management overhead.

### **7.5 Amdahl's Law**

If fraction f of the workload is serial:

\\[ Speedup(P)= \frac{1}{f+\frac{1-f}{P}} \\]

Assume 10% serial work and eight processors:

\\[ Speedup(8)= \frac{1}{0.1+\frac{0.9}{8}} \approx4.71 \\]

Eight processors do not imply eight-times speedup.

### **7.6 Primitive specialization**

Spliterator.OfInt avoids the requirement to represent every traversed int as an Integer.

This can reduce:

- Boxing and unboxing.
- Allocation pressure.
- Object indirection.
- Garbage-collection overhead.

Actual allocation behavior also depends on JVM optimizations and the operations in the stream pipeline.

### **7.7 Characteristics are not preserved universally**

| Stream operation | Typical characteristic implication          |
| ---------------- | ------------------------------------------- |
| filter           | Exact output size generally becomes unknown |
| map              | May destroy DISTINCT and SORTED             |
| distinct         | Establishes distinct output                 |
| sorted           | Establishes sorted output                   |
| unordered        | Relaxes encounter-order constraints         |
| flatMap          | Generally destroys exact-size information   |

OpenJDK internally represents stream optimization information through StreamOpFlag and related pipeline machinery.

Not every Spliterator characteristic maps directly to a stream optimization flag.

## **8. Production best practices**

Use existing collection spliterators or StreamSupport only when custom traversal is genuinely required.

For custom data sources, verify:

- No lost or duplicated elements across recursive splits.
- Correct encounter order.
- Exact-size accounting when SIZED is advertised.
- Correct comparator reporting for SORTED.
- Sequential and parallel result equivalence.
- Empty and singleton source behavior.
- Integer-overflow boundary cases.

### **Example verification code**

The following Java 17-compatible check can be added to the range implementation:

```java
static void verifyRange(int start, int end) {

    int[] expected =
            java.util.stream.IntStream
                    .range(start, end)
                    .toArray();

    int[] actual =
            java.util.stream.StreamSupport
                    .intStream(
                            new IntRangeSpliterator(
                                    start,
                                    end
                            ),
                            true
                    )
                    .toArray();

    if (!java.util.Arrays.equals(
            expected,
            actual
    )) {

        throw new AssertionError(
                "Parallel decomposition mismatch"
        );
    }
}
```

For enterprise data processing, use parallel streams primarily for suitable CPU-bound, independent transformations.

Avoid using a custom Spliterator to conceal unbounded database pagination, blocking remote calls or resource lifecycles that require explicit cancellation and closure.

## **9. Interviewer follow-up questions**

**Q: What is the difference between SIZED and SUBSIZED?**

SIZED establishes an exact size under its documented conditions. SUBSIZED additionally promises that spliterators produced through splitting are themselves SIZED and SUBSIZED.

**Q: Can a stream count operation skip peek entirely?**

Yes. If the stream implementation can determine the exact count without traversing elements, it may eliminate traversal and associated peek actions. Do not use peek for required business side effects.

## **10. Key takeaway**

**Spliterator characteristics are correctness contracts. False optimization metadata or incorrect partitioning can produce wrong stream results without throwing an exception.**

# **Q058. Why is modifying a stream's source during traversal unsafe?**

**Category:** Iterators, Spliterators and Structural Modification\
**Difficulty:** Advanced\
**Interview type:** Stream Non-Interference / Parallel Processing / Side Effects\
**Java version:** Java 8+; Java 17/21 examples

## **1. Interview-style answer — 60 seconds**

Java streams require behavioral parameters to be non-interfering, meaning they should not modify a non-concurrent stream source while the pipeline is executing.

For example, removing elements from an ArrayList inside its stream filter or forEach can invalidate the source's Spliterator traversal assumptions. Depending on the implementation and timing, this can cause ConcurrentModificationException, skipped elements, unexpected null values or other incorrect results.

The correct approach is to separate selection from mutation, use removeIf for bulk removal, or collect transformed results into a new collection.

Concurrent sources can support modifications under their documented consistency policies, but that does not guarantee deterministic results or exactly-once processing.

Parallel streams introduce additional concerns involving shared mutable accumulators, synchronization and associative reduction.

## **2. Gotcha / common misconception**

A stream is not a copy of its source.

```java
Stream<String> stream = values.stream();
```

does not ordinarily create an independent snapshot of values.

A stream pipeline describes computation over a source that may be traversed later.

### **Non-interference versus statelessness**

| Requirement      | Meaning                                                      |
| ---------------- | ------------------------------------------------------------ |
| Non-interference | Do not improperly modify the stream source                   |
| Statelessness    | Behavioral result does not depend on changing external state |
| Associativity    | Reduction can be regrouped without changing its meaning      |
| Thread safety    | Shared state is accessed with appropriate coordination       |

These are related but distinct requirements.

## **3. Problematic Java code**

### **Example A: Modify the source during traversal**

```java
import java.util.ArrayList;
import java.util.List;

public class StreamInterferenceGotcha {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        try {

            values.stream()
                    .forEach(value -> {

                        if ("B".equals(value)) {

                            values.remove(value);
                        }
                    });

        } catch (RuntimeException ex) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }

        System.out.println(values);
    }
}
```

### **Example B: Shared mutable parallel accumulator**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.IntStream;

public class ParallelAccumulatorGotcha {

    public static void main(String[] args) {

        List<Integer> results =
                new ArrayList<>();

        IntStream.range(0, 100_000)
                .parallel()
                .forEach(results::add);

        System.out.println(results.size());
    }
}
```

The second example does not modify the stream source, but introduces a separate unsafe shared-state problem.

## **4. Expected output or behavior**

**Example A — representative OpenJDK 17/21 behavior:**

```
ConcurrentModificationException
[A, C, D]
```

The list mutation is not rolled back.

ArrayList's optimized bulk traversal may detect interference only after invoking several callbacks.

**Example B:**

There is no deterministic correct output guarantee.

Possible outcomes include:

- A size smaller than 100,000.
- Exceptions.
- Missing or overwritten elements.
- Occasionally the expected size by coincidence.

Obtaining the expected size once does not establish thread safety.

## **5. Corrected Java code**

### **Solution A: Use removeIf**

```java
import java.util.ArrayList;
import java.util.List;

public class StreamRemovalSolution {

    public static void main(String[] args) {

        List<String> values =
                new ArrayList<>(
                        List.of("A", "B", "C", "D")
                );

        values.removeIf("B"::equals);

        System.out.println(values);
    }
}
```

**Output:**

```
[A, C, D]
```

### **Solution B: Build a new result**

```java
import java.util.List;

public class NonInterferingStream {

    public static void main(String[] args) {

        List<String> original =
                List.of("A", "B", "C", "D");

        List<String> filtered =
                original.stream()
                        .filter(value ->
                                !"B".equals(value)
                        )
                        .toList();

        System.out.println(original);

        System.out.println(filtered);
    }
}
```

**Output:**

```
[A, B, C, D]
[A, C, D]
```

### **Solution C: Use framework-managed parallel collection**

```java
import java.util.List;
import java.util.stream.IntStream;

public class ParallelCollectionSolution {

    public static void main(String[] args) {

        List<Integer> results =
                IntStream.range(0, 100_000)
                        .parallel()
                        .boxed()
                        .toList();

        System.out.println(results.size());

        System.out.println(results.get(0));

        System.out.println(
                results.get(results.size() - 1)
        );
    }
}
```

**Output:**

```
100000
0
99999
```

The stream implementation coordinates result accumulation and preserves encounter order for this ordered source.

### **Solution D: Use an associative reduction**

```java
import java.util.stream.IntStream;

public class ParallelReductionSolution {

    public static void main(String[] args) {

        long sum =
                IntStream.range(0, 1_000_000)
                        .parallel()
                        .asLongStream()
                        .sum();

        System.out.println(sum);
    }
}
```

**Output:**

```
499999500000
```

This avoids an externally shared mutable accumulator.

## **6. Why the solution works**

### **Unsafe source interference**

```mermaid
sequenceDiagram
    participant List as ArrayList
    participant Split as ArrayList spliterator
    participant Stream as Stream pipeline
    Stream->>Split: Begin traversal
    Split->>List: Read next element
    List-->>Split: B
    Split->>Stream: Invoke callback with B
    Stream->>List: Remove B from source
    Note over List: Elements shift and modCount changes
    Stream->>Split: Continue traversal
    Note over List,Split: Traversal assumptions are invalid
    Split-->>Stream: May throw ConcurrentModificationException
```

### **Safe parallel collection**

```mermaid
flowchart TD
    stream["Ordered stream source"]
    stream --> first["Partition 1"] & second["Partition 2"] & third["Partition 3"]
    first --> firstResult["Framework-managed result 1"]
    second --> secondResult["Framework-managed result 2"]
    third --> thirdResult["Framework-managed result 3"]
    firstResult & secondResult & thirdResult --> combine["Combine partial results"]
    combine --> result["Final ordered collection"]
```

The framework manages accumulation and combination according to the pipeline contract.

## **7. Internal implementation and complexity**

### **7.1 Lazy execution and late binding**

A stream is ordinarily evaluated when a terminal operation executes.

For well-behaved late-binding sources such as ArrayList, a modification before terminal traversal begins can be reflected in the stream.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Stream;

public class LateBindingExample {

    public static void main(String[] args) {

        var values =
                new ArrayList<>(
                        List.of("A", "B")
                );

        Stream<String> stream =
                values.stream();

        values.add("C");

        System.out.println(stream.toList());
    }
}
```

**Output:**

```
[A, B, C]
```

This differs from modifying the source during execution.

Not all stream sources have identical binding behavior.

### **7.2 ArrayListSpliterator state**

Conceptually:

```java
int index;

int fence;

int expectedModCount;
```

The fence represents the traversal's upper boundary.

During binding, the spliterator can capture the current size and modification count.

Structural modifications during traversal can invalidate these assumptions.

### **7.3 Associativity requirement**

For a reduction operator \\(\oplus\\):

\\[ (a\oplus b)\oplus c = a\oplus(b\oplus c) \\]

Integer addition is associative under Java's fixed-width modular arithmetic, although overflow may still violate business expectations.

Subtraction is not associative.

```java
int result =
        java.util.stream.IntStream
                .of(1, 2, 3, 4)
                .parallel()
                .reduce(0, (a, b) -> a - b);
```

This violates the reduction contract: subtraction is non-associative, and zero is not a two-sided identity for subtraction.

A sequential left fold would produce:

```
-10
```

A parallel regrouping can produce a different result.

Do not rely on a specific parallel result from an invalid reduction.

### **7.4 Correct reduction mathematics**

For integers from zero through N-1:

\\[ \sum\_{i=0}^{N-1}i = \frac{N(N-1)}{2} \\]

For N = 1,000,000:

\\[ \frac{1,000,000\times999,999}{2} = 499,999,500,000 \\]

Using IntStream.sum would produce an int result and overflow for this range.

Converting to LongStream before summation avoids that particular overflow.

### **7.5 Stream processing complexity**

| Operation          | Typical complexity                                   |
| ------------------ | ---------------------------------------------------- |
| filter             | O(N)                                                 |
| map                | O(N)                                                 |
| reduce             | O(N) total work                                      |
| distinct           | Expected O(N) with hashing; implementation-dependent |
| sorted             | O(N log N) worst case                                |
| collect into list  | O(N) result storage                                  |
| ArrayList.removeIf | O(N) bulk processing                                 |

Parallel execution may reduce elapsed computation time but does not eliminate total work.

Ordered stateful operations such as distinct can require significant buffering and coordination in parallel pipelines.

## **8. Production best practices**

### **Spring Boot request-processing example**

Avoid performing blocking remote operations through an uncontrolled parallel stream:

```java
orders.parallelStream()
        .forEach(order ->
                paymentClient.authorize(order)
        );
```

Potential problems include:

- Common ForkJoinPool contention.
- Unbounded pressure on downstream services.
- Difficult timeout and cancellation coordination.
- Partial side effects after a failure.
- Duplicate external effects during retries.
- Lost or inconsistent request context.

Parallel streams commonly use the shared ForkJoinPool when invoked from ordinary application threads. They do not provide a per-request downstream concurrency limit.

For external I/O, prefer explicitly bounded execution, appropriate timeouts, bulkheads and idempotency.

```mermaid
flowchart LR
    batch["Incoming batch"] --> validate["Validate and transform"]
    validate --> admit["Bounded admission"]
    admit --> workers["Controlled worker concurrency"]
    workers --> service["Payment service"]
    service --> outcomes["Persist individual outcomes"]
```

For WebFlux, an appropriate design may use bounded `flatMap` concurrency rather than a blocking parallel stream.

The selected concurrency must respect downstream connection pools, quotas and latency budgets.

### **Distributed-system non-interference**

Do not interpret a stream traversal over a live registry as a transaction.

For example, processing all currently visible jobs from a ConcurrentHashMap does not guarantee that every job is processed exactly once while other threads add or remove jobs.

Use explicit job ownership, durable state transitions and idempotent processing where required.

## **9. Interviewer follow-up questions**

**Q: Is modifying a collection before calling a stream terminal operation always illegal?**

No. Well-behaved late-binding sources can reflect modifications made before traversal begins. The source's documented binding and interference policies determine the behavior.

**Q: Does forEachOrdered make arbitrary shared mutable state safe?**

It establishes encounter-ordered action execution with a happens-before relationship between successive actions. It does not make the state safe against unrelated concurrent accesses, nor does it permit invalid source interference.

## **10. Key takeaway**

**Streams require non-interfering source access and correctly coordinated accumulation. Separate transformations from mutations and use explicit concurrency controls for external side effects.**

# **Q059. Why does ConcurrentHashMap reject null keys and values?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Intermediate\
**Interview type:** Concurrent Map Contracts / Null Semantics / Atomic Lookup\
**Java version:** Java 5+; OpenJDK 17/21 focus

## **1. Interview-style answer — 60 seconds**

ConcurrentHashMap prohibits null keys and values, unlike HashMap.

The restriction on null values is especially important for concurrent lookup semantics. If null were a valid stored value, a get returning null could mean either that the mapping was absent or that the key was explicitly mapped to null.

With an ordinary thread-confined HashMap, containsKey can distinguish these cases. In a concurrent map, however, another thread could modify the mapping between get and containsKey, making the combined observation inconsistent.

By prohibiting null values, ConcurrentHashMap gives null an unambiguous meaning for a retrieval operation: no mapping was found.

This also simplifies conditional updates and atomic computation methods. Applications requiring explicit negative results should represent them using non-null domain values, Optional or a dedicated result type.

## **2. Gotcha / common misconception**

The restriction is not simply an implementation deficiency.

```java
Map<String, String> map =
        new ConcurrentHashMap<>();
```

does not preserve every HashMap behavior.

### **Null support comparison**

| Map implementation    | Null key           | Null value |
| --------------------- | ------------------ | ---------- |
| HashMap               | Permitted          | Permitted  |
| LinkedHashMap         | Permitted          | Permitted  |
| Hashtable             | Rejected           | Rejected   |
| ConcurrentHashMap     | Rejected           | Rejected   |
| ConcurrentSkipListMap | Rejected           | Rejected   |
| Map.of                | Rejected           | Rejected   |
| TreeMap               | Ordering-dependent | Permitted  |

The absence ambiguity explains the null-value restriction particularly well. Null-key rejection is a separate part of ConcurrentHashMap's API contract.

## **3. Problematic Java code**

### **Example A: Migrating HashMap code directly**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentMapNullGotcha {

    public static void main(String[] args) {

        Map<String, String> ordinary =
                new HashMap<>();

        ordinary.put("customer-1", null);

        System.out.println(
                ordinary.containsKey("customer-1")
        );

        System.out.println(
                ordinary.get("customer-1")
        );

        Map<String, String> concurrent =
                new ConcurrentHashMap<>();

        try {

            concurrent.put("customer-1", null);

        } catch (NullPointerException ex) {

            System.out.println(
                    ex.getClass().getSimpleName()
            );
        }
    }
}
```

### **Example B: Ineffective negative caching**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public class NegativeCacheGotcha {

    public static void main(String[] args) {

        var cache =
                new ConcurrentHashMap<String, String>();

        var databaseCalls =
                new AtomicInteger();

        for (int i = 0; i < 3; i++) {

            cache.computeIfAbsent(
                    "missing-customer",
                    id -> {

                        databaseCalls.incrementAndGet();

                        return null;
                    }
            );
        }

        System.out.println(
                "Database calls: "
                        + databaseCalls.get()
        );

        System.out.println(
                "Cache size: " + cache.size()
        );
    }
}
```

## **4. Expected output or behavior**

**Example A:**

```
true
null
NullPointerException
```

**Example B:**

```
Database calls: 3
Cache size: 0
```

Returning null from computeIfAbsent does not create a mapping.

Therefore, subsequent calls can repeat the lookup.

This can cause substantial downstream load when many requests target nonexistent records.

## **5. Corrected Java code**

### **Solution A: Represent a cached negative result explicitly**

```java
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public class NegativeCachingSolution {

    public static void main(String[] args) {

        var cache =
                new ConcurrentHashMap<
                        String,
                        Optional<String>
                >();

        var databaseCalls =
                new AtomicInteger();

        for (int i = 0; i < 3; i++) {

            Optional<String> result =
                    cache.computeIfAbsent(
                            "missing-customer",
                            id -> {

                                databaseCalls
                                        .incrementAndGet();

                                return Optional.empty();
                            }
                    );

            System.out.println(result);
        }

        System.out.println(
                "Database calls: "
                        + databaseCalls.get()
        );

        System.out.println(
                "Cache size: " + cache.size()
        );
    }
}
```

**Output:**

```
Optional.empty
Optional.empty
Optional.empty
Database calls: 1
Cache size: 1
```

This example is deliberately sequential and demonstrates the difference between a missing mapping and a cached negative result.

### **Solution B: Explicit domain lookup result**

```java
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public class DomainLookupCache {

    sealed interface LookupResult
            permits Found, NotFound {}

    record Found(String customerName)
            implements LookupResult {

        Found {

            Objects.requireNonNull(customerName);
        }
    }

    enum NotFound implements LookupResult {

        INSTANCE
    }

    private final ConcurrentHashMap<
            String,
            LookupResult
            > cache = new ConcurrentHashMap<>();

    public LookupResult find(String customerId) {

        return cache.computeIfAbsent(
                customerId,
                this::lookup
        );
    }

    private LookupResult lookup(String customerId) {

        if ("customer-1".equals(customerId)) {

            return new Found("Alice");
        }

        return NotFound.INSTANCE;
    }

    public static void main(String[] args) {

        var cache = new DomainLookupCache();

        System.out.println(
                cache.find("customer-1")
        );

        System.out.println(
                cache.find("customer-2")
        );
    }
}
```

**Output:**

```
Found[customerName=Alice]
INSTANCE
```

A domain-specific result can distinguish successful lookup, authoritative absence and other explicitly modeled outcomes.

Transient infrastructure failures should not be silently converted into NotFound.

## **6. Why the solution works**

### **Ambiguous null semantics in a hypothetical concurrent map**

```mermaid
sequenceDiagram
    participant Writer
    participant Map as Hypothetical nullable concurrent map
    participant Reader
    Reader->>Map: get K
    Map-->>Reader: null
    Writer->>Map: put K with non-null value
    Reader->>Map: containsKey K
    Map-->>Reader: true
    Note over Map,Reader: Observations describe different map states
```

The reader cannot conclude that the earlier get observed a mapping to null.

### **Explicit negative caching**

```mermaid
flowchart TD
    lookup["Look up customer ID"] --> exists{"Cache mapping exists?"}
    exists -->|Yes| cached["Read cached result"]
    exists -->|No| query["Query authoritative source"]
    query --> outcome{"Authoritative outcome"}
    outcome -->|Found| found["Cache Found result"]
    outcome -->|Not found| missing["Cache NotFound result"]
    outcome -->|Infrastructure failure| fail["Propagate failure"]
```

The map itself never stores null.

## **7. Internal implementation and Java Memory Model**

### **7.1 ConcurrentHashMap.get**

Modern OpenJDK ConcurrentHashMap lookup conceptually performs:

```java
int hash = spread(key.hashCode());
```

followed by traversal of the appropriate bin.

The lookup may return null when no mapping is found.

The actual implementation handles ordinary nodes, tree bins and forwarding nodes during resizing.

Because stored values are non-null, a null result is not ambiguous with a stored null value.

### **7.2 Atomic operation null semantics**

| Operation                              | Meaning of null                          |
| -------------------------------------- | ---------------------------------------- |
| get(key) returns null                  | No mapping observed                      |
| putIfAbsent returns null               | No previous mapping; insertion succeeded |
| computeIfAbsent function returns null  | No mapping established                   |
| compute function returns null          | Mapping removed or remains absent        |
| computeIfPresent function returns null | Existing mapping removed                 |
| merge remapping function returns null  | Existing mapping removed                 |
| put(key, null)                         | NullPointerException                     |

A get returning null does not guarantee the key remains absent after the operation completes.

Another thread may insert a mapping immediately afterward.

### **7.3 Per-key happens-before relationship**

ConcurrentHashMap documents that an update for a key bears a happens-before relationship with a non-null retrieval for that key reporting the updated value.

```mermaid
flowchart LR
    init["Writer initializes immutable value"]
    init -->|Program order| put["ConcurrentHashMap.put"]
    put -->|Per-key happens-before guarantee| get["Reader get observes value"]
    get -->|Program order| access["Reader accesses initialized fields"]
```

This safely publishes state initialized before insertion.

It does not make arbitrary later mutations of the value thread-safe.

### **7.4 Complexity**

| Operation       | Typical complexity                            |
| --------------- | --------------------------------------------- |
| get             | Expected O(1)                                 |
| put             | Expected O(1), amortized with resizing        |
| putIfAbsent     | Expected O(1), contention-dependent           |
| computeIfAbsent | Lookup/update cost plus mapping-function cost |
| containsKey     | Expected O(1)                                 |

Collision patterns, tree bins, resizing and contention affect actual execution cost.

A slow computeIfAbsent mapping function can block competing updates in the affected region.

### **7.5 Negative-cache amplification**

Suppose a missing customer ID receives:

```
Requests per second: 2,000
Negative cache TTL:  10 seconds
```

Without negative caching, the application could issue approximately:

\\[ 2,000\times10=20,000 \\]

downstream lookups during ten seconds.

With a successfully coordinated negative-cache load, that interval may require only one authoritative lookup per cache instance, subject to expiration, failures and invalidation.

Across 20 independent service instances, process-local caching still permits multiple loads.

These are theoretical workload estimates, not measured throughput results.

## **8. Production best practices**

A raw ConcurrentHashMap is not a complete production cache.

It lacks built-in expiration, eviction policy, maximum-weight management and cache statistics.

For Spring Boot applications requiring bounded local caching, consider a mature cache implementation such as Caffeine.

Negative caching should include:

- Shorter TTLs where new records may appear soon.
- Maximum cache size or weight.
- Invalidation on relevant domain events.
- Distinction between authoritative absence and transient failure.
- Protection against unbounded unique-key requests.
- Tenant-aware cache keys.
- Monitoring of hit rate, load latency and eviction.

Do not execute long-running remote I/O inside ConcurrentHashMap.computeIfAbsent without understanding contention and failure behavior.

## **9. Interviewer follow-up questions**

**Q: Why does computeIfAbsent allow its mapping function to return null if the map prohibits null values?**

Null is a control result meaning that no mapping should be established. It is not stored as a map value.

**Q: Can containsKey followed by get provide a consistent view of ConcurrentHashMap?**

Not necessarily. Both operations are individually thread-safe, but another thread can remove or replace the mapping between them.

## **10. Key takeaway**

**ConcurrentHashMap reserves null for absence and control semantics. Represent legitimate negative results with explicit non-null values and use atomic map operations for conditional updates.**

# **Q060. Why is containsKey followed by put unsafe even with ConcurrentHashMap?**

**Category:** Concurrent Collections and Thread Safety\
**Difficulty:** Advanced\
**Interview type:** Check-Then-Act Race / Linearizability / Atomic Operations / Idempotency\
**Java version:** Java 8+; Java 17/21 examples

## **1. Interview-style answer — 60 seconds**

ConcurrentHashMap makes individual operations such as containsKey and put thread-safe, but it does not automatically make a sequence of operations atomic.

In a check-then-act pattern, two threads can both observe that a key is absent and then independently insert values or execute the same business action.

This is a time-of-check-to-time-of-use race.

The correct operation depends on the requirement. Use putIfAbsent for atomic conditional insertion, computeIfAbsent for coordinated initialization, compute for atomic per-key transformations and merge for suitable accumulation operations.

However, these methods only coordinate operations within the map's consistency boundary. They do not make database writes, remote API calls or distributed business transactions exactly once.

For distributed idempotency, use durable uniqueness constraints, transactional state transitions and appropriate downstream idempotency mechanisms.

## **2. Gotcha / common misconception**

The following is not atomic:

```java
if (!map.containsKey(key)) {

    map.put(key, value);
}
```

Even when map is a ConcurrentHashMap.

Thread safety of individual operations does not imply thread safety of their composition.

### **Atomicity boundaries**

| Operation                            | Atomic conditional update?                   |
| ------------------------------------ | -------------------------------------------- |
| containsKey                          | Individual lookup only                       |
| put                                  | Individual mapping update                    |
| containsKey followed by put          | No                                           |
| putIfAbsent                          | Yes                                          |
| computeIfAbsent                      | Yes, within its per-key computation contract |
| compute                              | Yes, within its per-key computation contract |
| merge                                | Yes, within its per-key computation contract |
| Updates to two independent keys      | Not automatically                            |
| Map update plus database transaction | Not automatically                            |

## **3. Problematic Java code**

The following example forces both threads to observe absence before either inserts a mapping.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.atomic.AtomicInteger;

public class CheckThenActRace {

    public static void main(String[] args)
            throws InterruptedException {

        var map =
                new ConcurrentHashMap<String, String>();

        var bothChecked =
                new CyclicBarrier(2);

        var businessExecutions =
                new AtomicInteger();

        Runnable task = () -> {

            if (!map.containsKey("order-101")) {

                await(bothChecked);

                businessExecutions.incrementAndGet();

                map.put(
                        "order-101",
                        "PROCESSED"
                );
            }
        };

        Thread first = new Thread(task);

        Thread second = new Thread(task);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(
                "Business executions: "
                        + businessExecutions.get()
        );

        System.out.println(
                "Map size: " + map.size()
        );

        System.out.println(
                map.get("order-101")
        );
    }

    private static void await(
            CyclicBarrier barrier
    ) {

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

Under normal execution without interruption:

```
Business executions: 2
Map size: 1
PROCESSED
```

The map remains structurally valid.

The business operation executes twice.

This is a particularly dangerous failure mode because the final map state appears correct.

## **5. Corrected Java code**

### **Solution A: Atomic conditional insertion with putIfAbsent**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

public class PutIfAbsentSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var claims =
                new ConcurrentHashMap<String, Boolean>();

        var executions =
                new AtomicInteger();

        var start =
                new CountDownLatch(1);

        Runnable task = () -> {

            try {

                start.await();

                if (claims.putIfAbsent(
                        "order-101",
                        Boolean.TRUE
                ) == null) {

                    executions.incrementAndGet();
                }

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
                "Business executions: "
                        + executions.get()
        );

        System.out.println(
                "Claims: " + claims.size()
        );
    }
}
```

**Output:**

```
Business executions: 1
Claims: 1
```

This establishes a process-local, one-winner claim for the demonstrated key.

**Important limitation:** If the winning thread fails after claiming the key but before completing the business operation, the claim can remain without successful processing.

This is not a complete retryable idempotency mechanism.

### **Solution B: Atomic initialization with computeIfAbsent**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

public class ComputeIfAbsentSolution {

    record Customer(String id) {}

    public static void main(String[] args)
            throws InterruptedException {

        var cache =
                new ConcurrentHashMap<String, Customer>();

        var initializations =
                new AtomicInteger();

        var start =
                new CountDownLatch(1);

        Runnable task = () -> {

            try {

                start.await();

                cache.computeIfAbsent(
                        "customer-1",
                        id -> {

                            initializations
                                    .incrementAndGet();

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
                "Initializations: "
                        + initializations.get()
        );

        System.out.println(
                cache.get("customer-1")
        );
    }
}
```

**Output:**

```
Initializations: 1
Customer[id=customer-1]
```

This assumes successful non-null initialization, no removal and no competing replacement.

It does not imply that computeIfAbsent executes its mapping function only once for a key throughout the application's lifetime.

### **Solution C: Atomic counters with merge**

```java
import java.util.concurrent.ConcurrentHashMap;

public class AtomicMergeSolution {

    public static void main(String[] args)
            throws InterruptedException {

        var counters =
                new ConcurrentHashMap<String, Long>();

        Runnable increment = () -> {

            for (int i = 0; i < 100_000; i++) {

                counters.merge(
                        "orders",
                        1L,
                        Long::sum
                );
            }
        };

        Thread first = new Thread(increment);

        Thread second = new Thread(increment);

        first.start();
        second.start();

        first.join();
        second.join();

        System.out.println(
                counters.get("orders")
        );
    }
}
```

**Output:**

```
200000
```

Compare this with the unsafe read-modify-write operation:

```java
counters.put(
        "orders",
        counters.getOrDefault("orders", 0L) + 1
);
```

Concurrent increments can overwrite one another.

### **Solution D: Atomic immutable state transition**

```java
import java.util.concurrent.ConcurrentHashMap;

public class AtomicOrderTransition {

    enum Status {

        PENDING,
        PROCESSING,
        COMPLETED
    }

    record OrderState(
            Status status,
            long version
    ) {}

    private final ConcurrentHashMap<
            String,
            OrderState
            > orders = new ConcurrentHashMap<>();

    public void register(String orderId) {

        orders.putIfAbsent(
                orderId,
                new OrderState(
                        Status.PENDING,
                        0
                )
        );
    }

    public boolean claim(String orderId) {

        OrderState previous =
                orders.get(orderId);

        if (previous == null
                || previous.status() != Status.PENDING) {

            return false;
        }

        OrderState replacement =
                new OrderState(
                        Status.PROCESSING,
                        Math.incrementExact(
                                previous.version()
                        )
                );

        return orders.replace(
                orderId,
                previous,
                replacement
        );
    }

    public static void main(String[] args) {

        var service =
                new AtomicOrderTransition();

        service.register("order-101");

        System.out.println(
                service.claim("order-101")
        );

        System.out.println(
                service.claim("order-101")
        );
    }
}
```

**Output:**

```
true
false
```

The conditional replace compares the current value with the expected value using the map's equality semantics.

The immutable versioned state makes the intended transition explicit.

The example does not implement claim expiration, completion, cancellation or recovery.

## **6. Why the solution works**

### **Check-then-act race interleaving**

```mermaid
sequenceDiagram
    participant First as Thread 1
    participant Map as ConcurrentHashMap
    participant Second as Thread 2
    First->>Map: containsKey order-101
    Map-->>First: false
    Second->>Map: containsKey order-101
    Map-->>Second: false
    First->>First: Execute business action
    Second->>Second: Execute business action
    First->>Map: put PROCESSED
    Second->>Map: put PROCESSED
    Note over First,Second: One mapping exists, but the action was executed twice
```

### **Atomic conditional insertion**

```mermaid
sequenceDiagram
    participant First as Thread 1
    participant Map as ConcurrentHashMap
    participant Second as Thread 2
    First->>Map: putIfAbsent order-101
    Map-->>First: null
    Second->>Map: putIfAbsent order-101
    Map-->>Second: Existing claim
    First->>First: Execute business action
    Second->>Second: Skip duplicate execution
```

Either thread can win.

The identity of the winner is nondeterministic, but the number of successful claims is one under the stated conditions.

## **7. Internal implementation, atomicity and Java Memory Model**

### **7.1 Linearizability**

A linearizable operation appears to take effect at a single logical instant between invocation and completion.

For a conditional insertion:

\\[ t\_{invocation} \leq t\_{linearization} \leq t\_{completion} \\]

The combined check and insertion must appear atomic relative to competing operations on the same mapping.

Two individually linearizable operations do not automatically form one linearizable compound operation.

### **7.2 Modern ConcurrentHashMap update mechanisms**

OpenJDK 17/21 does not use the fixed segment-based architecture associated with older Java versions.

Relevant implementation mechanisms include:

- CAS for suitable empty-bin insertion.
- Bin-level synchronization for certain contended updates.
- Tree-bin coordination.
- Cooperative table resizing.
- Volatile and atomic table access.
- Reservation nodes in applicable computation paths.

The exact linearization point depends on the operation and execution path.

### **7.3 CAS conceptual model**

```java
boolean compareAndSet(
        expected,
        replacement
);
```

Conceptually:

```
If current state equals expected:
    atomically publish replacement
    return success
Otherwise:
    return failure
```

For the actual ConcurrentHashMap conditional replace API, expected-value matching follows the documented value equality semantics, not necessarily reference identity.

### **7.4 Java Memory Model publication proof**

```mermaid
flowchart LR
    init["Thread 1 constructs immutable value"]
    init -->|Program order| publish["Successful atomic map insertion"]
    publish -->|ConcurrentHashMap happens-before guarantee| read["Thread 2 retrieves published value"]
    read -->|Program order| use["Thread 2 reads initialized state"]
```

The map's publication guarantee does not establish completion of business work performed after the insertion.

For example:

```java
claims.putIfAbsent(orderId, Boolean.TRUE);

paymentService.charge(orderId);
```

Another thread observing the claim cannot infer that the payment has completed.

### **7.5 Lost-update mathematics**

Assume two threads increment a counter whose current value is X.

Unsafe execution:

```
Thread 1 reads X
Thread 2 reads X
Thread 1 writes X + 1
Thread 2 writes X + 1
```

Expected result:

\\[ X+2 \\]

Actual result:

\\[ X+1 \\]

One update is lost.

For T threads that all read the same initial value before writing:

\\[ Expected=X+T \\]

A possible final result is:

\\[ Actual=X+1 \\]

Potential lost increments:

\\[ T-1 \\]

Atomic merge or compute prevents this particular lost-update race for the mapping.

### **7.6 AtomicLong versus LongAdder versus map merge**

| Strategy                         | Update behavior                           | Read behavior                                | Main trade-off                              |
| -------------------------------- | ----------------------------------------- | -------------------------------------------- | ------------------------------------------- |
| AtomicLong                       | Atomic increment                          | Atomic individual read                       | Hot counter contention                      |
| LongAdder                        | Distributed accumulation under contention | Sum is not an atomic snapshot during updates | Higher memory, weaker aggregate observation |
| ConcurrentHashMap.merge          | Atomic per-key replacement                | Concurrent map retrieval                     | Boxing and per-key update contention        |
| ConcurrentHashMap with LongAdder | Scalable per-key frequency accumulation   | Weak aggregate snapshot                      | Mutable value lifecycle requires care       |

For high-contention frequency counters, the documented ConcurrentHashMap pattern is:

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.LongAdder;

public class FrequencyCounter {

    private final ConcurrentHashMap<
            String,
            LongAdder
            > frequencies = new ConcurrentHashMap<>();

    public void increment(String key) {

        frequencies.computeIfAbsent(
                key,
                ignored -> new LongAdder()
        ).increment();
    }

    public long count(String key) {

        LongAdder counter = frequencies.get(key);

        return counter == null
                ? 0
                : counter.sum();
    }
}
```

This is suitable when counters are not concurrently removed or replaced without additional lifecycle coordination.

If a mapping is removed between computeIfAbsent and increment, the increment can target an object no longer reachable through the map.

### **7.7 Complexity and contention**

| Operation           | Algorithmic cost                         | Contention considerations                         |
| ------------------- | ---------------------------------------- | ------------------------------------------------- |
| putIfAbsent         | Expected O(1)                            | Competing updates to affected bin                 |
| computeIfAbsent     | Expected lookup cost plus initialization | Slow mapping function can delay competing updates |
| compute             | Expected lookup cost plus remapping      | Per-key update coordination                       |
| merge               | Expected lookup cost plus merge function | Hot-key serialization                             |
| Conditional replace | Expected O(1)                            | May require retry for multi-step transformations  |

These are not hard latency guarantees.

A mapping function performing remote I/O can dominate the cost of the underlying map operation.

## **8. Production best practices**

### **8.1 Process-local versus distributed idempotency**

Consider a Spring Boot order service running on three Kubernetes pods.

```mermaid
flowchart TD
    client["Client retries order request"] --> balance["Load balancer"]
    balance --> first["Pod 1"] & second["Pod 2"] & third["Pod 3"]
    first --> firstMap["Local ConcurrentHashMap"]
    second --> secondMap["Local ConcurrentHashMap"]
    third --> thirdMap["Local ConcurrentHashMap"]
    firstMap & secondMap & thirdMap --> service["Shared business dependency"]
```

Each pod has an independent map.

Consequently, all three pods can successfully claim the same order ID in their local maps.

A process-local ConcurrentHashMap cannot establish distributed uniqueness.

### **8.2 Durable idempotency with PostgreSQL**

For business-critical processing, establish uniqueness at the authoritative persistence boundary.

```
CREATE TABLE idempotency_record (
    tenant_id       VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(200) NOT NULL,
    request_hash    VARCHAR(128) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    response_body   JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (
        tenant_id,
        idempotency_key
    ),

    CHECK (
        status IN (
            'PROCESSING',
            'COMPLETED',
            'FAILED'
        )
    )
);
```

Atomic claim:

```
INSERT INTO idempotency_record (
    tenant_id,
    idempotency_key,
    request_hash,
    status
)
VALUES (
    :tenantId,
    :idempotencyKey,
    :requestHash,
    'PROCESSING'
)
ON CONFLICT (
    tenant_id,
    idempotency_key
)
DO NOTHING;
```

The unique constraint coordinates competing insertions across application instances.

### **8.3 Spring Boot transactional order acceptance**

The following is an integration-oriented example using Spring JDBC and an application-defined transactional outbox repository.

```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderAcceptanceService {

    private final JdbcTemplate jdbc;

    private final OutboxRepository outbox;

    public OrderAcceptanceService(
            JdbcTemplate jdbc,
            OutboxRepository outbox
    ) {

        this.jdbc = jdbc;

        this.outbox = outbox;
    }

    @Transactional
    public boolean accept(
            String tenantId,
            String idempotencyKey,
            String requestHash,
            String orderId
    ) {

        int inserted = jdbc.update(
                """
                INSERT INTO idempotency_record (
                    tenant_id,
                    idempotency_key,
                    request_hash,
                    status
                )
                VALUES (?, ?, ?, 'PROCESSING')
                ON CONFLICT (
                    tenant_id,
                    idempotency_key
                )
                DO NOTHING
                """,
                tenantId,
                idempotencyKey,
                requestHash
        );

        if (inserted == 0) {

            return false;
        }

        outbox.saveOrderAccepted(
                tenantId,
                orderId,
                idempotencyKey
        );

        return true;
    }
}
```

This assumes the outbox repository participates in the same database transaction and does not publish directly to an external broker.

The example demonstrates durable conditional acceptance, not a complete idempotency API.

A complete implementation must also:

- Compare request hashes when an idempotency key already exists.
- Reject reuse of a key for a different request.
- Return the previously recorded outcome when appropriate.
- Define in-progress request behavior.
- Establish completion and failure transitions.
- Implement recovery for abandoned work.
- Validate tenant ownership and authorization.
- Define retention and cleanup policies.

### **8.4 Distributed execution architecture**

```mermaid
sequenceDiagram
    participant Client
    participant API as Order API
    participant DB as PostgreSQL
    participant Publisher as Outbox publisher
    participant Kafka
    participant Worker as Order worker
    Client->>API: Submit order with idempotency key
    API->>DB: Begin transaction
    alt New request
        API->>DB: Insert unique idempotency record
        API->>DB: Persist outbox event
        API->>DB: Commit transaction
        API-->>Client: Accepted
    else Existing request
        API->>DB: Read existing request state
        API-->>Client: Existing outcome or conflict
    end
    Publisher->>DB: Read unpublished outbox event
    Publisher->>Kafka: Publish event
    Kafka->>Worker: Deliver event
    Worker->>DB: Perform idempotent state transition
    Worker->>DB: Persist processing outcome
```

The transactional outbox addresses the database-and-message-publication consistency boundary.

It does not prevent duplicate message delivery.

Consumers must remain idempotent.

### **8.5 External payment side-effect limitation**

A database uniqueness constraint cannot independently guarantee exactly-once execution of an external payment API.

Consider:

```mermaid
sequenceDiagram
    participant Worker
    participant Provider as Payment provider
    participant DB as Local database
    Worker->>Provider: Charge payment
    Provider-->>Worker: Payment successful
    Note over Worker,DB: Worker crashes before local completion is persisted
    Worker->>DB: Recovery reads incomplete state
    Note over Worker,Provider: Retrying may duplicate the payment without provider idempotency
```

A robust solution requires an external idempotency key supported by the payment provider, durable local state and reconciliation of ambiguous outcomes.

### **8.6 Production failure-mode analysis**

| Failure mode                                | Consequence                        | Mitigation                              |
| ------------------------------------------- | ---------------------------------- | --------------------------------------- |
| Check-then-act race                         | Duplicate business action          | Atomic conditional update               |
| Process crashes after local claim           | Work may remain incomplete         | Durable recoverable state               |
| Multiple pods use local claims              | Cross-instance duplicate execution | Shared authoritative uniqueness         |
| Remote timeout after successful side effect | Ambiguous outcome                  | Provider idempotency and reconciliation |
| Long-running map computation                | Update contention                  | Separate loading and coordination       |
| Concurrent removal of mutable counter       | Lost detached updates              | Explicit value lifecycle                |
| Duplicate Kafka delivery                    | Repeated processing                | Idempotent consumer transaction         |
| Reused key with different request           | Incorrect deduplication            | Request-hash validation                 |

### **8.7 Observability**

Recommended application metrics include:

| Metric                               | Purpose                           |
| ------------------------------------ | --------------------------------- |
| `idempotency_claim_total`            | Track successful claims           |
| `idempotency_duplicate_total`        | Measure duplicate submissions     |
| `idempotency_conflict_total`         | Detect incompatible key reuse     |
| `idempotency_inflight`               | Monitor unfinished processing     |
| `idempotency_oldest_pending_seconds` | Detect abandoned work             |
| `outbox_pending_total`               | Monitor publication backlog       |
| `outbox_publish_failure_total`       | Detect messaging failures         |
| `payment_reconciliation_total`       | Track ambiguous external outcomes |

These are proposed metric names, not automatically provided Spring Boot metrics.

Avoid using individual order IDs or idempotency keys as metric labels because they introduce unbounded cardinality.

## **9. Interviewer follow-up questions**

**Q: Does computeIfAbsent guarantee exactly-once execution of a business operation?**

No. It provides atomic computation semantics within the map. The mapping function can execute again after a null result, exception, removal or later absence. It also cannot coordinate external side effects or survive process failure by itself.

**Q: Can ConcurrentHashMap atomically update two independent keys?**

Not through ordinary independent per-key operations. A multi-key invariant requires a higher-level synchronization mechanism, immutable aggregate replacement, transactional storage or another explicitly designed consistency boundary.

## **10. Key takeaway**

**Thread-safe operations do not automatically compose into atomic workflows. Use atomic map operations for local invariants and durable transactional mechanisms for distributed business correctness.**

# **Batch 6 — Consolidated interview revision guide**

## **1. Rapid-fire interview answers**

| ID   | Topic                       | One-line interview answer                                                                                           |
| ---- | --------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Q051 | Single-threaded CME         | ConcurrentModificationException can detect invalid structural modification during traversal even within one thread. |
| Q052 | Best-effort fail-fast       | An iterator may terminate or continue without detecting every illegal modification.                                 |
| Q053 | Structural modification     | ArrayList.set normally preserves traversal structure, whereas add changes modCount.                                 |
| Q054 | Iterator.remove             | Removal requires a previously returned element that has not already been removed.                                   |
| Q055 | ListIterator                | Bidirectional traversal and coordinated mutation depend on cursor and last-returned-element state.                  |
| Q056 | Iterator consistency        | Snapshot iterators freeze membership; weakly consistent iterators tolerate concurrent changes.                      |
| Q057 | Spliterator characteristics | Incorrect characteristics can cause stream optimizations to produce incorrect results.                              |
| Q058 | Stream interference         | Modifying a non-concurrent stream source during execution violates non-interference requirements.                   |
| Q059 | ConcurrentHashMap nulls     | Null represents absence or a computation control result, not a stored mapping.                                      |
| Q060 | Check-then-act race         | Individually thread-safe operations do not make a compound operation atomic.                                        |

## **2. Iterator implementation comparison**

| Property                                           | ArrayList                                 | LinkedList                                | CopyOnWriteArrayList | ConcurrentHashMap                      |
| -------------------------------------------------- | ----------------------------------------- | ----------------------------------------- | -------------------- | -------------------------------------- |
| Iterator consistency                               | Fail-fast                                 | Fail-fast                                 | Snapshot             | Weakly consistent                      |
| Concurrent modification permitted during traversal | No, outside supported iterator operations | No, outside supported iterator operations | Yes                  | Yes                                    |
| Guaranteed CME detection                           | No                                        | No                                        | Not applicable       | Not applicable                         |
| Iterator.remove                                    | Supported                                 | Supported                                 | Unsupported          | Supported by applicable view iterators |
| Bidirectional ListIterator                         | Yes                                       | Yes                                       | Yes, read-only       | No                                     |
| Stable structural snapshot                         | No                                        | No                                        | Yes                  | No                                     |
| Deep snapshot of mutable elements                  | No                                        | No                                        | No                   | No                                     |
| Collection thread-safe                             | No                                        | No                                        | Yes                  | Yes                                    |

### **Important terminology**

The expression *fail-safe iterator* is frequently used in interviews, but it is not a precise standard Java iterator consistency category.

Prefer the documented terminology:

- Fail-fast.
- Snapshot.
- Weakly consistent.

## **3. Iterator operation complexity cheat sheet**

| Operation              | ArrayList                  | LinkedList | CopyOnWriteArrayList        |
| ---------------------- | -------------------------- | ---------- | --------------------------- |
| Create iterator        | O(1)                       | O(1)       | O(1)                        |
| next                   | O(1)                       | O(1)       | O(1)                        |
| previous               | O(1)                       | O(1)       | O(1)                        |
| Iterator.remove        | O(N) worst case            | O(1)       | Unsupported                 |
| ListIterator.set       | O(1)                       | O(1)       | Unsupported                 |
| ListIterator.add       | O(N) worst case            | O(1)       | Unsupported                 |
| Complete traversal     | O(N)                       | O(N)       | O(N)                        |
| Bulk predicate removal | O(N) for OpenJDK ArrayList | O(N)       | Generally O(N) with copying |

These bounds assume constant-time predicates and exclude contention, allocation latency and garbage-collection overhead.

## **4. Spliterator characteristics of common collections**

Representative OpenJDK 17/21 behavior:

| Collection or view         | Principal characteristics                                |
| -------------------------- | -------------------------------------------------------- |
| ArrayList                  | ORDERED, SIZED, SUBSIZED                                 |
| LinkedList                 | ORDERED, SIZED, SUBSIZED                                 |
| HashSet                    | DISTINCT, SIZED at initial source level                  |
| LinkedHashSet              | DISTINCT, ORDERED, SIZED, SUBSIZED                       |
| TreeSet                    | DISTINCT, SORTED, ORDERED, SIZED at initial source level |
| CopyOnWriteArrayList       | IMMUTABLE, ORDERED, SIZED, SUBSIZED                      |
| ConcurrentHashMap.keySet   | CONCURRENT, DISTINCT, NONNULL                            |
| ConcurrentHashMap.values   | CONCURRENT, NONNULL                                      |
| ConcurrentHashMap.entrySet | CONCURRENT, DISTINCT, NONNULL                            |
| ConcurrentLinkedQueue      | CONCURRENT, ORDERED, NONNULL                             |

Characteristics can differ between the original spliterator and spliterators returned by trySplit.

For example, a HashSet spliterator's initial exact-size property does not imply that every resulting partition has an exact known size.

### **Inspecting characteristics programmatically**

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.TreeSet;
import java.util.Spliterator;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

public class SpliteratorCharacteristicsInspector {

    static void inspect(
            String name,
            Spliterator<?> spliterator
    ) {

        System.out.println(name);

        print(spliterator, Spliterator.ORDERED, "ORDERED");
        print(spliterator, Spliterator.DISTINCT, "DISTINCT");
        print(spliterator, Spliterator.SORTED, "SORTED");
        print(spliterator, Spliterator.SIZED, "SIZED");
        print(spliterator, Spliterator.SUBSIZED, "SUBSIZED");
        print(spliterator, Spliterator.NONNULL, "NONNULL");
        print(spliterator, Spliterator.IMMUTABLE, "IMMUTABLE");
        print(spliterator, Spliterator.CONCURRENT, "CONCURRENT");

        System.out.println();
    }

    static void print(
            Spliterator<?> spliterator,
            int characteristic,
            String name
    ) {

        if (spliterator.hasCharacteristics(
                characteristic
        )) {

            System.out.println("  " + name);
        }
    }

    public static void main(String[] args) {

        inspect(
                "ArrayList",
                new ArrayList<>().spliterator()
        );

        inspect(
                "LinkedList",
                new LinkedList<>().spliterator()
        );

        inspect(
                "HashSet",
                new HashSet<>().spliterator()
        );

        inspect(
                "LinkedHashSet",
                new LinkedHashSet<>().spliterator()
        );

        inspect(
                "TreeSet",
                new TreeSet<>().spliterator()
        );

        inspect(
                "CopyOnWriteArrayList",
                new CopyOnWriteArrayList<>().spliterator()
        );

        inspect(
                "ConcurrentHashMap.keySet",
                new ConcurrentHashMap<>()
                        .keySet()
                        .spliterator()
        );
    }
}
```

This diagnostic program can be executed on Java 17 and Java 21 to compare the characteristics advertised by the installed JDK.

## **5. ConcurrentHashMap atomic operation selection matrix**

| Requirement                       | Recommended operation                  | Important limitation                                    |
| --------------------------------- | -------------------------------------- | ------------------------------------------------------- |
| Insert only if absent             | putIfAbsent                            | Value may be constructed unnecessarily before insertion |
| Lazily initialize                 | computeIfAbsent                        | Keep mapping function short and appropriate             |
| Update existing mapping           | computeIfPresent                       | Null result removes mapping                             |
| Update regardless of presence     | compute                                | Atomic per mapping, not multi-key                       |
| Accumulate a value                | merge                                  | Hot-key contention                                      |
| Replace expected value            | replace(key, old, new)                 | Expected-value equality semantics                       |
| Remove expected value             | remove(key, value)                     | Conditional removal only                                |
| High-throughput frequency counter | computeIfAbsent with LongAdder         | Sum is not an atomic snapshot                           |
| Atomic multi-key configuration    | Immutable state with AtomicReference   | Copying and CAS retry costs                             |
| Distributed uniqueness            | Database unique constraint             | Requires transaction and recovery design                |
| Distributed idempotency           | Durable state and idempotent execution | External side effects need independent guarantees       |

## **6. Atomic map operation decision tree**

```mermaid
flowchart TD
    start["Concurrent state update required"] --> single{"Single mapping invariant?"}
    single -->|No| local{"Process-local state?"}
    local -->|Yes| lock["Lock or atomically replace an immutable aggregate"]
    local -->|No| durable["Transactional storage or distributed coordination"]
    single -->|Yes| intent{"Operation intent"}
    intent -->|Insert if absent| insert["putIfAbsent"]
    intent -->|Lazy initialization| initialize["computeIfAbsent"]
    intent -->|Update existing mapping| update["computeIfPresent"]
    intent -->|General transformation| compute["compute"]
    intent -->|Accumulate| merge["merge"]
    intent -->|Conditional replacement| replace["replace with expected value"]
    intent -->|Conditional removal| remove["remove with expected value"]
    insert & initialize & update & compute & merge & replace & remove --> effects{"External side effects involved?"}
    effects -->|Yes| boundary["Define durability and idempotency boundary"]
    effects -->|No| enough["Local atomic operation may be sufficient"]
```

## **7. Iterator consistency selection decision tree**

```mermaid
flowchart TD
    start["Select traversal strategy"] --> concurrent{"Concurrent mutation required?"}
    concurrent -->|No| ordinary["Ordinary collection iterator"]
    concurrent -->|Yes| exact{"Exact structural snapshot required?"}
    exact -->|No| weak["Concurrent collection with weakly consistent traversal"]
    exact -->|Yes| writes{"Writes infrequent?"}
    writes -->|Yes| copyOnWrite["CopyOnWriteArrayList or immutable snapshot"]
    writes -->|No| coordinated{"Writers can be coordinated during snapshot?"}
    coordinated -->|Yes| locked["Lock and copy or use a transactional snapshot"]
    coordinated -->|No| versioned["Versioned immutable state or specialized snapshot design"]
```

## **8. Java Memory Model cheat sheet**

### **Happens-before relationships relevant to this batch**

| Mechanism               | Guarantee                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| Program order           | Earlier actions in a thread happen-before subsequent actions according to program-order rules |
| Monitor unlock and lock | Unlock happens-before a subsequent lock of the same monitor                                   |
| Volatile write and read | Write happens-before subsequent reads of the same volatile field                              |
| Thread.start            | Starting a thread happens-before actions in the started thread                                |
| Thread.join             | Thread actions happen-before another thread successfully returns from joining it              |
| CountDownLatch          | Actions before countDown happen-before actions after a corresponding successful await         |
| CyclicBarrier           | Pre-await actions are ordered through the barrier's documented memory-consistency effects     |
| ConcurrentHashMap       | Per-key update happens-before a non-null retrieval reporting that update                      |
| AtomicReference         | Atomic and volatile-style memory effects according to the selected operation                  |

### **Concepts that must not be confused**

| Concept              | Meaning                                                                              |
| -------------------- | ------------------------------------------------------------------------------------ |
| Atomicity            | An operation appears indivisible within its defined boundary                         |
| Visibility           | Writes become observable under the applicable memory-model guarantees                |
| Ordering             | Constraints on the ordering of observable actions                                    |
| Linearizability      | Operations appear to occur at individual instants consistent with real-time ordering |
| Snapshot consistency | Observations correspond to a defined captured state                                  |
| Durability           | Accepted state survives specified failures                                           |
| Idempotency          | Repeated equivalent operations do not produce unintended additional effects          |

A data structure can provide atomicity and visibility without providing durability, multi-key transactions or distributed idempotency.

## **9. Mathematical complexity and performance formulas**

| Formula                                      | Application                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------- |
| \\(N(N-1)/2\\)                               | Worst-case reference shifts during repeated front removal from ArrayList          |
| \\(N+1\\)                                    | Number of ListIterator cursor positions                                           |
| \\(2^{32}\\)                                 | Modulo range of a 32-bit modification counter                                     |
| \\(NWR\\)                                    | Approximate copy-on-write reference-copy traffic                                  |
| \\(O(KN)\\)                                  | Historical array retention across K distinct snapshots                            |
| \\(m=a+\lfloor(b-a)/2\rfloor\\)              | Balanced interval partitioning                                                    |
| \\(S\_{before}=S\_{prefix}+S\_{remaining}\\) | Exact-size splitting invariant                                                    |
| \\(\lceil\log_2(N/B)\rceil\\)                | Approximate balanced splitting depth when N exceeds target leaf size B            |
| \\(\max(W/P,S)\\)                            | Lower bound on parallel execution time                                            |
| \\(1/(f+(1-f)/P)\\)                          | Amdahl's Law                                                                      |
| \\(N(N-1)/2\\)                               | Sum of integers from zero through N-1                                             |
| \\(T-1\\)                                    | Potential lost increments when T threads overwrite the same initial counter value |

These formulas describe algorithmic bounds or simplified performance models, not empirical JVM benchmarks.

# **Principal Engineer production failure-mode matrix**

| Failure mode                       | Root cause                                  | Business impact                  | Recommended mitigation                  |
| ---------------------------------- | ------------------------------------------- | -------------------------------- | --------------------------------------- |
| Single-threaded CME                | Direct structural mutation during traversal | Failed processing                | Iterator mutation or bulk operations    |
| Silent element skipping            | Best-effort detection limitation            | Incomplete processing            | Correct traversal contract              |
| Quadratic removal cost             | Repeated ArrayList shifts                   | Latency and CPU pressure         | Bulk compaction or result construction  |
| Invalid iterator state             | Repeated remove or set after add            | Runtime exception                | Respect iterator state machine          |
| Inconsistent registry view         | Weakly consistent traversal                 | Mixed configuration observations | Atomic immutable snapshot               |
| Excessive copy-on-write allocation | High mutation rate                          | GC and memory-bandwidth pressure | Alternative concurrent structure        |
| Historical object retention        | Long-lived snapshot iterators               | Increased retained heap          | Short iterator lifetime                 |
| Incorrect stream count             | False SIZED characteristic                  | Incorrect business totals        | Truthful source metadata                |
| Duplicate stream results           | False DISTINCT characteristic               | Incorrect deduplication          | Accurate characteristic declaration     |
| Missing parallel elements          | Invalid splitting                           | Data loss                        | Partition invariant testing             |
| Stream interference                | Source mutation during traversal            | Incorrect results or exceptions  | Non-interfering transformations         |
| Parallel accumulation race         | Shared mutable ArrayList                    | Lost or corrupted results        | Framework-managed collection            |
| Downstream saturation              | Uncontrolled parallel I/O                   | Cascading failures               | Bounded concurrency                     |
| Repeated missing-record lookup     | Null result not cached                      | Database amplification           | Explicit negative caching               |
| Duplicate order execution          | Check-then-act race                         | Duplicate side effects           | Atomic conditional insertion            |
| Lost counter updates               | Non-atomic read-modify-write                | Incorrect metrics or totals      | merge, compute or atomic counter        |
| Abandoned processing claim         | Crash after claim                           | Stuck business operation         | Recoverable durable state               |
| Cross-pod duplicate execution      | Independent local maps                      | Distributed inconsistency        | Shared uniqueness constraint            |
| Duplicate external payment         | Ambiguous remote outcome                    | Financial inconsistency          | Provider idempotency and reconciliation |

# **Authoritative technical references**

## **1. Java SE 17/21 API documentation**

| Official reference                                                                                                                                                                      | Relevant questions |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| [Iterator — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html?utm_source=chatgpt.com)                                                       | Q051–Q055          |
| [Iterator — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html?utm_source=chatgpt.com)                                                       | Q051–Q055          |
| [ListIterator — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ListIterator.html?utm_source=chatgpt.com)                                               | Q053–Q055          |
| [ConcurrentModificationException — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ConcurrentModificationException.html?utm_source=chatgpt.com)         | Q051, Q052         |
| [AbstractList — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/AbstractList.html?utm_source=chatgpt.com)                                               | Q051–Q055          |
| [ArrayList — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html?utm_source=chatgpt.com)                                                     | Q051–Q055, Q058    |
| [ArrayList — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html?utm_source=chatgpt.com)                                                     | Q051–Q055, Q058    |
| [LinkedList — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html?utm_source=chatgpt.com)                                                   | Q054, Q055         |
| [Collection.removeIf — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html?utm_source=chatgpt.com#removeIf\(java.util.function.Predicate\)) | Q051, Q058         |
| [CopyOnWriteArrayList — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html?utm_source=chatgpt.com)                    | Q056               |
| [ConcurrentLinkedQueue — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentLinkedQueue.html?utm_source=chatgpt.com)                  | Q056               |
| [Spliterator — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Spliterator.html?utm_source=chatgpt.com)                                                 | Q057               |
| [Spliterator — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Spliterator.html?utm_source=chatgpt.com)                                                 | Q057               |
| [Spliterators — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Spliterators.html?utm_source=chatgpt.com)                                               | Q057               |
| [StreamSupport — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/StreamSupport.html?utm_source=chatgpt.com)                                      | Q057               |
| [Stream package documentation — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html?utm_source=chatgpt.com)                     | Q057, Q058         |
| [Stream — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html?utm_source=chatgpt.com)                                                    | Q057, Q058         |
| [ConcurrentHashMap — Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)                          | Q056, Q059, Q060   |
| [ConcurrentHashMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)                          | Q056, Q059, Q060   |
| [ConcurrentMap — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentMap.html?utm_source=chatgpt.com)                                  | Q059, Q060         |
| [AtomicReference — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)                       | Q056, Q060         |
| [LongAdder — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)                                   | Q060               |
| [CountDownLatch — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CountDownLatch.html?utm_source=chatgpt.com)                                | Q056, Q060         |
| [CyclicBarrier — Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CyclicBarrier.html?utm_source=chatgpt.com)                                  | Q060               |

## **2. OpenJDK implementation source**

The following links target the OpenJDK 21 GA source tag rather than the continuously changing main development branch.

| Source file                                                                                                                                                                      | Implementation focus                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [AbstractList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/AbstractList.java?utm_source=chatgpt.com)                              | modCount and structural modification                       |
| [ArrayList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/ArrayList.java?utm_source=chatgpt.com)                                    | Itr, ListItr, ArrayListSpliterator, removeIf               |
| [LinkedList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/LinkedList.java?utm_source=chatgpt.com)                                  | Bidirectional node traversal                               |
| [CopyOnWriteArrayList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java?utm_source=chatgpt.com)   | Volatile array publication and snapshot iterator           |
| [ConcurrentHashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com)         | Traverser, ForwardingNode, compute and conditional updates |
| [ConcurrentLinkedQueue.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/ConcurrentLinkedQueue.java?utm_source=chatgpt.com) | Weakly consistent traversal                                |
| [Spliterator.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/Spliterator.java?utm_source=chatgpt.com)                                | Characteristics and splitting contracts                    |
| [Spliterators.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/Spliterators.java?utm_source=chatgpt.com)                              | Standard spliterator implementations                       |
| [StreamOpFlag.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/stream/StreamOpFlag.java?utm_source=chatgpt.com)                       | Pipeline optimization flags                                |
| [DistinctOps.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/stream/DistinctOps.java?utm_source=chatgpt.com)                         | DISTINCT optimization                                      |
| [ReduceOps.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/stream/ReduceOps.java?utm_source=chatgpt.com)                             | Reduction and counting optimization                        |
| [AbstractTask.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/stream/AbstractTask.java?utm_source=chatgpt.com)                       | Parallel stream task decomposition                         |
| [AtomicReference.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/atomic/AtomicReference.java?utm_source=chatgpt.com)      | Atomic publication and update                              |
| [LongAdder.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/concurrent/atomic/LongAdder.java?utm_source=chatgpt.com)                  | Contention-aware accumulation                              |

## **3. Java Language Specification and JEPs**

| Reference                                                                                                                                  | Subject                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| [JLS §14.14.2 — Enhanced for Statement](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html?utm_source=chatgpt.com#jls-14.14.2) | Enhanced for loop translation          |
| [JLS §4.2.2 — Integer Operations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.2.2)          | Counter overflow and arithmetic        |
| [JLS §17.4 — Memory Model](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4)                 | Inter-thread actions and visibility    |
| [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)     | Publication and synchronization proofs |
| [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)        | Immutable value construction           |
| [JEP 193 — Variable Handles](https://openjdk.org/jeps/193?utm_source=chatgpt.com)                                                          | Atomic and ordered memory access       |
| [JEP 395 — Records](https://openjdk.org/jeps/395?utm_source=chatgpt.com)                                                                   | Immutable-style state objects          |
| [JEP 409 — Sealed Classes](https://openjdk.org/jeps/409?utm_source=chatgpt.com)                                                            | Explicit domain result types           |
| [JEP 431 — Sequenced Collections](https://openjdk.org/jeps/431?utm_source=chatgpt.com)                                                     | Java 21 encounter-order APIs           |

## **4. Concurrency, Spring Boot and distributed systems**

| Reference                                                                                                                                                                    | Subject                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [Java Concurrency in Practice — Brian Goetz et al.](https://jcip.net/?utm_source=chatgpt.com)                                                                                | Compound actions, publication and concurrent collection usage |
| [Herlihy and Wing — Linearizability](https://doi.org/10.1145/78969.78972?utm_source=chatgpt.com)                                                                             | Formal concurrent-object correctness                          |
| [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)                                                                                                         | JVM microbenchmarking                                         |
| [OpenJDK JCStress](https://github.com/openjdk/jcstress?utm_source=chatgpt.com)                                                                                               | Java concurrency stress testing                               |
| [Spring Framework — Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html?utm_source=chatgpt.com)                           | Transaction boundaries                                        |
| [Spring Framework — JDBC](https://docs.spring.io/spring-framework/reference/data-access/jdbc.html?utm_source=chatgpt.com)                                                    | Database integration                                          |
| [PostgreSQL INSERT documentation](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com)                                                            | ON CONFLICT conditional insertion                             |
| [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html?utm_source=chatgpt.com)                                                                | Durable uniqueness                                            |
| [Caffeine](https://github.com/ben-manes/caffeine?utm_source=chatgpt.com)                                                                                                     | Bounded local caching                                         |
| [Apache Kafka Documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com)                                                                                 | Message delivery and processing semantics                     |
| [AWS Builders' Library — Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/?utm_source=chatgpt.com) | Distributed idempotency                                       |
| [Google SRE — Handling Overload](https://sre.google/sre-book/handling-overload/?utm_source=chatgpt.com)                                                                      | Admission control and downstream protection                   |

# **Master index progress — 60 of 100 questions**

**Overall completion: 60%**

| Category                                  | Completed | Total   | Status           |
| ----------------------------------------- | --------- | ------- | ---------------- |
| Collection fundamentals and API contracts | 8         | 8       | Complete         |
| List internals and gotchas                | 10        | 10      | Complete         |
| HashMap and map internals                 | 15        | 15      | Complete         |
| Set, sorting and comparators              | 10        | 10      | Complete         |
| Queue, Deque and PriorityQueue            | 7         | 7       | Complete         |
| Iterators and Spliterators                | 8         | 8       | Complete         |
| Concurrent collections and thread safety  | 2         | 12      | In progress      |
| Immutable collections and views           | 0         | 7       | Pending          |
| Generics fundamentals                     | 0         | 8       | Pending          |
| Wildcards, PECS and variance              | 0         | 8       | Pending          |
| Type erasure and advanced generics        | 0         | 7       | Pending          |
| **Total**                                 | **60**    | **100** | **60% complete** |

## **Difficulty distribution**

| Difficulty   | Batch 6 | Cumulative completed | Remaining | Master target |
| ------------ | ------- | -------------------- | --------- | ------------- |
| Intermediate | 3       | 22                   | 3         | 25            |
| Advanced     | 5       | 31                   | 19        | 50            |
| Expert       | 2       | 7                    | 18        | 25            |
| **Total**    | **10**  | **60**               | **40**    | **100**       |

The reconciled master-index classifications remain:

| Question | Original difficulty | Reconciled difficulty |
| -------- | ------------------- | --------------------- |
| Q068     | Expert              | Advanced              |
| Q086     | Advanced            | Intermediate          |
| Q094     | Expert              | Advanced              |

No further difficulty reclassification has been introduced.

# **Batch 6 — Quality gates and verification**

| Acceptance criterion                                 | Status        |
| ---------------------------------------------------- | ------------- |
| Original Q051–Q060 numbering                         | Preserved     |
| Ten mandatory sections per question                  | Included      |
| 60-second interview answers                          | 10 included   |
| Problematic Java examples                            | Included      |
| Corrected Java 17/21 examples                        | Included      |
| Expected outputs and behavior                        | Included      |
| modCount and expectedModCount internals              | Included      |
| Best-effort fail-fast detection                      | Included      |
| Iterator and ListIterator state machines             | Included      |
| Snapshot and weakly consistent iteration             | Included      |
| Copy-on-write memory analysis                        | Included      |
| Spliterator characteristic contracts                 | Included      |
| Splitting mathematics                                | Included      |
| Amdahl's Law and parallel complexity                 | Included      |
| Stream non-interference                              | Included      |
| ConcurrentHashMap null semantics                     | Included      |
| Deterministic check-then-act race demonstration      | Included      |
| Atomic map operation comparison                      | Included      |
| JMM happens-before analysis                          | Included      |
| Spring Boot transactional example                    | Included      |
| Distributed idempotency and outbox architecture      | Included      |
| Standard editable fenced Mermaid diagrams            | Included      |
| Proprietary rendering and interactive visualizations | Omitted       |
| Interviewer follow-up questions                      | 20 included   |
| Authoritative reference links                        | Included      |
| Java compilation and execution                       | Not performed |
| Live documentation verification                      | Not performed |
| JMH and JCStress execution                           | Not performed |

**Verification limitations and design decisions:** Java outputs have been derived analytically rather than verified through compilation and execution. Implementation-specific explanations target OpenJDK 17/21 and are distinguished from public API guarantees. The reference links have not been independently retrieved during this response. Spring Boot and PostgreSQL examples illustrate architectural boundaries rather than a complete deployable application. The custom Spliterator is educational; standard JDK range implementations are preferable for ordinary range processing. Performance calculations are theoretical estimates, and concurrency examples assume normal execution without unexpected interruption or resource exhaustion.

# **Next batch — Q061–Q070**

## **Advanced concurrent collections, thread safety and Java Memory Model**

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

## **Upcoming technical deep dive**

Batch 7 will cover CAS, bin-level synchronization, tree bins, cooperative resizing, forwarding nodes, sizeCtl, reservation nodes, Striped64, LongAdder cells, cache-line contention, mutable value races, synchronized wrappers, monitor ownership, copy-on-write allocation, lock-free linked queues, safe publication, skip-list probability mathematics and concurrent data-structure selection.

## **Ready-to-use continuation prompt**

Continue with Batch 7: Questions Q061–Q070.

Follow the established 100-question Java Collections & Generics master index. Preserve the original question numbering, question wording and reconciled difficulty distribution of 25 Intermediate, 50 Advanced and 25 Expert questions, including the Advanced classification of Q068.

For every question, include all ten mandatory detailed sections:

1. Interview-style spoken answer suitable for 60 seconds.
2. Gotcha and common misconceptions.
3. Problematic, self-contained Java 17/21 code.
4. Expected output or behavior, distinguishing deterministic results from nondeterministic concurrency outcomes.
5. Corrected Java code with expected outputs.
6. Detailed explanation of why the solution works.
7. OpenJDK internal implementation, mathematical complexity analysis and Java Memory Model guarantees.
8. Production-grade engineering best practices and architectural trade-offs.
9. At least two interviewer follow-up questions with technically accurate answers.
10. Key takeaway.

Provide an expert-level technical deep dive into:

- Java 7 segmented ConcurrentHashMap versus Java 8–21 implementation architecture.
- CAS, volatile memory semantics, bin-level synchronization, tree bins, forwarding nodes, sizeCtl, transferIndex and cooperative resizing.
- ConcurrentHashMap.computeIfAbsent atomicity, reservation nodes, recursive computation, mapping-function failures and exactly-once business execution limitations.
- Mutable values stored inside concurrent maps, nested collection races, immutable replacement and per-key synchronization.
- LongAdder, Striped64, base counters, cells, contention distribution, false sharing, cache-line effects and non-atomic aggregate snapshots.
- Collections.synchronizedList and synchronizedMap, monitor ownership, external synchronization during iteration, compound-operation races and deadlock considerations.
- CopyOnWriteArrayList write amplification, historical backing-array retention, shallow snapshots, GC pressure and read/write workload selection.
- ConcurrentLinkedQueue lock-free algorithms, CAS retries, weakly consistent traversal, logical removal, size complexity and why size is unsuitable for admission control.
- BlockingQueue safe-publication guarantees, post-publication mutation races, immutable messages, ownership transfer and happens-before proofs.
- ConcurrentSkipListMap probabilistic data structures, expected logarithmic complexity, range queries, ordering semantics, memory overhead and comparison with ConcurrentHashMap.

Include deterministic concurrency demonstrations using CountDownLatch, CyclicBarrier, Phaser or other appropriate synchronization mechanisms. Never use Thread.sleep as proof of concurrency correctness.

Include production-grade Spring Boot, Kafka, distributed caching, Kubernetes, durable idempotency, backpressure, observability and failure-recovery examples wherever technically justified.

Distinguish Java API guarantees, JLS guarantees, OpenJDK 17/21 implementation details, theoretical mathematical models and empirical performance claims.

Use standard editable fenced Mermaid code blocks for all architecture, sequence, state-machine, data-structure and concurrency diagrams. Ensure IntelliJ IDEA Markdown and Mermaid plugin compatibility. Use plain Markdown for summaries and tables. Do not use proprietary rendering markup, interactive visualizations, custom calculators or generated diagram images.

Provide authoritative Java SE 17/21 API, OpenJDK source, JLS, JEP, JMH, JCStress and relevant distributed-system references. Clearly disclose whether examples were compiled, executed or independently verified.

Conclude with a consolidated complexity cheat sheet, concurrent collection selection matrix, Java Memory Model summary, production failure-mode matrix, difficulty-distribution verification and master-index progress of 70/100 questions.

Stop after Q070 and provide the continuation prompt for Batch 8: Q071–Q080.