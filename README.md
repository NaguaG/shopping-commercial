# E-Commerce Platform

An e-commerce backend where customers browse products, fill a cart, check out, and pay from a
wallet balance, with event-driven order, payment, refund, ledger, and notification workflows.

Built in **TypeScript** on **Node.js** with **NestJS** as a **domain-driven modular monolith**: one
deployable app, with one NestJS module and one database schema per bounded context, communicating
through public APIs and Kafka events.

- [00 — High-level design](docs/00-high-level-design.md): one-page overview: context, architecture, flows, decisions
- [01 — Domain design](docs/01-domain-design.md): DDD, bounded contexts, events, order lifecycle
- [02 — Data model](docs/02-data-model.md): schemas and tables per module, with TypeORM examples
- [03 — Learning roadmap](docs/03-learning-roadmap.md): foundations first, then build part by part with concepts to study for each part
- [04 — Interview questions](docs/04-interview-questions.md): question bank (JS, TS, Node.js, NestJS, …) linked to each part
- [05 — TypeScript, Node.js and NestJS concepts](docs/05-typescript-node-nestjs-concepts.md): beginner guide to the stack, with a Java/Spring → NestJS cheat sheet

## Tech stack

| Area | Technology |
|---|---|
| Language / runtime | TypeScript (strict), Node.js LTS (24; 22 also works) |
| Framework | NestJS 11 (Express adapter), class-validator, `@nestjs/config` |
| Database / migrations | PostgreSQL 16, TypeORM + TypeORM migrations, `@nestjs-cls/transactional` |
| Messaging | Apache Kafka (KRaft) with `@confluentinc/kafka-javascript`: retry topics, DLQ, transactional outbox |
| Cache / cart | Redis 7 (`ioredis`) |
| Security | Keycloak, OAuth2/OIDC JWT, `@nestjs/passport` + `passport-jwt` + `jwks-rsa`, guards |
| Scheduling | `@nestjs/schedule`, Postgres advisory locks |
| Observability | `prom-client`, Prometheus, Grafana, pino (`nestjs-pino`), `@nestjs/terminus`, Splunk (logs/alerts) |
| Email (local) | nodemailer + Mailpit |
| Testing | Jest, Supertest, `@nestjs/testing`, Testcontainers for Node, k6 |
| Build / CI | npm, Nest CLI, ESLint + Prettier, dependency-cruiser, Docker Compose, GitHub Actions |

## Project layout (planned)

```
shopping-commercial/
├── src/
│   ├── main.ts             ← bootstrap: NestFactory, global ValidationPipe and exception filter
│   ├── app.module.ts       ← imports all feature modules, config, TypeORM, schedule
│   ├── shared/             ← Money, event envelope, outbox publisher, Kafka client, error handling
│   └── modules/
│       ├── catalog/
│       ├── cart/
│       ├── orders/
│       ├── payments/
│       ├── refunds/
│       ├── ledger/
│       ├── notifications/
│       └── reconciliation/
├── test/                   ← e2e tests
├── docs/
├── package.json
├── tsconfig.json
├── Dockerfile
├── docker-compose.yml
└── .github/workflows/ci.yml
```

Inside each module:
```
src/modules/orders/
├── orders.module.ts  ← NestJS @Module: providers, controllers, imports; exports only OrdersApi
├── api/              ← public API other modules may call (OrdersApi abstract class) + DTO and event types
├── domain/           ← Order, OrderItem, OrderStatus, business rules (plain TypeScript, no NestJS/TypeORM)
├── application/      ← use cases: PlaceOrderService, event handlers
├── infrastructure/   ← TypeORM entities and repositories, Kafka consumers/producers, migrations
└── web/              ← controllers and request DTOs
```

## Checkout flow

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
    P->>P: debit wallet (balance >= amount)
    P->>K: PaymentCompleted / PaymentFailed
    K->>O: CONFIRMED, or CANCELLED + release stock
    K->>L: double-entry journal entry
    K->>N: email + in-app notification
```

## Build order

| Step | Deliverable |
|---|---|
| 0 | Foundations: JavaScript, TypeScript, Node.js, NestJS basics (see the [roadmap](docs/03-learning-roadmap.md#stage-0--foundations-before-the-project)) |
| 1 | NestJS project, Docker Compose (Postgres), Catalog + Orders, TypeORM migrations |
| 2 | Redis cart + product cache |
| 3 | Wallets + Payments + Kafka events (outbox, idempotent consumer) |
| 4 | Ledger + Notifications (Mailpit) |
| 5 | Retry topics, DLQ, replay endpoint |
| 6 | Refunds + Reconciliation job |
| 7 | Keycloak security (CUSTOMER / ADMIN) |
| 8 | Prometheus/Grafana dashboards + Splunk alerts |
| 9 | k6 load tests, failure-injection tests, GitHub Actions CI |

Steps 1–5 are the core.

## Running locally (once step 1 is built)

```bash
npm ci
docker compose up -d postgres
npm run migration:run
npm run start:dev          # http://localhost:3000/health
npm test                   # unit tests
npm run test:e2e           # e2e tests (needs Docker for Testcontainers)
```
