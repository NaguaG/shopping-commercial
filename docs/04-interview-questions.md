# 04 — Interview Question Bank

Your original Antra list, cleaned up (duplicates merged, typos fixed), grouped by topic, plus many
added questions.

**Legend**
- ★ = added question (not in the original list)
- 🔨 P2 = you **build** this in Part 2 of the project → answer with your own code as the example
- 📖 = read-only topic (not in the project, still asked)

**How to answer any concept question (30–90 seconds):**
1. **Definition** in one sentence
2. **How it works** (2–3 points)
3. **Example from my project** ("In my e-commerce project, I used it for…")
4. **Trade-off / pitfall** (shows seniority)

Study plan: follow [03 — Learning roadmap](03-learning-roadmap.md); each part lists which IDs to study.

---

## 1. Core Java (J)

| ID | Question |
|---|---|
| J-1 | Interface vs abstract class (Java 8+ default/static methods change what?) |
| J-2 | HashMap vs ConcurrentHashMap (vs Hashtable / `Collections.synchronizedMap`) |
| J-3 | Array vs ArrayList |
| J-4 | ArrayList vs LinkedList — time complexity of get/add/remove |
| J-5 | List vs Set vs Map |
| J-6 | `==` vs `equals()` |
| J-7 | `equals()` and `hashCode()` contract — what breaks if you override only one? |
| J-8 | String vs StringBuilder vs StringBuffer |
| J-9 | What is an immutable class? How to write one? Why is String immutable? String pool |
| J-10 | `final` vs `finally` vs `finalize` |
| J-11 | Overriding vs overloading |
| J-12 | static vs non-static (why can't a static method call an instance method?) |
| J-13 | Comparator vs Comparable |
| J-14 | Access modifiers (private, default, protected, public) |
| J-15 | Java Collections hierarchy |
| J-16 | How does HashMap work? (hashing, buckets, collisions, treeify at 8, load factor 0.75, resize) |
| J-17 | How does ConcurrentHashMap work? (CAS + bucket-level locking, no null keys) |
| J-18 | ★ Fail-fast vs fail-safe iterators; `ConcurrentModificationException` |
| J-19 | ★ HashSet internals; TreeMap; LinkedHashMap (how to build an LRU cache) |
| J-20 | What is serialization? `serialVersionUID` |
| J-21 | What is `transient`? |
| J-22 | ★ Generics, type erasure, `? extends` vs `? super` (PECS) |
| J-23 | Types of exceptions: checked vs unchecked vs Error 🔨 P1 |
| J-24 | How do you handle exceptions? (try-with-resources, custom exceptions, don't swallow) 🔨 P1 |
| J-25 | `throw` vs `throws` |
| J-26 | ★ How do you design custom exceptions and map them to HTTP responses? 🔨 P1 |
| J-27 | New features in Java 8 |
| J-28 | Stream API — pros and cons |
| J-29 | Stream vs Collection |
| J-30 | Lambda expressions — pros and cons |
| J-31 | `@FunctionalInterface`; built-ins: Function, Predicate, Supplier, Consumer |
| J-32 | ★ Optional — correct and incorrect usage |
| J-33 | ★ `map` vs `flatMap`; intermediate vs terminal operations; lazy evaluation |
| J-34 | ★ Parallel streams — when they hurt |
| J-35 | ★ Java 11–21 features: `var`, records, text blocks, switch expressions, sealed classes, pattern matching, virtual threads |
| J-36 | ★ Record vs class vs Lombok `@Data` 🔨 P1 (DTOs as records) |
| J-37 | How does garbage collection work? (generations, G1, ZGC, stop-the-world) |
| J-38 | ★ Heap vs stack; can Java leak memory? Types of `OutOfMemoryError` |
| J-39 | ★ JVM vs JRE vs JDK; class loading |
| J-40 | What is ThreadLocal? Why can it leak in thread pools? |
| J-41 | How does optimistic locking work? 🔨 P2 |
| J-42 | What does an exclusive (pessimistic) lock do? 🔨 P7 |
| J-43 | ★ Shallow vs deep copy |
| J-44 | ★ Is Java pass-by-value or pass-by-reference? |

## 2. OOP & SOLID (OOP)

| ID | Question |
|---|---|
| OOP-1 | What is OOP? The 4 pillars: encapsulation, inheritance, polymorphism, abstraction |
| OOP-2 | Encapsulation — example from your code 🔨 P2 (`Order` changes status only through methods) |
| OOP-3 | Compile-time vs runtime polymorphism |
| OOP-4 | Abstraction vs encapsulation |
| OOP-5 | SOLID principles — one example each |
| OOP-6 | ★ Composition vs inheritance — which do you prefer and why? |

## 3. Multithreading & Concurrency (MT)

| ID | Question |
|---|---|
| MT-1 | Process vs thread |
| MT-2 | Thread life cycle (NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED) |
| MT-3 | Ways to create threads; how many threads should you create? (CPU-bound vs IO-bound) |
| MT-4 | Runnable vs Callable |
| MT-5 | What is ExecutorService and why use it? Types of thread pools |
| MT-6 | Future vs CompletableFuture |
| MT-7 | ★ CompletableFuture: `thenApply` vs `thenCompose`, `allOf`, `exceptionally` |
| MT-8 | What is synchronization? synchronized method vs block |
| MT-9 | What is `volatile`? Visibility and happens-before |
| MT-10 | `wait()` / `notify()` / `notifyAll()` |
| MT-11 | `sleep()` vs `wait()` |
| MT-12 | What is `join()`? |
| MT-13 | ★ Deadlock: 4 conditions, how to prevent and detect |
| MT-14 | ★ ReentrantLock vs synchronized; ReadWriteLock |
| MT-15 | ★ Atomic classes and CAS |
| MT-16 | ★ CountDownLatch vs CyclicBarrier vs Semaphore |
| MT-17 | ★ Producer–consumer with BlockingQueue |
| MT-18 | ★ Show a race condition and fix it 🔨 P2 (two buyers, last item) |
| MT-19 | ★ Thread-safe singleton (see DP-6) |
| MT-20 | ★ Virtual threads (Java 21) vs platform threads |
| MT-21 | ★ ThreadPoolExecutor parameters: core size, max size, queue, rejection policy |
| MT-22 | ★ `@Async` in Spring — how it works and pitfalls 🔨 P5 |
| MT-23 | ★ ForkJoinPool and work stealing |
| MT-24 | ★ Why immutable objects are thread-safe |
| MT-25 | ★ Where did you use concurrency in your project? |

## 4. Spring & Spring Boot (SP)

| ID | Question |
|---|---|
| SP-1 | Spring Framework vs Spring Boot |
| SP-2 | Spring Boot Actuator 🔨 P9 |
| SP-3 | What are IoC, DI, AOP? |
| SP-4 | AOP terms: aspect, join point, pointcut, advice; JDK proxy vs CGLIB |
| SP-5 | Types of injection (constructor, setter, field) — which is preferred and why? |
| SP-6 | Bean life cycle |
| SP-7 | What is DispatcherServlet? Main Spring MVC components |
| SP-8 | BeanFactory vs ApplicationContext |
| SP-9 | Bean scopes — which is the default? |
| SP-10 | `@Autowired` vs `@Qualifier` (and `@Primary`) |
| SP-11 | What is `@SpringBootApplication`? How does auto-configuration work? |
| SP-12 | `@Component` vs `@Service` vs `@Repository` |
| SP-13 | `@Controller` vs `@RestController` |
| SP-14 | `@RequestBody` vs `@ResponseBody` |
| SP-15 | `@PathVariable` vs `@RequestParam` |
| SP-16 | `@Transactional`: propagation, isolation, rollback rules, `readOnly`, self-invocation pitfall 🔨 P2 |
| SP-17 | What is a circular dependency? How to fix it? |
| SP-18 | BeanFactory vs FactoryBean |
| SP-19 | `@Async` |
| SP-20 | ★ Profiles; `@ConfigurationProperties` vs `@Value` |
| SP-21 | ★ Filter vs HandlerInterceptor vs AOP aspect |
| SP-22 | ★ `@RestControllerAdvice` / `@ExceptionHandler` 🔨 P1 |
| SP-23 | ★ Bean Validation (`@Valid`, `@NotNull`, custom validator) 🔨 P1 |
| SP-24 | ★ What are starters? |
| SP-25 | ★ `@Scheduled` — what happens with 3 instances? (ShedLock) 🔨 P7 |
| SP-26 | ★ Spring events, `@TransactionalEventListener` |
| SP-27 | ★ What happens when a Spring Boot app starts? |
| SP-28 | ★ RestTemplate vs WebClient vs RestClient |
| SP-29 | ★ Spring MVC vs WebFlux |
| SP-30 | ★ What changed from Spring Boot 2 to 3? (your resume) |
| SP-31 | ★ Why `javax.*` → `jakarta.*`? |
| SP-32 | ★ Spring Security 5 → 6 configuration changes |
| SP-33 | ★ How do you plan a framework migration safely? (how you used Claude Code + tests) |

## 5. REST & HTTP (REST)

| ID | Question |
|---|---|
| REST-1 | HTTP methods |
| REST-2 | HTTP status codes — the main 2xx, 3xx, 4xx, 5xx |
| REST-3 | POST vs PUT vs PATCH |
| REST-4 | RESTful principles |
| REST-5 | ★ Safe vs idempotent methods |
| REST-6 | ★ API versioning options |
| REST-7 | ★ Pagination, filtering, sorting 🔨 P1 |
| REST-8 | ★ 401 vs 403; 400 vs 422; when 409? |
| REST-9 | ★ What is an Idempotency-Key header and how did you implement it? 🔨 P2 |
| REST-10 | ★ REST vs GraphQL vs gRPC |
| REST-11 | ★ How do you document APIs? (OpenAPI / Swagger) |
| REST-12 | ★ How would you rate-limit an API? |

## 6. Hibernate & Spring Data JPA (JPA)

| ID | Question |
|---|---|
| JPA-1 | What is Hibernate / ORM? |
| JPA-2 | JDBC vs JPA vs Hibernate vs Spring Data JPA |
| JPA-3 | Entity states: transient, managed, detached, removed |
| JPA-4 | Persistence context, first-level cache, dirty checking |
| JPA-5 | `save()` vs `saveAndFlush()`; when does flush happen? |
| JPA-6 | Derived queries vs `@Query` vs native queries |
| JPA-7 | Projections / DTO queries |
| JPA-8 | ★ Why Flyway/Liquibase instead of `ddl-auto`? 🔨 P1 |
| JPA-9 | Lazy vs eager loading; defaults per relationship |
| JPA-10 | `LazyInitializationException`; what is open-in-view? |
| JPA-11 | How do you identify and solve the N+1 problem? 🔨 P2 |
| JPA-12 | Cascade types, `orphanRemoval` |
| JPA-13 | Relationship mapping: owning side, `mappedBy` 🔨 P2 (Order ↔ OrderItem) |
| JPA-14 | ★ Second-level cache |
| JPA-15 | Optimistic vs pessimistic locking — how to implement (`@Version`, `@Lock`) 🔨 P2 P7 |
| JPA-16 | ★ How do you handle `OptimisticLockException`? (retry) |
| JPA-17 | ★ Transaction isolation in JPA / Spring |
| JPA-18 | ★ Batch inserts and updates |
| JPA-19 | ★ Query performance checklist (indexes, fetch joins, projections, pagination) |
| JPA-20 | ★ How to implement equals/hashCode for entities |
| JPA-21 | ★ Benefits of `@Transactional(readOnly = true)` |
| JPA-22 | ★ Pitfalls: bidirectional `toString` loops, huge collections, `ddl-auto` in prod |

## 7. Databases & SQL (DB)

| ID | Question |
|---|---|
| DB-1 | ACID |
| DB-2 | Isolation levels and anomalies (dirty, non-repeatable, phantom reads) |
| DB-3 | How do indexes work (B-tree)? Cost of indexes |
| DB-4 | Composite index — why column order matters |
| DB-5 | Clustered vs non-clustered index |
| DB-6 | How do you find and fix a slow query? (`EXPLAIN ANALYZE`) |
| DB-7 | Normalization (1NF–3NF); when to denormalize |
| DB-8 | Types of joins |
| DB-9 | WHERE vs HAVING |
| DB-10 | UNION vs UNION ALL |
| DB-11 | DELETE vs TRUNCATE vs DROP |
| DB-12 | Primary key vs unique key vs foreign key |
| DB-13 | ★ Database deadlocks — cause and prevention |
| DB-14 | ★ `SELECT ... FOR UPDATE` and `SKIP LOCKED` 🔨 P4 (outbox poller) P7 |
| DB-15 | SQL vs NoSQL — when to use each |
| DB-16 | NoSQL types: document, key-value, wide-column, graph |
| DB-17 | CAP theorem |
| DB-18 | ★ Replication and read replicas |
| DB-19 | ★ Sharding vs partitioning |
| DB-20 | ★ Connection pooling (HikariCP) |

### SQL to write (practise on paper)

Assume `employees(id, name, salary, dept_id, manager_id)`, `customers(id, name)`,
`orders(id, customer_id, total, created_at)`.

| ID | Task | Answer |
|---|---|---|
| DB-21 | Second highest salary | `SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);` |
| DB-22 | Top 3 salaries per department | `SELECT * FROM (SELECT e.*, DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) r FROM employees e) t WHERE r <= 3;` |
| DB-23 | Find duplicate names | `SELECT name, COUNT(*) FROM employees GROUP BY name HAVING COUNT(*) > 1;` |
| DB-24 | Employees earning more than their manager | `SELECT e.name FROM employees e JOIN employees m ON e.manager_id = m.id WHERE e.salary > m.salary;` |
| DB-25 | Customers with no orders | `SELECT c.* FROM customers c LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL;` |
| DB-26 | Revenue per day, last 30 days | `SELECT DATE(created_at) d, SUM(total) FROM orders WHERE created_at >= NOW() - INTERVAL '30 days' GROUP BY d ORDER BY d;` |
| DB-27 | Running total of revenue | `SELECT created_at, total, SUM(total) OVER (ORDER BY created_at) AS running FROM orders;` |
| DB-28 | Delete duplicates, keep lowest id | `DELETE FROM employees a USING employees b WHERE a.name = b.name AND a.id > b.id;` |
| DB-29 | ★ 🔨 P7 Completed payments with no ledger entry | `SELECT p.id FROM payments.payments p LEFT JOIN ledger.journal_entries j ON j.reference_type = 'PAYMENT' AND j.reference_id = p.id WHERE p.status = 'COMPLETED' AND j.id IS NULL;` |
| DB-30 | ★ 🔨 Top 5 products by quantity sold | `SELECT product_id, SUM(quantity) q FROM orders.order_items GROUP BY product_id ORDER BY q DESC LIMIT 5;` |

## 8. Domain-Driven Design (DDD) 🔨 whole project

| ID | Question |
|---|---|
| DDD-1 | What is DDD and why use it? |
| DDD-2 | What is a bounded context? Name yours |
| DDD-3 | Ubiquitous language — example |
| DDD-4 | Entity vs value object (`Order` vs `Money`) |
| DDD-5 | Aggregate and aggregate root — rules (one transaction per aggregate, reference by ID) |
| DDD-6 | Domain event — naming, contents |
| DDD-7 | Repository in DDD vs DAO |
| DDD-8 | Domain service vs application service |
| DDD-9 | Anti-corruption layer |
| DDD-10 | Context map — how do your modules depend on each other? |
| DDD-11 | Modular monolith vs microservices — how DDD helps either |
| DDD-12 | How did you apply DDD in your project? (your 2-minute answer) |

## 9. Kafka & Event-Driven Architecture (K) 🔨 P4–P6

| ID | Question |
|---|---|
| K-1 | What is Kafka? Typical use cases |
| K-2 | Topic, partition, offset, broker |
| K-3 | Producer, consumer, consumer group |
| K-4 | How does Kafka guarantee ordering? (key → same partition) |
| K-5 | What is rebalancing? |
| K-6 | Auto vs manual offset commit |
| K-7 | At-most-once vs at-least-once vs exactly-once |
| K-8 | Idempotent producer; `acks=all`; `min.insync.replicas` |
| K-9 | Kafka transactions / exactly-once — limits |
| K-10 | Replication factor, leader, ISR |
| K-11 | KRaft vs ZooKeeper |
| K-12 | Retry strategies (blocking vs non-blocking retry topics) |
| K-13 | What is a DLQ? How do you replay it? (your resume) |
| K-14 | What is a poison message? |
| K-15 | Consumer lag — how to monitor and fix |
| K-16 | Transactional outbox pattern — what problem does it solve? |
| K-17 | Idempotent consumer — how? (your resume) |
| K-18 | Kafka vs RabbitMQ |
| K-19 | Schema evolution (Avro / JSON schema, schema registry) |
| K-20 | Event-driven architecture — pros and cons |

## 10. Caching & Redis (RED) 🔨 P3

| ID | Question |
|---|---|
| RED-1 | What is Redis and why is it fast? |
| RED-2 | Redis data types (string, hash, list, set, sorted set, stream) |
| RED-3 | TTL and eviction policies (LRU, LFU) |
| RED-4 | Persistence: RDB vs AOF |
| RED-5 | Cache-aside vs write-through vs write-behind |
| RED-6 | Cache invalidation strategies |
| RED-7 | Cache stampede, penetration, avalanche — and fixes |
| RED-8 | Distributed lock with Redis (`SET NX PX`, Redisson) |
| RED-9 | Redis Sentinel vs Cluster |
| RED-10 | Spring Cache: `@Cacheable`, `@CachePut`, `@CacheEvict` |
| RED-11 | What should you NOT cache? |
| RED-12 | Redis vs Memcached |

## 11. Spring Security, OAuth2, JWT, RBAC (SEC) 🔨 P8

| ID | Question |
|---|---|
| SEC-1 | Authentication vs authorization |
| SEC-2 | How do you implement security in a Spring Boot app? |
| SEC-3 | How do you configure Spring Security? (`SecurityFilterChain` bean) |
| SEC-4 | Core components: filter chain, AuthenticationManager, ProviderManager, AuthenticationProvider, UserDetailsService, SecurityContextHolder |
| SEC-5 | Role of AuthenticationManager / ProviderManager |
| SEC-6 | Several authentication methods — how to implement? ProviderManager loops through providers — how to speed it up? (`supports()`, separate filter chains per path) |
| SEC-7 | What is UserDetailsService? How to define custom user details? |
| SEC-8 | What is SecurityContext / SecurityContextHolder and why is it needed? |
| SEC-9 | How do you add a custom filter? (`addFilterBefore`) |
| SEC-10 | How do you verify roles? URL rules vs `@PreAuthorize` |
| SEC-11 | How do you restrict access to methods? (`@EnableMethodSecurity`) |
| SEC-12 | How do you secure REST APIs? |
| SEC-13 | Where and how do you store passwords? (BCrypt/Argon2, never plain text) |
| SEC-14 | What is a JWT? Structure (header.payload.signature) |
| SEC-15 | How does JWT authentication work end to end? |
| SEC-16 | ★ How does a resource server validate a JWT? (issuer, JWKS public key, expiry) |
| SEC-17 | ★ Access token vs refresh token |
| SEC-18 | ★ JWT vs server sessions; how to revoke a JWT |
| SEC-19 | What is OAuth2? Roles: resource owner, client, authorization server, resource server |
| SEC-20 | ★ OAuth2 flows: authorization code + PKCE, client credentials |
| SEC-21 | ★ OAuth2 vs OpenID Connect |
| SEC-22 | How do you integrate OAuth2 with Spring Security? (Keycloak) |
| SEC-23 | ★ RBAC vs ABAC |
| SEC-24 | ★ CSRF — why can stateless JWT APIs disable it? |
| SEC-25 | ★ CORS |
| SEC-26 | ★ Service-to-service security (client credentials, mTLS) |
| SEC-27 | ★ How do you secure Actuator endpoints? |
| SEC-28 | ★ OWASP top risks: SQL injection, XSS, broken access control |
| SEC-29 | ★ How do you make sure a user only sees their own orders? 🔨 P8 |
| SEC-30 | ★ How do you test secured endpoints? |

## 12. Testing (T) 🔨 every part

| ID | Question |
|---|---|
| T-1 | Unit testing vs integration testing |
| T-2 | What tools do you use? (JUnit 5, Mockito, AssertJ, Testcontainers, MockMvc) |
| T-3 | What is a mock? |
| T-4 | What is a spy? Mock vs spy vs stub |
| T-5 | `doAnswer` vs `thenReturn` / `doReturn` |
| T-6 | ★ `verify()` and `ArgumentCaptor` |
| T-7 | `@ParameterizedTest` — how to use (`@CsvSource`, `@MethodSource`) |
| T-8 | What is TDD? Red–green–refactor |
| T-9 | How do you test a backend API? (MockMvc, RestAssured) |
| T-10 | How do you write clean tests? (Arrange–Act–Assert, naming, one behavior per test) |
| T-11 | ★ `@SpringBootTest` vs test slices (`@WebMvcTest`, `@DataJpaTest`) |
| T-12 | ★ `@MockitoBean` (`@MockBean` before Boot 3.4) vs `@Mock` |
| T-13 | ★ Testcontainers — why not H2? |
| T-14 | ★ How do you test Kafka consumers/producers? |
| T-15 | ★ How do you test concurrency? (two buyers, last item) 🔨 P2 |
| T-16 | ★ Test pyramid |
| T-17 | ★ Code coverage — what's a good number and why it's not enough |
| T-18 | ★ Contract testing (Spring Cloud Contract, Pact) 📖 |
| T-19 | ★ Flaky tests — causes and fixes |
| T-20 | How do you test an application without code? (Postman, manual/exploratory, black-box) |
| T-21 | ★ Load testing — what did you measure? (k6: req/s, p95) 🔨 P10 |
| T-22 | ★ Testing secured endpoints (`@WithMockUser`, `jwt()`) 🔨 P8 |
| T-23 | ★ Test data management (builders, fixtures, cleaning DB between tests) |
| T-24 | What tests did you write in your last project? |
| T-25 | Your testing experience overall |

## 13. Microservices & System Architecture (MS)

| ID | Question |
|---|---|
| MS-1 | Monolith vs microservices — pros and cons |
| MS-2 | ★ What is a modular monolith? Why did you choose it? 🔨 |
| MS-3 | ★ How do you decompose a system into services? |
| MS-4 | Sync (REST/gRPC) vs async (events) communication |
| MS-5 | ★ Saga: choreography vs orchestration 🔨 P4 |
| MS-6 | ★ Why avoid two-phase commit (2PC)? |
| MS-7 | ★ How do you handle distributed transactions? |
| MS-8 | ★ Eventual consistency — how do you explain it to the business? |
| MS-9 | ★ Database per service |
| MS-10 | Circuit breaker |
| MS-11 | ★ Timeouts, retries with backoff, bulkhead |
| MS-12 | ★ Idempotency across services |
| MS-13 | API Gateway |
| MS-14 | Service discovery |
| MS-15 | ★ Centralized configuration |
| MS-16 | ★ Distributed tracing |
| MS-17 | ★ Security between services |
| MS-18 | ★ Containers and Kubernetes basics |
| MS-19 | ★ Testing microservices |
| MS-20 | ★ When should you NOT use microservices? |

## 14. Spring Cloud (CLOUD) 📖

| ID | Question |
|---|---|
| CLOUD-1 | What is service discovery and how does Eureka handle it? |
| CLOUD-2 | Why an API Gateway? What is Spring Cloud Gateway? |
| CLOUD-3 | How does Spring Cloud Config Server work? Refreshing properties without restart (`@RefreshScope`, Bus) |
| CLOUD-4 | Client-side load balancing and OpenFeign |
| CLOUD-5 | ★ Resilience4j: circuit breaker, retry, rate limiter, bulkhead |
| CLOUD-6 | ★ Micrometer Tracing (replaced Sleuth in Boot 3) |
| CLOUD-7 | ★ Spring Cloud Stream |
| CLOUD-8 | ★ On Kubernetes, what replaces Eureka and Config Server? |

## 15. Design Patterns (DP)

| ID | Question |
|---|---|
| DP-1 | What design patterns have you used? |
| DP-2 | ★ Where are they in your project? (Strategy: notification channels; Observer: domain events; Builder: DTOs/Order; Factory; Proxy: Spring AOP/`@Transactional`) |
| DP-3 | What is the Singleton pattern? |
| DP-4 | Create a singleton: eager and lazy initialization (code) |
| DP-5 | Is Singleton thread-safe? |
| DP-6 | Make it thread-safe (synchronized, double-checked locking + volatile, holder class, enum) |
| DP-7 | Prevent breaking Singleton via reflection, serialization (`readResolve`), cloning |
| DP-8 | Factory pattern — why use factories? Where in your app? |
| DP-9 | Factory pattern — code example |
| DP-10 | Factory vs Abstract Factory |
| DP-11 | Builder pattern — code example |
| DP-12 | API Gateway pattern |
| DP-13 | Circuit Breaker pattern |
| DP-14 | Observer pattern (relation to Kafka / Spring events) |
| DP-15 | Proxy pattern (how Spring uses it) |
| DP-16 | ★ Strategy pattern 🔨 P5 |
| DP-17 | Chain of Responsibility (Spring Security filter chain) |
| DP-18 | ★ Template Method, Adapter, Decorator — one example each |

## 16. Payments Domain (PAY) ★ — your resume, expect deep follow-ups

| ID | Question |
|---|---|
| PAY-1 | Why never use `double` for money? |
| PAY-2 | How do you make a payment API idempotent? |
| PAY-3 | How do you prevent a double charge? |
| PAY-4 | Two requests spend the same wallet balance at once — what happens? 🔨 P4 |
| PAY-5 | At-least-once delivery + idempotent consumer 🔨 P4 |
| PAY-6 | Why the transactional outbox? 🔨 P4 |
| PAY-7 | Walk through the checkout → payment saga 🔨 P4 |
| PAY-8 | Payment succeeded but the order update failed — what now? |
| PAY-9 | Payment states and transitions |
| PAY-10 | What is double-entry bookkeeping? 🔨 P5 |
| PAY-11 | Why is a ledger append-only? |
| PAY-12 | How do you correct a wrong ledger entry? (reversal) |
| PAY-13 | Currency and rounding |
| PAY-14 | Audit trail |
| PAY-15 | How did you design partial refunds? 🔨 P7 |
| PAY-16 | How do you prevent over-refunding? 🔨 P7 |
| PAY-17 | What is reconciliation and how did you implement it? 🔨 P7 |
| PAY-18 | What do you do when reconciliation finds a mismatch? |
| PAY-19 | PCI basics: never store card numbers, tokenization |
| PAY-20 | Payment provider webhooks: signature verification, duplicates, ordering |

## 17. Observability (OBS) 🔨 P9

| ID | Question |
|---|---|
| OBS-1 | Metrics vs logs vs traces |
| OBS-2 | What is p95 / p99 latency and why not average? |
| OBS-3 | Micrometer, Prometheus, Grafana — how do they fit together? |
| OBS-4 | What business metrics did you add? |
| OBS-5 | Correlation / trace IDs with MDC |
| OBS-6 | SLI vs SLO vs SLA |
| OBS-7 | How do you set alerts that aren't noisy? |
| OBS-8 | How did you debug a production issue? (story) |

## 18. Docker, CI/CD, Deployment (OPS)

| ID | Question |
|---|---|
| OPS-1 | ★ Image vs container |
| OPS-2 | ★ Write a Dockerfile for a Spring Boot app |
| OPS-3 | ★ Multi-stage builds; layer caching |
| OPS-4 | ★ Docker Compose — what is it for? 🔨 P0 |
| OPS-5 | ★ Volumes and networks |
| OPS-6 | ★ Kubernetes: pod, deployment, service, configmap, secret |
| OPS-7 | ★ Liveness vs readiness probes |
| OPS-8 | ★ How do you pass config and secrets to a container? |
| OPS-9 | What is your CI/CD pipeline? 🔨 P10 |
| OPS-10 | ★ Continuous integration vs delivery vs deployment |
| OPS-11 | ★ Jira → branch → PR → CI → deploy: walk through it |
| OPS-12 | ★ Blue-green vs canary vs rolling deployment |
| OPS-13 | ★ How do you roll back? (including DB migrations) |
| OPS-14 | ★ Environments: dev, staging, prod |
| OPS-15 | ★ Where do secrets live in CI? |
| OPS-16 | ★ What quality gates run in your pipeline? (tests, coverage, static analysis) |

## 19. Git & GitHub (GIT)

| ID | Question |
|---|---|
| GIT-1 | Git merge strategies (merge commit, squash, rebase) |
| GIT-2 | `git fetch` vs `git pull` |
| GIT-3 | `git pull` vs `git pull --rebase` |
| GIT-4 | `git add` vs `git commit` |
| GIT-5 | `git stash` |
| GIT-6 | ★ Merge vs rebase — when to use which |
| GIT-7 | ★ `git reset` vs `git revert` |
| GIT-8 | ★ `git cherry-pick` |
| GIT-9 | ★ How do you resolve a merge conflict? |
| GIT-10 | ★ Branching strategies: GitFlow vs trunk-based |

## 20. System Design (SD)

Answer framework: **requirements → estimates → API → data model → high-level design → deep dive →
bottlenecks & trade-offs.**

| ID | Question |
|---|---|
| SD-1 | ★ Design an e-commerce checkout (use your project!) 🔨 |
| SD-2 | ★ Design a payment system / wallet |
| SD-3 | ★ Design a URL shortener |
| SD-4 | ★ Design a rate limiter (token bucket, sliding window) |
| SD-5 | ★ Add a caching layer — where and how? |
| SD-6 | ★ Design a notification system |
| SD-7 | ★ How do you scale reads? Writes? |
| SD-8 | ★ How do you scale a database? (indexes → replicas → partitioning → sharding) |
| SD-9 | ★ Design an idempotent API |
| SD-10 | ★ Load balancers: L4 vs L7, algorithms |
| SD-11 | ★ Strong vs eventual consistency — where did you choose each? |
| SD-12 | ★ Back-of-the-envelope estimation (QPS, storage) |

## 21. Behavioral (BQ)

Use **STAR**: Situation → Task → Action (most time here, say "I") → Result (numbers if possible).
Prepare 5–6 stories and reuse them across questions.

| ID | Question |
|---|---|
| BQ-1 | Introduce yourself and your project (2 minutes) |
| BQ-2 | The most challenging problem you solved recently |
| BQ-3 | What are your responsibilities? |
| BQ-4 | What is your team size and process? (Scrum, sprints, Jira) |
| BQ-5 | Strengths and weaknesses |
| BQ-6 | Why do you want to change your current role? |
| BQ-7 | Where do you see yourself in five years? |
| BQ-8 | How do you keep improving your Java, SQL, and Spring skills? |
| BQ-9 | ★ Tell me about a production incident you handled |
| BQ-10 | ★ A disagreement with a teammate or manager — what happened? |
| BQ-11 | ★ A time you missed a deadline or made a mistake |
| BQ-12 | ★ A time you improved performance (numbers) |
| BQ-13 | ★ How do you handle unclear requirements? |
| BQ-14 | ★ A time you mentored someone or led a feature |
| BQ-15 | ★ How do you use AI tools in development? (Boot 2→3 migration with Claude Code — and how you verified it) |
| BQ-16 | ★ How do you prioritize when everything is urgent? |
| BQ-17 | ★ Questions to ask the interviewer (team, on-call, tech stack, what success looks like in 6 months) |

**Stories to prepare from your resume:**
1. Refunds module (design + over-refund protection)
2. Kafka retry/DLQ (a failure you made recoverable)
3. Idempotency + reconciliation (a money bug you prevented or found)
4. Spring Boot 2→3 migration with AI assistance (~60% faster)
5. A conflict or tough trade-off
6. A mistake and what you changed afterwards
