# E-Commerce Platform

An e-commerce backend where customers browse products, fill a cart, check out, and pay from a
wallet balance, with event-driven order, payment, refund, ledger, and notification workflows.

Built as a **domain-driven modular monolith** in Spring Boot: one deployable app, with one Maven
module and one database schema per bounded context, communicating through public APIs and Kafka events.

- [01 — Domain design](docs/01-domain-design.md): DDD, bounded contexts, events, order lifecycle
- [02 — Data model](docs/02-data-model.md): schemas and tables per module
- [03 — Learning roadmap](docs/03-learning-roadmap.md): build part by part, with concepts to study for each part
- [04 — Interview questions](docs/04-interview-questions.md): question bank linked to each part

## Tech stack

| Area | Technology |
|---|---|
| Language / framework | Java 21, Spring Boot 3, Spring Data JPA, Spring Kafka |
| Database / migrations | PostgreSQL 16, Flyway |
| Messaging | Apache Kafka (KRaft): retry topics, DLQ, transactional outbox |
| Cache / cart | Redis 7 |
| Security | Spring Security, OAuth2 resource server, JWT, Keycloak |
| Observability | Micrometer, Prometheus, Grafana, Splunk (logs/alerts) |
| Email (local) | MailHog |
| Testing | JUnit 5, Testcontainers, k6 |
| Build / CI | Maven multi-module, Docker Compose, GitHub Actions |

## Module layout (planned)

```
ecommerce-platform/
├── app/              ← Spring Boot main class, config, wires all modules
├── shared/           ← Money, event envelope, outbox publisher, error handling
├── catalog/
├── cart/
├── orders/
├── payments/
├── refunds/
├── ledger/
├── notifications/
├── reconciliation/
├── docs/
├── docker-compose.yml
└── .github/workflows/ci.yml
```

Inside each module:
```
orders/src/main/java/.../orders/
├── api/            ← public interface other modules may call (OrdersApi) + DTOs
├── domain/         ← Order, OrderItem, OrderStatus, business rules (no Spring)
├── application/    ← use cases: PlaceOrderService, event handlers
├── infrastructure/ ← JPA repositories, Kafka consumers/producers
└── web/            ← REST controllers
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
| 1 | Maven modules, Docker Compose (Postgres), Catalog + Orders, Flyway schemas |
| 2 | Redis cart + product cache |
| 3 | Wallets + Payments + Kafka events (outbox, idempotent consumer) |
| 4 | Ledger + Notifications (MailHog) |
| 5 | Retry topics, DLQ, replay endpoint |
| 6 | Refunds + Reconciliation job |
| 7 | Keycloak security (CUSTOMER / ADMIN) |
| 8 | Prometheus/Grafana dashboards + Splunk alerts |
| 9 | k6 load tests, failure-injection tests, GitHub Actions CI |

Steps 1–5 are the core.
