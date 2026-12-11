# 03 — Learning Roadmap: Build Part by Part, Study Part by Part

How to use this file:
1. Do **one part at a time**: build the checklist, then study the concepts listed for that part.
2. Each part links to questions in [04 — Interview Questions](04-interview-questions.md) by ID (e.g. `SP-16`).
3. When a part is done, practise saying its **"Interview story"** out loud (1–2 minutes).
4. Parts marked 📖 are **read-only**: the project does not build them, but interviewers ask about them.

Resume link: every part maps to something on your resume (payments, refunds, Kafka retry/DLQ,
idempotency, reconciliation, Spring Boot 2→3 migration, testing).

---

## Project at a glance

```
ecommerce-platform/
├── pom.xml                 ← parent POM (Java 21, Spring Boot 3, dependency versions)
├── app/                    ← @SpringBootApplication, application.yml, wires all modules
├── shared/                 ← Money, event envelope, outbox publisher, error handling
├── catalog/                ← products, prices, stock          (Postgres schema: catalog)
├── cart/                   ← shopping cart                     (Redis only)
├── orders/                 ← checkout, order lifecycle         (schema: orders)
├── payments/               ← wallets, payments, top-ups        (schema: payments)
├── refunds/                ← refunds                           (schema: refunds)
├── ledger/                 ← double-entry journal              (schema: ledger)
├── notifications/          ← email + in-app                    (schema: notifications)
├── reconciliation/         ← scheduled money checks            (schema: reconciliation)
├── docs/                   ← these documents
├── docker-compose.yml      ← postgres, redis, kafka, keycloak, mailhog, prometheus, grafana
└── .github/workflows/ci.yml
```

Inside every module (example: orders):
```
orders/src/main/java/com/shop/orders/
├── api/            ← OrdersApi interface + DTOs (the ONLY thing other modules may use)
├── domain/         ← Order, OrderItem, OrderStatus — pure Java, business rules
├── application/    ← PlaceOrderService, event handlers (use cases, @Transactional)
├── infrastructure/ ← JPA repositories, Kafka producers/consumers
└── web/            ← REST controllers, request/response DTOs
orders/src/main/resources/db/migration/orders/V1__create_orders.sql
```

Full design: [01 — Domain design](01-domain-design.md) · Full SQL: [02 — Data model](02-data-model.md)

### Schemas and tables (summary)

| Schema | Tables | Key constraint you will talk about |
|---|---|---|
| `catalog` | `products` | `CHECK (stock >= 0)`, `version` for optimistic lock |
| `orders` | `orders`, `order_items`, `outbox` | `UNIQUE (user_id, idempotency_key)`; items snapshot price/name |
| `payments` | `wallets`, `payments`, `top_ups`, `processed_events`, `outbox` | `CHECK (balance_amount >= 0)`, `UNIQUE (order_id)` |
| `refunds` | `refunds`, `outbox` | sum of refunds ≤ payment amount (row lock) |
| `ledger` | `journal_entries`, `ledger_lines` | `UNIQUE (reference_type, reference_id)`; debits = credits |
| `notifications` | `notifications` | `UNIQUE (event_id, channel)` |
| `reconciliation` | `reconciliation_runs`, `reconciliation_issues` | — |
| Redis | `cart:{userId}` (hash, 7-day TTL), `product:{id}` (10 min) | — |

```mermaid
erDiagram
    PRODUCTS ||--o{ ORDER_ITEMS : "snapshot of (by product_id)"
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS ||--o| PAYMENTS : "paid by (order_id)"
    WALLETS ||--o{ PAYMENTS : debits
    WALLETS ||--o{ TOP_UPS : credits
    PAYMENTS ||--o{ REFUNDS : "refunded by"
    JOURNAL_ENTRIES ||--|{ LEDGER_LINES : "has (debit/credit)"
```
(Across modules these are **IDs only**, not JPA relations — rule 2 of DDD in doc 01.)

---

## Part 0 — Setup: Git, Maven multi-module, Docker Compose

**Build**
- [ ] `git init`, `.gitignore`, push to GitHub (`gh repo create`)
- [ ] Parent `pom.xml` + modules `app`, `shared`, `catalog`, `orders`
- [ ] `docker-compose.yml` with `postgres:16`
- [ ] App starts and connects to Postgres (`mvn spring-boot:run`)

**Study**
- Maven lifecycle (`clean`, `compile`, `test`, `package`, `verify`, `install`), parent POM, `dependencyManagement`
- Docker image vs container, ports, volumes, how compose services talk by service name
- Git basics: add/commit/push, branches, merge vs rebase

**Questions:** `GIT-1…10`, `OPS-1…8`, `SP-1`, `SP-11`

**Interview story:** "I structured it as a Maven multi-module modular monolith, one module per bounded
context, so boundaries are enforced at compile time. Local infra runs with Docker Compose."

---

## Part 1 — Catalog module (your first full REST module)

**Build**
- [ ] Flyway `V1__create_catalog.sql` (schema `catalog`, table `products`)
- [ ] `Product` entity, `ProductRepository` (Spring Data JPA)
- [ ] `ProductService`, `ProductController`: `GET /products` (paged), `GET /products/{id}`, `POST /admin/products`
- [ ] Request DTO + Bean Validation (`@Valid`, `@NotBlank`, `@Positive`)
- [ ] Global error handling with `@RestControllerAdvice` → consistent error JSON (`ProblemDetail`)
- [ ] Tests: unit test (Mockito) for service, `@WebMvcTest` for controller, `@DataJpaTest` + Testcontainers for repository

**Study**
- IoC / DI, beans, bean scopes, bean life cycle, `@Component` vs `@Service` vs `@Repository`
- `@SpringBootApplication`, auto-configuration, starters, profiles, `application.yml`
- REST principles, HTTP methods, status codes, `@PathVariable` vs `@RequestParam`, `@RequestBody`
- JPA entity, repository, pagination, Flyway migrations
- Exceptions: checked vs unchecked, how `@ControllerAdvice` works
- Unit vs integration tests, mocks, Testcontainers

**Questions:** `SP-1…19`, `REST-1…12`, `JPA-1…8`, `J-23…26`, `T-1…12`, `OOP-1…6`

**Interview story:** "Each module exposes REST endpoints with DTOs and validation; errors go through one
`@RestControllerAdvice` returning RFC 7807 problem details. Repositories are tested against a real
Postgres via Testcontainers, not H2, so SQL behaves like production."

---

## Part 2 — Orders + checkout (DDD aggregate, transactions, concurrency)

**Build**
- [ ] Flyway: `orders`, `order_items`
- [ ] `Order` aggregate root + `OrderItem`, `OrderStatus` enum with allowed transitions
- [ ] `CatalogApi` interface in `catalog/api` (`reserveStock`, `releaseStock`); Orders calls it, never catalog tables
- [ ] Atomic stock update: `UPDATE ... SET stock = stock - :qty WHERE id = :id AND stock >= :qty`
- [ ] `POST /orders` with `Idempotency-Key` header → unique `(user_id, idempotency_key)`
- [ ] `@Version` on `Order` (optimistic locking)
- [ ] Fix N+1 when listing orders with items (`JOIN FETCH` or `@EntityGraph`)
- [ ] Test: two threads buying the last item → only one succeeds

**Study**
- DDD: aggregate, entity vs value object, invariants, ubiquitous language, bounded context
- `@Transactional`: propagation, isolation, rollback rules, self-invocation pitfall
- Optimistic vs pessimistic locking; race conditions; idempotency
- ACID, isolation levels and anomalies (dirty/non-repeatable/phantom reads)
- N+1 problem, lazy vs eager loading, `LazyInitializationException`
- Builder / Factory patterns for creating an `Order`

**Questions:** `DDD-1…12`, `SP-16`, `JPA-9…22`, `DB-1…14`, `J-41…42`, `DP-8…11`, `PAY-1…4`, `MT-18`, `T-15`

**Interview story:** "Checkout reserves stock with a conditional UPDATE so two buyers can't get the last
item, and saves the order in the same local transaction. Clients retry safely because of the
idempotency key with a unique constraint — the database, not the code, is the final guard."

---

## Part 3 — Redis: cart + product cache

**Build**
- [ ] Redis in compose; cart stored as hash `cart:{userId}` with 7-day TTL
- [ ] `GET/POST/DELETE /cart` endpoints
- [ ] `@Cacheable("product")` on product lookup, `@CacheEvict` on update, 10-min TTL
- [ ] Measure: response time before/after cache

**Study**
- Redis data types, TTL, eviction policies, persistence (RDB/AOF)
- Cache-aside vs write-through vs write-behind; cache invalidation
- Cache stampede, penetration, avalanche; distributed lock basics
- Spring Cache abstraction, proxy-based AOP (why `@Cacheable` fails on self-calls)

**Questions:** `RED-1…12`, `SP-3…4`, `SD-5`

**Interview story:** "Cart lives only in Redis with a TTL since it's temporary. Product reads use
cache-aside with eviction on update; I measured p95 before and after."

---

## Part 4 — Payments, wallets, Kafka events (outbox + idempotent consumer)

**Build**
- [ ] Kafka (KRaft) in compose; topics `orders`, `payments`, `wallets`
- [ ] `payments` schema: `wallets`, `payments`, `top_ups`, `processed_events`, `outbox`
- [ ] Transactional outbox: save business row + outbox row in one transaction; poller publishes
- [ ] Payments consumes `OrderCreated` → atomic wallet debit → `PaymentCompleted` / `PaymentFailed`
- [ ] Orders consumes payment events → `CONFIRMED`, or `CANCELLED` + release stock (saga compensation)
- [ ] Idempotent consumer: `processed_events` + unique `payments.order_id`
- [ ] Message key = `orderId` (ordering per order)

**Study**
- Kafka: topic, partition, offset, consumer group, rebalancing, key → ordering
- Delivery semantics: at-most / at-least / exactly-once; idempotent producer
- Dual-write problem → transactional outbox; idempotent consumer
- Saga: choreography vs orchestration; compensation; why not 2PC
- Event-driven architecture pros/cons; eventual consistency

**Questions:** `K-1…20`, `MS-5…9`, `PAY-5…9`, `DP-14`

**Interview story (your resume):** "Kafka is at-least-once, so every consumer is idempotent: a
processed-events table plus unique constraints mean a redelivered `OrderCreated` can't double-charge.
Publishing goes through a transactional outbox, so we never commit a payment without its event."

---

## Part 5 — Ledger + Notifications

**Build**
- [ ] `ledger`: `journal_entries` + `ledger_lines`, every entry balanced (sum debits = sum credits)
- [ ] Ledger consumes `PaymentCompleted`, `WalletToppedUp`, `RefundCompleted`
- [ ] `notifications` consumes events → email via MailHog + in-app list; `UNIQUE (event_id, channel)`
- [ ] Strategy pattern: `NotificationChannel` interface → `EmailChannel`, `InAppChannel`

**Study**
- Double-entry bookkeeping, immutable records (never UPDATE money history, add a reversing entry)
- Strategy, Observer patterns; `@Async`, thread pools, `ExecutorService`

**Questions:** `PAY-10…14`, `DP-1…2`, `DP-16…18`, `MT-1…25`

**Interview story:** "Every money movement creates a balanced journal entry; the ledger is append-only,
so corrections are new reversing entries. That's what reconciliation checks against."

---

## Part 6 — Retry topics, DLQ, replay (your resume)

**Build**
- [ ] `@RetryableTopic` with exponential backoff → `<topic>.retry-N` → `<topic>.dlq`
- [ ] Non-retryable exceptions (validation errors) go straight to DLQ
- [ ] `POST /admin/dlq/replay` re-publishes DLQ messages
- [ ] Test: consumer throws → message ends in DLQ → replay succeeds

**Study**
- Transient vs permanent failures; poison messages; backoff + jitter
- Blocking vs non-blocking retries (ordering trade-off)
- Monitoring DLQ size, consumer lag

**Questions:** `K-12…20`, `MS-10…12`

**Interview story:** "Transient failures retry on separate retry topics with exponential backoff so
the main topic keeps flowing; permanent failures go to a DLQ with an alert, and we replay after fixing."

---

## Part 7 — Refunds + Reconciliation (your resume)

**Build**
- [ ] `refunds` module: `POST /admin/refunds` with `Idempotency-Key`; partial + full refunds
- [ ] Pessimistic lock on the payment row (`SELECT ... FOR UPDATE` / `@Lock(PESSIMISTIC_WRITE)`); check sum(refunds) + new ≤ paid
- [ ] Credit wallet via `PaymentsApi`; publish `RefundCompleted`; Orders → `PARTIALLY_REFUNDED` / `REFUNDED`
- [ ] Reconciliation `@Scheduled` job: compare payments/refunds vs ledger, store issues
- [ ] ShedLock (or DB lock) so only one instance runs the job

**Study**
- Pessimistic vs optimistic lock — when each fits; deadlocks
- Scheduling, distributed job locking
- Writing comparison SQL (LEFT JOIN … WHERE x IS NULL, GROUP BY / HAVING)

**Questions:** `JPA-15…18`, `DB-15…30`, `PAY-15…20`

**Interview story:** "Refunds lock the payment row so two admins can't over-refund concurrently. A
nightly reconciliation job compares payments and refunds against the ledger and flags mismatches."

---

## Part 8 — Security with Keycloak (OAuth2 + JWT + roles)

**Build**
- [ ] Keycloak in compose, realm, roles `CUSTOMER`, `ADMIN`, a test user
- [ ] App = OAuth2 resource server (`issuer-uri`), `SecurityFilterChain` with role rules
- [ ] `@PreAuthorize("hasRole('ADMIN')")` on admin endpoints
- [ ] `userId` from `jwt.getSubject()`; users only see their own orders
- [ ] Tests with `@WithMockUser` / `jwt()` request post-processor

**Study**
- Authentication vs authorization; filter chain; `SecurityContextHolder`
- JWT structure, signature, expiry, refresh tokens; OAuth2 flows (auth code + PKCE, client credentials)
- Password hashing (BCrypt) — Keycloak does this for us, but know how
- CORS, CSRF (why disabled for stateless APIs)

**Questions:** `SEC-1…30`

**Interview story:** "Identity is delegated to Keycloak; the app only validates JWTs as a resource
server. Roles map to authorities and are enforced in the filter chain and with method security."

---

## Part 9 — Observability

**Build**
- [ ] Actuator health/metrics, Micrometer → Prometheus → Grafana dashboard
- [ ] Custom metrics: orders created, payments failed, DLQ size
- [ ] Structured JSON logs with a correlation/trace ID (MDC)

**Study**
- Metrics vs logs vs traces; p50/p95/p99; SLI/SLO; alerting
- Distributed tracing (OpenTelemetry, trace propagation through Kafka headers)

**Questions:** `OBS-1…8`, `SP-2`

---

## Part 10 — Testing, load testing, CI

**Build**
- [ ] Integration tests for full checkout with Testcontainers (Postgres + Kafka + Redis)
- [ ] k6 script for checkout; record req/s and p95 before/after an optimization
- [ ] GitHub Actions: `mvn -B verify` on every PR; Docker image build

**Study**
- Test pyramid, TDD, mocks vs spies vs stubs, `@ParameterizedTest`
- CI/CD pipeline stages; blue-green / canary deployment

**Questions:** `T-1…25`, `OPS-9…16`

**Interview story:** "CI runs unit and Testcontainers integration tests on every PR. I load-tested
checkout with k6 and used the numbers to justify the cache and index changes."

---

## Part 11 📖 — Spring Boot 2 → 3 migration (your resume, talk only)

What changed and what you did:
- Java 17 minimum (we use 21); `javax.*` → `jakarta.*`
- Spring Security 6: `WebSecurityConfigurerAdapter` removed → `SecurityFilterChain` bean; `authorizeRequests` → `authorizeHttpRequests`
- Hibernate 6 (query/type changes), Micrometer Observation API, `ProblemDetail` support
- Approach: upgrade to latest 2.7 first, fix deprecations, run tests, then move to 3.x; Claude Code did the mechanical changes, tests proved behavior stayed the same

**Questions:** `SP-30…33`

---

## Part 12 📖 — Microservices & Spring Cloud (read only)

The project is a modular monolith; know how you **would** split it:
- Replace `CatalogApi` in-process call with an HTTP client (OpenFeign) — same interface
- Checkout's local transaction becomes a saga step (`StockReserved` / `StockReservationFailed`)
- API Gateway (Spring Cloud Gateway), service discovery (Eureka / Kubernetes DNS), config server,
  circuit breaker (Resilience4j), distributed tracing

**Questions:** `MS-1…20`, `CLOUD-1…8`, `SD-1…12`

---

## Progress tracker

| Part | Built | Studied | Story practised |
|---|---|---|---|
| 0 Setup | ☐ | ☐ | ☐ |
| 1 Catalog | ☐ | ☐ | ☐ |
| 2 Orders | ☐ | ☐ | ☐ |
| 3 Redis | ☐ | ☐ | ☐ |
| 4 Payments + Kafka | ☐ | ☐ | ☐ |
| 5 Ledger + Notifications | ☐ | ☐ | ☐ |
| 6 Retry / DLQ | ☐ | ☐ | ☐ |
| 7 Refunds + Reconciliation | ☐ | ☐ | ☐ |
| 8 Security | ☐ | ☐ | ☐ |
| 9 Observability | ☐ | ☐ | ☐ |
| 10 Testing / CI | ☐ | ☐ | ☐ |
| 11 📖 Boot 3 migration | — | ☐ | ☐ |
| 12 📖 Microservices | — | ☐ | ☐ |
