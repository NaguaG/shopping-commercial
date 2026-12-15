# 01 — Domain Design

## 1. What is Domain-Driven Design (DDD)?

DDD means **organizing code around the business**, not around technical layers.

Instead of one big app where every class can touch every table, we split the system into
**bounded contexts** (modules). Each module:

- owns **one business area** (catalog, orders, payments…)
- owns **its own tables** — no other module reads or writes them directly
- exposes a small **public API** (a TypeScript abstract class used as a NestJS injection token) and **events** (Kafka)
- uses its **own vocabulary** ("ubiquitous language")

| DDD term | Meaning | Example in this project |
|---|---|---|
| **Domain** | The business problem | Online shop with wallet payments |
| **Bounded context** | A module with clear borders and its own model | Orders, Payments |
| **Ubiquitous language** | Words the business and code both use | "Order is CONFIRMED", "Wallet is debited" |
| **Entity** | Object with an identity that changes over time | `Order`, `Wallet` |
| **Value object** | Object defined only by its values, immutable (`readonly` fields) | `Money.of(amount, currency)` |
| **Aggregate** | Cluster of objects changed together as one unit; one *root* | `Order` (root) + `OrderItem`s |
| **Domain event** | Fact that already happened, past tense | `OrderCreated`, `PaymentCompleted` |
| **Repository** | Loads/saves an aggregate | `OrderRepository` (wraps a TypeORM repository) |

**Rules we follow**
1. A module never queries another module's tables. It calls the other module's API or reacts to its events.
2. Modules reference each other **by ID only** (`orderId`, `userId`), never by TypeORM relations (`@ManyToOne` etc.) across modules.
3. One transaction changes **one aggregate** (exception: checkout reserves stock + saves order in one DB transaction — see §6).
4. Money is never a float like `19.99`. Use integer minor units (cents, `1999`) + currency. In TypeScript, check with `Number.isSafeInteger`.

## 2. Architecture style: modular monolith

One NestJS application (one Node.js process), one deployment, one PostgreSQL database —
but **one NestJS module (its own folder under `src/modules/`) and one DB schema per bounded context**.

Why not microservices? Same DDD boundaries, far less infrastructure. Because modules talk
through APIs and Kafka events, any module can later be extracted into its own service.
(Good interview answer: *"I designed it as a modular monolith with microservice-ready boundaries."*)

## 3. Bounded contexts

| Context | Responsibility | Aggregates | Storage |
|---|---|---|---|
| **Catalog** | Products, prices, stock | `Product` | Postgres `catalog` schema + Redis cache |
| **Cart** | Temporary shopping cart | `Cart` | Redis only (`cart:{userId}`, TTL 7 days) |
| **Orders** | Checkout, order lifecycle | `Order` (+ `OrderItem`) | Postgres `orders` |
| **Payments** | Wallet balance, charging orders | `Wallet`, `Payment` | Postgres `payments` |
| **Refunds** | Returning money for an order | `Refund` | Postgres `refunds` |
| **Ledger** | Immutable double-entry record of all money movement | `JournalEntry` (+ lines) | Postgres `ledger` |
| **Notifications** | Email + in-app messages | `Notification` | Postgres `notifications` + Mailpit (local SMTP) |
| **Reconciliation** | Scheduled check: payments/refunds vs ledger | `ReconciliationRun` | Postgres `reconciliation` |

**Identity** is not a module: Keycloak issues the JWT, and the `sub` claim (a UUID) is the `userId`
used everywhere. Roles: `CUSTOMER`, `ADMIN`.

## 4. Context map (who depends on whom)

```mermaid
flowchart LR
    Cart -- reads product/price --> Catalog
    Orders -- reads cart --> Cart
    Orders -- reserve/release stock (API) --> Catalog
    Orders -- OrderCreated --> Payments
    Payments -- PaymentCompleted / PaymentFailed --> Orders
    Payments -- PaymentCompleted / WalletToppedUp --> Ledger
    Payments -- PaymentCompleted / PaymentFailed --> Notifications
    Refunds -- reads order/payment (API) --> Orders
    Refunds -- credit wallet (API) --> Payments
    Refunds -- RefundCompleted --> Orders
    Refunds -- RefundCompleted --> Ledger
    Refunds -- RefundCompleted --> Notifications
    Reconciliation -- reads --> Payments
    Reconciliation -- reads --> Refunds
    Reconciliation -- reads --> Ledger
```

- **Solid arrow with an event name** = asynchronous, via Kafka.
- **Solid arrow with "API"/"reads"** = an in-process method call (with `await`) on that module's public API class, injected by NestJS.

## 5. Domain events (Kafka)

All events carry: `eventId` (UUID), `eventType`, `occurredAt`, `orderId` or `userId`.
**Message key = `orderId`** (or `userId` for wallet events) so events for one order stay in order.

| Event | Topic | Producer | Consumers | Key fields |
|---|---|---|---|---|
| `OrderCreated` | `orders` | Orders | Payments | orderId, userId, totalAmount, currency |
| `OrderConfirmed` | `orders` | Orders | Notifications | orderId, userId |
| `OrderCancelled` | `orders` | Orders | Notifications | orderId, userId, reason |
| `PaymentCompleted` | `payments` | Payments | Orders, Ledger, Notifications | paymentId, orderId, userId, amount |
| `PaymentFailed` | `payments` | Payments | Orders, Notifications | orderId, userId, reason |
| `WalletToppedUp` | `wallets` | Payments | Ledger | userId, amount |
| `RefundCompleted` | `refunds` | Refunds | Orders, Ledger, Notifications | refundId, orderId, userId, amount |

Event payloads are TypeScript types in the producer's `api/events.ts`, so consumers import the type, not the producer's internals.

Failure handling (build step 5): each consumer gets `<topic>.retry` with exponential backoff,
then `<topic>.dlq`. `POST /admin/dlq/replay` re-publishes DLQ messages.

## 6. Order lifecycle (state machine)

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /orders (stock reserved)
    PENDING --> CONFIRMED: PaymentCompleted
    PENDING --> CANCELLED: PaymentFailed (stock released)
    CONFIRMED --> PARTIALLY_REFUNDED: RefundCompleted (part)
    CONFIRMED --> REFUNDED: RefundCompleted (full)
    PARTIALLY_REFUNDED --> REFUNDED: RefundCompleted (rest)
```

**Design trade-off (interview talking point):** checkout reserves stock (Catalog) and saves the
order (Orders) in **one local DB transaction**, which is possible because it's a monolith with one
database. If Catalog became its own service, this would become a **saga** with a
`StockReserved`/`StockReservationFailed` step. Payment is already a saga: if it fails,
the compensation is **cancel order + release stock**.

## 7. Consistency guarantees (what each mechanism prevents)

| Problem | Mechanism | Where |
|---|---|---|
| Client retries `POST /orders` → duplicate order | `Idempotency-Key` header, unique `(user_id, idempotency_key)` | Orders |
| Two checkouts buy the last item | `UPDATE products SET stock = stock - :q WHERE id = :id AND stock >= :q` | Catalog |
| Two payments spend the same balance | `UPDATE wallets SET balance = balance - :a WHERE user_id = :u AND balance >= :a` | Payments |
| Kafka redelivers `OrderCreated` → double charge | Unique `payments.order_id` + `processed_events` table | Payments |
| DB commit succeeds but Kafka publish fails | **Transactional outbox** table, published by a poller | Orders, Payments, Refunds |
| Refund more than was paid | Check `sum(refunds) + new <= payment.amount` with a row lock on the payment | Refunds |
| Money record drifts from reality | Double-entry ledger + scheduled reconciliation | Ledger, Reconciliation |

## 8. REST API (first draft)

Paths use NestJS route syntax (`:id` is a route parameter, read with `@Param('id')`).

| Method | Path | Role | Module |
|---|---|---|---|
| GET | `/products`, `/products/:id` | public | Catalog |
| POST/PUT | `/admin/products` | ADMIN | Catalog |
| GET | `/cart` | CUSTOMER | Cart |
| POST | `/cart/items` | CUSTOMER | Cart |
| DELETE | `/cart/items/:productId` | CUSTOMER | Cart |
| POST | `/orders` (header `Idempotency-Key`) | CUSTOMER | Orders |
| GET | `/orders`, `/orders/:id` | CUSTOMER | Orders |
| GET | `/wallet` | CUSTOMER | Payments |
| POST | `/wallet/top-ups` (header `Idempotency-Key`) | CUSTOMER | Payments |
| POST | `/admin/refunds` (header `Idempotency-Key`) | ADMIN | Refunds |
| GET | `/notifications` | CUSTOMER | Notifications |
| POST | `/admin/dlq/replay` | ADMIN | shared |
| GET | `/admin/reconciliation/runs` | ADMIN | Reconciliation |
