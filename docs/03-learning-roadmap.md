# 03 — Learning Roadmap: Build Part by Part, Study Part by Part

The project is built in **TypeScript** on **Node.js** with **NestJS**. You are new to all three, so
the roadmap starts with **Stage 0: Foundations** before any project code, then teaches each new
concept at the moment the project needs it.

How to use this file:
1. Finish **Stage 0** first (about 3–4 weeks part-time). Don't skip it: NestJS is much easier once
   `async/await`, classes and types feel normal.
2. Then do **one part at a time**: build the checklist, then study the concepts listed for that part.
3. Concepts are explained in [05 — TypeScript, Node.js and NestJS concepts](05-typescript-node-nestjs-concepts.md)
   (linked as "doc 05 §x").
4. Each part links to questions in [04 — Interview Questions](04-interview-questions.md) by ID (e.g. `NEST-21`).
5. When a part is done, practise saying its **"Interview story"** out loud (1–2 minutes).
6. Parts marked 📖 are **read-only**: the project does not build them, but interviewers ask about them.

Resume link: the domain topics (payments, refunds, Kafka retry/DLQ, idempotency, reconciliation,
testing) are the same in any language. This project lets you tell those stories with TypeScript and NestJS code.

---

## Project at a glance

```
shopping-commercial/
├── package.json             ← dependencies and scripts (npm)
├── tsconfig.json            ← TypeScript compiler settings (strict)
├── nest-cli.json
├── src/
│   ├── main.ts              ← bootstrap: NestFactory.create(AppModule), global pipes/filters
│   ├── app.module.ts        ← imports every feature module, config, TypeORM, schedule
│   ├── shared/              ← Money, event envelope, outbox publisher, error handling, Kafka client
│   └── modules/
│       ├── catalog/         ← products, prices, stock          (Postgres schema: catalog)
│       ├── cart/            ← shopping cart                     (Redis only)
│       ├── orders/          ← checkout, order lifecycle         (schema: orders)
│       ├── payments/        ← wallets, payments, top-ups        (schema: payments)
│       ├── refunds/         ← refunds                           (schema: refunds)
│       ├── ledger/          ← double-entry journal              (schema: ledger)
│       ├── notifications/   ← email + in-app                    (schema: notifications)
│       └── reconciliation/  ← scheduled money checks            (schema: reconciliation)
├── test/                    ← e2e tests (Supertest + Testcontainers)
├── docs/                    ← these documents
├── Dockerfile
├── docker-compose.yml       ← postgres, redis, kafka, keycloak, mailpit, prometheus, grafana
└── .github/workflows/ci.yml
```

Inside every module (example: orders):
```
src/modules/orders/
├── orders.module.ts   ← @Module: imports CatalogModule, CartModule; provides services; exports OrdersApi
├── api/               ← OrdersApi abstract class + DTO types + event types (the ONLY thing other modules import)
├── domain/            ← Order, OrderItem, OrderStatus — plain TypeScript, business rules, no NestJS/TypeORM
├── application/       ← PlaceOrderService, event handlers (use cases, @Transactional())
├── infrastructure/    ← TypeORM entities + repositories, Kafka consumers, migrations/
└── web/               ← OrdersController, request/response DTOs (class-validator)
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
(Across modules these are **IDs only**, not TypeORM relations — rule 2 of DDD in doc 01.)

---

## Stage 0 — Foundations (before the project)

Goal: be comfortable reading and writing TypeScript, understand how Node.js runs code, and know
what each NestJS building block is for. Write small practice files in a separate scratch folder,
not in the project.

### 0.1 JavaScript (≈ 1 week)

**Learn** (doc 05 §3)
- `const`/`let`, `===`, `null` vs `undefined`, truthy/falsy, `??` and `?.`
- Functions and arrow functions, closures, `this`
- Objects and arrays: destructuring, spread, `map`/`filter`/`reduce`/`find`
- Modules: `import`/`export`
- Classes, inheritance, `Error` subclasses
- **Promises and `async/await`**, `try/catch` with `await`, `Promise.all`

**Practise**
- [ ] Write `cartTotal(items)` with `reduce`, using integer cents
- [ ] Show `0.1 + 0.2` in Node and explain why money is stored in cents
- [ ] Write an `async` function that "fetches" three products with `setTimeout`-based fakes, first one after another, then with `Promise.all`, and time both
- [ ] Throw and catch a custom `OutOfStockError`

**Questions:** `JS-1…30`

### 0.2 TypeScript (≈ 1 week)

**Learn** (doc 05 §4)
- Types, inference, `interface` vs `type`
- Union types, literal types, **narrowing**, discriminated unions, exhaustive `switch` with `never`
- Generics and utility types (`Partial`, `Pick`, `Omit`, `Record`, `Readonly`)
- `any` vs `unknown` vs `never`
- Classes with `private`/`readonly`, abstract classes, decorators (the idea)
- `tsconfig.json` with `strict: true`

**Practise**
- [ ] `npm init -y && npm i -D typescript tsx @types/node && npx tsc --init`
- [ ] Write the `Money` class from doc 05 §7.1 with `add`, `times`, `equals`
- [ ] Model `OrderStatus` as a union and write the transition table from doc 05 §7.2
- [ ] Model `PaymentResult` as a discriminated union and handle it with an exhaustive `switch`
- [ ] Write a generic `Page<T>` type and a `paginate<T>(items, page, size)` function

**Questions:** `TS-1…25`

### 0.3 Node.js (≈ 3–4 days)

**Learn** (doc 05 §5)
- What Node.js is (V8 + libuv), the **event loop**, microtasks vs macrotasks
- Why blocking the event loop hurts every request; `worker_threads` for CPU work
- npm: `package.json`, `package-lock.json`, `npm ci`, semver, scripts
- CommonJS vs ES modules, `process.env`, graceful shutdown

**Practise**
- [ ] Predict, then run, the `setTimeout` / `Promise` / `console.log` ordering example
- [ ] Write a tiny HTTP server with `node:http`, then add a 3-second busy loop to one route and see the other route freeze
- [ ] Show the race condition from doc 05 §5.1: two "requests" read stock, `await`, then both decrement

**Questions:** `NODE-1…12`

### 0.4 NestJS basics (≈ 1 week)

**Learn** (doc 05 §6 and docs.nestjs.com → Overview + Fundamentals)
- Modules, providers, dependency injection, controllers
- DTOs + `ValidationPipe`, pipes, guards, interceptors, exception filters, middleware
- Request lifecycle order
- `@nestjs/config`, testing with `Test.createTestingModule`

**Practise** (throwaway app, not this project)
- [ ] `nest new todo-practice --strict`, then `nest g resource todos`
- [ ] Keep todos in an in-memory array; add a `CreateTodoDto` with validation
- [ ] Add a guard that rejects requests without an `x-api-key` header
- [ ] Add an exception filter that returns `{ title, status, detail }`
- [ ] Write one unit test for the service and one Supertest e2e test

**Questions:** `NEST-1…20`

**Story so far:** "I came from a different background, learned TypeScript and NestJS, and then built
a modular-monolith shop backend with them."

---

## Part 0 — Setup: Git, NestJS project, Docker Compose

**Build**
- [ ] Replace the old Java skeleton: `nest new` in the repo, `--strict`, npm
- [ ] Node-friendly `.gitignore` (`node_modules/`, `dist/`, `.env`, `coverage/`)
- [ ] Folders `src/shared/` and `src/modules/catalog/`, `src/modules/orders/` with the five layer folders
- [ ] ESLint + Prettier (generated by `nest new`), add `@typescript-eslint/no-floating-promises`
- [ ] `docker-compose.yml` with `postgres:16`
- [ ] `@nestjs/config` with a zod-validated `.env` (`DATABASE_URL`, `PORT`)
- [ ] `TypeOrmModule.forRootAsync` connects to Postgres; `GET /health` with `@nestjs/terminus` returns `ok`
- [ ] `npm run start:dev` works; commit and push

**Study**
- npm scripts, `npm ci` vs `npm install`, lock file
- How `nest build` compiles TS → `dist/`
- Docker image vs container, ports, volumes, how compose services talk by service name
- Git basics: add/commit/push, branches, merge vs rebase

**Questions:** `GIT-1…10`, `OPS-1…8`, `NEST-1`, `NEST-11`, `NODE-9…12`

**Interview story:** "I structured it as a modular monolith in NestJS: one Nest module per bounded
context, each in its own folder, and only the public API is exported so other modules can't reach
internals. Local infrastructure runs with Docker Compose."

---

## Part 1 — Catalog module (your first full REST module)

**Build**
- [ ] TypeORM migration `CreateCatalog` (schema `catalog`, table `products`), run with `npm run migration:run`
- [ ] `ProductEntity` (infrastructure) with the money transformer; `Product` domain class; mapper between them
- [ ] `CatalogService`, `ProductsController`: `GET /products` (paged), `GET /products/:id`, `POST /admin/products`
- [ ] `CreateProductDto` + class-validator (`@IsString()`, `@IsInt()`, `@Min(0)`); global `ValidationPipe` with `whitelist`
- [ ] Global exception filter → consistent RFC 7807 error JSON; domain errors mapped to 404 / 409
- [ ] `CatalogApi` abstract class in `catalog/api`, exported by `CatalogModule`
- [ ] Tests: Jest unit test for `Product`/`Money`; service test with a mocked repository; Supertest e2e for the controller; repository test against real Postgres with Testcontainers

**Study**
- NestJS modules, providers, DI, custom providers (`useExisting`), why abstract classes as tokens (doc 05 §4.7, §6.2)
- Controllers, `@Param` vs `@Query` vs `@Body`, pipes, `ParseUUIDPipe`
- REST principles, HTTP methods, status codes
- TypeORM entities, repository API, pagination (`take`/`skip`), migrations, BIGINT → string
- Errors in JS/TS (no checked exceptions), exception filters
- Unit vs integration tests, Jest mocks, Testcontainers

**Questions:** `NEST-1…20`, `NEST-28`, `REST-1…12`, `ORM-1…8`, `ORM-20…21`, `JS-24…26`, `TS-13`, `T-1…13`, `OOP-1…6`

**Interview story:** "Each module exposes REST endpoints with DTOs validated by a global
ValidationPipe; unknown fields are stripped. Domain errors are plain TypeScript classes, and one
exception filter turns them into RFC 7807 problem details. Repositories are tested against a real
Postgres with Testcontainers, not an in-memory fake, so SQL behaves like production."

---

## Part 2 — Orders + checkout (DDD aggregate, transactions, concurrency)

**Build**
- [ ] Migration: `orders`, `order_items`
- [ ] `Order` aggregate root + `OrderItem`, `OrderStatus` union type with the allowed-transition table
- [ ] Orders calls `CatalogApi.reserveStock` / `releaseStock`, never catalog tables
- [ ] Atomic stock update: `UPDATE ... SET stock = stock - $1 WHERE id = $2 AND stock >= $1`, check `affected`
- [ ] `@nestjs-cls/transactional` with the TypeORM adapter; `PlaceOrderService.placeOrder` is `@Transactional()`
- [ ] `POST /orders` with `@Headers('idempotency-key')` → unique `(user_id, idempotency_key)`; on unique violation (Postgres error `23505`) return the existing order
- [ ] `@VersionColumn` on `OrderEntity` (optimistic locking)
- [ ] Fix N+1 when listing orders with items (`leftJoinAndSelect` or `relations`)
- [ ] Test: two concurrent checkouts (`Promise.all`) for the last item → exactly one succeeds

**Study**
- DDD: aggregate, entity vs value object, invariants, ubiquitous language, bounded context
- Transactions: what `@Transactional()` does with `AsyncLocalStorage` (doc 05 §6.7); rollback on throw
- Why race conditions happen in single-threaded Node (doc 05 §5.1); optimistic vs pessimistic locking; idempotency
- ACID, isolation levels and anomalies (dirty/non-repeatable/phantom reads)
- N+1 problem, lazy vs eager relations
- Factory method (`Order.place`), discriminated unions for results

**Questions:** `DDD-1…12`, `NEST-21`, `ORM-9…16`, `DB-1…14`, `NODE-13…16`, `TS-7`, `TS-24`, `DP-8…11`, `PAY-1…4`, `T-15`

**Interview story:** "Checkout reserves stock with a conditional UPDATE so two buyers can't get the
last item, and saves the order in the same local transaction using a `@Transactional()` decorator
backed by AsyncLocalStorage. Node is single-threaded, but requests still interleave at every await,
so the database, not in-memory code, is the final guard — the same goes for the idempotency key's
unique constraint."

---

## Part 3 — Redis: cart + product cache

**Build**
- [ ] Redis in compose; `ioredis` client provided through a `RedisModule` (`useFactory` provider)
- [ ] Cart stored as hash `cart:{userId}` with 7-day TTL; `GET /cart`, `POST /cart/items`, `DELETE /cart/items/:productId`
- [ ] Cache-aside for `GET /products/:id`: read Redis → on miss read DB, `SET product:{id} EX 600`; delete the key on update
- [ ] Measure: response time before/after cache (autocannon or k6)

**Study**
- Redis data types, TTL, eviction policies, persistence (RDB/AOF)
- Cache-aside vs write-through vs write-behind; cache invalidation
- Cache stampede, penetration, avalanche; distributed lock basics
- `@nestjs/cache-manager` and `CacheInterceptor` vs writing cache-aside yourself

**Questions:** `RED-1…12`, `NEST-6`, `NEST-25`, `SD-5`

**Interview story:** "Cart lives only in Redis with a TTL since it's temporary. Product reads use
cache-aside with eviction on update; I measured p95 before and after."

---

## Part 4 — Payments, wallets, Kafka events (outbox + idempotent consumer)

**Build**
- [ ] Kafka (KRaft) in compose; topics `orders`, `payments`, `wallets`
- [ ] `KafkaModule` in `shared/` wrapping `@confluentinc/kafka-javascript`: producer connects in `onModuleInit`, disconnects in `onApplicationShutdown`
- [ ] `payments` schema: `wallets`, `payments`, `top_ups`, `processed_events`, `outbox`
- [ ] Transactional outbox: save business row + outbox row in one `@Transactional()`; an `@Interval(1000)` poller publishes with `FOR UPDATE SKIP LOCKED`
- [ ] Payments consumes `OrderCreated` → atomic wallet debit → `PaymentCompleted` / `PaymentFailed`
- [ ] Orders consumes payment events → `CONFIRMED`, or `CANCELLED` + release stock (saga compensation)
- [ ] Idempotent consumer: insert into `processed_events` in the same transaction + unique `payments.order_id`
- [ ] Validate incoming event JSON with zod (types disappear at runtime!)
- [ ] Message key = `orderId` (ordering per order); commit offsets only after the transaction commits

**Study**
- Kafka: topic, partition, offset, consumer group, rebalancing, key → ordering
- Delivery semantics: at-most / at-least / exactly-once; idempotent producer
- Dual-write problem → transactional outbox; idempotent consumer
- Saga: choreography vs orchestration; compensation; why not 2PC
- NestJS lifecycle hooks and graceful shutdown; why runtime validation is needed in TypeScript
- Event-driven architecture pros/cons; eventual consistency

**Questions:** `K-1…20`, `MS-5…9`, `PAY-5…9`, `DP-14`, `NEST-22`, `NEST-24`, `NODE-17`, `NODE-22`, `TS-21`, `DB-14`

**Interview story:** "Kafka is at-least-once, so every consumer is idempotent: a processed-events
table plus unique constraints mean a redelivered `OrderCreated` can't double-charge. Publishing goes
through a transactional outbox, so we never commit a payment without its event. Incoming payloads
are validated with zod because TypeScript types don't exist at runtime."

---

## Part 5 — Ledger + Notifications

**Build**
- [ ] `ledger`: `journal_entries` + `ledger_lines`, every entry balanced (sum debits = sum credits), checked in the domain class
- [ ] Ledger consumes `PaymentCompleted`, `WalletToppedUp`, `RefundCompleted`
- [ ] `notifications` consumes events → email with `nodemailer` to Mailpit + in-app list; `UNIQUE (event_id, channel)`
- [ ] Strategy pattern: `NotificationChannel` abstract class → `EmailChannel`, `InAppChannel`, injected as an array with a custom token

**Study**
- Double-entry bookkeeping, immutable records (never UPDATE money history, add a reversing entry)
- Strategy and Observer patterns; `EventEmitter`
- Doing slow work without blocking: `await`ing I/O, queues, `worker_threads` for CPU work

**Questions:** `PAY-10…14`, `DP-1…2`, `DP-16…18`, `NODE-5…8`, `NODE-17…21`

**Interview story:** "Every money movement creates a balanced journal entry; the ledger is
append-only, so corrections are new reversing entries. That's what reconciliation checks against."

---

## Part 6 — Retry topics, DLQ, replay

**Build**
- [ ] A small `RetryingConsumer` wrapper: on error, publish to `<topic>.retry` with headers `attempt` and `notBefore`; after N attempts, publish to `<topic>.dlq`
- [ ] A retry consumer that waits until `notBefore` (exponential backoff + jitter), then re-runs the handler
- [ ] Non-retryable errors (zod validation errors, domain errors) go straight to DLQ
- [ ] `POST /admin/dlq/replay` re-publishes DLQ messages
- [ ] Test: handler throws → message ends in DLQ → replay succeeds

**Study**
- Transient vs permanent failures; poison messages; backoff + jitter
- Blocking vs non-blocking retries (ordering trade-off)
- Monitoring DLQ size, consumer lag

**Questions:** `K-12…20`, `MS-10…12`

**Interview story:** "Transient failures retry on separate retry topics with exponential backoff so
the main topic keeps flowing; permanent failures go to a DLQ with an alert, and we replay after
fixing. In Node there's no built-in retry-topic feature, so I wrote a small wrapper around the consumer."

---

## Part 7 — Refunds + Reconciliation

**Build**
- [ ] `refunds` module: `POST /admin/refunds` with `Idempotency-Key`; partial + full refunds
- [ ] Pessimistic lock on the payment row (`.setLock('pessimistic_write')` → `SELECT ... FOR UPDATE`); check sum(refunds) + new ≤ paid
- [ ] Credit wallet via `PaymentsApi`; publish `RefundCompleted`; Orders → `PARTIALLY_REFUNDED` / `REFUNDED`
- [ ] Reconciliation `@Cron('0 2 * * *')` job: compare payments/refunds vs ledger, store issues
- [ ] Postgres advisory lock (`SELECT pg_try_advisory_lock(...)`) so only one instance runs the job

**Study**
- Pessimistic vs optimistic lock — when each fits; deadlocks
- Scheduling with `@nestjs/schedule`, distributed job locking
- Writing comparison SQL (LEFT JOIN … WHERE x IS NULL, GROUP BY / HAVING)

**Questions:** `ORM-15…18`, `DB-15…30`, `PAY-15…20`, `NEST-23`

**Interview story:** "Refunds lock the payment row so two admins can't over-refund concurrently. A
nightly reconciliation job compares payments and refunds against the ledger and flags mismatches; a
Postgres advisory lock makes sure only one app instance runs it."

---

## Part 8 — Security with Keycloak (OAuth2 + JWT + roles)

**Build**
- [ ] Keycloak in compose, realm, roles `CUSTOMER`, `ADMIN`, a test user
- [ ] `@nestjs/passport` + `passport-jwt` strategy with `jwks-rsa` (issuer, audience, Keycloak JWKS URL)
- [ ] Global `JwtAuthGuard` (`APP_GUARD`) + `@Public()` decorator for open routes
- [ ] `RolesGuard` + `@Roles('ADMIN')` decorator using `Reflector`
- [ ] `@CurrentUser()` param decorator; `userId` = token `sub`; users only see their own orders
- [ ] `helmet`, CORS settings, `@nestjs/throttler` rate limit on checkout
- [ ] Tests: sign a test JWT with a local key in e2e tests, or override the guard

**Study**
- Authentication vs authorization; guards vs middleware; `ExecutionContext`, `Reflector`, `SetMetadata`
- JWT structure, signature, expiry, refresh tokens; OAuth2 flows (auth code + PKCE, client credentials)
- Password hashing (bcrypt/argon2, async) — Keycloak does this for us, but know how
- CORS, CSRF (why not needed for stateless bearer-token APIs)

**Questions:** `SEC-1…30`, `NEST-15`, `NEST-19`, `T-22`

**Interview story:** "Identity is delegated to Keycloak; the app only validates JWTs. A global guard
authenticates every route unless it's marked `@Public()`, and a roles guard reads `@Roles()` metadata
with the Reflector."

---

## Part 9 — Observability

**Build**
- [ ] `/health` (terminus: DB, Redis, Kafka) and `/metrics` (`prom-client`) → Prometheus → Grafana dashboard
- [ ] Custom metrics: orders created, payments failed, DLQ size, event-loop lag
- [ ] Structured JSON logs with `nestjs-pino`; correlation ID in `AsyncLocalStorage` (`nestjs-cls`), copied into Kafka headers

**Study**
- Metrics vs logs vs traces; p50/p95/p99; SLI/SLO; alerting
- Event-loop lag and heap metrics, what they tell you about a Node app
- Distributed tracing (OpenTelemetry Node SDK, trace propagation through Kafka headers)

**Questions:** `OBS-1…8`, `NEST-26…27`, `NODE-20`, `NODE-23…24`

---

## Part 10 — Testing, load testing, CI

**Build**
- [ ] Integration tests for full checkout with Testcontainers (Postgres + Kafka + Redis), started once in Jest `globalSetup`
- [ ] k6 script for checkout (k6 scripts are JavaScript too); record req/s and p95 before/after an optimization
- [ ] Multi-stage `Dockerfile` (`node:24-alpine`, `npm ci`, `npm run build`, `npm ci --omit=dev`, run as `node` user)
- [ ] GitHub Actions: `npm ci`, lint, build, `npm test`, `npm run test:e2e` on every PR; Docker image build
- [ ] dependency-cruiser rule: modules may only import other modules' `api/` folder

**Study**
- Test pyramid, TDD, mocks vs spies vs stubs (`jest.fn`, `jest.spyOn`), `test.each`
- Async test pitfalls (forgotten `await`, open handles), fake timers
- CI/CD pipeline stages; blue-green / canary deployment

**Questions:** `T-1…25`, `OPS-9…16`

**Interview story:** "CI runs lint, unit and Testcontainers integration tests on every PR, and a
dependency-cruiser rule fails the build if a module reaches into another module's internals. I
load-tested checkout with k6 and used the numbers to justify the cache and index changes."

---

## Part 11 📖 — Node.js and NestJS in production (talk only)

Things interviewers ask once you say "NestJS in production":
- **Upgrades:** Node.js LTS lines (even versions; plan upgrades before end of life); NestJS major
  upgrades (read the migration guide, upgrade all `@nestjs/*` packages together, run the full test
  suite). Approach: small steps, tests prove behaviour stays the same.
- **Express vs Fastify adapter**: Fastify is faster; some Express middleware won't work.
- **CommonJS vs ESM**: why many Nest apps still compile to CommonJS.
- **Performance:** never block the event loop; avoid `Scope.REQUEST`; connection pool size; run
  several instances behind a load balancer instead of one big process.
- **Memory leaks:** growing caches, event listeners never removed, closures holding large objects;
  find them with heap snapshots (`node --inspect`, Chrome DevTools).

**Questions:** `NEST-31…35`, `NODE-20…24`

---

## Part 12 📖 — Microservices (read only)

The project is a modular monolith; know how you **would** split it:
- Replace the in-process `CatalogApi` with an HTTP or gRPC client implementing the same abstract
  class — callers don't change
- NestJS has a microservices package (`@nestjs/microservices`) with Kafka, Redis, NATS, gRPC transports
- Checkout's local transaction becomes a saga step (`StockReserved` / `StockReservationFailed`)
- API gateway, service discovery (Kubernetes DNS), config/secrets, circuit breaker (`opossum`),
  distributed tracing (OpenTelemetry)

**Questions:** `MS-1…20`, `CLOUD-1…8`, `SD-1…12`, `NEST-30`

---

## Progress tracker

| Part | Built / practised | Studied | Story practised |
|---|---|---|---|
| 0.1 JavaScript | ☐ | ☐ | — |
| 0.2 TypeScript | ☐ | ☐ | — |
| 0.3 Node.js | ☐ | ☐ | — |
| 0.4 NestJS basics | ☐ | ☐ | ☐ |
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
| 11 📖 Node/Nest in production | — | ☐ | ☐ |
| 12 📖 Microservices | — | ☐ | ☐ |
