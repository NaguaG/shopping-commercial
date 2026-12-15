# 02 — Data Model

## Principles

- **One PostgreSQL database, one schema per module**: `catalog`, `orders`, `payments`, `refunds`,
  `ledger`, `notifications`, `reconciliation`. A module only touches its own schema.
- **No foreign keys across schemas.** Other modules' IDs are stored as plain columns
  (`user_id`, `order_id`). Foreign keys exist only *inside* a module (e.g. `order_items → orders`).
- **Money = `BIGINT` in minor units** (cents) + `currency CHAR(3)`. Never `FLOAT`/`DOUBLE`.
  The `pg` driver returns `BIGINT` as a **string** (to avoid precision loss), so every money column
  uses a TypeORM column transformer that turns it into an integer `number` and throws if it is not
  a safe integer (see below).
- **IDs = `UUID`** (generated in TypeScript with `crypto.randomUUID()`). `user_id` = Keycloak JWT `sub`.
- **Timestamps = `TIMESTAMPTZ`** (UTC).
- **`version` column** on mutable aggregates for TypeORM optimistic locking (`@VersionColumn`).
- Schemas are created with **TypeORM migrations** (plain SQL inside `up()` / `down()`), one folder per
  module: `src/modules/<module>/infrastructure/migrations/`. Never use `synchronize: true` outside throwaway experiments.
- Cart lives in **Redis**, so it has no table.

## Build order (create schemas in this order)

| Step | Schema | Tables | Why first |
|---|---|---|---|
| 1 | `catalog` | `products` | Nothing to buy without products |
| 1 | `orders` | `orders`, `order_items`, `outbox` | Checkout is the core flow |
| 3 | `payments` | `wallets`, `payments`, `top_ups`, `outbox`, `processed_events` | Completes the purchase |
| 4 | `ledger` | `journal_entries`, `ledger_lines`, `processed_events` | Money audit trail |
| 4 | `notifications` | `notifications`, `processed_events` | Customer messages |
| 6 | `refunds` | `refunds`, `outbox` | After the purchase flow works |
| 6 | `reconciliation` | `reconciliation_runs`, `reconciliation_issues` | Last safety net |

(Step numbers match the project build order in the README.)

```mermaid
erDiagram
    PRODUCTS {
        uuid id PK
        string sku UK
        bigint price_amount
        int stock
    }
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS {
        uuid id PK
        uuid user_id
        string status
        bigint total_amount
        string idempotency_key
    }
    ORDER_ITEMS {
        uuid order_id FK
        uuid product_id
        bigint unit_price_amount
        int quantity
    }
    WALLETS {
        uuid user_id PK
        bigint balance_amount
    }
    PAYMENTS {
        uuid id PK
        uuid order_id UK
        uuid user_id
        string status
    }
    REFUNDS {
        uuid id PK
        uuid order_id
        uuid payment_id
        bigint amount
    }
    JOURNAL_ENTRIES ||--|{ LEDGER_LINES : has
    JOURNAL_ENTRIES {
        uuid id PK
        string reference_type
        uuid reference_id
    }
    LEDGER_LINES {
        uuid entry_id FK
        string account
        string direction
        bigint amount
    }
```

(Lines between boxes = real foreign keys inside a module. Everything else is linked by ID only.)

### How a table maps to TypeScript (example: `catalog.products`)

```ts
// src/modules/catalog/infrastructure/product.entity.ts
import { Column, Entity, PrimaryColumn, VersionColumn } from 'typeorm';
import { moneyTransformer } from '../../../shared/money.transformer';

@Entity({ schema: 'catalog', name: 'products' })
export class ProductEntity {
  @PrimaryColumn('uuid') id!: string;
  @Column({ length: 64, unique: true }) sku!: string;
  @Column({ length: 200 }) name!: string;
  @Column({ type: 'bigint', name: 'price_amount', transformer: moneyTransformer }) priceAmount!: number;
  @Column({ type: 'char', length: 3 }) currency!: string;
  @Column('int') stock!: number;
  @VersionColumn() version!: number;
}

// src/shared/money.transformer.ts — BIGINT comes back from pg as a string
export const moneyTransformer = {
  to: (value: number) => value,
  from: (value: string | null) => {
    if (value === null) return null;
    const n = Number(value);
    if (!Number.isSafeInteger(n)) throw new Error(`Unsafe money amount: ${value}`);
    return n;
  },
};
```

The `ProductEntity` class is the **persistence model** (infrastructure). The `Product` class in
`domain/` is the **domain model** with the business rules. A small mapper converts between them, so
the domain never depends on TypeORM. (`!` tells TypeScript "TypeORM will set this field".)

---

## Step 1 — `catalog`

```sql
CREATE SCHEMA IF NOT EXISTS catalog;

CREATE TABLE catalog.products (
    id            UUID PRIMARY KEY,
    sku           VARCHAR(64)  NOT NULL UNIQUE,
    name          VARCHAR(200) NOT NULL,
    description   TEXT,
    price_amount  BIGINT       NOT NULL CHECK (price_amount >= 0),
    currency      CHAR(3)      NOT NULL DEFAULT 'USD',
    stock         INT          NOT NULL CHECK (stock >= 0),   -- DB refuses negative stock
    status        VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',     -- ACTIVE | INACTIVE
    version       BIGINT       NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX idx_products_status_name ON catalog.products (status, name);  -- product listing
```

Stock reservation (no overselling):
```sql
UPDATE catalog.products SET stock = stock - $1, version = version + 1
WHERE id = $2 AND stock >= $1;     -- 0 rows updated = out of stock
```

In TypeScript (TypeORM query builder; `affected` is the number of updated rows):
```ts
const result = await this.repo
  .createQueryBuilder()
  .update(ProductEntity)
  .set({ stock: () => 'stock - :qty', version: () => 'version + 1' })
  .where('id = :id AND stock >= :qty', { id: productId, qty })
  .execute();
if (result.affected === 0) throw new OutOfStockError(productId);
```
Postgres placeholders are `$1, $2…`. TypeORM's query builder uses named `:params` and converts them.

## Step 1 — `orders`

```sql
CREATE SCHEMA IF NOT EXISTS orders;

CREATE TABLE orders.orders (
    id               UUID PRIMARY KEY,
    user_id          UUID        NOT NULL,
    status           VARCHAR(30) NOT NULL,   -- PENDING | CONFIRMED | CANCELLED | PARTIALLY_REFUNDED | REFUNDED
    total_amount     BIGINT      NOT NULL CHECK (total_amount >= 0),
    refunded_amount  BIGINT      NOT NULL DEFAULT 0,
    currency         CHAR(3)     NOT NULL DEFAULT 'USD',
    idempotency_key  VARCHAR(100) NOT NULL,
    cancel_reason    VARCHAR(200),
    version          BIGINT      NOT NULL DEFAULT 0,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_orders_user_idem UNIQUE (user_id, idempotency_key)   -- duplicate checkout protection
);

CREATE INDEX idx_orders_user_created ON orders.orders (user_id, created_at DESC);  -- "my orders"

CREATE TABLE orders.order_items (
    id                 UUID PRIMARY KEY,
    order_id           UUID         NOT NULL REFERENCES orders.orders(id),
    product_id         UUID         NOT NULL,      -- catalog ID, no cross-schema FK
    product_name       VARCHAR(200) NOT NULL,      -- snapshot: price/name at purchase time
    unit_price_amount  BIGINT       NOT NULL,
    quantity           INT          NOT NULL CHECK (quantity > 0)
);

CREATE INDEX idx_order_items_order ON orders.order_items (order_id);
```

Why snapshot `product_name` and `unit_price_amount`? If the product price changes tomorrow,
yesterday's order must still show what the customer actually paid.

### Transactional outbox (same shape in `orders`, `payments`, `refunds`)

```sql
CREATE TABLE orders.outbox (
    id             UUID PRIMARY KEY,
    aggregate_id   UUID         NOT NULL,      -- orderId → becomes the Kafka key
    event_type     VARCHAR(100) NOT NULL,      -- OrderCreated, ...
    topic          VARCHAR(100) NOT NULL,
    payload        JSONB        NOT NULL,
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    published_at   TIMESTAMPTZ                 -- NULL = not sent yet
);

CREATE INDEX idx_outbox_unpublished ON orders.outbox (created_at) WHERE published_at IS NULL;
```

The order row and its outbox row are saved in **the same transaction**. A scheduled publisher
(`@Interval` from `@nestjs/schedule`) reads a batch with `SELECT … FOR UPDATE SKIP LOCKED`,
sends the rows to Kafka and sets `published_at`. So an event is never lost even if
Kafka is down at checkout time.

## Step 3 — `payments`

```sql
CREATE SCHEMA IF NOT EXISTS payments;

CREATE TABLE payments.wallets (
    user_id         UUID PRIMARY KEY,
    balance_amount  BIGINT      NOT NULL DEFAULT 0 CHECK (balance_amount >= 0),  -- never negative
    currency        CHAR(3)     NOT NULL DEFAULT 'USD',
    version         BIGINT      NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE payments.payments (
    id              UUID PRIMARY KEY,
    order_id        UUID        NOT NULL UNIQUE,   -- one payment per order → no double charge
    user_id         UUID        NOT NULL,
    amount          BIGINT      NOT NULL CHECK (amount > 0),
    currency        CHAR(3)     NOT NULL DEFAULT 'USD',
    status          VARCHAR(20) NOT NULL,          -- COMPLETED | FAILED
    failure_reason  VARCHAR(200),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_payments_user_created ON payments.payments (user_id, created_at DESC);
CREATE INDEX idx_payments_created ON payments.payments (created_at);  -- reconciliation scans

CREATE TABLE payments.top_ups (
    id               UUID PRIMARY KEY,
    user_id          UUID         NOT NULL,
    amount           BIGINT       NOT NULL CHECK (amount > 0),
    idempotency_key  VARCHAR(100) NOT NULL,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT uq_topups_user_idem UNIQUE (user_id, idempotency_key)
);

-- payments.outbox: same as orders.outbox

-- Idempotent consumer: remember which Kafka events were already handled
CREATE TABLE payments.processed_events (
    event_id      UUID PRIMARY KEY,
    processed_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Wallet debit (no double spending):
```sql
UPDATE payments.wallets SET balance_amount = balance_amount - $1, version = version + 1
WHERE user_id = $2 AND balance_amount >= $1;   -- 0 rows = insufficient funds
```

## Step 4 — `ledger`

Double-entry bookkeeping: every money movement is one **journal entry** with at least two
**lines**, and **total debits = total credits**. Rows are insert-only (never updated or deleted).

```sql
CREATE SCHEMA IF NOT EXISTS ledger;

CREATE TABLE ledger.journal_entries (
    id              UUID PRIMARY KEY,
    reference_type  VARCHAR(30) NOT NULL,   -- PAYMENT | REFUND | TOP_UP
    reference_id    UUID        NOT NULL,   -- paymentId / refundId / topUpId
    description     VARCHAR(200),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT uq_entry_reference UNIQUE (reference_type, reference_id)  -- one entry per business event
);

CREATE TABLE ledger.ledger_lines (
    id         UUID PRIMARY KEY,
    entry_id   UUID         NOT NULL REFERENCES ledger.journal_entries(id),
    account    VARCHAR(100) NOT NULL,   -- e.g. customer_wallet:{userId}, store_revenue, cash_in
    direction  VARCHAR(6)   NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount     BIGINT       NOT NULL CHECK (amount > 0),
    currency   CHAR(3)      NOT NULL DEFAULT 'USD'
);

CREATE INDEX idx_ledger_lines_entry   ON ledger.ledger_lines (entry_id);
CREATE INDEX idx_ledger_lines_account ON ledger.ledger_lines (account);

-- ledger.processed_events: same as payments.processed_events
```

| Business event | DEBIT | CREDIT |
|---|---|---|
| Top-up $50 | `cash_in` 5000 | `customer_wallet:{user}` 5000 |
| Payment $30 | `customer_wallet:{user}` 3000 | `store_revenue` 3000 |
| Refund $10 | `store_revenue` 1000 | `customer_wallet:{user}` 1000 |

Check: the wallet balance = credits − debits on `customer_wallet:{user}`. Reconciliation verifies this.

## Step 4 — `notifications`

```sql
CREATE SCHEMA IF NOT EXISTS notifications;

CREATE TABLE notifications.notifications (
    id          UUID PRIMARY KEY,
    user_id     UUID         NOT NULL,
    type        VARCHAR(50)  NOT NULL,   -- ORDER_CONFIRMED | PAYMENT_FAILED | REFUND_COMPLETED ...
    channel     VARCHAR(10)  NOT NULL,   -- EMAIL | IN_APP
    subject     VARCHAR(200) NOT NULL,
    body        TEXT         NOT NULL,
    status      VARCHAR(10)  NOT NULL,   -- PENDING | SENT | FAILED
    event_id    UUID         NOT NULL,   -- the Kafka event that caused it
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    sent_at     TIMESTAMPTZ,
    CONSTRAINT uq_notification_event_channel UNIQUE (event_id, channel)  -- no duplicate emails
);

CREATE INDEX idx_notifications_user_created ON notifications.notifications (user_id, created_at DESC);
```

## Step 6 — `refunds`

```sql
CREATE SCHEMA IF NOT EXISTS refunds;

CREATE TABLE refunds.refunds (
    id               UUID PRIMARY KEY,
    order_id         UUID         NOT NULL,
    payment_id       UUID         NOT NULL,
    user_id          UUID         NOT NULL,
    amount           BIGINT       NOT NULL CHECK (amount > 0),
    currency         CHAR(3)      NOT NULL DEFAULT 'USD',
    reason           VARCHAR(200),
    status           VARCHAR(20)  NOT NULL,   -- COMPLETED | FAILED
    idempotency_key  VARCHAR(100) NOT NULL UNIQUE,
    requested_by     UUID         NOT NULL,   -- admin user id
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX idx_refunds_order ON refunds.refunds (order_id);

-- refunds.outbox: same as orders.outbox
```

## Step 6 — `reconciliation`

```sql
CREATE SCHEMA IF NOT EXISTS reconciliation;

CREATE TABLE reconciliation.reconciliation_runs (
    id            UUID PRIMARY KEY,
    started_at    TIMESTAMPTZ NOT NULL,
    finished_at   TIMESTAMPTZ,
    status        VARCHAR(20) NOT NULL,   -- RUNNING | OK | MISMATCH | FAILED
    checked_count INT         NOT NULL DEFAULT 0,
    issue_count   INT         NOT NULL DEFAULT 0
);

CREATE TABLE reconciliation.reconciliation_issues (
    id            UUID PRIMARY KEY,
    run_id        UUID         NOT NULL REFERENCES reconciliation.reconciliation_runs(id),
    issue_type    VARCHAR(50)  NOT NULL,   -- MISSING_LEDGER_ENTRY | AMOUNT_MISMATCH | WALLET_BALANCE_MISMATCH
    reference_id  UUID         NOT NULL,
    details       TEXT,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

## Redis (Cart + cache) — no SQL

| Key | Type | Value | TTL |
|---|---|---|---|
| `cart:{userId}` | Hash | field `productId` → quantity | 7 days, refreshed on change |
| `product:{productId}` | String | product JSON | 10 minutes; deleted when admin updates the product |

Redis is accessed with the `ioredis` client:
```ts
const key = `cart:${userId}`;
await redis.hincrby(key, productId, qty);   // add qty of a product
await redis.expire(key, 7 * 24 * 3600);     // refresh the 7-day TTL
```
