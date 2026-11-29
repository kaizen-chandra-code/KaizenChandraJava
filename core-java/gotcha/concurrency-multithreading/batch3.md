# **Java Multithreading & Concurrency — Top 150 Interview Gotcha Questions**

## **Batch 3 of 15 — Race Conditions, Atomicity and Visibility**

**Question range:** Q021–Q030\
**Target audience:** Senior, Staff, Principal Engineers and Solution Architects\
**Primary focus:** Shared mutable state, atomic operations, thread confinement, business invariants, Spring Boot concurrency and distributed consistency.

Previously completed

**20 / 150**

## **Batch 3 — Question index**

| ID   | Interview question                                                              | Difficulty |
| ---- | ------------------------------------------------------------------------------- | ---------- |
| Q021 | Why does count++ lose updates under concurrent execution?                       | Advanced   |
| Q022 | Why is checking a balance before withdrawing money not thread-safe?             | Advanced   |
| Q023 | Can individually atomic reads and writes form a non-atomic operation?           | Expert     |
| Q024 | Why does composing thread-safe methods not guarantee a thread-safe workflow?    | Expert     |
| Q025 | When does thread confinement eliminate synchronization requirements?            | Advanced   |
| Q026 | Why are mutable fields in singleton Spring services dangerous?                  | Advanced   |
| Q027 | Does a final collection reference make the collection immutable?                | Advanced   |
| Q028 | Can exposing internal mutable state break a thread-safe class?                  | Expert     |
| Q029 | Why can't two AtomicInteger fields automatically preserve a business invariant? | Expert     |
| Q030 | How do TOCTOU races affect distributed inventory reservation?                   | Expert     |

The fundamental engineering principle for this module is:

**Protect the complete business invariant, not merely the individual variable or API operation.**

# **Q021. Why does count++ lose updates under concurrent execution?**

| Attribute          | Details                                       |
| ------------------ | --------------------------------------------- |
| Topic              | Lost updates and read-modify-write operations |
| Interview level    | Senior / Staff                                |
| Question type      | Gotcha / Predict Output                       |
| Interview priority | Critical                                      |

## **1. Interview Answer — 60 Seconds**

The increment operator looks like a single operation in Java source code, but it represents a compound read-modify-write operation. A thread reads the current value, calculates the incremented value and writes the result back.

When multiple threads execute this sequence concurrently, they can read the same original value and overwrite each other's updates. Declaring the counter volatile improves visibility and ordering but does not make the complete increment atomic.

For an independent counter, I use AtomicInteger or AtomicLong because they provide atomic read-modify-write operations. For high-contention monitoring metrics, LongAdder may offer better scalability. However, when the counter participates in a larger business invariant, I protect the complete state transition using a lock or an atomic immutable aggregate.

## **2. The Gotcha**

Developers frequently confuse the following properties:

| Property                 | Meaning                                                          |
| ------------------------ | ---------------------------------------------------------------- |
| Atomic read              | A read cannot observe a partially written value                  |
| Atomic write             | A write is indivisible                                           |
| Visibility               | A thread observes writes according to memory-model guarantees    |
| Atomic read-modify-write | Reading, calculating and updating form one indivisible operation |

Even this declaration is insufficient:

```java
private volatile int count;

public void increment() {
    count++;
}
```

Conceptually, the increment contains:

```java
int previous = count;
int next = previous + 1;
count = next;
```

Volatile does not combine these operations into one atomic transaction.

## **3. Problematic Java Code**

```java
import java.util.concurrent.CountDownLatch;

public class LostUpdateProblem {

    private volatile int count;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }

    public static void main(String[] args)
            throws InterruptedException {

        LostUpdateProblem counter =
                new LostUpdateProblem();

        int workers = 4;
        int increments = 100_000;

        CountDownLatch start =
                new CountDownLatch(1);

        Thread[] threads = new Thread[workers];

        for (int i = 0; i < workers; i++) {

            threads[i] = new Thread(() -> {

                try {
                    start.await();

                    for (int j = 0; j < increments; j++) {
                        counter.increment();
                    }

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });

            threads[i].start();
        }

        start.countDown();

        for (Thread thread : threads) {
            thread.join();
        }

        System.out.println(
                "Expected: " + workers * increments
        );

        System.out.println(
                "Actual: " + counter.getCount()
        );
    }
}
```

## **4. Possible Output or Failure Scenario**

Illustrative output, not an executed result:

```
Expected: 400000
Actual: 287416
```

The exact result is nondeterministic. A correct-looking result of 400000 is also possible.

### **Race-condition interleaving**

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant C as Shared Counter
    participant T2 as Thread 2
    Note over C: count = 10
    T1->>C: Read count
    C-->>T1: 10
    T2->>C: Read count
    C-->>T2: 10
    T1->>T1: Calculate 10 + 1
    T2->>T2: Calculate 10 + 1
    T1->>C: Write 11
    T2->>C: Write 11
    Note over C: Expected 12, actual 11
```

Both threads execute successfully, but one logical increment is lost.

## **5. Corrected Java Code**

### **Solution A — AtomicInteger**

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class AtomicCounter {

    private final AtomicInteger count =
            new AtomicInteger();

    public int increment() {
        return count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

### **Solution B — LongAdder for high-contention metrics**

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

Use LongAdder when a concurrently observed aggregate does not need to be a linearizable snapshot.

### **Solution C — Intrinsic locking**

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

## **6. Why the Solution Works — JMM and Atomicity Proof**

The volatile implementation can have a valid synchronization order:

\\[ R_1(10) <\_{so} R_2(10) <\_{so} W_1(11) <\_{so} W_2(11) \\]

Every volatile access satisfies its individual memory semantics, yet an update is lost.

AtomicInteger instead provides an atomic read-modify-write operation.

```mermaid
flowchart LR
    Initial["Initial count = 10"] --> Increment1["Thread 1 atomic increment"]
    Increment1 --> Value1["count = 11"] --> Increment2["Thread 2 atomic increment"]
    Increment2 --> Value2["count = 12"]
```

Assuming no integer overflow and no other modifications, after \\(n\\) successful increments:

\\[ count\_{final}=count\_{initial}+n \\]

AtomicInteger.incrementAndGet() has a linearization point: the operation appears to take effect atomically between invocation and completion.

The JVM may implement this using atomic hardware instructions or other implementation mechanisms. The API guarantee does not depend on a particular machine instruction.

## **7. Production Considerations and Trade-offs**

| Mechanism     | Atomic increment      | Linearizable read             | Typical use                             |
| ------------- | --------------------- | ----------------------------- | --------------------------------------- |
| Plain int     | No                    | No                            | Thread-confined state                   |
| Volatile int  | No                    | Individual read               | Publication flags or independent values |
| AtomicInteger | Yes                   | Yes                           | Independent counters                    |
| AtomicLong    | Yes                   | Yes                           | Larger counters and local sequences     |
| LongAdder     | Yes, for accumulation | No concurrent atomic snapshot | Metrics                                 |
| synchronized  | Yes                   | Yes, under consistent locking | Compound state                          |

LongAdder generally reduces contention by distributing updates across internal cells. This can improve throughput at the cost of additional memory and weaker aggregate-read semantics.

Do not use LongAdder for strict admission control:

```java
// Incorrect strict capacity enforcement
if (activeRequests.sum() < maxRequests) {
    activeRequests.increment();
}
```

The check and increment remain separate operations.

For strict JVM-local admission control, consider a Semaphore.

## **8. Follow-up Interview Question**

**Question:** Is AtomicInteger always faster than synchronized?

**Answer:** No. Performance depends on contention, critical-section duration, processor architecture and JVM implementation. Atomic operations can suffer cache-line contention and retry overhead. Locks may perform better for certain workloads. Use JMH with representative contention patterns rather than assuming one mechanism is universally faster.

## **9. Key Takeaway**

**Atomic reads and writes do not automatically make read-modify-write operations atomic.**

## **10. Authoritative References**

- [JLS §15.14.2 — Postfix Increment Operator](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html?utm_source=chatgpt.com#jls-15.14.2)
- [JLS §17.4 — Java Memory Model](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4)
- [AtomicInteger API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html?utm_source=chatgpt.com)
- [LongAdder API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)

# **Q022. Why is checking a balance before withdrawing money not thread-safe?**

| Attribute          | Details                        |
| ------------------ | ------------------------------ |
| Topic              | Check-then-act race conditions |
| Interview level    | Senior / Staff                 |
| Question type      | Scenario / Code Review         |
| Interview priority | Critical                       |

## **1. Interview Answer — 60 Seconds**

Checking an account balance and subsequently withdrawing money is a check-then-act operation. Even if the balance is stored in an AtomicLong, the validation and debit remain separate operations unless they are explicitly combined.

Two threads can independently observe sufficient funds, both pass validation and subsequently debit the account, violating the non-negative balance invariant. This can occur even when every individual memory operation is atomic and the execution is sequentially consistent.

For a single JVM, I synchronize the complete validation-and-update operation or use a compare-and-set loop that revalidates the balance after a failed update. For distributed payment services, I enforce the invariant in the authoritative database using conditional updates or appropriate transactional locking, together with idempotency and financial audit requirements.

## **2. The Gotcha**

A thread-safe variable does not make a business transaction thread-safe.

```java
if (balance.get() >= amount) {
    balance.addAndGet(-amount);
}
```

Both operations are individually atomic. Their composition is not.

The business invariant is:

\\[ balance \geq 0 \\]

Correctness requires the balance validation to remain valid until the debit takes effect.

## **3. Problematic Java Code**

```java
import java.util.concurrent.atomic.AtomicLong;

public final class BankAccountProblem {

    // Monetary amounts represented in minor units.
    private final AtomicLong balance =
            new AtomicLong(10_000);

    public boolean withdraw(long amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be positive"
            );
        }

        if (balance.get() >= amount) {

            // Another withdrawal can occur here.

            balance.addAndGet(-amount);

            return true;
        }

        return false;
    }

    public long getBalance() {
        return balance.get();
    }
}
```

## **4. Possible Output or Failure Scenario**

Initial balance: ₹100.00, represented as 10000 paise.

Two requests attempt to withdraw ₹80.00 each.

```mermaid
sequenceDiagram
    participant A as Withdrawal A
    participant B as AtomicLong Balance
    participant C as Withdrawal B
    Note over B: Balance = 10000
    A->>B: get()
    B-->>A: 10000
    C->>B: get()
    B-->>C: 10000
    A->>A: Validation succeeds
    C->>C: Validation succeeds
    A->>B: addAndGet(-8000)
    B-->>A: 2000
    C->>B: addAndGet(-8000)
    B-->>C: -6000
    Note over B: Non-negative balance invariant violated
```

Possible outcome:

```
Withdrawal A: SUCCESS
Withdrawal B: SUCCESS
Final balance: -6000
```

Unlike Q021, neither debit is lost. Both debits occur successfully, but the resulting business state is invalid.

## **5. Corrected Java Code**

### **Solution A — CAS-based conditional withdrawal**

```java
import java.util.concurrent.atomic.AtomicLong;

public final class AtomicBankAccount {

    private final AtomicLong balance;

    public AtomicBankAccount(long initialBalance) {

        if (initialBalance < 0) {
            throw new IllegalArgumentException();
        }

        balance = new AtomicLong(initialBalance);
    }

    public boolean withdraw(long amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException();
        }

        while (true) {

            long current = balance.get();

            if (current < amount) {
                return false;
            }

            long updated = current - amount;

            if (balance.compareAndSet(current, updated)) {
                return true;
            }

            // State changed. Read and validate again.
        }
    }

    public long getBalance() {
        return balance.get();
    }
}
```

This educational CAS loop has no retry bound and is not wait-free. Under sustained contention, an individual caller may repeatedly fail. Production APIs with latency deadlines should account for this or select a different synchronization mechanism.

### **Solution B — Lock the complete operation**

```java
public final class LockedBankAccount {

    private long balance;

    public LockedBankAccount(long initialBalance) {

        if (initialBalance < 0) {
            throw new IllegalArgumentException();
        }

        balance = initialBalance;
    }

    public synchronized boolean withdraw(long amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException();
        }

        if (balance < amount) {
            return false;
        }

        balance -= amount;

        return true;
    }

    public synchronized long getBalance() {
        return balance;
    }
}
```

## **6. Why the Solution Works — Invariant Proof**

The CAS implementation makes the debit conditional on the balance remaining equal to the value that was validated.

```mermaid
flowchart TD
    Read["Read current balance"] --> Funds{"Sufficient funds?"}
    Funds -->|No| Fail["Return insufficient funds"]
    Funds -->|Yes| Calculate["Calculate updated balance"]
    Calculate --> CAS{"CAS current to updated succeeds?"}
    CAS -->|Yes| Success["Return success"]
    CAS -->|No, revalidate| Read
```

For a successful CAS:

\\[ current \geq amount > 0 \\]

Therefore:

\\[ updated=current-amount \geq 0 \\]

If another thread modifies the balance between validation and CAS, the CAS fails unless the value has returned to the expected value. For this isolated numeric invariant, reappearance of the same balance does not invalidate the subtraction. Workflows requiring detection of intervening transactions need versioned state.

The successful CAS is the withdrawal's linearization point.

## **7. Production Considerations and Trade-offs**

### **Distributed payment service**

For multiple Spring Boot instances, AtomicLong is not an appropriate source of truth for account balances.

A PostgreSQL conditional update is a stronger starting point:

```sql
UPDATE account
SET balance_minor = balance_minor - :amount
WHERE account_id = :accountId
  AND balance_minor >= :amount;
```

A database constraint provides additional protection:

```sql
ALTER TABLE account
ADD CONSTRAINT non_negative_balance
CHECK (balance_minor >= 0);
```

A Spring Data JPA repository can expose the conditional operation:

```java
import org.springframework.data.jpa.repository.*;
import org.springframework.data.repository.query.Param;

public interface AccountRepository
        extends JpaRepository<Account, Long> {

    @Modifying
    @Query(value = """
        UPDATE account
        SET balance_minor = balance_minor - :amount
        WHERE account_id = :accountId
          AND balance_minor >= :amount
        """, nativeQuery = true)
    int debitIfSufficient(
            @Param("accountId") long accountId,
            @Param("amount") long amount
    );
}
```

This is an integration excerpt requiring the Account entity, transaction management and database schema.

A production financial workflow additionally needs:

- Idempotency keys to prevent duplicate debits.
- Transactional ledger entries.
- Appropriate isolation and locking.
- Auditability and reconciliation.
- Clear distinction between insufficient funds, missing accounts and infrastructure failures.
- Handling of ambiguous transaction outcomes.

A conditional balance update alone is not a complete payment architecture.

## **8. Follow-up Interview Question**

**Question:** Would replacing AtomicLong.get() with getAcquire() fix the original implementation?

**Answer:** No. Changing memory-ordering semantics does not combine validation and mutation into an atomic operation. The failure is a logical check-then-act race, not merely a visibility problem.

## **9. Key Takeaway**

**The validation and mutation must be atomic with respect to competing operations that can invalidate the precondition.**

## **10. Authoritative References**

- [AtomicLong API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html?utm_source=chatgpt.com)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)
- [Spring Data JPA Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 2 — Thread Safety.

# **Q023. Can individually atomic reads and writes form a non-atomic operation?**

| Attribute          | Details                                          |
| ------------------ | ------------------------------------------------ |
| Topic              | Compound operations and atomic state transitions |
| Interview level    | Staff / Principal                                |
| Question type      | Gotcha / Architecture                            |
| Interview priority | Critical                                         |

## **1. Interview Answer — 60 Seconds**

Yes. Atomicity is not automatically compositional. A sequence of individually atomic operations can still be interrupted by competing operations between its steps.

For example, reading a volatile configuration field and then updating another volatile field does not make the combined configuration change atomic. A reader can observe values from different configuration versions, even though every field access is individually atomic and visible according to the Java Memory Model.

When several values represent one logical state, I prefer an immutable aggregate published through a single volatile reference. If multiple writers derive new state from existing state, I use AtomicReference compare-and-set or locking. The synchronization boundary should match the logical state transition rather than the physical representation of individual fields.

## **2. The Gotcha**

Consider two configuration values:

```java
volatile String endpoint;
volatile String credentialId;
```

Each value can be read and written atomically.

However, the pair represents one configuration version.

The invariant is:

```
endpoint and credentialId must belong
to the same configuration version.
```

Separate volatile fields cannot automatically preserve this relationship.

## **3. Problematic Java Code**

```java
public final class PaymentConfigProblem {

    private volatile String endpoint =
            "https://gateway-a.example";

    private volatile String credentialId =
            "credential-a";

    public void switchGateway(
            String newEndpoint,
            String newCredentialId) {

        endpoint = newEndpoint;

        // Intermediate inconsistent state exists here.

        credentialId = newCredentialId;
    }

    public RequestConfig snapshot() {

        return new RequestConfig(
                endpoint,
                credentialId
        );
    }

    public record RequestConfig(
            String endpoint,
            String credentialId
    ) {}
}
```

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant W as Configuration Writer
    participant C as Shared Configuration
    participant R as Request Thread
    Note over C: Gateway A, Credential A
    W->>C: endpoint = Gateway B
    R->>C: Read endpoint
    C-->>R: Gateway B
    R->>C: Read credentialId
    C-->>R: Credential A
    Note over R: Mixed configuration version
    W->>C: credentialId = Credential B
```

Possible combinations:

| Endpoint  | Credential   | Valid? |
| --------- | ------------ | ------ |
| Gateway A | Credential A | Yes    |
| Gateway B | Credential B | Yes    |
| Gateway B | Credential A | No     |
| Gateway A | Credential B | No     |

Depending on the read/write interleaving, mixed-version observations are possible.

Production consequences include authentication failures, failed payment routing and incorrect downstream configuration.

## **5. Corrected Java Code**

### **Solution A — Immutable aggregate with volatile publication**

```java
import java.net.URI;
import java.util.Objects;

public final class PaymentConfiguration {

    public record Config(
            URI endpoint,
            String credentialId
    ) {
        public Config {

            Objects.requireNonNull(endpoint);
            Objects.requireNonNull(credentialId);

            if (!"https".equalsIgnoreCase(
                    endpoint.getScheme())) {

                throw new IllegalArgumentException(
                        "HTTPS endpoint required"
                );
            }

            if (credentialId.isBlank()) {
                throw new IllegalArgumentException(
                        "Credential ID required"
                );
            }
        }
    }

    private volatile Config current =
            new Config(
                    URI.create(
                            "https://gateway-a.example"
                    ),
                    "credential-a"
            );

    public void switchGateway(Config next) {
        current = Objects.requireNonNull(next);
    }

    public Config snapshot() {
        return current;
    }
}
```

Consumer:

```java
PaymentConfiguration.Config config =
        configuration.snapshot();

sendRequest(
        config.endpoint(),
        config.credentialId()
);
```

The consumer captures the reference once.

### **Solution B — AtomicReference for derived updates**

```java
import java.util.concurrent.atomic.AtomicReference;

public final class VersionedConfiguration {

    public record Config(
            String endpoint,
            int timeoutMillis,
            long version
    ) {}

    private final AtomicReference<Config> current =
            new AtomicReference<>(
                    new Config(
                            "https://service.example",
                            2_000,
                            1
                    )
            );

    public Config updateTimeout(int timeoutMillis) {

        if (timeoutMillis <= 0) {
            throw new IllegalArgumentException();
        }

        return current.updateAndGet(previous ->
                new Config(
                        previous.endpoint(),
                        timeoutMillis,
                        Math.incrementExact(previous.version())
                )
        );
    }

    public Config snapshot() {
        return current.get();
    }
}
```

The update function is side-effect-free because AtomicReference may evaluate it multiple times under contention.

## **6. Why the Solution Works — JMM Proof**

```mermaid
flowchart LR
    Ref["Volatile reference"] -->|Before replacement| A["Immutable Config A"]
    Ref -->|After replacement| B["Immutable Config B"]
    Reader["Reader captures reference once"] --> Ref
```

The state transition changes one reference rather than independently modifying multiple fields.

Let:

- \\(W_c\\): constructor writes for the new configuration.
- \\(W_v\\): volatile reference publication.
- \\(R_v\\): reader's volatile reference acquisition.
- \\(R_c\\): reads of configuration fields.

Then:

\\[ W_c \xrightarrow{hb} W_v \xrightarrow{sw} R_v \xrightarrow{hb} R_c \\]

The reader observes one safely published immutable aggregate.

The invariant follows from object identity: all fields are accessed through the same captured configuration reference.

## **7. Production Considerations and Trade-offs**

| Design                       | Consistent snapshot | Concurrent derived updates   | Cost                             |
| ---------------------------- | ------------------- | ---------------------------- | -------------------------------- |
| Multiple volatile fields     | No                  | Unsafe without coordination  | Low allocation                   |
| Volatile immutable aggregate | Yes                 | Last-writer-wins replacement | Allocation per update            |
| AtomicReference aggregate    | Yes                 | Atomic conditional update    | Allocation and potential retries |
| Lock-protected mutable state | Yes                 | Serialized updates           | Lock contention                  |

Immutable snapshots are especially useful for:

- Dynamic application configuration.
- Feature-flag snapshots.
- Routing tables.
- Authentication metadata.
- Circuit-breaker configuration.
- In-memory pricing rules.

Do not repeatedly fetch the reference during one logical operation:

```java
// Incorrect: may mix two snapshots
sendRequest(
        configuration.snapshot().endpoint(),
        configuration.snapshot().credentialId()
);
```

Always capture one snapshot when consistency across fields matters.

## **8. Follow-up Interview Question**

**Question:** Is a volatile immutable reference sufficient when two writers concurrently update different properties based on the current snapshot?

**Answer:** Not necessarily. Both writers can derive new snapshots from the same previous state and overwrite each other's changes. Use AtomicReference.updateAndGet(), a CAS loop or a lock when the update depends on the existing value.

## **9. Key Takeaway**

**Represent one logical state as one atomic publication unit whenever practical.**

## **10. Authoritative References**

- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- *Java Concurrency in Practice*, Chapters 3 and 4.

# **Q024. Why does composing thread-safe methods not guarantee a thread-safe workflow?**

| Attribute          | Details                                                    |
| ------------------ | ---------------------------------------------------------- |
| Topic              | Thread-safe composition and compound collection operations |
| Interview level    | Staff / Principal                                          |
| Question type      | Code Review / Scenario                                     |
| Interview priority | Critical                                                   |

## **1. Interview Answer — 60 Seconds**

Thread-safe APIs guarantee the documented behavior of individual operations, not arbitrary workflows composed from those operations. For example, ConcurrentHashMap.containsKey() and put() are thread-safe, but checking for a missing key and then inserting a value is not necessarily atomic.

Multiple threads can observe the same missing key, independently initialize expensive resources and overwrite each other's results. This can cause duplicate work, resource leaks or repeated external side effects.

I use atomic compound operations such as putIfAbsent(), computeIfAbsent() or compute() when their contracts match the requirement. For expensive or blocking initialization, I consider an explicit single-flight coordination mechanism. For durable business deduplication across JVM instances, I use persistent uniqueness constraints and idempotency protocols rather than relying on an in-memory concurrent collection.

## **2. The Gotcha**

```java
if (!cache.containsKey(key)) {
    cache.put(key, loadValue(key));
}
```

The collection is thread-safe, but the sequence is not atomic.

The required invariant is:

```
At most one active initialization per key.
```

This is stronger than:

```
The map contains at most one value per key.
```

ConcurrentHashMap guarantees the latter, but arbitrary caller workflows may violate the former.

## **3. Problematic Java Code**

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public final class ClientRegistryProblem {

    private final ConcurrentHashMap<String, Client> clients =
            new ConcurrentHashMap<>();

    private final AtomicInteger creations =
            new AtomicInteger();

    public Client getClient(String tenantId) {

        if (!clients.containsKey(tenantId)) {

            Client client = createClient(tenantId);

            clients.put(tenantId, client);
        }

        return clients.get(tenantId);
    }

    private Client createClient(String tenantId) {

        creations.incrementAndGet();

        return new Client(tenantId);
    }

    public int creationCount() {
        return creations.get();
    }

    public record Client(String tenantId) {}
}
```

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant A as Request A
    participant M as ConcurrentHashMap
    participant B as Request B
    A->>M: containsKey(tenant-1)
    M-->>A: false
    B->>M: containsKey(tenant-1)
    M-->>B: false
    A->>A: Create client A
    B->>B: Create client B
    A->>M: put(tenant-1, client A)
    B->>M: put(tenant-1, client B)
    Note over A,B: One stored client, two creations
```

Possible result:

```
Map size: 1
Client creation count: 2
```

If clients own sockets, threads or connection pools, the overwritten instance may leak resources.

## **5. Corrected Java Code**

### **Solution A — computeIfAbsent()**

For short, non-blocking initialization:

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public final class ClientRegistry {

    private final ConcurrentHashMap<String, Client> clients =
            new ConcurrentHashMap<>();

    private final AtomicInteger creations =
            new AtomicInteger();

    public Client getClient(String tenantId) {

        return clients.computeIfAbsent(
                tenantId,
                this::createClient
        );
    }

    private Client createClient(String tenantId) {

        creations.incrementAndGet();

        return new Client(tenantId);
    }

    public int creationCount() {
        return creations.get();
    }

    public record Client(String tenantId) {}
}
```

### **Solution B — Single-flight coordination for expensive loading**

```java
import java.util.Objects;
import java.util.concurrent.*;
import java.util.function.Function;

public final class SingleFlightLoader<K, V> {

    private final ConcurrentHashMap<K, CompletableFuture<V>>
            inFlight = new ConcurrentHashMap<>();

    private final Function<K, V> loader;

    public SingleFlightLoader(Function<K, V> loader) {
        this.loader = Objects.requireNonNull(loader);
    }

    public V load(K key, long timeout, TimeUnit unit)
            throws InterruptedException,
                   ExecutionException,
                   TimeoutException {

        Objects.requireNonNull(key);
        Objects.requireNonNull(unit);

        if (timeout <= 0) {
            throw new IllegalArgumentException();
        }

        CompletableFuture<V> candidate =
                new CompletableFuture<>();

        CompletableFuture<V> existing =
                inFlight.putIfAbsent(key, candidate);

        if (existing != null) {

            // Join the existing load.
            return existing.get(timeout, unit);
        }

        try {
            V result = Objects.requireNonNull(
                    loader.apply(key)
            );

            candidate.complete(result);

            return result;

        } catch (RuntimeException | Error failure) {

            candidate.completeExceptionally(failure);

            throw failure;

        } finally {
            inFlight.remove(key, candidate);
        }
    }
}
```

This example deduplicates overlapping loads rather than caching completed results.

The waiting timeout applies only to callers joining an existing load. The winning caller executes the loader synchronously, so the loader must enforce its own downstream timeout. Recursive same-key loading must be prohibited, and production deployments need admission limits for distinct keys.

## **6. Why the Solution Works — Atomicity Proof**

ConcurrentHashMap.computeIfAbsent() performs the documented compound computation atomically for the key.

For the single-flight design, putIfAbsent() establishes ownership:

```mermaid
flowchart TD
    Request["Request arrives for key K"] --> Candidate["Create candidate future"]
    Candidate --> Install{"putIfAbsent succeeds?"}
    Install -->|Yes| Owner["Become loading owner"] --> Load["Execute loader"]
    Load --> Complete["Complete shared future"] --> Remove["Remove owned in-flight entry"]
    Remove --> Result["Return result or failure"]
    Install -->|No| Wait["Wait on existing future"] --> Result
```

At any point while an entry remains installed, only one caller owns that entry.

Future completion and successful Future.get() provide the documented memory-consistency guarantees for transferring the computed result.

However, neither design guarantees exactly-once execution across removal, failed initialization, process crashes or multiple JVMs.

## **7. Production Considerations and Trade-offs**

| Mechanism                          | Duplicate computation possible?           | Suitable use                    |
| ---------------------------------- | ----------------------------------------- | ------------------------------- |
| containsKey + put                  | Yes                                       | Avoid for atomic initialization |
| putIfAbsent with precomputed value | Yes                                       | Cheap candidate creation        |
| computeIfAbsent                    | Controlled by atomic computation contract | Short initialization            |
| Single-flight future               | One active owner per installed key        | Expensive overlapping loads     |
| Persistent unique constraint       | Enforces durable uniqueness               | Distributed business operations |

Avoid remote HTTP calls, long database queries or blocking resource creation inside ConcurrentHashMap computation functions unless the implications are understood.

For enterprise caching, a mature cache library such as Caffeine may be preferable to maintaining custom loading, eviction and refresh mechanisms.

For Kafka event deduplication, an in-memory map is insufficient when processing must survive restarts and consumer rebalances. Use a durable event identifier and an idempotent consumer transaction.

## **8. Follow-up Interview Question**

**Question:** Does computeIfAbsent guarantee the mapping function executes exactly once for a key throughout the application's lifetime?

**Answer:** No. It provides atomic computation under its documented conditions. The function may execute again if the mapping is removed, initialization fails or returns null, or another invocation occurs when the key is absent. It is not a durable exactly-once mechanism.

## **9. Key Takeaway**

**Thread-safe components require thread-safe composition at the workflow boundary.**

## **10. Authoritative References**

- [ConcurrentHashMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html?utm_source=chatgpt.com)
- [ConcurrentMap API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentMap.html?utm_source=chatgpt.com)
- [Future API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapter 4 — Composing Objects.

# **Q025. When does thread confinement eliminate synchronization requirements?**

| Attribute          | Details                                |
| ------------------ | -------------------------------------- |
| Topic              | Thread confinement and state ownership |
| Interview level    | Senior / Staff                         |
| Question type      | Architecture / Code Review             |
| Interview priority | Very High                              |

## **1. Interview Answer — 60 Seconds**

Thread confinement eliminates the need for synchronization when mutable state is exclusively accessed by one thread and does not escape to concurrent owners. Instead of coordinating access to shared state, the design removes sharing entirely.

Examples include method-local mutable objects, thread-owned buffers and state processed exclusively by a single-threaded event loop. However, a local variable is not automatically confined if it references a shared object or is captured by asynchronous tasks.

I prefer explicit ownership and immutable handoffs over unnecessary ThreadLocal usage. When ownership transfers between threads, the transfer must establish the required happens-before relationship, and the previous owner must stop accessing the mutable state. Thread confinement is often simpler and more scalable than introducing locks around state that does not need to be shared.

## **2. The Gotcha**

A local reference is not necessarily a thread-confined object.

```java
List<String> local = sharedList;
```

The variable `local` is local to the method invocation, but the referenced list remains shared.

Similarly:

```java
List<String> results = new ArrayList<>();

executor.submit(() -> results.add("A"));
executor.submit(() -> results.add("B"));
```

The list was allocated locally but escaped into multiple asynchronous tasks.

## **3. Problematic Java Code**

```java
import java.util.ArrayList;
import java.util.List;

public final class ParallelBatchProblem {

    public List<String> normalize(List<String> input) {

        List<String> results = new ArrayList<>();

        input.parallelStream()
                .forEach(value ->
                        results.add(value.strip())
                );

        return results;
    }
}
```

The ArrayList is created within the method, but parallel-stream workers concurrently modify it.

## **4. Possible Output or Failure Scenario**

For 10000 valid input elements, possible outcomes include:

```
Expected size: 10000
Actual size: 8731
```

Other possible outcomes include exceptions, null entries or apparently correct results.

```mermaid
flowchart TD
    Caller["Calling Thread"] -->|Creates| List["Method-local ArrayList"]
    Caller -->|Starts parallel processing| W1["Parallel Worker 1"]
    Caller --> W2["Parallel Worker 2"]
    Caller --> W3["Parallel Worker 3"]
    W1 -->|Mutates| List
    W2 -->|Mutates| List
    W3 -->|Mutates| List
```

The collection is no longer thread-confined.

## **5. Corrected Java Code**

### **Solution A — Stateless transformation**

```java
import java.util.List;

public final class ParallelBatchSolution {

    public List<String> normalize(List<String> input) {

        return input.parallelStream()
                .map(String::strip)
                .toList();
    }
}
```

The stream implementation handles the result accumulation according to the stream contract.

For inexpensive transformations, a sequential stream may be more appropriate:

```java
return input.stream()
        .map(String::strip)
        .toList();
```

### **Solution B — Thread-confined mutable accumulation**

```java
import java.util.ArrayList;
import java.util.List;

public final class BatchNormalizer {

    public List<String> normalize(List<String> input) {

        List<String> localResults =
                new ArrayList<>(input.size());

        for (String value : input) {
            localResults.add(value.strip());
        }

        return List.copyOf(localResults);
    }
}
```

The mutable accumulation is owned by the invoking thread. The returned list is unmodifiable and contains immutable String elements.

The input collection must not be concurrently mutated without an appropriate contract.

### **Solution C — Exclusive ownership transfer**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;

public final class OwnershipTransfer {

    private final BlockingQueue<List<String>> queue =
            new ArrayBlockingQueue<>(128);

    public void produce() throws InterruptedException {

        List<String> batch = new ArrayList<>();

        batch.add("event-1");
        batch.add("event-2");

        queue.put(batch);

        // Ownership transferred.
        // Producer must not access or mutate batch again.
    }

    public List<String> consume()
            throws InterruptedException {

        List<String> batch = queue.take();

        batch.replaceAll(String::toUpperCase);

        return List.copyOf(batch);
    }
}
```

## **6. Why the Solution Works — JMM Proof**

When state is strictly confined, there are no conflicting accesses from different threads to that state.

Therefore, no cross-thread synchronization is required for its internal mutation.

For ownership transfer through BlockingQueue:

\\[ ProducerWrites \xrightarrow{hb} QueueInsertion \xrightarrow{hb} QueueRemoval \xrightarrow{hb} ConsumerReads \\]

BlockingQueue provides the documented memory-consistency guarantee.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as BlockingQueue
    participant C as Consumer
    P->>P: Create and populate mutable batch
    P->>Q: put(batch)
    Note over P,Q: Producer relinquishes ownership
    C->>Q: take()
    Q-->>C: Transfer batch reference
    C->>C: Mutate exclusively owned batch
    C->>C: Create immutable result
```

The queue establishes visibility. The ownership discipline prevents concurrent mutation.

Both properties are required.

## **7. Production Considerations and Trade-offs**

| Confinement strategy     | Advantage                    | Limitation                           |
| ------------------------ | ---------------------------- | ------------------------------------ |
| Method-local state       | Simple and explicit          | Cannot escape to concurrent tasks    |
| Single-thread event loop | Serialized state transitions | Blocking work delays the loop        |
| Partition-owned state    | Scalable by partition        | Hot partitions and rebalances        |
| ThreadLocal              | Thread-specific state        | Cleanup and context propagation      |
| Ownership transfer       | Avoids shared mutation       | Requires strict ownership discipline |

### **Kafka partition processing**

```mermaid
flowchart TD
    Topic["Kafka Topic"] --> P0["Partition 0"]
    Topic --> P1["Partition 1"]
    Topic --> P2["Partition 2"]
    P0 --> A["Partition Owner A"] --> StateA["Confined State A"]
    P1 --> B["Partition Owner B"] --> StateB["Confined State B"]
    P2 --> C["Partition Owner C"] --> StateC["Confined State C"]
```

Partition-oriented processing can reduce shared-state synchronization while preserving relevant ordering.

However:

- KafkaConsumer itself is not generally thread-safe.
- Rebalances require correct ownership transition.
- Asynchronous processing must preserve offset and ordering requirements.
- Local state may require restoration or durable persistence.
- Partitioning does not automatically protect external database invariants.

## **8. Follow-up Interview Question**

**Question:** Does using ThreadLocal automatically make the stored object thread-safe?

**Answer:** No. ThreadLocal provides per-thread reference storage. If multiple threads store references to the same mutable object, the object remains shared. Thread confinement depends on actual object ownership, not the storage mechanism alone.

## **9. Key Takeaway**

**The simplest synchronization strategy is often eliminating shared mutable state through explicit ownership.**

## **10. Authoritative References**

- [BlockingQueue API — Memory Consistency Effects](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html?utm_source=chatgpt.com)
- [Stream API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html?utm_source=chatgpt.com)
- [ThreadLocal API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ThreadLocal.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, §3.3 — Thread Confinement.

# **Q026. Why are mutable fields in singleton Spring services dangerous?**

| Attribute          | Details                                         |
| ------------------ | ----------------------------------------------- |
| Topic              | Shared mutable state and Spring singleton scope |
| Interview level    | Senior / Staff / Principal                      |
| Question type      | Production Scenario / Code Review               |
| Interview priority | Critical                                        |

## **1. Interview Answer — 60 Seconds**

Spring singleton scope means one bean instance per bean definition within a container, not one instance per request or thread. Multiple concurrent HTTP requests can therefore invoke methods on the same service object.

If request-specific information is stored in mutable instance fields, one request can overwrite another request's state, causing incorrect responses, tenant-data leakage or authorization errors. Spring does not automatically synchronize singleton bean methods.

I design singleton services as stateless components with immutable dependencies and keep request-specific data in method parameters, local variables or immutable request contexts. When shared mutable state is genuinely required, I give it an explicit synchronization and ownership policy. Changing bean scope or introducing ThreadLocal is not my default fix because it can introduce lifecycle, propagation and cleanup complexity.

## **2. The Gotcha**

Developers sometimes assume:

```
One HTTP request = one service instance
```

The normal singleton arrangement is:

```mermaid
flowchart TD
    A["HTTP Request A"] --> T1["Request Thread 1"]
    B["HTTP Request B"] --> T2["Request Thread 2"]
    C["HTTP Request C"] --> T3["Request Thread 3"]
    T1 --> Service["Shared Singleton Service"]
    T2 --> Service
    T3 --> Service
    Service --> Downstream["Repository or Downstream Client"]
```

Spring bean scope is a lifecycle and identity policy, not a concurrency policy.

## **3. Problematic Java Code**

```java
import org.springframework.stereotype.Service;

@Service
public class OrderServiceProblem {

    private String currentTenant;

    private String currentOrderId;

    public OrderResponse process(
            String tenantId,
            String orderId) {

        currentTenant = tenantId;
        currentOrderId = orderId;

        validateOrder();

        return new OrderResponse(
                currentTenant,
                currentOrderId
        );
    }

    private void validateOrder() {

        if (currentOrderId == null
                || currentOrderId.isBlank()) {

            throw new IllegalArgumentException(
                    "Invalid order ID"
            );
        }
    }

    public record OrderResponse(
            String tenantId,
            String orderId
    ) {}
}
```

The service stores per-request data in shared instance fields.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant A as Tenant A Request
    participant S as Singleton OrderService
    participant B as Tenant B Request
    A->>S: process(A, ORDER-101)
    S->>S: currentTenant = A
    S->>S: currentOrderId = ORDER-101
    B->>S: process(B, ORDER-202)
    S->>S: currentTenant = B
    S->>S: currentOrderId = ORDER-202
    S->>S: Resume request processing
    S-->>A: Response(B, ORDER-202)
    Note over A,S: Cross-request state contamination
```

Potential consequences:

- Cross-tenant data exposure.
- Incorrect order processing.
- Authorization-context contamination.
- Misattributed audit events.
- Intermittent failures under concurrent traffic.

This is a security issue as well as a concurrency issue.

## **5. Corrected Java Code**

### **Stateless singleton service**

```java
import java.util.Objects;
import org.springframework.stereotype.Service;

@Service
public final class OrderService {

    public OrderResponse process(OrderCommand command) {

        Objects.requireNonNull(command);

        validateOrder(command);

        return new OrderResponse(
                command.tenantId(),
                command.orderId()
        );
    }

    private void validateOrder(OrderCommand command) {

        if (command.tenantId() == null
                || command.tenantId().isBlank()) {

            throw new IllegalArgumentException(
                    "Tenant ID required"
            );
        }

        if (command.orderId() == null
                || command.orderId().isBlank()) {

            throw new IllegalArgumentException(
                    "Order ID required"
            );
        }
    }

    public record OrderCommand(
            String tenantId,
            String orderId
    ) {}

    public record OrderResponse(
            String tenantId,
            String orderId
    ) {}
}
```

In a real multi-tenant service, the tenant identifier must come from a trusted authenticated context or be independently authorized. It should not be trusted merely because the caller supplied it.

### **Concurrent isolation test — JUnit 5**

```java
import org.junit.jupiter.api.Test;

import java.util.concurrent.*;

import static org.junit.jupiter.api.Assertions.*;

class OrderServiceTest {

    @Test
    void concurrentRequestsRemainIsolated()
            throws Exception {

        OrderService service = new OrderService();

        ExecutorService executor =
                Executors.newFixedThreadPool(2);

        CountDownLatch start =
                new CountDownLatch(1);

        try {
            Future<OrderService.OrderResponse> first =
                    executor.submit(() -> {

                        start.await();

                        return service.process(
                                new OrderService.OrderCommand(
                                        "tenant-a",
                                        "order-101"
                                )
                        );
                    });

            Future<OrderService.OrderResponse> second =
                    executor.submit(() -> {

                        start.await();

                        return service.process(
                                new OrderService.OrderCommand(
                                        "tenant-b",
                                        "order-202"
                                )
                        );
                    });

            start.countDown();

            assertEquals(
                    new OrderService.OrderResponse(
                            "tenant-a", "order-101"
                    ),
                    first.get(5, TimeUnit.SECONDS)
            );

            assertEquals(
                    new OrderService.OrderResponse(
                            "tenant-b", "order-202"
                    ),
                    second.get(5, TimeUnit.SECONDS)
            );

        } finally {
            executor.shutdownNow();
            executor.awaitTermination(
                    5, TimeUnit.SECONDS
            );
        }
    }
}
```

This test checks representative concurrent request isolation. It is not a proof that every future implementation is free from concurrency defects.

## **6. Why the Solution Works — State Ownership Proof**

The corrected implementation has no mutable request-specific instance fields.

```mermaid
flowchart LR
    A["Request A"] --> CommandA["Immutable Command A"]
    B["Request B"] --> CommandB["Immutable Command B"]
    CommandA --> Service["Stateless Singleton Service"]
    CommandB --> Service
    Service --> ResponseA["Response A"]
    Service --> ResponseB["Response B"]
```

Each method invocation owns its local variables and parameters.

The immutable commands are independent objects, and the service does not mutate shared request state.

There are no conflicting accesses to request-specific mutable fields because those fields have been removed.

This is stronger and simpler than adding synchronization to the original service.

## **7. Production Considerations and Trade-offs**

### **Spring bean scope selection**

| Scope or strategy           | Behavior                              | Recommendation                       |
| --------------------------- | ------------------------------------- | ------------------------------------ |
| Singleton stateless service | Shared instance                       | Preferred default                    |
| Singleton mutable service   | Shared mutable state                  | Requires explicit concurrency policy |
| Prototype                   | New instance when resolved            | Not automatically per request        |
| Request scope               | Instance associated with HTTP request | Useful for specific request context  |
| ThreadLocal                 | Per-thread storage                    | Use cautiously                       |
| Immutable request context   | Explicit state propagation            | Preferred for business context       |

A prototype bean injected directly into a singleton is ordinarily resolved at injection time. It does not automatically produce a new instance for every service invocation.

### **Additional enterprise gotchas**

**Spring transactions:** `@Transactional` does not serialize concurrent service invocations. It establishes transaction boundaries according to Spring's transaction management and the underlying resource.

**JPA entities:** Do not share managed mutable entities across unrelated threads or persistence contexts.

**Security context:** Spring Security context propagation requires care when using custom executors and asynchronous processing.

**Reactive applications:** A request may execute across different threads. ThreadLocal-based business context is not automatically suitable for reactive pipelines.

**Virtual threads:** Java 21 virtual threads do not change singleton bean identity or eliminate races on shared fields.

## **8. Follow-up Interview Question**

**Question:** Would adding synchronized to every service method be a good solution?

**Answer:** Usually not. It can prevent some JVM-local races but unnecessarily serializes requests, increases contention and does not protect distributed state across replicas. Stateless services with explicit state ownership are generally simpler and more scalable.

## **9. Key Takeaway**

**Spring singleton scope controls bean identity, not thread safety.**

## **10. Authoritative References**

- [Spring Framework — Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html?utm_source=chatgpt.com)
- [Spring Framework — Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html?utm_source=chatgpt.com)
- [Spring Security — Concurrency Support](https://docs.spring.io/spring-security/reference/servlet/integrations/concurrency.html?utm_source=chatgpt.com)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444?utm_source=chatgpt.com)

# **Q027. Does a final collection reference make the collection immutable?**

| Attribute          | Details                                              |
| ------------------ | ---------------------------------------------------- |
| Topic              | Immutability, final references and defensive copying |
| Interview level    | Senior / Staff                                       |
| Question type      | Gotcha / Code Review                                 |
| Interview priority | Very High                                            |

## **1. Interview Answer — 60 Seconds**

No. A final reference prevents reassignment of the reference after initialization, but it does not prevent modification of the referenced collection. A final ArrayList can still be modified by multiple threads, resulting in data races and inconsistent observations.

An unmodifiable wrapper is also not necessarily immutable because another reference may still mutate the backing collection. List.copyOf() creates an unmodifiable snapshot of the collection structure, but it does not deeply copy mutable elements.

For shared configuration and domain value objects, I prefer immutable element types, defensive copying during construction and no exposure of mutable internals. Properly constructed immutable objects simplify safe sharing, but I still use an appropriate publication mechanism when their references cross thread boundaries.

## **2. The Gotcha**

The following declaration:

```java
private final List<String> roles =
        new ArrayList<>();
```

Prevents:

```java
roles = new ArrayList<>();
```

But permits:

```java
roles.add("ADMIN");
roles.clear();
```

### **Important distinctions**

| Mechanism                     | Prevents reference reassignment | Prevents structural mutation through reference | Protects against backing changes |
| ----------------------------- | ------------------------------- | ---------------------------------------------- | -------------------------------- |
| final ArrayList reference     | Yes                             | No                                             | No                               |
| Collections.unmodifiableList  | Depends on declaration          | Yes                                            | No                               |
| List.copyOf                   | Depends on declaration          | Yes                                            | Yes, for collection structure    |
| Deeply immutable object graph | Design-dependent                | Yes                                            | Yes                              |

## **3. Problematic Java Code**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public final class AccessPolicyProblem {

    private final List<String> roles;

    public AccessPolicyProblem(List<String> roles) {

        // Unmodifiable view, not defensive copy.
        this.roles =
                Collections.unmodifiableList(roles);
    }

    public boolean hasRole(String role) {
        return roles.contains(role);
    }

    public List<String> roles() {
        return roles;
    }

    public static void main(String[] args) {

        List<String> source = new ArrayList<>();

        source.add("USER");

        AccessPolicyProblem policy =
                new AccessPolicyProblem(source);

        System.out.println(
                policy.hasRole("ADMIN")
        );

        // Mutates the backing collection.
        source.add("ADMIN");

        System.out.println(
                policy.hasRole("ADMIN")
        );
    }
}
```

## **4. Possible Output or Failure Scenario**

Under normal sequential execution:

```
false
true
```

The supposedly immutable access policy changes after construction.

Under concurrent mutation, the backing ArrayList may additionally exhibit data races and inconsistent observations.

```mermaid
flowchart LR
    Caller["External Caller"] -->|Retains mutable reference| List["Caller-owned mutable ArrayList"]
    Caller -->|Adds ADMIN role| List
    Policy["AccessPolicy"] --> View["Unmodifiable List View"] --> List
```

This is an aliasing problem: two references expose the same underlying mutable state.

## **5. Corrected Java Code**

### **Immutable access policy**

```java
import java.util.Collection;
import java.util.Objects;
import java.util.Set;

public final class AccessPolicy {

    private final Set<String> roles;

    public AccessPolicy(Collection<String> roles) {

        this.roles = Set.copyOf(
                Objects.requireNonNull(roles)
        );
    }

    public boolean hasRole(String role) {
        return roles.contains(role);
    }

    public Set<String> roles() {
        return roles;
    }
}
```

The collection structure is unmodifiable and the elements are immutable Strings.

### **Deep immutability for mutable source elements**

```java
import java.util.Collection;
import java.util.List;
import java.util.Objects;

public final class PermissionPolicy {

    public record Permission(
            String resource,
            String action
    ) {
        public Permission {
            Objects.requireNonNull(resource);
            Objects.requireNonNull(action);
        }
    }

    private final List<Permission> permissions;

    public PermissionPolicy(
            Collection<Permission> permissions) {

        this.permissions = List.copyOf(permissions);
    }

    public List<Permission> permissions() {
        return permissions;
    }
}
```

This representation is immutable because the Permission record contains only immutable components.

A record containing a mutable array or collection is not automatically deeply immutable.

## **6. Why the Solution Works — JMM and Immutability Proof**

```mermaid
flowchart LR
    Source["Caller-owned mutable collection"] --> Copy["Defensive copy"]
    Copy --> Snapshot["Unmodifiable independent collection"]
    Policy["Immutable AccessPolicy"] --> Snapshot
    Source -.->|Later mutations do not alter snapshot| Snapshot
```

The solution removes externally accessible mutable aliases to the internal collection structure.

Proper construction establishes the relevant final-field guarantees under JLS §17.5.

When the policy is published through a volatile reference:

\\[ Construction \xrightarrow{hb} VolatilePublication \xrightarrow{hb} ReaderAccess \\]

No synchronization is required for subsequent reads of the immutable state itself.

Defensive copying must occur while the source collection is stable or accessed according to its own concurrency contract. Copying a concurrently modified ordinary ArrayList is not a substitute for synchronization.

## **7. Production Considerations and Trade-offs**

| Requirement                       | Preferred approach                                    |
| --------------------------------- | ----------------------------------------------------- |
| Immutable authorization policy    | Set.copyOf with immutable elements                    |
| Read-only view of live state      | Unmodifiable wrapper with documented backing behavior |
| Frequently replaced configuration | Volatile immutable snapshot                           |
| Concurrent mutable registry       | ConcurrentHashMap                                     |
| Read-mostly mutable list          | CopyOnWriteArrayList, where justified                 |

CopyOnWriteArrayList is thread-safe for its documented operations, but it is not immutable. Its elements may also be mutable.

Immutable snapshots introduce allocation costs during updates but often eliminate locking and defensive synchronization during reads.

For authorization configuration, stale policy handling and revocation propagation across instances remain separate distributed-system concerns.

## **8. Follow-up Interview Question**

**Question:** Does List.copyOf() always create a physically new collection object?

**Answer:** No. The implementation may reuse an already suitable unmodifiable list. The important guarantee is the documented unmodifiable result and independence from subsequent structural changes to the supplied collection, not a guaranteed new object identity.

## **9. Key Takeaway**

**Final protects the reference; immutability protects the observable object state.**

## **10. Authoritative References**

- [JLS §4.12.4 — final Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html?utm_source=chatgpt.com#jls-4.12.4)
- [JLS §17.5 — Final Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.5)
- [List API — Unmodifiable Lists](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html?utm_source=chatgpt.com)
- [Collections.unmodifiableList()](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html?utm_source=chatgpt.com)
- *Effective Java*, Item 17 — Minimize Mutability.

# **Q028. Can exposing internal mutable state break a thread-safe class?**

| Attribute          | Details                                                   |
| ------------------ | --------------------------------------------------------- |
| Topic              | Representation exposure and synchronization encapsulation |
| Interview level    | Staff / Principal                                         |
| Question type      | Code Review / Design                                      |
| Interview priority | Critical                                                  |

## **1. Interview Answer — 60 Seconds**

Yes. A class may correctly synchronize every public method and still be thread-unsafe if it returns references to its internal mutable state. External callers can then modify that state without acquiring the class's lock, bypassing validation and violating invariants.

This is known as representation exposure. Returning a synchronized collection does not necessarily solve the problem because callers may still perform compound operations or bypass higher-level business rules.

I encapsulate mutable state behind domain operations and return immutable snapshots or defensive copies. When copying collections, I also consider whether their elements are mutable. The synchronization policy must protect every relevant access path, not just the methods declared inside the class. Otherwise, the class cannot reliably enforce its own thread-safety contract.

## **2. The Gotcha**

```java
public synchronized List<Order> getOrders() {
    return orders;
}
```

The monitor protects retrieval of the reference.

It does not protect subsequent operations performed by the caller:

```java
service.getOrders().clear();
```

By that point, the synchronized getter has already released its monitor.

## **3. Problematic Java Code**

```java
import java.util.ArrayList;
import java.util.List;

public final class OrderBookProblem {

    private final List<Order> orders =
            new ArrayList<>();

    private long totalAmount;

    public synchronized void addOrder(Order order) {

        orders.add(order);

        totalAmount += order.amount();
    }

    public synchronized List<Order> getOrders() {

        // Exposes internal mutable representation.
        return orders;
    }

    public synchronized long getTotalAmount() {
        return totalAmount;
    }

    public record Order(
            String orderId,
            long amount
    ) {}
}
```

The invariant is:

\\[ totalAmount=\sum\_{o \in orders}o.amount \\]

External callers can bypass this invariant.

## **4. Possible Output or Failure Scenario**

```java
OrderBookProblem book =
        new OrderBookProblem();

book.addOrder(
        new OrderBookProblem.Order("A", 100)
);

book.addOrder(
        new OrderBookProblem.Order("B", 200)
);

book.getOrders().clear();

System.out.println(book.getOrders().size());
System.out.println(book.getTotalAmount());
```

Expected output under this sequential misuse:

```
0
300
```

No concurrent execution is required to demonstrate the broken invariant.

Concurrent callers can additionally mutate the list while synchronized methods access it.

```mermaid
flowchart LR
    Book["OrderBook"] --> Monitor["Private monitor"]
    Monitor -->|Protects| Orders["Internal mutable orders"]
    Monitor -->|Protects| Total["Cached total amount"]
    Book -->|Getter exposes reference| Caller["External caller"]
    Caller -->|Mutates without monitor| Orders
```

## **5. Corrected Java Code**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

public final class OrderBook {

    private final Object lock = new Object();

    private final List<Order> orders =
            new ArrayList<>();

    private long totalAmount;

    public void addOrder(Order order) {

        Objects.requireNonNull(order);

        synchronized (lock) {

            long updatedTotal = Math.addExact(
                    totalAmount,
                    order.amount()
            );

            orders.add(order);

            totalAmount = updatedTotal;
        }
    }

    public boolean removeOrder(String orderId) {

        Objects.requireNonNull(orderId);

        synchronized (lock) {

            for (int i = 0; i < orders.size(); i++) {

                Order order = orders.get(i);

                if (order.orderId().equals(orderId)) {

                    orders.remove(i);

                    totalAmount -= order.amount();

                    return true;
                }
            }

            return false;
        }
    }

    public Snapshot snapshot() {

        synchronized (lock) {

            return new Snapshot(
                    orders,
                    totalAmount
            );
        }
    }

    public record Order(
            String orderId,
            long amount
    ) {
        public Order {

            Objects.requireNonNull(orderId);

            if (amount <= 0) {
                throw new IllegalArgumentException();
            }
        }
    }

    public record Snapshot(
            List<Order> orders,
            long totalAmount
    ) {
        public Snapshot {
            orders = List.copyOf(orders);
        }
    }
}
```

The snapshot constructor copies the list while the lock is held.

The elements are immutable records containing immutable components.

This illustrative order book does not enforce unique order identifiers; removeOrder removes the first matching entry. If uniqueness is a domain requirement, enforce it inside the same synchronization boundary.

## **6. Why the Solution Works — Invariant and JMM Proof**

```mermaid
flowchart LR
    Caller["Caller"] --> Methods["OrderBook domain methods"]
    Methods --> Monitor["Private monitor"]
    Monitor --> Orders["Internal orders"]
    Monitor --> Total["Internal total"]
    Orders --> Snapshot["Immutable snapshot"]
    Total --> Snapshot
    Snapshot --> Result["Safe read-only result"]
```

Every internal mutation is performed under the same private monitor.

For a writer followed by a snapshot reader:

\\[ StateWrites \xrightarrow{hb} Unlock \xrightarrow{sw} Lock \xrightarrow{hb} SnapshotReads \\]

Mutual exclusion ensures the list and total are captured from one consistent state.

The immutable snapshot prevents external callers from bypassing the lock.

The add operation also calculates the new total before mutating the list. If Math.addExact throws an overflow exception, the list remains unchanged.

## **7. Production Considerations and Trade-offs**

| Exposure strategy             | Safety                                                              | Cost                      |
| ----------------------------- | ------------------------------------------------------------------- | ------------------------- |
| Return internal collection    | Unsafe                                                              | Minimal                   |
| Return unmodifiable live view | Prevents caller structural mutation, not concurrent backing changes | Low                       |
| Return defensive copy         | Protects collection structure                                       | O(n) copying              |
| Return immutable aggregate    | Strong snapshot semantics                                           | Allocation during updates |
| Expose domain operations only | Strong encapsulation                                                | API design effort         |

For large, frequently read collections, copying under a lock can increase critical-section duration and allocation pressure.

Alternatives include:

- Immutable snapshot publication.
- Persistent immutable data structures.
- Read-write locks when justified by workload.
- Pagination or query-specific projections.
- A database-backed read model.

Do not perform slow remote calls while holding the internal monitor.

For high-volume order systems, the in-memory example is not a substitute for durable order storage, transactional state changes and event publication.

## **8. Follow-up Interview Question**

**Question:** Is returning Collections.unmodifiableList(internalList) from a synchronized method sufficient?

**Answer:** Not generally. It prevents mutation through the returned wrapper, but the backing list can still change after the method releases the lock. Readers may observe changing state or encounter unsafe concurrent iteration. Use a defensive snapshot when stable observations are required.

## **9. Key Takeaway**

**A synchronization policy is only as strong as the weakest access path to its protected state.**

## **10. Authoritative References**

- [JLS §17.1 — Synchronization](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.1)
- [JLS §17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html?utm_source=chatgpt.com#jls-17.4.5)
- [List.copyOf()](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html?utm_source=chatgpt.com)
- *Effective Java*, Item 50 — Make Defensive Copies When Needed.
- *Java Concurrency in Practice*, Chapter 4 — Composing Objects.

# **Q029. Why can't two AtomicInteger fields automatically preserve a business invariant?**

| Attribute          | Details                                                |
| ------------------ | ------------------------------------------------------ |
| Topic              | Multi-variable invariants and atomic aggregate updates |
| Interview level    | Staff / Principal                                      |
| Question type      | Architecture / Code Review                             |
| Interview priority | Critical                                               |

## **1. Interview Answer — 60 Seconds**

AtomicInteger guarantees atomic operations on one integer, not transactions spanning multiple independent variables. If available inventory and reserved inventory are represented by separate atomic counters, moving stock between them requires multiple operations.

A concurrent reader can observe the intermediate state, and competing writers may invalidate business constraints between validation and mutation. The Java Memory Model can permit these observations even when every individual operation is atomic.

I identify the complete invariant and represent the related values as one immutable state object updated through AtomicReference compare-and-set, or protect them using one lock. For distributed inventory, the invariant belongs in the authoritative database transaction. The correct atomicity boundary follows the business state transition, not the number of atomic variables used in the implementation.

## **2. The Gotcha**

Suppose inventory is represented as:

```java
AtomicInteger available;
AtomicInteger reserved;
```

Required invariants:

\\[ available \geq 0 \\]

\\[ reserved \geq 0 \\]

\\[ available+reserved=totalStock \\]

Each atomic variable can be correct independently while the combined state is inconsistent.

## **3. Problematic Java Code**

```java
import java.util.concurrent.atomic.AtomicInteger;

public final class InventoryProblem {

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

        // Intermediate state is externally observable.

        reserved.addAndGet(quantity);

        return true;
    }

    public int totalStock() {

        return available.get()
                + reserved.get();
    }
}
```

There are two distinct defects:

1. Validation and available-stock decrement are not one atomic operation.
2. Available-stock decrement and reserved-stock increment are not one atomic state transition.

## **4. Possible Output or Failure Scenario**

### **Scenario A — Inconsistent snapshot**

```mermaid
sequenceDiagram
    participant R as Reservation Thread
    participant A as Available
    participant S as Reserved
    participant O as Observer
    Note over A,S: available = 100, reserved = 0
    R->>A: addAndGet(-20)
    A-->>R: 80
    O->>A: get()
    A-->>O: 80
    O->>S: get()
    S-->>O: 0
    Note over O: Observed total = 80
    R->>S: addAndGet(20)
    S-->>R: 20
```

### **Scenario B — Overselling**

Two concurrent requests reserve 80 units each.

| Step                          | Available | Reserved |
| ----------------------------- | --------- | -------- |
| Initial state                 | 100       | 0        |
| Both requests validate        | 100       | 0        |
| Request A decrements          | 20        | 0        |
| Request B decrements          | -60       | 0        |
| Request A increments reserved | -60       | 80       |
| Request B increments reserved | -60       | 160      |

The final total is still 100, but available stock is negative.

Preserving one invariant does not imply preserving every invariant.

## **5. Corrected Java Code**

### **Solution A — Immutable aggregate with bounded CAS retries**

```java
import java.util.concurrent.atomic.AtomicReference;

public final class AtomicInventory {

    public enum Result {
        RESERVED,
        INSUFFICIENT_STOCK,
        CONTENTION
    }

    public record Stock(
            int available,
            int reserved
    ) {
        public Stock {

            if (available < 0 || reserved < 0) {
                throw new IllegalArgumentException();
            }

            Math.addExact(available, reserved);
        }

        public int total() {
            return available + reserved;
        }
    }

    private final AtomicReference<Stock> state;

    private static final int MAX_ATTEMPTS = 32;

    public AtomicInventory(int initialStock) {

        state = new AtomicReference<>(
                new Stock(initialStock, 0)
        );
    }

    public Result reserve(int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        for (int attempt = 0;
             attempt < MAX_ATTEMPTS;
             attempt++) {

            Stock current = state.get();

            if (current.available() < quantity) {
                return Result.INSUFFICIENT_STOCK;
            }

            Stock next = new Stock(
                    current.available() - quantity,
                    current.reserved() + quantity
            );

            if (state.compareAndSet(current, next)) {
                return Result.RESERVED;
            }
        }

        return Result.CONTENTION;
    }

    public Stock snapshot() {
        return state.get();
    }
}
```

The retry bound of 32 is illustrative, not a universally recommended production setting. It should be derived from workload characteristics and latency requirements.

Contention is explicitly distinguished from insufficient stock.

### **Solution B — Lock-protected aggregate**

```java
public final class LockedInventory {

    private int available;
    private int reserved;

    public LockedInventory(int initialStock) {

        if (initialStock < 0) {
            throw new IllegalArgumentException();
        }

        available = initialStock;
    }

    public synchronized boolean reserve(int quantity) {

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

    public synchronized Stock snapshot() {

        return new Stock(
                available,
                reserved
        );
    }

    public record Stock(
            int available,
            int reserved
    ) {}
}
```

For most ordinary application-level state machines, the lock-based solution is a reasonable default unless measurements justify the CAS implementation.

## **6. Why the Solution Works — Formal Invariant Proof**

Let the initial state be:

\\[ S=(a,r) \\]

Where:

\\[ a \geq 0,\quad r \geq 0,\quad a+r=T \\]

A valid reservation of quantity \\(q\\) requires:

\\[ 0\<q\leq a \\]

The next state is:

\\[ S'=(a-q,r+q) \\]

Therefore:

\\[ a-q\geq0 \\]

\\[ r+q\geq0 \\]

And:

\\[ (a-q)+(r+q)=a+r=T \\]

All invariants are preserved.

The successful CAS publishes the entire new state atomically.

```mermaid
stateDiagram-v2
    state "Available 100, Reserved 0" as Initial
    state "Available 20, Reserved 80" as Reserved
    Initial --> Reserved: CAS reserve 80 succeeds
    Reserved --> Reserved: Reserve 80 rejected
```

A reader cannot observe a partially updated immutable Stock object through the atomic reference.

The lock-based solution establishes the same invariant through mutual exclusion rather than atomic reference replacement.

## **7. Production Considerations and Trade-offs**

| Approach                      | Multi-field invariant                | Contention behavior           | Complexity         |
| ----------------------------- | ------------------------------------ | ----------------------------- | ------------------ |
| Separate AtomicInteger fields | Not automatically                    | Independent atomic operations | Deceptively simple |
| synchronized                  | Yes                                  | Blocking and serialization    | Low                |
| ReentrantLock                 | Yes                                  | Configurable acquisition      | Medium             |
| AtomicReference aggregate     | Yes                                  | Optimistic retries            | Medium             |
| Database transaction          | Yes, with correct transaction design | Database locking/conflicts    | Higher             |

CAS-based aggregates work well for small immutable state objects and short state transitions.

They are less attractive when:

- Updates are expensive to calculate.
- The state object is large.
- Contention causes repeated allocation and retries.
- The update requires irreversible external side effects.

Never perform an irreversible side effect inside a retryable atomic update function.

```java
// Incorrect: callback may be evaluated repeatedly.
state.updateAndGet(previous -> {

    paymentGateway.charge();

    return calculateNextState(previous);
});
```

External side effects require a separate reliable workflow, often involving durable state transitions, idempotency and an outbox.

## **8. Follow-up Interview Question**

**Question:** Would replacing both AtomicInteger fields with LongAdder improve this inventory implementation?

**Answer:** It might change update contention characteristics, but it would not preserve the invariant. LongAdder also does not provide a linearizable concurrent sum. It is suitable for metrics accumulation, not strict inventory reservation decisions.

## **9. Key Takeaway**

**When several variables represent one invariant, synchronize or atomically replace the entire logical state.**

## **10. Authoritative References**

- [AtomicReference API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html?utm_source=chatgpt.com)
- [AtomicInteger API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html?utm_source=chatgpt.com)
- [LongAdder API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html?utm_source=chatgpt.com)
- *Java Concurrency in Practice*, Chapters 4 and 15.

# **Q030. How do TOCTOU races affect distributed inventory reservation?**

| Attribute          | Details                                                        |
| ------------------ | -------------------------------------------------------------- |
| Topic              | Time-of-check to time-of-use races and distributed concurrency |
| Interview level    | Principal / Solution Architect                                 |
| Question type      | Architecture / Production Incident                             |
| Interview priority | Critical                                                       |

## **1. Interview Answer — 60 Seconds**

A TOCTOU race occurs when a condition is validated at one point in time but the protected operation executes later, after another actor may have changed that condition.

In distributed inventory reservation, two service replicas can read the same available stock, independently validate a reservation and subsequently update the database. JVM-local synchronization cannot prevent this because each replica has independent memory and locks.

I enforce the inventory invariant at the authoritative database using an atomic conditional update, optimistic version checking or transactional row locking. For retry-safe reservation processing, I also persist a unique idempotency key and reservation outcome within the transaction. If downstream events are required, I use a transactional outbox. The architecture must distinguish atomic database consistency from distributed workflow coordination and eventual message delivery.

## **2. The Gotcha**

TOCTOU stands for **Time Of Check to Time Of Use**.

The vulnerable workflow is:

```
1. Read available inventory.
2. Validate requested quantity.
3. Perform additional processing.
4. Update inventory.
```

The checked state may no longer be valid at step 4.

Editable Mermaid source:

```mermaid
flowchart LR
    Check["Check stock = 100"] --> Concurrent["Another request reserves 80"]
    Concurrent --> Stock["Stock now = 20"]
    Stock --> Reserve["Original request reserves 80"]
```

The interval between check and use is the vulnerability window.

## **3. Problematic Java Code**

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class InventoryServiceProblem {

    private final InventoryRepository repository;

    public InventoryServiceProblem(
            InventoryRepository repository) {

        this.repository = repository;
    }

    @Transactional
    public boolean reserve(
            String sku,
            int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        Inventory inventory = repository.findById(sku)
                .orElseThrow();

        if (inventory.getAvailable() < quantity) {
            return false;
        }

        inventory.setAvailable(
                inventory.getAvailable() - quantity
        );

        repository.save(inventory);

        return true;
    }
}
```

Assumptions for this problematic example:

- No optimistic version field.
- No explicit pessimistic row lock.
- PostgreSQL READ COMMITTED isolation.
- No additional database mechanism preventing the lost update.

The entity and repository are omitted because this is a Spring integration excerpt.

Adding `@Transactional` alone does not necessarily prevent concurrent transactions from reading the same initial value.

## **4. Possible Output or Failure Scenario**

```mermaid
sequenceDiagram
    participant A as Service Replica A
    participant D as PostgreSQL
    participant B as Service Replica B
    Note over D: available = 100
    A->>D: SELECT available
    D-->>A: 100
    B->>D: SELECT available
    D-->>B: 100
    A->>A: Validate reserve 80
    B->>B: Validate reserve 80
    A->>D: UPDATE available = 20
    A->>D: COMMIT
    B->>D: UPDATE available = 20
    B->>D: COMMIT
    Note over D: Stored available = 20
    Note over A,B: Both reservations report success
```

Result:

| Metric                     | Value    |
| -------------------------- | -------- |
| Initial inventory          | 100      |
| Successful reservations    | 160      |
| Stored available inventory | 20       |
| Correctness                | Violated |

The stored value may look valid while the business has promised more stock than it owns.

This is a distributed lost-update problem combined with a check-then-act race.

## **5. Corrected Java Code**

### **Step A — Enforce database invariants**

```sql
CREATE TABLE inventory (
    sku VARCHAR(100) PRIMARY KEY,
    available INTEGER NOT NULL,
    reserved INTEGER NOT NULL DEFAULT 0,

    CONSTRAINT inventory_available_non_negative
        CHECK (available >= 0),

    CONSTRAINT inventory_reserved_non_negative
        CHECK (reserved >= 0)
);
```

### **Step B — Atomic conditional update**

```sql
UPDATE inventory
SET available = available - :quantity,
    reserved = reserved + :quantity
WHERE sku = :sku
  AND available >= :quantity;
```

Validation and mutation occur within one database statement.

### **Step C — Spring JDBC repository**

```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class InventoryRepository {

    private final JdbcTemplate jdbc;

    public InventoryRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public boolean reserve(
            String sku,
            int quantity) {

        if (quantity <= 0) {
            throw new IllegalArgumentException();
        }

        int updated = jdbc.update("""
            UPDATE inventory
            SET available = available - ?,
                reserved = reserved + ?
            WHERE sku = ?
              AND available >= ?
            """,
            quantity,
            quantity,
            sku,
            quantity
        );

        return updated == 1;
    }
}
```

A zero-row result means the condition did not match. It does not distinguish a missing SKU from insufficient stock.

### **Step D — Durable idempotency**

For production retry handling, introduce a reservation table:

```sql
CREATE TABLE inventory_reservation (
    reservation_id UUID PRIMARY KEY,
    tenant_id VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(150) NOT NULL,
    sku VARCHAR(100) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    status VARCHAR(30) NOT NULL,

    CONSTRAINT reservation_status_valid
        CHECK (
            status IN (
                'PENDING',
                'RESERVED',
                'REJECTED'
            )
        ),

    CONSTRAINT reservation_idempotency_unique
        UNIQUE (tenant_id, idempotency_key)
);
```

The tenant-scoped idempotency key prevents duplicate processing of the same reservation request.

A reused key with different request parameters must be rejected.

### **Step E — Transactional service orchestration**

```java
import java.util.Objects;
import java.util.UUID;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class InventoryReservationService {

    private final InventoryRepository inventory;
    private final ReservationRepository reservations;
    private final OutboxRepository outbox;

    public InventoryReservationService(
            InventoryRepository inventory,
            ReservationRepository reservations,
            OutboxRepository outbox) {

        this.inventory = inventory;
        this.reservations = reservations;
        this.outbox = outbox;
    }

    @Transactional
    public ReservationResult reserve(
            ReservationCommand command) {

        Objects.requireNonNull(command);

        validate(command);

        UUID reservationId = UUID.randomUUID();

        boolean claimed = reservations.tryCreatePending(
                reservationId,
                command
        );

        if (!claimed) {

            return reservations.findExistingAndValidate(
                    command
            );
        }

        boolean reserved = inventory.reserve(
                command.sku(),
                command.quantity()
        );

        Status status = reserved
                ? Status.RESERVED
                : Status.REJECTED;

        reservations.complete(
                reservationId,
                status
        );

        if (reserved) {

            outbox.appendInventoryReserved(
                    reservationId,
                    command
            );
        }

        return new ReservationResult(
                reservationId,
                status
        );
    }

    private void validate(ReservationCommand command) {

        Objects.requireNonNull(command.tenantId());
        Objects.requireNonNull(command.idempotencyKey());
        Objects.requireNonNull(command.sku());

        if (command.tenantId().isBlank()
                || command.idempotencyKey().isBlank()
                || command.sku().isBlank()
                || command.quantity() <= 0) {

            throw new IllegalArgumentException();
        }
    }

    public enum Status {
        RESERVED,
        REJECTED
    }

    public record ReservationCommand(
            String tenantId,
            String idempotencyKey,
            String sku,
            int quantity
    ) {}

    public record ReservationResult(
            UUID reservationId,
            Status status
    ) {}

    public interface ReservationRepository {

        boolean tryCreatePending(
                UUID reservationId,
                ReservationCommand command
        );

        ReservationResult findExistingAndValidate(
                ReservationCommand command
        );

        void complete(
                UUID reservationId,
                Status status
        );
    }

    public interface OutboxRepository {

        void appendInventoryReserved(
                UUID reservationId,
                ReservationCommand command
        );
    }
}
```

This is a production-oriented architectural excerpt, not a complete deployable application.

The repository contracts require:

- Atomic idempotency-key claiming.
- Validation of duplicate request parameters.
- Consistent transaction participation using the same database.
- Failure propagation so partial updates roll back.
- Authorization of the tenant context.

For PostgreSQL READ COMMITTED, a typical claim implementation uses:

```sql
INSERT INTO inventory_reservation (
    reservation_id,
    tenant_id,
    idempotency_key,
    sku,
    quantity,
    status
)
VALUES (
    :reservationId,
    :tenantId,
    :idempotencyKey,
    :sku,
    :quantity,
    'PENDING'
)
ON CONFLICT (tenant_id, idempotency_key)
DO NOTHING;
```

The affected-row count determines whether the caller owns the reservation attempt.

Under the stated isolation and transaction design, a competing insertion waits for the relevant conflicting transaction as necessary. A subsequent statement can retrieve the committed reservation outcome.

## **6. Why the Solution Works — Transactional Invariant Proof**

The database operation combines the precondition and mutation:

\\[ available\geq quantity \\]

With:

\\[ available'=available-quantity \\]

\\[ reserved'=reserved+quantity \\]

For PostgreSQL READ COMMITTED, a competing UPDATE targeting the same row waits as required for the concurrent update and re-evaluates its WHERE condition against the updated row.

```mermaid
sequenceDiagram
    participant A as Replica A
    participant D as PostgreSQL
    participant B as Replica B
    Note over D: available = 100
    A->>D: Conditional reserve 80
    D->>D: Lock row and update available = 20
    B->>D: Conditional reserve 80
    Note over B,D: Wait for conflicting row update
    A->>D: COMMIT
    D->>D: Re-evaluate available >= 80
    D-->>B: 0 rows updated
    B->>D: Commit rejected outcome
    Note over D: available = 20, reserved = 80
```

The database establishes the atomicity boundary.

### **Important distinction from the JMM**

There is no Java happens-before relationship spanning two independent JVMs merely because both access the same database.

The guarantees come from different layers:

| Layer                | Correctness mechanism                       |
| -------------------- | ------------------------------------------- |
| JVM memory           | JMM, locks, atomics                         |
| Database             | Transactions, constraints, row locking      |
| Messaging            | Broker delivery and ordering contracts      |
| Distributed workflow | Idempotency, durable state and compensation |

## **7. Production Considerations and Trade-offs**

### **High-level architecture**

```mermaid
flowchart TD
    Client["Client or Order Service"] --> Gateway["API Gateway"]
    Gateway --> A["Inventory Service Replica A"]
    Gateway --> B["Inventory Service Replica B"]
    A --> Database["PostgreSQL"]
    B --> Database
    Database --> Inventory
    Database --> Reservations
    Database --> Outbox
    subgraph Transaction["Atomic Database Transaction"]
        Inventory["Inventory Table"]
        Reservations["Reservation Table"]
        Outbox["Outbox Table"]
    end
    Outbox --> Publisher["Outbox Publisher"] --> Kafka["Kafka"]
    Kafka --> Consumer["Idempotent Downstream Consumer"]
```

### **Reservation transaction sequence**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Inventory Service
    participant D as PostgreSQL
    participant P as Outbox Publisher
    participant K as Kafka
    C->>S: Reserve with idempotency key
    S->>D: Begin transaction
    S->>D: Claim idempotency key
    alt Existing reservation
        D-->>S: Existing committed outcome
        S->>D: Commit
        S-->>C: Return existing result
    else New reservation
        S->>D: Atomic conditional inventory update
        alt Stock available
            S->>D: Persist RESERVED
            S->>D: Insert outbox event
        else Insufficient stock
            S->>D: Persist REJECTED
        end
        S->>D: Commit transaction
        S-->>C: Reservation result
    end
    P->>D: Read committed outbox events
    P->>K: Publish event
    K-->>P: Acknowledge
    P->>D: Mark event published
```

The outbox publisher can still publish duplicates if it crashes after broker acknowledgement but before marking the event published. Downstream consumers must therefore be idempotent.

### **Concurrency-control decision matrix**

| Strategy                         | Best use case                                 | Trade-off                                     |
| -------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Atomic conditional SQL           | Simple single-row invariant                   | Database row contention                       |
| Optimistic locking with @Version | Read-modify-write entity workflows            | Conflict handling and retries                 |
| SELECT FOR UPDATE                | Multi-step row-level decisions                | Blocking and deadlock risk                    |
| Serializable isolation           | Complex transactional invariants              | Serialization failures and retry overhead     |
| Distributed lock                 | Coordination when no simpler authority exists | Lease expiry, fencing and failure complexity  |
| Partitioned command processing   | Ordered high-volume workflows                 | Hot keys, rebalances and asynchronous results |

### **Production failure modes**

| Failure                                | Required behavior                                             |
| -------------------------------------- | ------------------------------------------------------------- |
| Duplicate HTTP request                 | Return persisted idempotent outcome                           |
| Crash before commit                    | Roll back transaction                                         |
| Crash after commit but before response | Retry with same idempotency key                               |
| Database lock timeout                  | Classify as transient infrastructure failure                  |
| Insufficient stock                     | Return explicit business rejection                            |
| Kafka unavailable                      | Preserve committed outbox event                               |
| Duplicate Kafka event                  | Idempotent consumer processing                                |
| Reservation expiration                 | Conditional state transition and stock release                |
| Hot SKU contention                     | Measure lock waits, bound admission and consider partitioning |

### **Observability recommendations**

Monitor:

- Reservation success and rejection rates.
- Idempotency conflicts.
- Database row-lock wait duration.
- Transaction latency and timeout rates.
- Outbox backlog and oldest-event age.
- Consumer duplicate detection.
- Inventory reconciliation discrepancies.

Avoid high-cardinality SKU or tenant identifiers as unrestricted metric labels. Use appropriately protected structured logs and traces for detailed investigation.

### **Testing strategy**

Use PostgreSQL integration tests rather than relying exclusively on an in-memory database.

A meaningful concurrent integration test should verify:

```
Initial stock: 100
Concurrent requests: 20
Quantity per request: 10

Expected successful reservations: 10
Expected rejected reservations: 10
Expected available stock: 0
Expected reserved stock: 100
```

These expectations assume all requests complete normally, use distinct idempotency keys and encounter no unrelated infrastructure failures.

Additional tests should cover duplicate keys, rollback, ambiguous client timeouts, transaction conflicts and outbox publication retries.

## **8. Follow-up Interview Question**

**Question:** Why not use Redis distributed locks around every inventory reservation?

**Answer:** If the invariant resides in PostgreSQL, a conditional database update is usually simpler and stronger. A distributed lock adds lease expiry, network partitions and ownership-loss concerns. Without fencing or authoritative conditional writes, an expired lock holder may still modify the database. Introduce distributed locking only when the requirement cannot be satisfied more simply at the state owner.

## **9. Key Takeaway**

**Enforce distributed business invariants at the authoritative state owner, not through JVM-local synchronization or stale application-side checks.**

## **10. Authoritative References**

- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)
- [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html?utm_source=chatgpt.com)
- [PostgreSQL — UPDATE](https://www.postgresql.org/docs/current/sql-update.html?utm_source=chatgpt.com)
- [PostgreSQL — INSERT and ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com)
- [Spring Framework — Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html?utm_source=chatgpt.com)
- [MITRE CWE-367 — TOCTOU Race Condition](https://cwe.mitre.org/data/definitions/367.html?utm_source=chatgpt.com)

# **Batch 3 — Race Conditions and Atomicity Revision Material**

## **1. Top 10 interview gotchas**

| ID   | Incorrect assumption                                    | Correct engineering principle                    |
| ---- | ------------------------------------------------------- | ------------------------------------------------ |
| Q021 | Volatile count++ is atomic                              | Use an atomic read-modify-write operation        |
| Q022 | Atomic balance guarantees safe withdrawals              | Atomically validate and debit                    |
| Q023 | Multiple volatile fields form one atomic state          | Publish an immutable aggregate                   |
| Q024 | Thread-safe APIs guarantee thread-safe workflows        | Protect compound operations                      |
| Q025 | Local variables are always thread-confined              | Examine referenced object ownership              |
| Q026 | Spring singleton services are automatically thread-safe | Prefer stateless singleton services              |
| Q027 | Final collections are immutable                         | Use defensive copying and immutable elements     |
| Q028 | Synchronized getters protect returned mutable objects   | Prevent representation exposure                  |
| Q029 | Multiple atomic variables preserve business invariants  | Protect the complete aggregate                   |
| Q030 | Local locks prevent distributed overselling             | Enforce invariants at the authoritative database |

## **2. Concurrency correctness hierarchy**

Correctness at a lower level does not automatically establish correctness at a higher level.

Editable Mermaid source:

```mermaid
flowchart TD
    Access["Individual access atomicity"] --> Visibility["Memory visibility and ordering"]
    Visibility --> Compound["Compound-operation atomicity"]
    Compound --> Business["Business invariant preservation"]
    Business --> Distributed["Distributed consistency"]
```

A system may satisfy individual access atomicity while violating every higher-level requirement.

## **3. Interactive lost-update demonstration**

Use this deterministic interleaving to understand why volatile does not fix increment operations.

### **Read-modify-write race simulator**

Step 0/6

Shared volatile counter

# **10**

Thread A

**Not started**

Thread B

**Not started**

Initial shared counter is 10.

ResetPreviousNext operation

## **4. Java concurrency mechanism selection matrix**

| Requirement                    | Recommended mechanism                    | Avoid                                |
| ------------------------------ | ---------------------------------------- | ------------------------------------ |
| No shared state required       | Thread confinement                       | Unnecessary locks                    |
| Immutable shared configuration | Volatile immutable reference             | Multiple independent volatile fields |
| Independent atomic counter     | AtomicLong                               | Volatile increment                   |
| High-throughput metrics        | LongAdder                                | Strict decisions based on sum()      |
| Strict concurrency limit       | Semaphore                                | Check-then-increment counter         |
| Conditional numeric update     | CAS or lock                              | Separate validation and mutation     |
| Multi-field invariant          | Lock or AtomicReference aggregate        | Independent atomic fields            |
| Short per-key initialization   | computeIfAbsent                          | containsKey followed by put          |
| Expensive overlapping loads    | Single-flight coordination               | Unbounded duplicate initialization   |
| Request-specific service state | Immutable parameters and local variables | Mutable singleton fields             |
| Distributed inventory          | Conditional SQL or transaction           | JVM-local lock                       |
| Durable deduplication          | Unique constraint and idempotency record | In-memory set alone                  |

## **5. Principal Engineer concurrency design decision tree**

```mermaid
flowchart TD
    Invariant["Identify business invariant"] --> Shared{"Is mutable state shared?"}
    Shared -->|No| Confine["Use thread confinement"]
    Shared -->|Yes| Immutable{"Can state be immutable?"}
    Immutable -->|Yes| Publish["Publish immutable snapshot"]
    Immutable -->|No| Distributed{"State shared across JVMs?"}
    Distributed -->|Yes| Database["Enforce at authoritative datastore"]
    Distributed -->|No| Independent{"Single independent value?"}
    Independent -->|Yes| Atomic["Atomic class or volatile as appropriate"]
    Independent -->|No| Compound{"Compound state transition?"}
    Compound -->|Yes| Lock["Single lock or atomic immutable aggregate"]
    Compound -->|No| Policy["Define synchronization policy"]
    Confine --> Validate["Validate atomicity and happens-before"]
    Publish --> Validate
    Database --> Verify["Test failure and contention behavior"]
    Atomic --> Validate
    Lock --> Validate
    Policy --> Validate
    Validate --> Verify
```

## **6. Data race vs logical race vs distributed race**

| Characteristic                   | Data race                          | Logical race       | Distributed race                           |
| -------------------------------- | ---------------------------------- | ------------------ | ------------------------------------------ |
| Typical scope                    | JVM memory                         | Business operation | Multiple processes or services             |
| Example                          | Unsynchronized field mutation      | Check-then-act     | Concurrent inventory reservation           |
| Formal JMM concern               | Yes                                | Not necessarily    | No, as a cross-JVM mechanism               |
| Can exist with atomic variables? | Depends on access modes            | Yes                | Yes                                        |
| Typical solution                 | Happens-before and synchronization | Atomic workflow    | Authoritative transaction                  |
| Verification                     | JMM proof and JCStress             | Invariant tests    | Database and distributed integration tests |

## **7. Testing and verification strategy**

| Verification mechanism         | Purpose                                  | Limitation                                |
| ------------------------------ | ---------------------------------------- | ----------------------------------------- |
| JUnit 5                        | Functional behavior and invariants       | Cannot exhaust thread interleavings       |
| CountDownLatch                 | Coordinate concurrent test execution     | Does not guarantee all race windows       |
| CyclicBarrier                  | Align participating threads              | Does not prove correctness                |
| JCStress                       | Explore memory-model outcomes            | Not a general distributed workflow test   |
| JMH                            | Measure performance and contention       | Not a correctness proof                   |
| Testcontainers with PostgreSQL | Validate real transaction behavior       | Limited scenario coverage                 |
| Java Flight Recorder           | Diagnose runtime contention and blocking | Observational evidence                    |
| Fault-injection tests          | Validate retries and recovery            | Requires representative failure scenarios |

A strong verification approach combines formal reasoning, functional tests, stress tests and production diagnostics.

# **Batch 3 — Interview readiness assessment**

### **Race conditions and atomicity readiness**

## **0/14**

Explain why volatile count++ loses updates.

Construct a check-then-act race interleaving.

Explain why atomicity is not compositional.

Choose between AtomicReference and locking.

Identify unsafe composition of concurrent collection operations.

Distinguish local references from thread-confined objects.

Explain singleton Spring bean concurrency risks.

Distinguish final, unmodifiable and deeply immutable objects.

Identify representation exposure in synchronized classes.

Prove preservation of multi-field business invariants.

Design atomic distributed inventory reservation.

Explain idempotency, transactional outbox and duplicate delivery.

Distinguish JVM happens-before from database isolation.

Select appropriate concurrency verification tools.

Complete a topic only when you can explain the failure, demonstrate a valid solution, prove the relevant invariant and defend the production trade-offs.Reset assessment

# **Batch 3 — Completion Report**

### **Overall curriculum progress**

Batch 3 complete

# **30 / 150**

20% of the complete interview curriculum

Completed batches

# **3 / 15**

Remaining questions

# **120**

Problem–solution examples

# **60+**

Follow-up questions

# **30**

**Module 1 — Thread Fundamentals**

Q001–Q008 · 8/8 completed

**Module 2 — Java Memory Model**

Q009–Q020 · 12/12 completed

**Module 3 — Race Conditions and Atomicity**

Q021–Q030 · 10/10 completed

**Module 4 — synchronized and Intrinsic Locks**

Q031–Q040 · Upcoming

## **Verification, design decisions and limitations**

All ten questions preserve the established question numbering and include the ten mandatory technical sections.

The Java examples, JMM reasoning and business invariant proofs have been reviewed conceptually. They have not been compiled, executed, benchmarked or validated through JCStress during this session. Reference links are provided without live retrieval.

The Spring Boot and PostgreSQL examples are architectural implementation excerpts rather than complete deployable projects. PostgreSQL READ COMMITTED was selected as the explicit database isolation assumption for Q030. The bounded CAS retry count in Q029 is illustrative and requires workload-specific validation.

The key design decision throughout this batch is to prefer the simplest mechanism that protects the complete invariant, escalating from confinement and immutable state to JVM synchronization and database transactions only when required.

# **Next Batch — Q031–Q040**

## **synchronized and Intrinsic Locks**

| ID   | Upcoming interview question                                                       |
| ---- | --------------------------------------------------------------------------------- |
| Q031 | What is the difference between object-level and class-level locking?              |
| Q032 | Are synchronized methods and synchronized blocks equivalent?                      |
| Q033 | Why are Java intrinsic locks reentrant?                                           |
| Q034 | Why is synchronizing on a mutable reference dangerous?                            |
| Q035 | Why should you avoid synchronizing on interned strings and cached boxed values?   |
| Q036 | Is an intrinsic monitor released when a synchronized block throws an exception?   |
| Q037 | Why must wait(), notify() and notifyAll() be invoked while owning the monitor?    |
| Q038 | Why must Object.wait() be called inside a while loop instead of an if condition?  |
| Q039 | How do missed notifications occur, and when should notifyAll() be preferred?      |
| Q040 | How do lock granularity, contention and monitor optimizations affect scalability? |

Batch 4 will examine monitor ownership, reentrancy, JVM locking semantics, guarded blocks, wait sets, spurious wakeups, missed notifications, producer-consumer coordination and version-sensitive HotSpot locking optimizations.

Continue — Batch 4: synchronized and Intrinsic Locks&#x20;
