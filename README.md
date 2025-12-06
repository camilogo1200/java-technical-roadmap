# ☕ Java Zero-to-Architect: The Hard Path (v2025)
> **Target Versions:** JDK 17 (LTS), JDK 21 (LTS), JDK 23 (Preview)
> **Goal:** From "Hello World" to High-Performance Cloud Architect.
> **Philosophy:** Spec-First, Memory-Aware, Cloud-Native.

---

## 🧭 Phase 0: The Ecosystem & The Machine
### 0.1 The Java Environment
- **JDK vs JRE vs JVM:** Distinctions for containerization (Distroless images).
- **The Toolchain:** `javac` (Compiler), `java` (Launcher), `javap` (Disassembler), `jar`.
- **Classfiles:** Structure, Bytecode basics, and Verification.
- **The Classpath:** `-cp`, JAR hell, and dependency resolution fundamentals.

### 0.2 Runtime Data Areas (JVM Memory Model I)
- **Stack Memory:** Frames, Primitives, Object References.
- **Heap Memory:** Objects, String Pool, Metaspace (Class Metadata).
- **Execution Engine:** Interpreter vs JIT (C1/C2) vs AOT (GraalVM).

---

## 🛠️ Phase 1: Environment, Text & Time Architecture
### 1.1 Text Architecture (Strings & Characters)
- **Internal Representation:** `String` immutability, Compact Strings (JDK 9+ `byte[]` optimization).
- **Memory Management:** The String Pool, `String.intern()`, and Deduplication (G1GC).
- **Mutation:** `StringBuilder` (Single-threaded perf) vs `StringBuffer` (Legacy thread-safe).
- **Manipulation:** `substring` (Memory implications), `split` (Regex costs) vs `StringTokenizer`.
- **Text Blocks:** Multiline strings, indentation management (JDK 15+).
- **Encoding:** `char` (UTF-16) vs `byte`, `StandardCharsets.UTF_8`, and Unicode surrogates.

### 1.2 Temporal Architecture (Date, Time, & Scheduling)
- **The Legacy Trap:** Why `java.util.Date` and `Calendar` are banned (Mutability, Thread-safety).
- **The Modern API (JSR-310):**
    - **`Instant`:** Machine time (UTC), epoch timestamps.
    - **`LocalDateTime`:** Wall-clock time (context-less).
    - **`ZonedDateTime` & `OffsetDateTime`:** Timezone aware, ISO-8601 compliance.
- **Durations & Periods:**
    - `Duration` (Time-based: nanos/seconds).
    - `Period` (Date-based: days/months/years).
- **Manipulation:** `TemporalAdjusters` (First day of month, Next Tuesday).
- **Formatting:** `DateTimeFormatter` (Thread-safety) vs `SimpleDateFormat` (Legacy/Broken).
- **Timezones:** `ZoneId`, DST rules, handling ambiguous times (Fall back/Spring forward).

---

## 🧩 Phase 2: Language Fundamentals & Control Flow
### 2.1 Type System & Primitives
- **The 8 Primitives:** Sizes, ranges, and default values.
- **Wrappers & Auto-boxing:** `Integer` cache, memory overhead, performance pitfalls.
- **Variable Inference:** `var` keyword usage and readability guidelines.

### 2.2 Control Flow & Logic
- **Branching:** `if`, `else`, ternary operators.
- **Modern Switch:** Switch Expressions (yield), Pattern Matching for Switch (JDK 17/21).
- **Loops:** `for`, Enhanced `for`, `while`, `do-while`, Loop unrolling concepts.
- **Jump Statements:** `break`, `continue`, Labeled loops.

---

## 🧱 Phase 3: OOP Anatomy & Object Design
### 3.1 Class Structure & Initialization
- **Members:** Fields, Methods, Constructors.
- **Initialization Order:** Static Blocks -> Instance Blocks -> Constructors.
- **Access Modifiers:** `public`, `protected`, package-private, `private`.
- **The `final` Keyword:** Classes, Methods, Variables (Immutability).

### 3.2 Advanced Modeling
- **Records (JDK 17):** Canonical constructors, compact constructors, data-carrier semantics.
- **Sealed Classes (JDK 17):** Permitted subclasses, hierarchy control, switch exhaustiveness.
- **Interfaces:** Default methods, Static methods, Private interface methods.
- **Enums:** Advanced Enum patterns, constant-specific class bodies.
- **Nested Classes:** Static Nested vs Inner vs Anonymous classes.

---

## 🧬 Phase 4: Generics & Type Safety
### 4.1 Generic Fundamentals
- **Syntax:** Type parameters `<T>`, Generic Classes, Generic Methods.
- **Type Erasure:** Compile-time checks vs Runtime representation (`Object` casting).
- **Constraints:** Bounded Type Parameters (`<T extends Number>`).

### 4.2 API Design with Generics
- **Wildcards:** Unbounded `<?>`, Upper Bounded `<? extends T>`, Lower Bounded `<? super T>`.
- **PECS Principle:** Producer Extends, Consumer Super.
- **Heap Pollution:** Varargs and generics hazards.

---

## 📦 Phase 5: Collections Framework & Complexity
### 5.1 The Collection Hierarchy
- **Lists:** `ArrayList` (Resizing logic) vs `LinkedList` (Node overhead).
- **Sets:** `HashSet` (HashMap backing), `TreeSet` (Red-Black Tree), `LinkedHashSet`.
- **Queues/Deque:** `PriorityQueue` (Heap), `ArrayDeque` (Ring buffer).

### 5.2 Maps & Hashing
- **HashMap Internals:** Buckets, HashCode/Equals contract, Collision resolution (Chaining -> Treeification).
- **Map Variants:** `LinkedHashMap` (LRU Cache capability), `IdentityHashMap`, `EnumMap`.
- **Complexity Analysis:** Big-O notation for Insert/Delete/Search per structure.

---

## 🌊 Phase 6: Functional Programming & Streams
### 6.1 Functional Interfaces
- **Core Interfaces:** `Function`, `Predicate`, `Consumer`, `Supplier`.
- **Lambdas:** Syntax, Method References (`::`), Scope/Closure (Effectively final).

### 6.2 The Stream API
- **Pipeline:** Source -> Intermediate (Lazy) -> Terminal (Eager).
- **Operations:** `map`, `filter`, `flatMap`, `reduce`, `collect`.
- **Collectors:** `groupingBy`, `partitioningBy`, `joining`, Custom Collectors.
- **Parallel Streams:** ForkJoinPool, splitting heuristics, performance hazards.

---

## 🧯 Phase 7: Exception Handling & Reliability
### 7.1 The Exception Hierarchy
- **Throwable:** `Error` (JVM failures) vs `Exception`.
- **Checked vs Unchecked:** Architecture decision guidelines (`RuntimeException` vs `IOException`).
- **Handling:** `try-catch-finally`, `try-with-resources` (AutoCloseable).

### 7.2 Failure Patterns
- **Best Practices:** Exception wrapping, suppressing exceptions, StackTrace costs.
- **Anti-patterns:** Swallowing exceptions, Control flow via exceptions.

---

## 🧰 Phase 8: Build Engineering & Modules
### 8.1 Build Systems (Maven/Gradle)
- **Dependency Management:** Transitive dependencies, BOMs, Scope (Test/Provided/Runtime).
- **Lifecycle:** Clean, Compile, Test, Package, Verify, Install, Deploy.
- **Plugins:** Compiler, Surefire (Test), Shade/FatJar.

### 8.2 Java Platform Module System (JPMS)
- **Module Info:** `requires`, `exports`, `opens`, `provides/uses`.
- **The Graph:** Module path vs Classpath.
- **Encapsulation:** Strong encapsulation boundaries.

---

## 🧷 Phase 9: Annotations & Metaprogramming
### 9.1 Annotations
- **Built-in:** `@Override`, `@Deprecated`, `@FunctionalInterface`.
- **Custom Annotations:** Meta-annotations (`@Retention`, `@Target`).

### 9.2 Reflection & Processing
- **Reflection API:** Accessing private members, dynamic instantiation (Performance cost).
- **Annotation Processing:** Pluggable Annotation Processing API (Lombok mechanics, MapStruct).

---

## 🧠 Phase 10: Memory Management & Garbage Collection
### 10.1 Heap Architecture
- **Generational Hypothesis:** Young Gen (Eden, Survivor S0/S1) vs Old Gen.
- **Allocation:** TLABs (Thread Local Allocation Buffers), Escape Analysis (Stack Allocation).

### 10.2 Garbage Collectors
- **The Algorithms:** Serial, Parallel, G1GC (Region based), ZGC (Generational/Low Latency).
- **Tuning:** `-Xmx`, `-Xms`, GC Logging, analyzing pauses (Stop-The-World).
- **Troubleshooting:** `OutOfMemoryError` types, Heap Dump analysis (Eclipse MAT).

---

## 🔒 Phase 11: Concurrency I - The Foundations
### 11.1 The Java Memory Model (JMM)
- **Concepts:** Atomicity, Visibility, Ordering.
- **Happens-Before Relationship:** The rules of memory consistency.
- **Keywords:** `volatile` (Visibility guarantees), `synchronized` (Monitor locks).

### 11.2 Thread Basics
- **Lifecycle:** New, Runnable, Blocked, Waiting, Terminated.
- **Inter-thread Communication:** `wait`, `notify`, `notifyAll` (Spurious wakeups).
- **Hazards:** Deadlocks, Livelocks, Race Conditions.

---

## 🧵 Phase 12: Concurrency II - Modern Patterns
### 12.1 java.util.concurrent (JUC)
- **Executors:** `ThreadPoolExecutor`, `ForkJoinPool`.
- **Future API:** `Future`, `CompletableFuture` (Async pipelines).
- **Synchronization Aids:** `CountDownLatch`, `CyclicBarrier`, `Semaphore`.
- **Locks:** `ReentrantLock`, `ReadWriteLock`, `StampedLock`.

### 12.2 Virtual Threads (Project Loom - JDK 21)
- **Architecture:** Carrier Threads vs Virtual Threads (M:N Scheduling).
- **Blocking:** The cost of blocking in Virtual vs Platform threads.
- **Structured Concurrency:** Scope, supervision, error handling hierarchies (Preview).

---

## 🚦 Phase 13: Concurrent Collections
### 13.1 Thread-Safe Structures
- **Maps:** `ConcurrentHashMap` (Segment locking vs CAS).
- **Queues:** `BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`), `TransferQueue`.
- **Lists:** `CopyOnWriteArrayList` (Read-heavy use cases).

---

## ✅ Phase 14: Testing Strategy
### 14.1 Unit Testing
- **JUnit 5:** Lifecycle (`@BeforeAll`, `@Test`), Parameterized Tests, Assertions.
- **Mocking:** Mockito (Stubs, Spies, Verify), Strictness levels.

### 14.2 Integration & E2E
- **TestContainers:** Ephemeral Docker instances for DBs/Brokers.
- **Benchmarks:** JMH (Java Microbenchmark Harness) - Avoiding JVM warmup traps.

---

## 🗃️ Phase 15: Persistence & Data Access
### 15.1 JDBC & SQL
- **Core:** `DataSource`, `Connection`, `PreparedStatement` (SQL Injection prevention).
- **Transactions:** ACID properties, Isolation Levels, Commit/Rollback.

### 15.2 ORM (JPA/Hibernate)
- **Entity Lifecycle:** Transient, Managed, Detached, Removed.
- **Mapping:** `@Entity`, `@Id`, `@OneToMany`, `@ManyToOne`.
- **Performance:** N+1 Select Problem, Lazy vs Eager loading, L1/L2 Cache.

---

## 🧪 Phase 16: JVM Internals & Dynamic Features
### 16.1 Class Loading
- **Hierarchy:** Bootstrap -> Platform -> App ClassLoader.
- **Delegation Model:** Parent-first delegation.
- **Dynamic Loading:** `Class.forName()`, Context ClassLoaders.

### 16.2 Proxies
- **Dynamic Proxies:** Interface-based (`java.lang.reflect.Proxy`).
- **CGLIB/ByteBuddy:** Class-based proxies (Spring mechanics).

---

## ☁️ Phase 17: Cloud-Native Java
### 17.1 Observability
- **Logging:** SLF4J (Facade) vs Logback/Log4j2, Structured Logging (JSON).
- **Metrics:** Micrometer, Prometheus exposition formats.
- **Tracing:** OpenTelemetry, Correlation IDs, Distributed context propagation.

### 17.2 Resiliency
- **Patterns:** Circuit Breaker, Bulkhead, Rate Limiter, Retry (Resilience4j).
- **Configuration:** Externalized Config (12-Factor App).

---

## 📣 Phase 18: Event-Driven Architecture
### 18.1 Async Patterns
- **Messaging:** JMS (Legacy) vs Kafka/RabbitMQ concepts.
- **Patterns:** Outbox Pattern, Saga Pattern (Orchestration vs Choreography).
- **Consistency:** Eventual Consistency, Idempotency keys.

---

## 🏗️ Phase 19: Capstones & Architecture
### 19.1 Architectural Patterns
- **Layered:** Controller -> Service -> Repository.
- **Hexagonal (Ports & Adapters):** Domain isolation.
- **Modular Monolith:** Package-by-feature, strict boundaries.

### 19.2 The "Bridge to Go" (2025 Prep)
- **Comparison:** Java Interfaces vs Go Interfaces.
- **Concurrency:** Virtual Threads vs Goroutines.
- **Error Handling:** Exceptions vs Go `error` values.
- **Deployment:** JRE Containers vs Go Static Binaries.