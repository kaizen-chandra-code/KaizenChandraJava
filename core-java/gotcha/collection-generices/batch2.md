# **Java Collections & Generics — Batch 2**

## **Questions 11–20: List Internals, Hashing and Map Contracts**

**Target audience:** Senior Software Engineer, Staff Engineer, Principal Engineer, Technical Lead and Solution Architect.

**Technology baseline:** Java 17/21, with earlier Java versions identified where relevant.

Batch

# **02 / 10**

Question range

# **Q011–Q020**

Cumulative coverage

# **20%**

## **Batch 2 question index**

| ID   | Interview question                                                                | Difficulty   |
| ---- | --------------------------------------------------------------------------------- | ------------ |
| Q011 | Why does Arrays.asList allow set but reject add and remove?                       | Intermediate |
| Q012 | Why does Arrays.asList on an int array produce a list containing one element?     | Intermediate |
| Q013 | Why can List.of reject elements accepted by ArrayList?                            | Intermediate |
| Q014 | Why can modifying a parent list invalidate its subList?                           | Advanced     |
| Q015 | Why is ArrayList append amortized O(1), but an individual append may be O(n)?     | Advanced     |
| Q016 | Why is LinkedList often slower than ArrayList despite O(1) node insertion?        | Advanced     |
| Q017 | How can ignoring RandomAccess turn a linear algorithm into a quadratic algorithm? | Advanced     |
| Q018 | Why does copying a list not isolate its mutable elements?                         | Advanced     |
| Q019 | Why can equal objects become separate HashMap keys?                               | Intermediate |
| Q020 | Why can a HashMap key become unreachable after mutation?                          | Intermediate |

The original question numbering, category allocation, and ten-section answer format are preserved. Difficulty reconciliation is addressed at the end of this batch without reducing the technical depth.

# **Q011. Why does Arrays.asList allow set but reject add and remove?**

## **1. Interview-style answer — 60 seconds**

Arrays.asList returns a fixed-size List backed by the original array. It does not return a regular java.util.ArrayList. Instead, OpenJDK uses an internal Arrays.ArrayList implementation that delegates element storage to the supplied array.

Because the underlying array has a fixed length, structural operations such as add and remove are unsupported and can throw UnsupportedOperationException. However, set is supported because replacing an existing element does not change the array length.

Another important gotcha is that changes made through the list are reflected in the original array, and vice versa.

If independent, resizable storage is required, create a new ArrayList from Arrays.asList. If an unmodifiable snapshot is required, use List.copyOf, subject to its null restrictions.

## **2. Gotcha / common misconception**

The common misconception is that the following statement creates a normal, resizable ArrayList:

```java
List<String> names = Arrays.asList("Java", "Go");
```

The actual behavior is different.

| Operation                | Arrays.asList | java.util.ArrayList |
| ------------------------ | ------------- | ------------------- |
| get(index)               | Supported     | Supported           |
| set(index, value)        | Supported     | Supported           |
| add(value)               | Unsupported   | Supported           |
| remove(existing element) | Unsupported   | Supported           |
| Resizable                | No            | Yes                 |
| Backed by supplied array | Yes           | No                  |

A fixed-size collection is not necessarily an unmodifiable collection.

## **3. Problematic Java code**

```java
import java.util.Arrays;
import java.util.List;

public class ArraysAsListGotcha {

    public static void main(String[] args) {

        String[] languages = {"Java", "Go", "Python"};

        List<String> list = Arrays.asList(languages);

        list.set(0, "Kotlin");

        System.out.println(list);
        System.out.println(Arrays.toString(languages));

        // Unsupported structural modification
        list.add("Scala");
    }
}
```

## **4. Expected output or behavior**

```
[Kotlin, Go, Python]
[Kotlin, Go, Python]
Exception in thread "main" java.lang.UnsupportedOperationException
```

The call to set succeeds and modifies the original array. The call to add fails because it requires changing the list size.

The precise exception stack trace is implementation-dependent.

## **5. Corrected Java code**

### **Solution A: Independent mutable list**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class ArraysAsListSolution {

    public static void main(String[] args) {

        String[] languages = {"Java", "Go", "Python"};

        List<String> list =
                new ArrayList<>(Arrays.asList(languages));

        list.set(0, "Kotlin");
        list.add("Scala");
        list.remove("Go");

        System.out.println("List: " + list);

        System.out.println(
                "Array: " + Arrays.toString(languages)
        );
    }
}
```

**Output:**

```
List: [Kotlin, Python, Scala]
Array: [Java, Go, Python]
```

### **Solution B: Unmodifiable snapshot**

```java
List<String> snapshot =
        List.copyOf(Arrays.asList(languages));
```

This prevents structural changes and element replacement through the returned list. It rejects null elements and does not deep-copy mutable elements.

## **6. Why the solution works**

Arrays.asList shares the supplied array, whereas constructing a new ArrayList copies its element references into independent storage.

```mermaid
flowchart TD
    array["Original String array<br/>Java, Go, Python"]
    view["Arrays.asList view"] -->|Backed by| array
    view --> copy["new ArrayList(view)"]
    copy --> storage["Independent backing array<br/>Java, Go, Python"]
    setValue["view.set(0, Kotlin)"] -->|Updates original storage| array
    append["copy.add(Scala)"] -->|Changes copy only| storage
```

Changing a reference in the independent list does not replace the corresponding reference in the original array.

However, both containers can still reference the same mutable objects.

## **7. Internal implementation and complexity**

A simplified representation of the OpenJDK internal implementation is:

```java
// Illustrative representation, not complete JDK source

private static class ArrayList<E>
        extends java.util.AbstractList<E>
        implements java.util.RandomAccess {

    private final E[] array;

    ArrayList(E[] array) {
        this.array = array;
    }

    @Override
    public int size() {
        return array.length;
    }

    @Override
    public E get(int index) {
        return array[index];
    }

    @Override
    public E set(int index, E element) {

        E previous = array[index];

        array[index] = element;

        return previous;
    }
}
```

The internal class is different from java.util.ArrayList.

| Operation                     | Time complexity                 | Additional space |
| ----------------------------- | ------------------------------- | ---------------- |
| Arrays.asList(existing array) | O(1)                            | O(1)             |
| get(index)                    | O(1)                            | O(1)             |
| set(index, value)             | O(1)                            | O(1)             |
| new ArrayList(view)           | O(n)                            | O(n)             |
| List.copyOf(view)             | O(n) for this array-backed view | O(n)             |

The O(1) conversion assumes an existing array. Passing individual varargs arguments can require allocating and populating an array.

## **8. Production best practices**

- Use Arrays.asList when a fixed-size, array-backed view is intentional.
- Use new ArrayList when the receiving component requires independent mutable storage.
- Avoid unintentionally exposing array-backed views across service or domain ownership boundaries.

## **9. Interviewer follow-up questions**

**Q: Is Arrays.asList thread-safe?**

No. Concurrent modifications require appropriate synchronization or another suitable concurrency mechanism.

**Q: Does Arrays.asList support null elements?**

Yes. Null elements are permitted when the supplied array supports them. List.of and List.copyOf reject null elements.

## **10. Key takeaway**

**Arrays.asList creates a fixed-size, mutable-element, array-backed view—not a resizable ArrayList.**

# **Q012. Why does Arrays.asList on an int array produce a list containing one element?**

## **1. Interview-style answer — 60 seconds**

Arrays.asList is a generic varargs method with the signature `List<T> asList(T... a)`. Java generic type parameters cannot directly represent primitive types such as int.

When an int array is passed, the compiler infers T as int array rather than Integer. An int array is itself a reference type, so it becomes a single element inside the returned list.

Consequently, the resulting list has type List of int arrays and size one, rather than List of Integer containing individual numbers.

Java does not automatically box an entire primitive array into a wrapper array. Autoboxing applies to individual primitive values.

To convert an int array into a List of Integer, use Arrays.stream, boxed, and an appropriate collection terminal operation, or explicitly iterate and box each element.

## **2. Gotcha / common misconception**

These two arrays behave differently when passed to Arrays.asList.

```java
int[] primitive = {10, 20, 30};

Integer[] wrapper = {10, 20, 30};
```

| Input                    | Inferred T | Returned type   | Size |
| ------------------------ | ---------- | --------------- | ---- |
| int[]                    | int[]      | `List<int[]>`   | 1    |
| Integer[]                | Integer    | `List<Integer>` | 3    |
| String[]                 | String     | `List<String>`  | 3    |
| Individual int arguments | Integer    | `List<Integer>` | 3    |

## **3. Problematic Java code**

```java
import java.util.Arrays;
import java.util.List;

public class PrimitiveArrayGotcha {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        var list = Arrays.asList(numbers);

        System.out.println("Size: " + list.size());

        System.out.println(
                "First element: "
                        + Arrays.toString(list.get(0))
        );

        System.out.println(
                "Contains 20: " + list.contains(20)
        );
    }
}
```

## **4. Expected output or behavior**

```
Size: 1
First element: [10, 20, 30]
Contains 20: false
```

The returned list contains the entire int array as its only element.

The following assignment does not compile:

```java
List<Integer> numbers =
        Arrays.asList(new int[]{10, 20, 30});
```

The compiler cannot reconcile the required Integer element type with the supplied int array.

## **5. Corrected Java code**

### **Solution A: Streams and boxing**

```java
import java.util.Arrays;
import java.util.List;

public class PrimitiveArraySolution {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        List<Integer> list = Arrays.stream(numbers)
                .boxed()
                .toList();

        System.out.println(list);
        System.out.println("Size: " + list.size());
        System.out.println("Contains 20: " + list.contains(20));
    }
}
```

**Output:**

```
[10, 20, 30]
Size: 3
Contains 20: true
```

Stream.toList, introduced in Java 16, returns an unmodifiable list.

### **Solution B: Explicitly mutable result**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class MutablePrimitiveArraySolution {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        List<Integer> list = Arrays.stream(numbers)
                .boxed()
                .collect(
                        Collectors.toCollection(ArrayList::new)
                );

        list.add(40);

        System.out.println(list);
    }
}
```

**Output:**

```
[10, 20, 30, 40]
```

### **Solution C: Avoid stream overhead when appropriate**

```java
List<Integer> list = new ArrayList<>(numbers.length);

for (int number : numbers) {
    list.add(number);
}
```

## **6. Why the solution works**

Arrays.stream(int[]) creates an IntStream. The boxed operation converts individual primitive int values into Integer references.

```mermaid
flowchart TD
    array["int array: 10, 20, 30"]
    array --> asList["Arrays.asList(array)"]
    asList --> inferred["T inferred as int array"]
    inferred --> arrayList["List of int arrays<br/>Size = 1"]
    array --> asStream["Arrays.stream(array)"]
    asStream --> primitive["IntStream"]
    primitive --> boxed["boxed()"]
    boxed --> wrappers["Stream of Integer"]
    wrappers --> list["toList()<br/>Size = 3"]
```

The conceptual varargs translation for the problematic example is:

```java
int[] numbers = {10, 20, 30};

int[][] varargs = new int[][]{numbers};

List<int[]> list = Arrays.asList(varargs);
```

The primitive array becomes one element in an array of int arrays.

## **7. Internal implementation and complexity**

| Approach                      | Time | Additional space | Result                    |
| ----------------------------- | ---- | ---------------- | ------------------------- |
| Arrays.asList(int[])          | O(1) | O(1)             | List containing one array |
| Arrays.asList(Integer[])      | O(1) | O(1)             | Array-backed list         |
| IntStream.boxed().toList()    | O(n) | O(n)             | Unmodifiable boxed list   |
| Explicit ArrayList population | O(n) | O(n)             | Mutable boxed list        |

### **Memory implications**

An int array stores primitive values directly. A List of Integer stores references to Integer objects.

Boxing may introduce object allocation, reference storage, pointer indirection, and additional garbage collection pressure. Integer caching can avoid some allocations but does not eliminate reference-storage overhead.

For large numerical datasets, keeping values in primitive arrays or primitive streams may be more efficient.

## **8. Production best practices**

- Avoid boxing large numerical datasets unless an object-based collection API requires it.
- Use primitive streams for numerical aggregation.
- Explicitly select the collection implementation when mutability is required.

For example:

```java
long sum = Arrays.stream(numbers)
        .asLongStream()
        .sum();
```

This performs aggregation without constructing a List of Integer.

## **9. Interviewer follow-up questions**

**Q: What happens with Arrays.asList(10, 20, 30)?**

Each primitive argument is individually boxed into Integer, and the compiler supplies an Integer varargs array. The resulting list contains three elements.

**Q: Can a generic type parameter represent int[]?**

Yes. Although int is primitive, int[] is a reference type and can be used as a generic type argument.

## **10. Key takeaway**

**Autoboxing converts individual primitive values, not entire primitive arrays.**

# **Q013. Why can List.of reject elements accepted by ArrayList?**

## **1. Interview-style answer — 60 seconds**

List.of creates an unmodifiable list with stricter element constraints than ArrayList. In particular, List.of rejects null elements and does not support adding, removing, or replacing elements.

ArrayList, by contrast, supports null elements and structural modifications.

A common migration mistake is replacing ArrayList or Arrays.asList with List.of without checking whether the input contains null values or whether downstream code modifies the list.

Another important distinction is that List.of provides shallow unmodifiability, not deep immutability. If an element is a mutable object, its internal state can still change.

Use List.of for small, non-null, unmodifiable collections. Use ArrayList when mutation or null elements are legitimate requirements, and use defensive copying when stronger ownership or immutability guarantees are needed.

## **2. Gotcha / common misconception**

Developers often treat List.of as a shorter syntax for creating ArrayList.

It is a different API with a different behavioral contract.

| Property           | ArrayList | Arrays.asList | List.of     |
| ------------------ | --------- | ------------- | ----------- |
| Null elements      | Allowed   | Allowed       | Rejected    |
| Duplicate elements | Allowed   | Allowed       | Allowed     |
| add/remove         | Supported | Unsupported   | Unsupported |
| set                | Supported | Supported     | Unsupported |
| Deep immutability  | No        | No            | No          |
| Available since    | Java 1.2  | Java 1.2      | Java 9      |

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class ListOfGotcha {

    public static void main(String[] args) {

        List<String> mutable = new ArrayList<>();

        mutable.add("Java");
        mutable.add(null);

        System.out.println(mutable);

        // Null is rejected
        List<String> immutable =
                List.of("Java", null);

        System.out.println(immutable);
    }
}
```

## **4. Expected output or behavior**

```
[Java, null]
Exception in thread "main" java.lang.NullPointerException
```

The failure occurs during List.of construction.

A separate mutation failure is:

```java
List<String> languages = List.of("Java", "Go");

languages.set(0, "Kotlin");
```

```
java.lang.UnsupportedOperationException
```

## **5. Corrected Java code**

### **Solution A: Preserve legitimate null elements**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class NullableListSolution {

    public static void main(String[] args) {

        List<String> languages =
                new ArrayList<>(
                        Arrays.asList("Java", null)
                );

        languages.add("Go");

        System.out.println(languages);
    }
}
```

**Output:**

```
[Java, null, Go]
```

### **Solution B: Unmodifiable snapshot allowing nulls**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

public class NullableSnapshotSolution {

    public static void main(String[] args) {

        List<String> source =
                Arrays.asList("Java", null);

        List<String> snapshot =
                Collections.unmodifiableList(
                        new ArrayList<>(source)
                );

        source.set(0, "Go");

        System.out.println(source);
        System.out.println(snapshot);
    }
}
```

**Output:**

```
[Go, null]
[Java, null]
```

### **Solution C: Normalize nulls when the domain permits it**

```java
import java.util.Arrays;
import java.util.List;
import java.util.Objects;

public class NonNullListSolution {

    public static void main(String[] args) {

        List<String> source =
                Arrays.asList("Java", null, "Go");

        List<String> snapshot = source.stream()
                .filter(Objects::nonNull)
                .toList();

        System.out.println(snapshot);
    }
}
```

**Output:**

```
[Java, Go]
```

Filtering nulls changes the data semantics. Only use this solution when discarding null elements is explicitly acceptable.

## **6. Why the solution works**

The solutions distinguish three different requirements:

- Mutable collection allowing nulls.
- Unmodifiable snapshot allowing nulls.
- Unmodifiable collection containing only non-null elements.

```mermaid
flowchart TD
    start["Collection construction"] --> mutate{"Mutation required?"}
    mutate -->|Yes| mutableList["ArrayList"]
    mutate -->|No| allowNull{"Null elements required?"}
    allowNull -->|Yes| defensiveCopy["Unmodifiable defensive copy"]
    allowNull -->|No| factory["List.of or List.copyOf"]
```

Collections.unmodifiableList alone creates a view. Wrapping a newly constructed ArrayList ensures that the original collection's structural changes do not affect the returned snapshot.

## **7. Internal implementation and complexity**

OpenJDK uses specialized internal implementations for List.of, including implementations optimized for small numbers of elements.

These classes are implementation details and must not be used as application-level contracts.

| Operation                                                  | Complexity                   |
| ---------------------------------------------------------- | ---------------------------- |
| List.of with n elements                                    | O(n) construction in general |
| List.copyOf mutable source                                 | O(n)                         |
| Collections.unmodifiableList(existing list)                | O(1)                         |
| Unmodifiable defensive ArrayList copy                      | O(n)                         |
| Indexed access in standard OpenJDK List.of implementations | O(1)                         |

List.of instances are value-based. Applications should not depend on their object identity or use them as synchronization monitors.

## **8. Production best practices**

- Define nullability and collection mutability explicitly in API contracts.
- Do not silently discard null elements during modernization unless the domain permits it.
- Prefer immutable element types when constructing unmodifiable configuration or domain snapshots.

## **9. Interviewer follow-up questions**

**Q: Does List.of reject duplicate elements?**

No. List.of permits duplicates. Set.of rejects duplicate elements, while Map.of rejects duplicate keys.

**Q: Does Stream.toList reject null elements like List.of?**

No. Stream.toList can retain null elements while returning an unmodifiable list. Do not assume all unmodifiable-list factories have identical null policies.

## **10. Key takeaway**

**Unmodifiable collections have distinct behavioral contracts; null handling, mutation support, and deep immutability are separate concerns.**

# **Q014. Why can modifying a parent list invalidate its subList?**

## **1. Interview-style answer — 60 seconds**

List.subList returns a view over a range of the original list rather than creating an independent collection. Changes made through the sublist are reflected in the parent list, and supported nonstructural changes to the parent are visible through the view.

The problem occurs when the parent list is structurally modified outside the sublist. Operations such as adding or removing elements can invalidate the sublist's offsets, size, or modification-tracking state.

The List API specifies that the sublist's semantics become undefined after such modifications. OpenJDK ArrayList commonly detects this using modification counters and throws ConcurrentModificationException.

If independent ownership is required, create a new ArrayList from the sublist. If a backed view is intentional, perform structural modifications through that view and respect its lifecycle.

## **2. Gotcha / common misconception**

The common misconception is that subList creates a new list containing copied elements.

```java
List<String> page = original.subList(1, 3);
```

Instead, it creates a backed view over the specified range.

```mermaid
flowchart TD
    parent["Parent ArrayList<br/>Index 0: A<br/>Index 1: B<br/>Index 2: C<br/>Index 3: D"]
    view["subList(1, 3)"] -->|Backed by indexes 1 and 2| parent
    view --> copy["new ArrayList(subList)"]
    copy --> storage["Independent storage: B, C"]
```

The range uses an inclusive starting index and an exclusive ending index.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class SubListGotcha {

    public static void main(String[] args) {

        List<String> parent = new ArrayList<>(
                List.of("A", "B", "C", "D")
        );

        List<String> view = parent.subList(1, 3);

        System.out.println("View: " + view);

        // Structural modification outside the view
        parent.add(0, "X");

        System.out.println("Parent: " + parent);

        // The view is no longer valid
        System.out.println("View: " + view);
    }
}
```

## **4. Expected output or behavior**

For standard OpenJDK 17/21 ArrayList implementations:

```
View: [B, C]
Parent: [X, A, B, C, D]
Exception in thread "main" java.util.ConcurrentModificationException
```

**Important specification distinction:** The List API does not universally guarantee ConcurrentModificationException in this scenario. It specifies that the view's semantics become undefined after an unsupported structural modification of the backing list.

The exception is an implementation-level detection mechanism.

## **5. Corrected Java code**

### **Solution A: Independent range snapshot**

```java
import java.util.ArrayList;
import java.util.List;

public class SubListSnapshotSolution {

    public static void main(String[] args) {

        List<String> parent = new ArrayList<>(
                List.of("A", "B", "C", "D")
        );

        List<String> snapshot =
                new ArrayList<>(parent.subList(1, 3));

        parent.add(0, "X");

        snapshot.add("Y");

        System.out.println("Parent: " + parent);
        System.out.println("Snapshot: " + snapshot);
    }
}
```

**Output:**

```
Parent: [X, A, B, C, D]
Snapshot: [B, C, Y]
```

### **Solution B: Modify through the backed view**

```java
import java.util.ArrayList;
import java.util.List;

public class SubListViewSolution {

    public static void main(String[] args) {

        List<String> parent = new ArrayList<>(
                List.of("A", "B", "C", "D")
        );

        List<String> view = parent.subList(1, 3);

        view.remove(0);
        view.add("X");

        System.out.println("Parent: " + parent);
        System.out.println("View: " + view);
    }
}
```

**Output:**

```
Parent: [A, C, X, D]
View: [C, X]
```

### **Solution C: Efficient range removal**

```java
parent.subList(fromIndex, toIndex).clear();
```

This is an idiomatic way to remove a contiguous range from a mutable list.

## **6. Why the solution works**

The independent snapshot copies the element references into separate storage, removing the structural dependency on the parent.

The backed-view solution works because structural modifications are routed through the view, allowing the implementation to update its range and modification-tracking information.

```mermaid
sequenceDiagram
    participant Caller
    participant Parent as Parent ArrayList
    participant View as SubList
    Caller->>Parent: subList(1, 3)
    Parent-->>Caller: Backed view
    Caller->>Parent: add(0, X)
    Note over Parent: Parent modCount changes
    Caller->>View: get(0)
    View->>Parent: Check modification state
    Parent-->>View: Modification mismatch
    View-->>Caller: ConcurrentModificationException
```

This sequence describes the standard OpenJDK ArrayList implementation, not a universal List requirement.

## **7. Internal implementation and complexity**

A simplified representation of an OpenJDK ArrayList sublist is:

```java
// Illustrative representation

class SubList<E> {

    ArrayList<E> root;

    SubList<E> parent;

    int offset;

    int size;

    int modCount;
}
```

Conceptually, indexed access performs:

```java
checkForComodification();

checkIndex(index);

return root.get(offset + index);
```

### **Complexity**

Let n be the parent size and k be the selected range size.

| Operation                    | Time            | Additional space                               |
| ---------------------------- | --------------- | ---------------------------------------------- |
| ArrayList.subList creation   | O(1)            | O(1)                                           |
| SubList.get(index)           | O(1)            | O(1)                                           |
| SubList.set(index, value)    | O(1)            | O(1)                                           |
| Independent ArrayList copy   | O(k)            | O(k)                                           |
| Structural insertion/removal | O(n) worst case | Implementation-dependent                       |
| SubList.clear                | O(n) worst case | O(1) auxiliary space in typical implementation |

Nested sublists can introduce additional bookkeeping proportional to their nesting depth.

### **Memory-retention gotcha**

A small sublist may retain a reference to a very large backing list.

```java
List<byte[]> largeList = loadLargeDataset();

List<byte[]> smallView = largeList.subList(0, 10);

largeList = null;
```

The backing list can remain reachable through smallView.

Creating an independent copy can eliminate that particular retention relationship:

```java
List<byte[]> smallSnapshot =
        new ArrayList<>(smallView);
```

The snapshot still retains references to the selected byte arrays.

## **8. Production best practices**

- Avoid returning long-lived sublist views from service APIs unless shared ownership is intentional.
- Use defensive copies for pagination results, asynchronous processing, and independent batch ownership.
- Prefer subList.clear for contiguous range removal rather than repeatedly removing elements by index.

## **9. Interviewer follow-up questions**

**Q: Does parent.set invalidate an ArrayList sublist?**

Normally, no. Replacing an existing element is nonstructural and the replacement is visible through the backed view.

**Q: Does wrapping a sublist with Collections.unmodifiableList prevent parent modifications from invalidating it?**

No. The wrapper prevents mutation through that wrapper but does not eliminate the underlying view's dependency on its parent.

## **10. Key takeaway**

**subList is a shared-storage view with a structural modification lifecycle, not an independent slice.**

# **Q015. Why is ArrayList append amortized O(1), but an individual append may be O(n)?**

## **1. Interview-style answer — 60 seconds**

ArrayList uses a dynamically resizable backing array. When unused capacity is available, appending an element requires storing a reference at the next available index and incrementing the size, which takes constant time.

When the backing array becomes full, ArrayList must allocate a larger array and copy existing references before inserting the new element. That individual operation takes O(n) time.

However, capacity grows geometrically rather than by one element at a time. Across a sequence of n appends, the total copying cost remains O(n), giving an amortized O(1) cost per append.

OpenJDK typically prefers approximately 50 percent capacity growth, but the exact growth policy is not an API guarantee. Pre-sizing is useful when expected collection size is known, especially in allocation-sensitive or latency-sensitive workloads.

## **2. Gotcha / common misconception**

Amortized O(1) does not mean:

- Every append takes constant time.
- Append latency is uniform.
- Resizing is free.
- The operation has an O(1) worst-case guarantee.

### **Illustrative capacity growth**

Example growth sequence using approximately 1.5× capacity expansion.

Capacity

Logical size

The illustrated growth policy is an implementation example, not a contractual guarantee.

## **3. Problematic Java code**

The following implementation demonstrates a poor dynamic-array growth strategy.

```java
import java.util.Arrays;

public class InefficientDynamicArray {

    private Object[] elements = new Object[0];

    private long copiedReferences;

    public void add(Object element) {

        copiedReferences += elements.length;

        // Allocates a new array on every append
        elements = Arrays.copyOf(
                elements,
                elements.length + 1
        );

        elements[elements.length - 1] = element;
    }

    public int size() {
        return elements.length;
    }

    public long copiedReferences() {
        return copiedReferences;
    }

    public static void main(String[] args) {

        var array = new InefficientDynamicArray();

        for (int i = 0; i < 10_000; i++) {
            array.add(i);
        }

        System.out.println("Size: " + array.size());

        System.out.println(
                "Copied references: "
                        + array.copiedReferences()
        );
    }
}
```

## **4. Expected output or behavior**

```
Size: 10000
Copied references: 49995000
```

The number of copied references follows:

\\[ 0+1+2+\cdots+(n-1)=\frac{n(n-1)}{2} \\]

Therefore, the total append cost is:

\\[ T(n)=\Theta(n^2) \\]

The average cost per append grows linearly with n.

This is not how the standard ArrayList grows.

## **5. Corrected Java code**

### **Solution A: Geometric growth**

```java
import java.util.Arrays;

public class EfficientDynamicArray {

    private Object[] elements = new Object[1];

    private int size;

    private long copiedReferences;

    public void add(Object element) {

        if (size == elements.length) {

            copiedReferences += size;

            int newCapacity =
                    Math.multiplyExact(elements.length, 2);

            elements = Arrays.copyOf(
                    elements,
                    newCapacity
            );
        }

        elements[size++] = element;
    }

    public int size() {
        return size;
    }

    public int capacity() {
        return elements.length;
    }

    public long copiedReferences() {
        return copiedReferences;
    }

    public static void main(String[] args) {

        var array = new EfficientDynamicArray();

        for (int i = 0; i < 10_000; i++) {
            array.add(i);
        }

        System.out.println("Size: " + array.size());
        System.out.println("Capacity: " + array.capacity());

        System.out.println(
                "Copied references: "
                        + array.copiedReferences()
        );
    }
}
```

**Expected output:**

```
Size: 10000
Capacity: 16384
Copied references: 16383
```

This is an educational implementation. Production applications should normally use the standard ArrayList.

### **Solution B: Pre-sized standard ArrayList**

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListCapacitySolution {

    public static void main(String[] args) {

        int expectedSize = 10_000;

        List<Integer> numbers =
                new ArrayList<>(expectedSize);

        for (int i = 0; i < expectedSize; i++) {
            numbers.add(i);
        }

        System.out.println(numbers.size());
    }
}
```

**Output:**

```
10000
```

## **6. Why the solution works**

Geometric expansion reduces the frequency of resizing.

For a doubling strategy, the number of references copied during successive expansions is:

\\[ 1+2+4+\cdots+2^{k-1}=2^k-1 \\]

After n appends, the final capacity is less than 2n for n greater than zero.

Therefore:

\\[ T(n)=\Theta(n) \\]

And the amortized append cost is:

\\[ \frac{T(n)}{n}=\Theta(1) \\]

This is an aggregate-method amortized analysis. It does not rely on a probability distribution.

```mermaid
flowchart TD
    append["Append element"] --> full{"Size equals capacity?"}
    full -->|No| store["Store reference"]
    full -->|Yes| grow["Allocate larger array"]
    grow --> copy["Copy existing references"]
    copy --> store
    store --> increment["Increment logical size"]
    increment --> done["Return"]
```

## **7. Internal implementation and complexity**

Modern OpenJDK ArrayList uses an Object array and a logical size field. Its growth implementation generally prefers an increase of half the old capacity, while accounting for minimum required growth and array-size limits.

The exact growth sequence can vary.

### **Dynamic array growth cost calculator**

Compare exact-fit growth against doubling from an initial capacity of one.

Number of appended elements

**10,000**

Grow by one: copied references

# **49,995,000**

Double capacity: copied references

# **16,383**

Doubling strategy resize operations

**14**

Final allocated capacity

**16,384**

Unused capacity

**6,384**

Reduction in reference-copy count

**3051.6×**

These are calculated algorithmic operation counts, not measured JVM execution times or actual ArrayList resize counts.

### **Complexity comparison**

| Growth strategy    | Worst-case append | Total n appends | Amortized append |
| ------------------ | ----------------- | --------------- | ---------------- |
| Grow by one        | O(n)              | O(n²)           | O(n)             |
| Geometric growth   | O(n)              | O(n)            | O(1)             |
| Pre-sized capacity | O(1) until full   | O(n)            | O(1)             |

### **Production latency implications**

A resize may introduce allocation latency, reference-copying costs, temporary memory pressure, garbage collection overhead, and tail-latency spikes.

Amortized complexity does not establish a p99 or p999 latency guarantee.

## **8. Production best practices**

- Pre-size collections for predictable bulk-processing workloads.
- Avoid excessive preallocation when collection sizes are highly variable.
- Use JMH and allocation profiling to validate performance-sensitive collection decisions.

## **9. Interviewer follow-up questions**

**Q: Why not always double capacity instead of using approximately 1.5× growth?**

Larger growth factors reduce resizing frequency but may increase unused memory. Smaller growth factors trade additional copying for reduced spare capacity.

**Q: Is amortized complexity the same as average-case complexity?**

No. Amortized analysis bounds the cost across an operation sequence without requiring a probability distribution. Average-case analysis depends on assumptions about input distributions.

## **10. Key takeaway**

**ArrayList achieves amortized constant-time append through geometric growth, but individual resize operations remain linear.**

# **Q016. Why is LinkedList often slower than ArrayList despite O(1) node insertion?**

## **1. Interview-style answer — 60 seconds**

LinkedList provides constant-time insertion or removal once the target node or iterator position is already known. However, locating an arbitrary index requires traversing nodes, which takes O(n) time in the worst case.

ArrayList requires shifting references for middle insertions, also taking O(n), but those references are stored in a contiguous array. Modern JVMs can optimize array copying, and sequential array traversal generally benefits from better cache locality.

LinkedList additionally allocates a node for each element and follows next and previous references, increasing allocation pressure, memory overhead, and pointer-chasing costs.

Therefore, Big-O complexity alone does not determine practical performance. ArrayList is usually a better general-purpose List, while LinkedList can be useful for iterator-positioned modifications. For queue and deque workloads, ArrayDeque is generally the preferred starting point.

## **2. Gotcha / common misconception**

The frequently repeated claim that LinkedList insertion is O(1) is incomplete.

The complete operation is:

\\[ T\_{\text{insert}} = T\_{\text{locate position}} + T\_{\text{modify structure}} \\]

For arbitrary indexed insertion:

\\[ O(n)+O(1)=O(n) \\]

Conceptual memory layout. ArrayList stores references contiguously; the referenced element objects themselves need not be contiguous.

## **3. Problematic Java code**

```java
import java.util.LinkedList;
import java.util.List;

public class LinkedListPerformanceGotcha {

    public static void main(String[] args) {

        List<Integer> numbers = new LinkedList<>();

        for (int i = 0; i < 10_000; i++) {
            numbers.add(i);
        }

        // Repeated arbitrary-position insertion
        for (int i = 0; i < 10_000; i++) {

            int middle = numbers.size() / 2;

            numbers.add(middle, -1);
        }

        System.out.println(numbers.size());
    }
}
```

## **4. Expected output or behavior**

```
20000
```

The program is functionally correct but repeatedly traverses the list to locate the middle position.

With n initial elements and n middle insertions, the overall traversal work is quadratic.

No exact execution-time comparison can be inferred without benchmarking.

## **5. Corrected Java code**

### **Solution A: Locate the insertion position once**

When all insertions target the same logical region, retain a ListIterator.

```java
import java.util.LinkedList;
import java.util.List;
import java.util.ListIterator;

public class LinkedListIteratorSolution {

    public static void main(String[] args) {

        List<Integer> numbers = new LinkedList<>();

        for (int i = 0; i < 10_000; i++) {
            numbers.add(i);
        }

        ListIterator<Integer> iterator =
                numbers.listIterator(numbers.size() / 2);

        for (int i = 0; i < 10_000; i++) {
            iterator.add(-1);
        }

        System.out.println(numbers.size());
    }
}
```

**Output:**

```
20000
```

The iterator performs one initial traversal, followed by constant-time node insertions in the standard LinkedList implementation.

For this example, all inserted values are identical and both approaches produce the same final element sequence.

### **Solution B: Bulk insertion using ArrayList**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class ArrayListBulkInsertionSolution {

    public static void main(String[] args) {

        List<Integer> numbers =
                new ArrayList<>(20_000);

        for (int i = 0; i < 10_000; i++) {
            numbers.add(i);
        }

        numbers.addAll(
                numbers.size() / 2,
                Collections.nCopies(10_000, -1)
        );

        System.out.println(numbers.size());
    }
}
```

**Output:**

```
20000
```

Bulk insertion avoids repeatedly shifting the same suffix.

## **6. Why the solution works**

LinkedList's insertion advantage becomes useful when the target node is already known.

```mermaid
flowchart TD
    indexed["Insert at arbitrary index"] --> locate["Locate node<br/>Traversal: O(n)"]
    locate --> relinkIndexed["Relink nodes: O(1)"]
    relinkIndexed --> indexedCost["Total: O(n)"]
    positioned["Insert using positioned ListIterator"] --> cursor["Known cursor position"]
    cursor --> relinkPositioned["Relink nodes: O(1)"]
    relinkPositioned --> positionedCost["Total per insertion: O(1)"]
```

The ArrayList solution instead transforms repeated single-element operations into one bulk operation.

This is often more important than switching collection implementations.

## **7. Internal implementation and complexity**

OpenJDK LinkedList uses doubly linked nodes conceptually similar to:

```java
private static class Node<E> {

    E item;

    Node<E> next;

    Node<E> prev;
}
```

ArrayList stores element references in an Object array.

| Operation                     | ArrayList       | LinkedList      |
| ----------------------------- | --------------- | --------------- |
| get(index)                    | O(1)            | O(n) worst case |
| Append                        | Amortized O(1)  | O(1)            |
| Insert at arbitrary index     | O(n)            | O(n)            |
| Insert at positioned iterator | O(n) worst case | O(1)            |
| Remove first                  | O(n)            | O(1)            |
| Remove last                   | O(1)            | O(1)            |
| Sequential iteration          | O(n)            | O(n)            |
| Per-element node allocation   | No              | Yes             |

### **JVM and hardware considerations**

LinkedList can incur additional object headers, next/previous references, allocation overhead, garbage collection work, and dependent memory accesses.

ArrayList often benefits from compact reference storage and optimized System.arraycopy operations.

Exact object sizes depend on JVM configuration, compressed references, object alignment, and implementation.

### **JMH benchmark example**

```java
import org.openjdk.jmh.annotations.*;

import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import java.util.concurrent.TimeUnit;

@State(Scope.Thread)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3)
@Measurement(iterations = 5)
@Fork(2)
public class ListTraversalBenchmark {

    @Param({"1000", "100000"})
    private int size;

    private List<Integer> arrayList;
    private List<Integer> linkedList;

    @Setup(Level.Trial)
    public void setup() {

        arrayList = new ArrayList<>(size);
        linkedList = new LinkedList<>();

        for (int i = 0; i < size; i++) {
            arrayList.add(i);
            linkedList.add(i);
        }
    }

    @Benchmark
    public long traverseArrayList() {

        long sum = 0;

        for (int value : arrayList) {
            sum += value;
        }

        return sum;
    }

    @Benchmark
    public long traverseLinkedList() {

        long sum = 0;

        for (int value : linkedList) {
            sum += value;
        }

        return sum;
    }
}
```

This benchmark requires JMH dependencies and annotation processing. It measures traversal, not insertion performance, and has not been executed.

## **8. Production best practices**

- Default to ArrayList for general-purpose list workloads.
- Prefer ArrayDeque for most non-concurrent FIFO and LIFO workloads.
- Optimize operation patterns, such as bulk insertion, before switching collection implementations based solely on Big-O complexity.

## **9. Interviewer follow-up questions**

**Q: When can LinkedList genuinely outperform ArrayList?**

It can be advantageous for repeated structural modifications at an already positioned iterator, especially when ArrayList would repeatedly shift large suffixes. Actual performance remains workload-dependent.

**Q: Why is ArrayDeque often preferable to LinkedList for queue workloads?**

ArrayDeque uses a resizable array and avoids per-element linked-node allocation, often improving memory efficiency and locality. It does not permit null elements.

## **10. Key takeaway**

**Constant-time node modification is not constant-time indexed insertion; memory locality and allocation costs also matter.**

# **Q017. How can ignoring RandomAccess turn a linear algorithm into a quadratic algorithm?**

## **1. Interview-style answer — 60 seconds**

RandomAccess is a marker interface used by list implementations to indicate that indexed access is generally efficient. ArrayList implements RandomAccess, whereas LinkedList does not.

An algorithm that traverses a List using repeated get(index) calls runs in O(n) time for ArrayList because each indexed lookup is constant-time.

For LinkedList, however, each indexed lookup may require traversing nodes from the beginning or end. Repeating this operation for every index results in O(n²) total work.

This is a common performance bug in reusable APIs that accept List but implicitly assume array-backed storage.

The simplest solution for sequential processing is to use an Iterator or enhanced for-loop. When an algorithm genuinely needs different access strategies, it can inspect the RandomAccess marker or convert the input into suitable storage.

## **2. Gotcha / common misconception**

Developers often assume the following loop is O(n) for every List implementation:

```java
for (int i = 0; i < list.size(); i++) {

    process(list.get(i));
}
```

The loop executes n times, but the cost of each iteration depends on the concrete list.

## **3. Problematic Java code**

```java
import java.util.LinkedList;
import java.util.List;

public class RandomAccessGotcha {

    static long sum(List<Integer> numbers) {

        long result = 0;

        for (int i = 0; i < numbers.size(); i++) {

            result += numbers.get(i);
        }

        return result;
    }

    public static void main(String[] args) {

        List<Integer> numbers = new LinkedList<>();

        for (int i = 1; i <= 10_000; i++) {
            numbers.add(i);
        }

        System.out.println(sum(numbers));
    }
}
```

## **4. Expected output or behavior**

```
50005000
```

The result is correct, but the implementation has quadratic traversal complexity for LinkedList.

For OpenJDK LinkedList, the approximate traversal cost of get(i) is proportional to the distance from the nearest end:

\\[ T\_{\text{get}}(i)= \Theta(1+\min(i,n-1-i)) \\]

For an even number of elements, n = 2m, the total number of node-to-node traversal steps is:

\\[ 2\sum\_{i=0}^{m-1}i=m(m-1) \\]

For 10,000 elements:

\\[ 5000\times4999=24,995,000 \\]

This is an algorithmic traversal count, not an execution-time measurement.

## **5. Corrected Java code**

### **Solution A: Use sequential iteration**

```java
import java.util.LinkedList;
import java.util.List;

public class IteratorTraversalSolution {

    static long sum(List<Integer> numbers) {

        long result = 0;

        for (int number : numbers) {
            result += number;
        }

        return result;
    }

    public static void main(String[] args) {

        List<Integer> numbers = new LinkedList<>();

        for (int i = 1; i <= 10_000; i++) {
            numbers.add(i);
        }

        System.out.println(sum(numbers));
    }
}
```

**Output:**

```
50005000
```

The traversal is now O(n) for both ArrayList and LinkedList.

### **Solution B: Select an algorithm based on access characteristics**

```java
import java.util.List;
import java.util.ListIterator;
import java.util.RandomAccess;

public class AdaptiveListAlgorithm {

    static <T> void reverse(List<T> list) {

        int size = list.size();

        if (list instanceof RandomAccess) {

            for (int i = 0; i < size / 2; i++) {

                int j = size - i - 1;

                T left = list.get(i);

                list.set(i, list.get(j));
                list.set(j, left);
            }

        } else {

            ListIterator<T> left = list.listIterator();

            ListIterator<T> right =
                    list.listIterator(size);

            for (int i = 0; i < size / 2; i++) {

                T leftValue = left.next();

                T rightValue = right.previous();

                left.set(rightValue);
                right.set(leftValue);
            }
        }
    }

    public static void main(String[] args) {

        List<Integer> numbers =
                new java.util.LinkedList<>(
                        List.of(1, 2, 3, 4, 5)
                );

        reverse(numbers);

        System.out.println(numbers);
    }
}
```

**Output:**

```
[5, 4, 3, 2, 1]
```

This educational implementation requires a list supporting set. In production, use `Collections.reverse(list)` unless a custom algorithm is justified.

## **6. Why the solution works**

An iterator retains its current traversal position. Moving to the next LinkedList node does not require starting again from the beginning or end.

```mermaid
flowchart TD
    process["Process generic List"] --> sequential{"Sequential traversal sufficient?"}
    sequential -->|Yes| iterator["Use Iterator or enhanced for"]
    sequential -->|No| randomAccess{"Implements RandomAccess?"}
    randomAccess -->|Yes| indexed["Use indexed algorithm"]
    randomAccess -->|No| alternate["Use iterator-based algorithm"]
    alternate -.-> copy["Consider ArrayList copy for repeated random access"]
```

RandomAccess provides a performance hint, not a universal formal guarantee that every get operation has strict O(1) complexity.

## **7. Internal implementation and complexity**

Conceptually, LinkedList indexed lookup behaves like:

```java
// Simplified OpenJDK-style representation

Node<E> node(int index) {

    if (index < (size >> 1)) {

        Node<E> current = first;

        for (int i = 0; i < index; i++) {
            current = current.next;
        }

        return current;
    }

    Node<E> current = last;

    for (int i = size - 1; i > index; i--) {
        current = current.prev;
    }

    return current;
}
```

### **Algorithmic growth comparison**

LinkedList indexed traversalSequential iterator

07M14M21M28M1K2K4K6K8K10K

Illustrative algorithmic work counts: indexed node traversals versus iterator element visits. These are not measured JVM timings.

| Algorithm              | ArrayList | LinkedList |
| ---------------------- | --------- | ---------- |
| Indexed traversal      | O(n)      | O(n²)      |
| Iterator traversal     | O(n)      | O(n)       |
| Indexed reverse        | O(n)      | O(n²)      |
| Iterator-based reverse | O(n)      | O(n)       |
| Copy into ArrayList    | O(n)      | O(n)       |

Java's Collections utility algorithms can select different implementation strategies based on RandomAccess and collection size.

## **8. Production best practices**

- Prefer enhanced for-loops when indexes are not required.
- Review reusable List-processing algorithms for hidden assumptions about indexed access.
- Materialize sequential lists into ArrayList when repeated random access justifies the O(n) copy cost.

## **9. Interviewer follow-up questions**

**Q: Does CopyOnWriteArrayList implement RandomAccess?**

Yes. Its reads use an array-based representation. However, mutation can be expensive because writes may copy the backing array.

**Q: Does RandomAccess guarantee efficient insertion at arbitrary indexes?**

No. It concerns indexed access characteristics, not insertion, removal, or mutation complexity.

## **10. Key takeaway**

**An algorithm's complexity depends on both its control flow and the complexity of operations supplied by the collection implementation.**

# **Q018. Why does copying a list not isolate its mutable elements?**

## **1. Interview-style answer — 60 seconds**

Creating a new ArrayList from an existing collection performs a shallow copy. The new list has independent structural storage, but its elements are references to the same objects as those in the original list.

Therefore, adding or removing elements from one list does not structurally modify the other. However, mutating an object referenced by both lists makes that change visible through both.

The same limitation applies to List.copyOf, which provides an unmodifiable collection but does not recursively copy its elements.

This becomes particularly important when exposing domain entities, DTOs, configuration objects, or shared state across threads.

To achieve stronger isolation, copy mutable elements explicitly or use immutable value objects. Deep copying must follow domain ownership rules rather than blindly duplicating an arbitrary object graph.

## **2. Gotcha / common misconception**

Developers often confuse independent collection storage with independent object ownership.

```java
List<Customer> copy = new ArrayList<>(original);
```

This copies references, not Customer objects.

```mermaid
flowchart LR
    subgraph original["Original ArrayList"]
        originalA["Reference slot 0"]
        originalB["Reference slot 1"]
    end
    subgraph copied["Copied ArrayList"]
        copiedA["Reference slot 0"]
        copiedB["Reference slot 1"]
    end
    originalA --> customerA["Customer A: mutable"]
    copiedA --> customerA
    originalB --> customerB["Customer B: mutable"]
    copiedB --> customerB
```

Both lists have different containers but share their element objects.

## **3. Problematic Java code**

```java
import java.util.ArrayList;
import java.util.List;

public class ShallowCopyGotcha {

    static class Customer {

        private final long id;

        private String name;

        Customer(long id, String name) {
            this.id = id;
            this.name = name;
        }

        void setName(String name) {
            this.name = name;
        }

        String getName() {
            return name;
        }
    }

    public static void main(String[] args) {

        List<Customer> original = new ArrayList<>();

        original.add(new Customer(101, "Alice"));

        List<Customer> copy =
                new ArrayList<>(original);

        copy.get(0).setName("Bob");

        System.out.println(original.get(0).getName());

        System.out.println(copy.get(0).getName());

        System.out.println(
                original.get(0) == copy.get(0)
        );
    }
}
```

## **4. Expected output or behavior**

```
Bob
Bob
true
```

The two lists reference the same Customer instance.

The list copy did not establish independent ownership of the mutable customer.

## **5. Corrected Java code**

### **Solution A: Explicit element copying**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class DeepCopySolution {

    static class Customer {

        private final long id;

        private String name;

        Customer(long id, String name) {
            this.id = id;
            this.name = name;
        }

        Customer(Customer source) {
            this(source.id, source.name);
        }

        void setName(String name) {
            this.name = name;
        }

        String getName() {
            return name;
        }
    }

    public static void main(String[] args) {

        List<Customer> original = new ArrayList<>();

        original.add(new Customer(101, "Alice"));

        List<Customer> copy = original.stream()
                .map(Customer::new)
                .collect(
                        Collectors.toCollection(ArrayList::new)
                );

        copy.get(0).setName("Bob");

        System.out.println(original.get(0).getName());

        System.out.println(copy.get(0).getName());

        System.out.println(
                original.get(0) == copy.get(0)
        );
    }
}
```

**Output:**

```
Alice
Bob
false
```

For this particular Customer class, the copy constructor provides sufficient state isolation because long is primitive and String is immutable.

### **Solution B: Prefer immutable value objects**

```java
import java.util.ArrayList;
import java.util.List;

public class ImmutableCustomerSolution {

    record Customer(long id, String name) {

        Customer withName(String updatedName) {

            return new Customer(id, updatedName);
        }
    }

    public static void main(String[] args) {

        List<Customer> original = List.of(
                new Customer(101, "Alice")
        );

        List<Customer> copy =
                new ArrayList<>(original);

        copy.set(
                0,
                copy.get(0).withName("Bob")
        );

        System.out.println(original.get(0));
        System.out.println(copy.get(0));
    }
}
```

**Output:**

```
Customer[id=101, name=Alice]
Customer[id=101, name=Bob]
```

The original object is not mutated. The copied list receives a new immutable value object.

### **Solution C: Defensive copying of nested collection components**

```java
import java.util.List;

public record CustomerSnapshot(
        long id,
        String name,
        List<String> roles
) {

    public CustomerSnapshot {

        roles = List.copyOf(roles);
    }
}
```

The compact constructor prevents subsequent structural changes to the supplied roles collection from affecting the snapshot.

This example assumes non-null roles and non-null role elements.

## **6. Why the solution works**

Explicit copying establishes independent mutable element instances. Immutable value objects eliminate shared-state mutation rather than duplicating objects unnecessarily.

```mermaid
flowchart TD
    original["Original List"] --> alice["Customer A: Alice"]
    original -->|Deep copy| copy["Deep copied List"]
    copy --> copiedAlice["Customer A copy: Alice"]
    copiedAlice --> modify["Modify copied customer"]
    modify --> copiedBob["Customer A copy: Bob"]
    alice --> unchanged["Original remains Alice"]
```

### **Important distinction**

A Java record is not automatically deeply immutable.

For example:

```java
record UnsafeSnapshot(List<String> roles) {}
```

The roles reference is final, but the referenced list may still be mutable.

A defensive constructor is needed when the record owns the collection state.

## **7. Internal implementation and complexity**

Let n represent the number of collection elements and s represent the total amount of mutable object state copied.

| Copy strategy                | Time                    | Additional space | Mutable element isolation |
| ---------------------------- | ----------------------- | ---------------- | ------------------------- |
| new ArrayList(source)        | O(n)                    | O(n)             | No                        |
| List.copyOf(mutable source)  | O(n)                    | O(n)             | No                        |
| Collections.unmodifiableList | O(1)                    | O(1)             | No                        |
| Explicit deep copy           | O(n + s)                | O(n + s)         | Depends on copy depth     |
| Sharing immutable elements   | O(n) for container copy | O(n)             | Mutation eliminated       |

Deep copying arbitrary object graphs may require handling cycles, shared references, identity semantics, external resources, and objects that should not be duplicated.

A generic recursive copy is not automatically a correct domain-level copy.

### **Java Memory Model implications**

Copying a collection does not itself establish a happens-before relationship between threads.

For example:

```java
private List<CustomerSnapshot> current;
```

Assigning a newly created list to an ordinary shared field is not, by itself, a general safe-publication protocol.

A volatile reference can provide an explicit publication boundary:

```java
private volatile List<CustomerSnapshot> current =
        List.of();

public void update(List<CustomerSnapshot> source) {

    current = List.copyOf(source);
}

public List<CustomerSnapshot> snapshot() {

    return current;
}
```

A volatile write happens-before a subsequent read of the same volatile field. This publishes the constructed snapshot, but it does not make later mutations of shared elements thread-safe.

The input collection must also be stable or appropriately synchronized while it is being copied.

## **8. Production best practices**

- Prefer immutable value objects for configuration snapshots, events, and cross-thread state.
- Define copy semantics explicitly for mutable domain aggregates.
- Avoid serialization-based deep copying as a default solution; it introduces overhead and may violate identity or resource-ownership semantics.

## **9. Interviewer follow-up questions**

**Q: Does List.copyOf perform a deep copy?**

No. It creates or reuses an unmodifiable list containing the same element references.

**Q: Is an immutable list containing mutable objects thread-safe?**

Not necessarily. The list structure may be unmodifiable, but concurrent access to mutable elements still requires appropriate synchronization or confinement.

## **10. Key takeaway**

**Copying containers isolates structure; copying mutable elements or using immutable values isolates state.**

# **Q019. Why can equal objects become separate HashMap keys?**

## **1. Interview-style answer — 60 seconds**

HashMap uses both hashCode and equals to identify keys. It first computes a hash and locates a candidate bucket, then compares matching candidate keys using reference identity or equals.

The Java contract requires that two objects considered equal by equals must produce the same hashCode. If a class overrides equals but does not provide a consistent hashCode implementation, logically equal objects can produce different hashes.

Consequently, HashMap may store them as separate keys or fail to retrieve a value using an equivalent key because it searches a different bucket or rejects the stored hash.

The correct solution is to implement equals and hashCode consistently using the same equality-defining state. Immutable records are often suitable for value-based map keys because the compiler generates consistent equality and hashing implementations.

## **2. Gotcha / common misconception**

Developers frequently assume that HashMap identifies duplicate keys using only equals.

The actual lookup process uses hashing to narrow the candidate search before performing equality checks.

The fundamental contract is:

\\[ a.equals(b)=true \Rightarrow a.hashCode()=b.hashCode() \\]

The reverse implication is not required.

\\[ a.hashCode()=b.hashCode() \not\Rightarrow a.equals(b)=true \\]

Different objects may legitimately have the same hash code.

## **3. Problematic Java code**

The following example deliberately violates the equals/hashCode contract.

```java
import java.util.HashMap;
import java.util.Map;

public class HashCodeContractGotcha {

    static final class CustomerKey {

        private final long customerId;

        private final int inconsistentHash;

        CustomerKey(
                long customerId,
                int inconsistentHash
        ) {
            this.customerId = customerId;
            this.inconsistentHash = inconsistentHash;
        }

        @Override
        public boolean equals(Object other) {

            if (this == other) {
                return true;
            }

            return other instanceof CustomerKey key
                    && customerId == key.customerId;
        }

        @Override
        public int hashCode() {

            // Incorrect: equal keys can have different hashes
            return inconsistentHash;
        }
    }

    public static void main(String[] args) {

        CustomerKey key1 = new CustomerKey(101, 1);

        CustomerKey key2 = new CustomerKey(101, 2);

        System.out.println(
                "Equal: " + key1.equals(key2)
        );

        System.out.println(
                "Same hash: "
                        + (key1.hashCode() == key2.hashCode())
        );

        Map<CustomerKey, String> customers =
                new HashMap<>();

        customers.put(key1, "Alice");
        customers.put(key2, "Bob");

        System.out.println("Size: " + customers.size());

        System.out.println(
                "Lookup: "
                        + customers.get(new CustomerKey(101, 3))
        );
    }
}
```

## **4. Expected output or behavior**

For standard OpenJDK 17/21 HashMap:

```
Equal: true
Same hash: false
Size: 2
Lookup: null
```

The example intentionally supplies distinct hash codes so that the problem is reproducible under the specified implementation.

In the more common mistake of overriding equals while inheriting Object.hashCode, different instances may produce different hash codes, but different identity-based hash codes are not guaranteed.

Because the key class violates the Object contract, normal map equality semantics cannot be relied upon.

## **5. Corrected Java code**

### **Solution A: Consistent equals and hashCode**

```java
import java.util.HashMap;
import java.util.Map;

public class HashCodeContractSolution {

    static final class CustomerKey {

        private final long customerId;

        CustomerKey(long customerId) {
            this.customerId = customerId;
        }

        @Override
        public boolean equals(Object other) {

            if (this == other) {
                return true;
            }

            return other instanceof CustomerKey key
                    && customerId == key.customerId;
        }

        @Override
        public int hashCode() {

            return Long.hashCode(customerId);
        }
    }

    public static void main(String[] args) {

        CustomerKey key1 = new CustomerKey(101);

        CustomerKey key2 = new CustomerKey(101);

        Map<CustomerKey, String> customers =
                new HashMap<>();

        customers.put(key1, "Alice");
        customers.put(key2, "Bob");

        System.out.println(
                "Equal: " + key1.equals(key2)
        );

        System.out.println(
                "Same hash: "
                        + (key1.hashCode() == key2.hashCode())
        );

        System.out.println("Size: " + customers.size());

        System.out.println(
                "Lookup: "
                        + customers.get(new CustomerKey(101))
        );
    }
}
```

**Output:**

```
Equal: true
Same hash: true
Size: 1
Lookup: Bob
```

### **Solution B: Use an immutable record key**

```java
import java.util.HashMap;
import java.util.Map;

public class RecordKeySolution {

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
                new CustomerKey("tenant-a", 101),
                "Bob"
        );

        customers.put(
                new CustomerKey("tenant-b", 101),
                "Charlie"
        );

        System.out.println(customers.size());

        System.out.println(
                customers.get(
                        new CustomerKey("tenant-a", 101)
                )
        );
    }
}
```

**Output:**

```
2
Bob
```

Records are particularly useful for composite keys when their components accurately represent the domain's equality semantics.

## **6. Why the solution works**

A consistent hashCode ensures that logically equal keys have the same hash and therefore enter the same hash-based candidate search.

HashMap can then identify an existing mapping using key equality and replace its value instead of inserting a separate logical key.

```mermaid
flowchart TD
    put["put(key, value)"] --> hash["Calculate key hash"]
    hash --> index["Calculate bucket index"]
    index --> empty{"Bucket empty?"}
    empty -->|Yes| insert["Insert new mapping"]
    empty -->|No| matchingHash{"Matching stored hash?"}
    matchingHash -->|Yes| matchingKey{"Same reference or equals?"}
    matchingHash -->|No| more{"More candidates?"}
    matchingKey -->|Yes| replace["Replace existing value"]
    matchingKey -->|No| more
    more -->|Yes| nextCandidate["Inspect next candidate"]
    nextCandidate --> matchingHash
    more -->|No| insert
```

This is a simplified conceptual flow for hash-based candidate matching. Tree-bin traversal and resizing details are omitted.

### **Broken contract versus correct contract**

**Broken contract**

Equal keys are separated by inconsistent hashes.

**Correct contract**

The second put replaces the existing value.

## **7. Internal implementation and complexity**

OpenJDK HashMap uses a hash-spreading operation conceptually equivalent to:

```java
static int hash(Object key) {

    int h;

    return key == null
            ? 0
            : (h = key.hashCode()) ^ (h >>> 16);
}
```

For a table with power-of-two capacity:

```java
int index = (table.length - 1) & hash;
```

Candidate matching is conceptually:

```java
node.hash == hash
        && (
            node.key == key
            || (key != null && key.equals(node.key))
        )
```

An inconsistent hash may prevent equals from being evaluated at all.

### **Object equality requirements**

A correct equals implementation must be:

| Property   | Meaning                                                           |
| ---------- | ----------------------------------------------------------------- |
| Reflexive  | x equals x                                                        |
| Symmetric  | If x equals y, y equals x                                         |
| Transitive | If x equals y and y equals z, x equals z                          |
| Consistent | Repeated comparisons agree while relevant state remains unchanged |
| Null-safe  | A non-null object is not equal to null                            |

The hashCode implementation must additionally be consistent with equals.

### **HashMap complexity**

| Operation                | Typical complexity      |
| ------------------------ | ----------------------- |
| get                      | Expected O(1)           |
| put                      | Expected amortized O(1) |
| remove                   | Expected O(1)           |
| Collision-chain search   | O(k)                    |
| Suitable tree-bin search | O(log k)                |

Here, k is the number of entries in the relevant bucket.

Treeification does not establish a universal logarithmic worst-case lookup guarantee for all key types and collision patterns.

## **8. Production best practices**

- Generate or implement equals and hashCode together using the same equality-defining fields.
- Prefer immutable composite key types for caches, deduplication, and domain identity.
- Add automated tests for equality contracts and equivalent-key retrieval.

### **JUnit 5 regression test**

```java
import org.junit.jupiter.api.Test;

import java.util.HashMap;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class CustomerKeyTest {

    record CustomerKey(String tenantId, long customerId) {}

    @Test
    void equivalentKeysMustIdentifySameMapping() {

        var first = new CustomerKey("tenant-a", 101);

        var second = new CustomerKey("tenant-a", 101);

        assertEquals(first, second);

        assertEquals(
                first.hashCode(),
                second.hashCode()
        );

        Map<CustomerKey, String> map = new HashMap<>();

        map.put(first, "Alice");

        assertEquals("Alice", map.get(second));

        map.put(second, "Bob");

        assertEquals(1, map.size());
        assertEquals("Bob", map.get(first));
    }
}
```

## **9. Interviewer follow-up questions**

**Q: Can two unequal objects have the same hashCode?**

Yes. Hash collisions are legal. HashMap uses equality checks to distinguish keys with matching hashes.

**Q: Is returning a constant hashCode technically valid?**

It can satisfy the equals/hashCode correctness contract because equal objects receive the same hash. However, it produces poor hash distribution and can severely degrade hash-based collection performance.

## **10. Key takeaway**

**Equal keys must have equal hash codes; hashing narrows the search, and equality establishes key equivalence.**

# **Q020. Why can a HashMap key become unreachable after mutation?**

## **1. Interview-style answer — 60 seconds**

HashMap determines a key's storage location using its hash code when the mapping is inserted. OpenJDK also stores the calculated hash in the internal node.

If a field participating in equals or hashCode changes after insertion, the key's current hash or equality semantics may no longer match the stored mapping.

A subsequent get, containsKey, or remove operation can search a different bucket or fail the stored-hash comparison, even when supplied with the exact same key object.

The mapping may remain physically present and visible during iteration while becoming unreachable through normal key lookup.

The recommended solution is to use immutable keys whose equality-defining state cannot change. If identity must change, remove the original mapping before changing the key, or create a new immutable key and perform an explicitly coordinated rekeying operation.

## **2. Gotcha / common misconception**

Developers often assume that HashMap tracks changes made to key objects.

It does not automatically observe field mutations, recompute stored hashes, or relocate entries.

The Map API explicitly warns against modifying keys in a manner that affects equality while they are stored in the map.

## **3. Problematic Java code**

```java
import java.util.HashMap;
import java.util.Map;

public class MutableKeyGotcha {

    static final class CustomerKey {

        private int customerId;

        CustomerKey(int customerId) {
            this.customerId = customerId;
        }

        void setCustomerId(int customerId) {
            this.customerId = customerId;
        }

        @Override
        public boolean equals(Object other) {

            return other instanceof CustomerKey key
                    && customerId == key.customerId;
        }

        @Override
        public int hashCode() {

            return Integer.hashCode(customerId);
        }

        @Override
        public String toString() {

            return "CustomerKey[" + customerId + "]";
        }
    }

    public static void main(String[] args) {

        Map<CustomerKey, String> customers =
                new HashMap<>();

        CustomerKey key = new CustomerKey(1);

        customers.put(key, "Alice");

        System.out.println(
                "Before mutation: " + customers.get(key)
        );

        // Changes equality-defining state
        key.setCustomerId(2);

        System.out.println(
                "After mutation: " + customers.get(key)
        );

        System.out.println(
                "Contains key: " + customers.containsKey(key)
        );

        System.out.println(
                "Removed value: " + customers.remove(key)
        );

        System.out.println("Size: " + customers.size());

        System.out.println("Entries: " + customers);
    }
}
```

## **4. Expected output or behavior**

For standard OpenJDK 17/21 HashMap:

```
Before mutation: Alice
After mutation: null
Contains key: false
Removed value: null
Size: 1
Entries: {CustomerKey[2]=Alice}
```

The entry still exists, but ordinary lookup and removal cannot locate it using the mutated key.

This behavior is derived from the OpenJDK implementation. Once equality-defining key state is mutated while stored, the general Map contract no longer specifies normal behavior.

### **Interactive bucket demonstration**

### **Explore mutable-key lookup failure**

Simulated OpenJDK HashMap with capacity 16. A key with ID 1 was inserted before mutation.

Current customer ID

# **1**

Bucket 0

Empty

Bucket 1

Alice

Bucket 2

Empty

Bucket 3

Empty

Bucket 4

Empty

Bucket 5

Empty

Bucket 6

Empty

Bucket 7

Empty

Bucket 8

Empty

Bucket 9

Empty

Bucket 10

Empty

Bucket 11

Empty

Bucket 12

Empty

Bucket 13

Empty

Bucket 14

Empty

Bucket 15

Empty

Stored node hash

**1**

Current lookup hash

**1**

Lookup bucket

**1**

map.get(key)

## **"Alice"**

The current hash matches the stored node hash.Restore original key state

Try IDs 2, 17, and 33. IDs 17 and 33 select the original bucket but still fail the stored-hash comparison.

## **5. Corrected Java code**

### **Solution A: Immutable key and mutable business data**

```java
import java.util.HashMap;
import java.util.Map;

public class ImmutableKeySolution {

    record CustomerKey(int customerId) {}

    static final class Customer {

        private String name;

        Customer(String name) {
            this.name = name;
        }

        void setName(String name) {
            this.name = name;
        }

        String getName() {
            return name;
        }
    }

    public static void main(String[] args) {

        Map<CustomerKey, Customer> customers =
                new HashMap<>();

        CustomerKey key = new CustomerKey(1);

        Customer customer = new Customer("Alice");

        customers.put(key, customer);

        // Business state can change independently
        customer.setName("Alice Smith");

        System.out.println(
                customers.get(new CustomerKey(1)).getName()
        );

        System.out.println(
                customers.containsKey(new CustomerKey(1))
        );

        System.out.println(customers.size());
    }
}
```

**Output:**

```
Alice Smith
true
1
```

Mutable business attributes belong in the value when they are not part of the key's identity.

### **Solution B: Explicit rekeying with conflict validation**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.NoSuchElementException;

public class RekeyingSolution {

    record CustomerKey(int customerId) {}

    static <K, V> void rekey(
            Map<K, V> map,
            K oldKey,
            K newKey
    ) {

        if (!map.containsKey(oldKey)) {

            throw new NoSuchElementException(
                    "Original key does not exist"
            );
        }

        if (oldKey.equals(newKey)) {
            return;
        }

        if (map.containsKey(newKey)) {

            throw new IllegalStateException(
                    "Target key already exists"
            );
        }

        V value = map.get(oldKey);

        map.put(newKey, value);

        map.remove(oldKey);
    }

    public static void main(String[] args) {

        Map<CustomerKey, String> customers =
                new HashMap<>();

        CustomerKey oldKey = new CustomerKey(1);

        CustomerKey newKey = new CustomerKey(2);

        customers.put(oldKey, "Alice");

        rekey(customers, oldKey, newKey);

        System.out.println(customers.get(oldKey));
        System.out.println(customers.get(newKey));
        System.out.println(customers.size());
    }
}
```

**Output:**

```
null
Alice
1
```

This example assumes non-null immutable keys, a mutable map, and exclusive access during the operation.

It is not a transactional rekeying implementation for concurrent or persistent storage.

## **6. Why the solution works**

Immutable keys preserve the relationship between:

- The key's equality-defining state.
- Its hash code.
- The stored node hash.
- Its bucket selection.

```mermaid
sequenceDiagram
    participant Caller
    participant Key as Mutable Key
    participant Map as HashMap
    Caller->>Key: Create key with ID 1
    Caller->>Map: put(key, Alice)
    Map->>Key: hashCode()
    Key-->>Map: 1
    Note over Map: Store hash 1 in bucket 1
    Caller->>Key: Change ID to 2
    Caller->>Map: get(key)
    Map->>Key: hashCode()
    Key-->>Map: 2
    Note over Map: Search bucket 2
    Map-->>Caller: null
    Note over Map: Original mapping remains stored
```

The immutable-key approach prevents the inconsistency from occurring.

Explicit rekeying changes the mapping through normal Map operations instead of changing the identity of a stored key.

## **7. Internal implementation and complexity**

OpenJDK HashMap stores entries in nodes conceptually represented as:

```java
static class Node<K, V>
        implements Map.Entry<K, V> {

    final int hash;

    final K key;

    V value;

    Node<K, V> next;
}
```

A critical distinction:

```java
final K key;
```

The key reference cannot be reassigned within that node, but the referenced object may still be mutable.

The stored hash is also final and is not automatically recalculated when key fields change.

### **Bucket calculation example**

For table capacity 16:

\\[ index=(16-1)\ \&\ hash \\]

| Key state     | Hash | Bucket index |
| ------------- | ---- | ------------ |
| Original ID 1 | 1    | 1            |
| Mutated ID 2  | 2    | 2            |
| Mutated ID 17 | 17   | 1            |
| Mutated ID 33 | 33   | 1            |

For these small positive integers, the OpenJDK spreading function leaves the hash unchanged.

Even if a mutated key selects the same bucket, lookup can fail because the stored node hash no longer matches the newly calculated hash.

### **Why HashMap resizing does not repair mutable keys**

OpenJDK HashMap uses stored node hashes when redistributing entries during resizing.

It does not generally call hashCode again on every existing key to repair invalid key state.

Therefore, growing the map is not a recovery mechanism.

### **Potential production failure modes**

| Failure mode                | Impact                       |
| --------------------------- | ---------------------------- |
| Lookup failure              | False cache miss             |
| Removal failure             | Stale mapping retention      |
| Repeated insertion          | Duplicate logical keys       |
| Deduplication failure       | Repeated business processing |
| Incorrect identity mapping  | Data-integrity violations    |
| Long-lived retained entries | Memory pressure              |

### **Concurrency implications**

Using ConcurrentHashMap instead of HashMap does not solve mutable-key identity problems.

ConcurrentHashMap provides concurrency guarantees for mapping operations, not automatic synchronization or tracking of arbitrary mutations to key objects.

A multi-step rekeying operation also requires an appropriate coordination mechanism. Individual concurrent map operations do not make the entire workflow atomic.

## **8. Production best practices**

- Use immutable identifiers and composite value objects as hash-based collection keys.
- Exclude mutable business attributes from equality and hashing when they are not part of stable identity.
- Treat identity changes as explicit domain operations with conflict handling and appropriate consistency guarantees.

For JPA entities, be especially careful when using database-generated identifiers in equals and hashCode. An identifier assigned after persistence can change hashing behavior if the entity was already stored in a HashSet or HashMap.

Prefer stable domain identifiers or dedicated immutable key objects where appropriate.

## **9. Interviewer follow-up questions**

**Q: Does every mutation of a HashMap key break lookup?**

No. Mutating fields that do not participate in equals or hashCode does not necessarily affect lookup. The risk arises when equality-defining or hashing state changes.

**Q: Can restoring the original key state recover the mapping?**

It may recover lookup in OpenJDK if the original hash and equality state are restored and the map has not otherwise become inconsistent. This is not a general recovery guarantee and should not be relied upon in production.

## **10. Key takeaway**

**A hash-based collection key must have stable equality and hashing semantics for its entire lifetime inside the collection.**

# **Batch 2: Consolidated revision guide**

## **1. Rapid-fire interview answers**

| ID   | Topic                  | One-line answer                                                                                      |
| ---- | ---------------------- | ---------------------------------------------------------------------------------------------------- |
| Q011 | Arrays.asList          | Fixed-size array-backed view supporting replacement but not structural resizing.                     |
| Q012 | Primitive arrays       | An int array is a single reference-type varargs element, not automatically boxed element by element. |
| Q013 | List.of                | Creates an unmodifiable, null-rejecting list without guaranteeing deep immutability.                 |
| Q014 | subList                | A backed range view can become invalid after external structural modifications.                      |
| Q015 | Amortized append       | Geometric capacity growth distributes linear resize costs across many constant-time appends.         |
| Q016 | LinkedList performance | Constant-time relinking excludes the cost of locating the node and memory-access overhead.           |
| Q017 | RandomAccess           | Repeated indexed access can make sequential-list traversal quadratic.                                |
| Q018 | Shallow copying        | Copying a collection copies element references rather than mutable element state.                    |
| Q019 | equals/hashCode        | Equal keys must have equal hash codes for correct hash-based lookup.                                 |
| Q020 | Mutable keys           | Changing equality-defining state can make an existing mapping unreachable.                           |

## **2. Collection construction and ownership cheat sheet**

| Construction                              | Resizable   | Supports set | Allows null      | Backed view             | Deep copy |
| ----------------------------------------- | ----------- | ------------ | ---------------- | ----------------------- | --------- |
| `new ArrayList<>()`                       | Yes         | Yes          | Yes              | No                      | No        |
| `new ArrayList<>(source)`                 | Yes         | Yes          | Yes              | No                      | No        |
| `Arrays.asList(array)`                    | No          | Yes          | Yes              | Yes                     | No        |
| `List.of(...)`                            | No          | No           | No               | No                      | No        |
| `List.copyOf(source)`                     | No          | No           | No               | No live structural view | No        |
| `Collections.unmodifiableList(source)`    | No          | No           | Source-dependent | Yes                     | No        |
| `Stream.toList()`                         | No          | No           | Yes              | No live structural view | No        |
| `Collectors.toList()`                     | Unspecified | Unspecified  | Yes              | No live structural view | No        |
| `Collectors.toCollection(ArrayList::new)` | Yes         | Yes          | Yes              | No                      | No        |
| `ArrayList.subList(...)`                  | Yes         | Yes          | Yes              | Yes                     | No        |

The Java API does not guarantee the concrete type or mutability of Collectors.toList results. Do not rely on its current OpenJDK implementation returning an ArrayList.

## **3. ArrayList versus LinkedList complexity cheat sheet**

| Operation                     | ArrayList      | LinkedList          |
| ----------------------------- | -------------- | ------------------- |
| size                          | O(1)           | O(1)                |
| get(index)                    | O(1)           | O(n)                |
| set(index)                    | O(1)           | O(n)                |
| add at end                    | Amortized O(1) | O(1)                |
| add at beginning              | O(n)           | O(1)                |
| add at arbitrary index        | O(n)           | O(n)                |
| remove at beginning           | O(n)           | O(1)                |
| remove at end                 | O(1)           | O(1)                |
| remove at arbitrary index     | O(n)           | O(n)                |
| contains                      | O(n)           | O(n)                |
| Iterator traversal            | O(n)           | O(n)                |
| Indexed traversal             | O(n)           | O(n²)               |
| Positioned iterator insertion | O(n)           | O(1)                |
| Positioned iterator removal   | O(n)           | O(1)                |
| Backing storage               | Dynamic array  | Doubly linked nodes |
| RandomAccess                  | Yes            | No                  |

Complexities describe standard OpenJDK implementations, with constant-time element equality where applicable.

## **4. Collection selection decision tree**

```mermaid
flowchart TD
    start["Select collection"] --> associations{"Need key-value associations?"}
    associations -->|Yes| concurrent{"Concurrent access?"}
    concurrent -->|Yes| concurrentMap["ConcurrentHashMap"]
    concurrent -->|No| sortedKeys{"Sorted keys required?"}
    sortedKeys -->|Yes| treeMap["TreeMap"]
    sortedKeys -->|No| hashMap["HashMap"]
    associations -->|No| unique{"Unique elements required?"}
    unique -->|Yes| sortedElements{"Sorted elements required?"}
    sortedElements -->|Yes| treeSet["TreeSet"]
    sortedElements -->|No| hashSet["HashSet or LinkedHashSet"]
    unique -->|No| queue{"Queue or stack workload?"}
    queue -->|Yes| deque["ArrayDeque"]
    queue -->|No| snapshot{"Unmodifiable snapshot required?"}
    snapshot -->|Yes| immutableList["List.copyOf"]
    snapshot -->|No| edits{"Repeated positioned iterator edits?"}
    edits -->|Yes| linkedList["Consider LinkedList"]
    edits -->|No| arrayList["ArrayList"]
```

This decision tree is a starting point. Null handling, ordering, concurrency, capacity limits, ownership, and workload characteristics must still be evaluated.

## **5. Java version compatibility**

| API or language feature                    | Introduced |
| ------------------------------------------ | ---------- |
| Arrays.asList                              | Java 1.2   |
| RandomAccess                               | Java 1.4   |
| Generics and autoboxing                    | Java 5     |
| Streams and IntStream.boxed                | Java 8     |
| List.of                                    | Java 9     |
| List.copyOf                                | Java 10    |
| Local variable type inference using var    | Java 10    |
| Records, finalized                         | Java 16    |
| Pattern matching for instanceof, finalized | Java 16    |
| Stream.toList                              | Java 16    |
| SequencedCollection                        | Java 21    |

All standalone primary examples in this batch use APIs and syntax available in Java 17.

# **Authoritative technical references**

## **Java API documentation**

| Reference                                                                                                                                     | Questions              |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| [Arrays — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html?utm_source=chatgpt.com)             | Q011, Q012             |
| [List — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html?utm_source=chatgpt.com)                 | Q011, Q013, Q014, Q018 |
| [ArrayList — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html?utm_source=chatgpt.com)       | Q011, Q014–Q018        |
| [LinkedList — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html?utm_source=chatgpt.com)     | Q016, Q017             |
| [RandomAccess — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/RandomAccess.html?utm_source=chatgpt.com) | Q017                   |
| [Collections — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html?utm_source=chatgpt.com)   | Q013, Q014, Q017, Q018 |
| [Stream — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html?utm_source=chatgpt.com)      | Q012, Q013             |
| [Object — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html?utm_source=chatgpt.com)             | Q019, Q020             |
| [Map — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html?utm_source=chatgpt.com)                   | Q019, Q020             |
| [HashMap — Java 21 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com)           | Q019, Q020             |

## **Java Language Specification**

| Specification                                                                                                                                 | Subject                       |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [JLS §4.3 — Reference Types and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.3)         | Reference semantics           |
| [JLS §4.5 — Parameterized Types](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.5)                | Generic types                 |
| [JLS §5.1.7 — Boxing Conversion](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html?utm_source=chatgpt.com#jls-5.1.7)              | Primitive boxing              |
| [JLS §8.10 — Record Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html?utm_source=chatgpt.com#jls-8.10)                   | Record equality and state     |
| [JLS §15.12 — Method Invocation Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.12) | Varargs and method resolution |
| [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)        | Safe publication              |

## **OpenJDK implementation references**

These references are pinned to the Java 21 GA source tag rather than a continuously changing development branch.

- [Arrays.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/Arrays.java?utm_source=chatgpt.com)
- [ArrayList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/ArrayList.java?utm_source=chatgpt.com)
- [LinkedList.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/LinkedList.java?utm_source=chatgpt.com)
- [HashMap.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/HashMap.java?utm_source=chatgpt.com)
- [ImmutableCollections.java](https://github.com/openjdk/jdk/blob/jdk-21%2B35/src/java.base/share/classes/java/util/ImmutableCollections.java?utm_source=chatgpt.com)
- [OpenJDK JMH](https://github.com/openjdk/jmh?utm_source=chatgpt.com)

# **Difficulty distribution reconciliation**

The original master index contained 24 intermediate, 50 advanced, and 26 expert questions.

Rather than downgrading an expert question directly to intermediate, the following two classification adjustments better reflect the actual conceptual difficulty.

| Question                                               | Original | Revised      | Rationale                                                                                         |
| ------------------------------------------------------ | -------- | ------------ | ------------------------------------------------------------------------------------------------- |
| Q086 — List of unknown type versus List of Object      | Advanced | Intermediate | Primarily evaluates foundational wildcard and invariance concepts.                                |
| Q094 — Runtime class identity and bounded type erasure | Expert   | Advanced     | Evaluates established erasure rules without necessarily requiring expert-level compiler analysis. |

Both questions will retain their original wording, numbering, implementation details, code examples, and mandatory technical depth.

### **Reconciled difficulty distribution**

25%

50%

25%

Intermediate

24 →

**25**

Advanced

50 →

**50**

Expert

26 →

**25**

**Total**\
**100**

# **Batch completion and verification**

Cumulative progress

# **20 / 100**

Batch 2 complete

Batch 1 — Q001–Q010

Completed

Batch 2 — Q011–Q020

Completed

Batch 3 — Q021–Q030

Next

Batch 4 — Q031–Q040

Pending

Batch 5 — Q041–Q050

Pending

Batch 6 — Q051–Q060

Pending

Batch 7 — Q061–Q070

Pending

Batch 8 — Q071–Q080

Pending

Batch 9 — Q081–Q090

Pending

Batch 10 — Q091–Q100

Pending

Questions remaining

# **80**

Next question

# **Q021**

### **Quality gate results**

| Acceptance criterion               | Status        |
| ---------------------------------- | ------------- |
| Original numbering preserved       | Satisfied     |
| Ten questions completed            | Satisfied     |
| Mandatory answer sections included | Satisfied     |
| 60-second interview answers        | Included      |
| Problem and solution code          | Included      |
| Expected behavior explained        | Included      |
| Internal implementation details    | Included      |
| Complexity analysis                | Included      |
| Production recommendations         | Included      |
| Interviewer follow-ups             | 20 included   |
| Editable Mermaid source            | Included      |
| Difficulty distribution            | Reconciled    |
| Java compilation and execution     | Not performed |
| JMH performance measurement        | Not performed |
| Live source verification           | Not performed |

**Verification limitations and design decisions:** Code examples, expected outputs, and complexity calculations have been reviewed analytically but have not been compiled or executed. The official references have not been independently retrieved during this response. The JMH example is a benchmark harness, not a measured performance result. Implementation-specific behavior is identified separately from Java API guarantees. The difficulty reclassification affects only Q086 and Q094.

# **Next batch preview — Q021–Q030**

**Focus: HashMap, hashing internals, map computation semantics, and specialized maps.**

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

Continue — Batch 3: Q021–Q030&#x20;