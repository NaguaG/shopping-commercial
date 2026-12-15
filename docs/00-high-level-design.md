# 00 — High-Level Design

This page is the one-page overview of the system: what it does, how it is put together, and why.
The detailed design lives in the other docs:

- [01 — Domain design](01-domain-design.md): bounded contexts, events, order state machine
- [02 — Data model](02-data-model.md): schemas, tables and SQL per module
- [03 — Learning roadmap](03-learning-roadmap.md): build order and concepts per part
- [04 — Interview questions](04-interview-questions.md)
- [05 — TypeScript, Node.js and NestJS concepts](05-typescript-node-nestjs-concepts.md): the beginner guide to the stack

---

## 1. Purpose and scope

An e-commerce backend where customers browse products, fill a cart, check out and pay from a
wallet balance. Orders, payments, refunds, the ledger and notifications are driven by events.

**In scope**
- Product catalog with stock that is never oversold
- A cart kept in Redis
- Checkout with idempotent order creation
- Wallet top-ups and wallet payments
- Refunds, both partial and full
- A double-entry ledger of all money movement, with scheduled reconciliation
- Email and in-app notifications
- Role-based security (`CUSTOMER`, `ADMIN`) through Keycloak
- Metrics, dashboards, log alerts, load tests and CI

**Out of scope**
- A frontend UI
- Real payment gateways or card data (the wallet stands in for them)
- Shipping
- Tax
- Multi-currency conversion
- Multi-region deployment

## 2. Goals and quality attributes

| Attribute | How the design addresses it |
|---|---|
| **Correctness of money** | Money is stored as integer minor units (cents) plus a currency, never as a float. Debits are conditional atomic updates. Every movement is recorded as double entries in the ledger and checked by a reconciliation job. |
| **Consistency** | One local transaction per aggregate. The transactional outbox removes "DB committed but event lost". Idempotent consumers remove "event processed twice". |
| **Reliability** | Kafka retry topics with backoff, then a DLQ and an admin replay endpoint. |
| **Modularity / evolvability** | Each bounded context is its own NestJS module and owns its own DB schema. Modules talk only through public APIs and events, so any module can later be extracted into a service. |
| **Observability** | Prometheus metrics (`prom-client`) and Grafana. Structured JSON logs (pino) go to Splunk alerts. Health checks through `@nestjs/terminus`. |
| **Security** | Stateless JWT validation in a NestJS guard. Roles are checked per endpoint. |
| **Testability** | Jest unit tests for the domain. Testcontainers (Postgres, Kafka, Redis) for integration. k6 for load. |

## 3. System context

```mermaid
flowchart LR
    Customer([Customer]) -->|REST + JWT| Shop
    Admin([Admin]) -->|REST + JWT| Shop
    Shop[Shopping backend<br/>NestJS modular monolith<br/>Node.js + TypeScript]
    Shop -->|validate JWT / JWKS| KC[Keycloak]
    Shop -->|SQL| PG[(PostgreSQL 16<br/>one schema per module)]
    Shop -->|cart, product cache| RD[(Redis 7)]
    Shop <-->|domain events| KF[[Kafka KRaft]]
    Shop -->|SMTP| MH[Mailpit]
    Prom[Prometheus] -->|scrape /metrics| Shop
    Graf[Grafana] --> Prom
    Shop -->|logs| SP[Splunk]
```

## 4. Architecture style: modular monolith

The whole backend is **one NestJS application and one deployable** (one Node.js process), with
**DDD bounded contexts as NestJS modules**, each in its own folder under `src/modules/`.

```mermaid
flowchart TB
    subgraph app["AppModule (main.ts, config, wiring)"]
        direction TB
        catalog[CatalogModule]
        cart[CartModule]
        orders[OrdersModule]
        payments[PaymentsModule]
        refunds[RefundsModule]
        ledger[LedgerModule]
        notifications[NotificationsModule]
        reconciliation[ReconciliationModule]
    end
    shared[shared kernel<br/>Money, event envelope,<br/>outbox publisher, errors]
    catalog & cart & orders & payments & refunds & ledger & notifications & reconciliation --> shared
```

**Why not microservices?** We get the same domain boundaries with far less infrastructure: no
service discovery, no distributed transactions for checkout, and one build. Because the
boundaries are enforced (see §5), moving to microservices later is mostly packaging work.

### Modules

| Module | Responsibility | Storage | Talks to |
|---|---|---|---|
| `catalog` | Products, prices, stock reservation | `catalog` schema, Redis cache | — |
| `cart` | Temporary cart per user | Redis `cart:{userId}`, TTL 7 days | Catalog API (price/product) |
| `orders` | Checkout, order lifecycle | `orders` schema + outbox | Cart, Catalog API. Publishes `orders` events and consumes `payments` and `refunds` events |
| `payments` | Wallets, top-ups, charging orders | `payments` schema + outbox | Consumes `OrderCreated`. Publishes `payments` and `wallets` events |
| `refunds` | Partial and full refunds | `refunds` schema + outbox | Orders API, Payments API (credit wallet). Publishes `refunds` events |
| `ledger` | Immutable double-entry journal | `ledger` schema | Consumes payment, wallet and refund events |
| `notifications` | Email and in-app messages | `notifications` schema, Mailpit | Consumes order, payment and refund events |
| `reconciliation` | Scheduled check of payments and refunds against the ledger | `reconciliation` schema | Reads the Payments, Refunds and Ledger APIs |
| `shared` | Shared kernel only: no business logic | — | — |
| `app` | `main.ts`, `AppModule`, configuration, security, wiring | — | All modules |

The full context map is in [01 §4](01-domain-design.md#4-context-map-who-depends-on-whom).

## 5. Module internals and dependency rules

Every bounded context has the same folders:

```
src/modules/<module>/
├── <module>.module.ts  the NestJS @Module: what it provides, imports and exports
├── api/                public interface (abstract class) + DTO types + event types: the ONLY folder other modules import
├── domain/             aggregates, entities, value objects, business rules (plain TypeScript: no NestJS, no TypeORM)
├── application/        use cases, transactions, event handlers; implements api
├── infrastructure/     TypeORM entities + repositories, Kafka producers/consumers, Redis, outbox
└── web/                controllers and request/response DTOs (class-validator)
```

```mermaid
flowchart LR
    web --> application
    application --> domain
    infrastructure --> domain
    application -. implements .-> api
    other[other module] --> api
```

**Rules**
1. A module never reads or writes another module's tables. It calls that module's `api` or reacts to its events.
2. Modules refer to each other's entities by ID only. There are no TypeORM relations or foreign keys across modules.
3. One transaction changes one aggregate. The only exception is checkout (see §7.1).
4. Imports between modules follow the context map and must not form cycles. A **dependency-cruiser** rule in CI (planned) fails the build if a module imports anything but another module's `api/` folder.
5. A NestJS module only **exports** its `api` provider, so Nest's dependency injection also refuses access to internal services.

## 6. Data architecture

- **One PostgreSQL database with one schema per module**, managed by **TypeORM migrations** (one migration folder per module).
- **IDs** are UUIDs generated in TypeScript (`crypto.randomUUID()`). `user_id` is the Keycloak JWT `sub`.
- **Money** is stored as a `BIGINT` amount in minor units plus a `CHAR(3)` currency. In TypeScript the amount is an integer `number`, checked with `Number.isSafeInteger`. Floating-point maths on money is never used.
- **Optimistic locking** through a `version` column (`@VersionColumn`) on mutable aggregates.
- **Timestamps** are `TIMESTAMPTZ`, in UTC.
- **Redis** holds the cart (the source of truth for carts) and a cache-aside product cache, which is cleared on product updates.

| Schema | Main tables |
|---|---|
| `catalog` | `products` |
| `orders` | `orders`, `order_items`, `outbox` |
| `payments` | `wallets`, `payments`, `top_ups`, `outbox`, `processed_events` |
| `refunds` | `refunds`, `outbox` |
| `ledger` | `journal_entries`, `ledger_lines`, `processed_events` |
| `notifications` | `notifications`, `processed_events` |
| `reconciliation` | `reconciliation_runs`, `reconciliation_issues` |

The full DDL is in [02 — Data model](02-data-model.md).

## 7. Key flows

### 7.1 Checkout and payment (saga)

```mermaid
sequenceDiagram
    actor C as Customer
    participant O as Orders
    participant Cat as Catalog
    participant R as Redis (cart)
    participant K as Kafka
    participant P as Payments
    participant L as Ledger
    participant N as Notifications

    C->>O: POST /orders (Idempotency-Key)
    O->>R: read cart
    O->>Cat: reserve stock (same DB transaction)
    O->>O: save Order PENDING + outbox row
    O-->>C: 201 Created (PENDING)
    O->>K: OrderCreated (outbox publisher)
    K->>P: OrderCreated
    P->>P: debit wallet if balance >= amount
    P->>K: PaymentCompleted / PaymentFailed
    K->>O: CONFIRMED, or CANCELLED + release stock
    K->>L: journal entry
    K->>N: email + in-app notification
```

- Stock reservation and order creation share **one local transaction**. This works because it's a monolith with one database. If Catalog is extracted later, this step becomes a saga step.
- Payment is a **choreographed saga**. Its compensation is to cancel the order and release the stock.

### 7.2 Wallet top-up
`POST /wallet/top-ups` (with an `Idempotency-Key`) credits the wallet and writes a `WalletToppedUp` outbox row in one transaction. The Ledger then records the entry.

### 7.3 Refund
An admin calls `POST /admin/refunds`. Refunds locks the payment row and checks that `sum(refunds) + amount <= paid`. It then credits the wallet through the Payments API, saves the refund and writes a `RefundCompleted` outbox row. Orders moves the order to `PARTIALLY_REFUNDED` or `REFUNDED`. Ledger and Notifications react.

### 7.4 Reconciliation
A scheduled job (`@nestjs/schedule`) compares payments and refunds against ledger entries. It records a `reconciliation_run` and an issue for each mismatch, and alerts.

## 8. Messaging design

| Topic | Producer | Consumers | Key |
|---|---|---|---|
| `orders` | Orders | Payments, Notifications | `orderId` |
| `payments` | Payments | Orders, Ledger, Notifications | `orderId` |
| `wallets` | Payments | Ledger | `userId` |
| `refunds` | Refunds | Orders, Ledger, Notifications | `orderId` |

- **Client library:** `@confluentinc/kafka-javascript` (Confluent's supported client, with a KafkaJS-style API). KafkaJS itself is no longer actively maintained.
- **Envelope:** `eventId`, `eventType`, `occurredAt` and an aggregate ID. Payloads are JSON, described by TypeScript types and validated with zod on the consumer side.
- **Ordering:** the message key is the aggregate ID, so all events for one order go to the same partition and stay in order.
- **Publishing:** a **transactional outbox**. The event row is written in the same DB transaction as the state change, and a poller publishes it to Kafka and marks it sent. This gives at-least-once delivery.
- **Consuming:** an **idempotent consumer**. A `processed_events (event_id)` unique row is inserted in the same transaction as the side effect. Unique business keys add a second guard, for example `payments.order_id`.
- **Failures:** messages go to `<topic>.retry` with exponential backoff, then to `<topic>.dlq`. Node.js has no ready-made retry-topic feature, so we write this small retry/DLQ layer ourselves (a good learning exercise). `POST /admin/dlq/replay` re-publishes DLQ messages.

## 9. Consistency and concurrency guarantees

| Risk | Mechanism |
|---|---|
| A client retry creates a duplicate order or top-up | `Idempotency-Key` header with a unique `(user_id, idempotency_key)` |
| Two buyers take the last item | `UPDATE … SET stock = stock - q WHERE id = ? AND stock >= q` |
| Two payments spend the same balance | `UPDATE … SET balance = balance - a WHERE user_id = ? AND balance >= a` |
| Kafka redelivers an event | `processed_events` + unique business keys |
| The DB commits but the event is lost | Transactional outbox |
| A refund exceeds the paid amount | Row lock on the payment (`SELECT … FOR UPDATE`) + sum check |
| Money records drift | Double-entry ledger + reconciliation job |
| Lost updates on aggregates | TypeORM `@VersionColumn` optimistic locking |

Node.js runs your JavaScript on **one thread**, but that does not remove race conditions: two HTTP
requests can interleave at every `await`, and with several app instances they run truly in
parallel. That is why the guards above live in the **database**, not in in-memory locks.

## 10. Security

- Keycloak issues OAuth2/OIDC JWTs. The app is stateless: a global NestJS **`JwtAuthGuard`** (Passport `passport-jwt` + `jwks-rsa`) validates signatures against Keycloak's JWKS.
- A **`RolesGuard`** plus a `@Roles('ADMIN')` decorator checks roles. `CUSTOMER` can use cart, orders, wallet and notifications. `ADMIN` can use `/admin/**`: products, refunds, DLQ replay, reconciliation. `GET /products` is public (`@Public()` decorator).
- `userId` always comes from the token's `sub` (a `@CurrentUser()` decorator) and never from the request body. Customers can only see their own resources.

The REST endpoints are listed in [01 §8](01-domain-design.md#8-rest-api-first-draft).

## 11. Observability

- **Metrics:** `prom-client` (through `@willsoto/nestjs-prometheus`) exposes `/metrics`, including default Node.js metrics such as event-loop lag and heap size. Business counters cover orders created, payments failed and DLQ size. Grafana shows the dashboards.
- **Logs:** structured JSON through `nestjs-pino`, with a correlation ID (`orderId`, `eventId`) carried by `AsyncLocalStorage` (`nestjs-cls`). Logs go to Splunk, with alerts on DLQ growth and reconciliation issues.
- **Health:** `/health` through `@nestjs/terminus`, with readiness checks for the DB, Kafka and Redis.
- **Tracing (later):** OpenTelemetry Node SDK, with the trace context carried in Kafka headers.

## 12. Deployment

```mermaid
flowchart LR
    subgraph compose["Docker Compose (local / CI)"]
        APP[app container<br/>node dist/main.js]
        PG[(postgres:16)]
        RD[(redis:7)]
        KF[[kafka KRaft]]
        KC[keycloak]
        MH[mailpit]
        PR[prometheus]
        GF[grafana]
    end
    APP --> PG & RD & KF & KC & MH
    PR --> APP
    GF --> PR
```

- TypeScript is compiled to JavaScript (`nest build` → `dist/`). A multi-stage Dockerfile on `node:24-alpine` installs only production dependencies and runs `node dist/main.js`.
- Configuration comes from environment variables, loaded and validated at start-up by `@nestjs/config` with a zod schema. A `.env` file is used locally only.
- **CI (GitHub Actions):** `npm ci`, `npm run lint`, `npm run build`, `npm test` and `npm run test:e2e` (Testcontainers) on every push and pull request.

## 13. Testing strategy

| Level | Tooling | Focus |
|---|---|---|
| Unit | Jest | Domain rules: order state machine, `Money`, refund limits |
| Module / integration | `@nestjs/testing` + Testcontainers | Repositories, migrations, outbox, consumers |
| HTTP | Supertest | Controllers, validation, error format, guards |
| Architecture | dependency-cruiser (planned) | Module boundaries and layer rules |
| End-to-end | Testcontainers stack | Checkout → payment → ledger → notification |
| Failure injection | Testcontainers, toxiproxy | Kafka down, duplicate delivery, DLQ and replay |
| Load | k6 | Concurrent checkout on scarce stock, wallet contention |

## 14. Key design decisions

| # | Decision | Alternatives considered | Reason |
|---|---|---|---|
| 1 | Modular monolith | Microservices | Same boundaries, much less operational cost. Can be extracted later. |
| 2 | Schema per module in one DB | DB per service, shared tables | Enforces ownership, allows a local transaction at checkout, and is simple to run |
| 3 | Kafka with transactional outbox | Direct publish, in-process `EventEmitter` | Reliable at-least-once delivery and survives restarts. Mirrors real systems. |
| 4 | Choreographed saga for payment | Orchestrator, 2PC | Few steps, loose coupling, no distributed locks |
| 5 | Wallet balance instead of a payment gateway | Stripe sandbox | Keeps the focus on consistency problems, not vendor APIs |
| 6 | Money as integer minor units (`number`, checked safe integer) | `bigint`, decimal library, plain float | Exact. `number` is safe up to 2^53, far beyond any order total, and serialises to JSON, which `bigint` does not. |
| 7 | Conditional `UPDATE` for stock and balance | Pessimistic locks, version retry | One atomic statement and no retry storms under contention |
| 8 | Cart in Redis only | Cart table | A temporary, high-churn object. A TTL handles cleanup. |
| 9 | TypeScript (strict), Node.js LTS, NestJS 11 | Plain Express, Fastify alone, Java/Spring | Types catch bugs early. NestJS gives modules, dependency injection and a structure close to Spring, which fits DDD. |
| 10 | TypeORM + TypeORM migrations | Prisma, MikroORM, Drizzle | Official NestJS integration, Postgres schemas per entity, `@VersionColumn`, pessimistic locks and raw SQL when needed |
| 11 | `@nestjs-cls/transactional` for transactions | Passing a transaction object by hand | Gives a `@Transactional()` decorator, so checkout can span two modules' repositories in one transaction |
| 12 | Mailpit for local email | MailHog | MailHog is unmaintained. Mailpit is a drop-in SMTP + web UI replacement. |

## 15. Evolution path

1. Add a dependency-cruiser rule that enforces the module boundaries.
2. If one module needs to scale on its own (for example Notifications), give it its own deployable and database. It already talks only through Kafka. Nest monorepo mode (`nest generate app`) makes the split easy.
3. Once Catalog is a separate service, replace the checkout's local transaction with a `StockReserved` / `StockReservationFailed` saga step.
4. Replace the outbox poller with Debezium CDC if publish latency matters.

## 16. Status

| Step | Deliverable | State |
|---|---|---|
| — | 2026-12-14: stack changed from Java/Spring Boot to TypeScript/NestJS/Node.js | ✅ Docs updated |
| 1a | NestJS project skeleton (`nest new`), module folders, health check | ⏳ Next (replaces the earlier Java skeleton) |
| 1b–1d | Catalog, Docker Compose + Postgres, Orders + migrations | Planned |
| 2–9 | See [README build order](../README.md#build-order) | Planned |
