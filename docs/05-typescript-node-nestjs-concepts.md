# 05 — TypeScript, Node.js and NestJS: Concepts for Beginners

This is the study guide for the stack. It explains each concept briefly, shows a small example,
and says **where you will use it in this project**. Read it alongside
[03 — Learning roadmap](03-learning-roadmap.md): Stage 0 of the roadmap walks through this file in
order, then each build part points back to the sections it needs.

Contents
1. [How the pieces fit together](#1-how-the-pieces-fit-together)
2. [Set up your machine](#2-set-up-your-machine)
3. [JavaScript essentials](#3-javascript-essentials)
4. [TypeScript essentials](#4-typescript-essentials)
5. [Node.js essentials](#5-nodejs-essentials)
6. [NestJS essentials](#6-nestjs-essentials)
7. [Project patterns in TypeScript](#7-project-patterns-in-typescript)
8. [Cheat sheet: Java / Spring → TypeScript / NestJS](#8-cheat-sheet-java--spring--typescript--nestjs)
9. [Learning resources](#9-learning-resources)

---

## 1. How the pieces fit together

| Piece | What it is | Analogy if you know Java |
|---|---|---|
| **JavaScript (JS)** | The language. Dynamic types. Runs in browsers and in Node.js. | — |
| **TypeScript (TS)** | JavaScript + static types. The compiler (`tsc`) checks types, then outputs plain JS. Types disappear at runtime. | Java's type checking, but erased at runtime |
| **Node.js** | A runtime that runs JS outside the browser (V8 engine + libuv for async I/O). | The JVM |
| **npm** | Package manager and script runner. `package.json` lists dependencies and scripts. | Maven (`pom.xml`) |
| **NestJS** | A backend framework on top of Node.js, with modules, dependency injection and decorators. Uses Express (or Fastify) underneath for HTTP. | Spring Boot |
| **TypeORM** | An ORM for TypeScript: entities with decorators, repositories, migrations. | JPA / Hibernate + Flyway |

```
your .ts files ──tsc / nest build──▶ dist/*.js ──node──▶ running app (NestJS on Express on Node.js)
```

## 2. Set up your machine

```bash
# Node.js LTS through nvm (lets you switch versions per project)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
nvm install --lts            # Node 24 LTS; Node 22 (already installed) also works
node -v && npm -v

npm install -g @nestjs/cli   # the `nest` command
nest new shopping-commercial --package-manager npm --strict
```

Editor: VS Code with the ESLint and Prettier extensions, or WebStorm/IntelliJ Ultimate.
Always keep `"strict": true` in `tsconfig.json`: it is what makes TypeScript useful.

---

## 3. JavaScript essentials

Learn these before TypeScript. TypeScript is JavaScript with types on top, so every JS rule still applies.

### 3.1 Variables, equality, null

```js
const price = 1999;         // cannot be reassigned (use by default)
let qty = 1;                // can be reassigned
// never use `var` (function-scoped, confusing)

1 === 1      // true   always use === and !==
'1' == 1     // true   == converts types: avoid it

let a;       // undefined: "no value yet"
let b = null // null: "deliberately empty"
```

**Truthy / falsy:** `0`, `''`, `null`, `undefined`, `NaN`, `false` are falsy. Careful:
`if (stock)` is false when stock is `0`. Use `stock > 0` or `stock !== undefined`.

`??` (nullish coalescing) and `?.` (optional chaining):
```js
const page = query.page ?? 1;          // 1 only if page is null/undefined (0 stays 0)
const city = user?.address?.city;      // undefined instead of a crash
```

### 3.2 Functions, objects, arrays

```js
function add(a, b) { return a + b; }
const add2 = (a, b) => a + b;                       // arrow function

const item = { productId: 'p1', qty: 2 };
const { productId, qty } = item;                    // destructuring
const updated = { ...item, qty: 3 };                // spread: copy + change (immutability)

const total = items
  .filter(i => i.qty > 0)
  .map(i => i.unitPrice * i.qty)
  .reduce((sum, x) => sum + x, 0);                  // used in Order.total()
```

### 3.3 Modules

```js
// money.ts
export class Money { /* ... */ }
export const ZERO = 0;

// order.ts
import { Money } from './money';
```
Each file is a module. Nothing is visible outside unless it is `export`ed.

### 3.4 Classes and `this`

```js
class Counter {
  #count = 0;                  // # = truly private at runtime
  increment() { this.#count++; }
}
```
`this` depends on **how a function is called**. Passing `obj.method` as a callback loses `this`;
arrow functions keep the surrounding `this`. NestJS mostly hides this problem, but you will meet it.

### 3.5 Asynchronous code: callbacks → Promises → async/await

Node.js never blocks while waiting for I/O (database, network, files). Instead it gives you a
**Promise**: a value that will arrive later.

```js
// Promise style
repo.findOne(id).then(product => console.log(product)).catch(err => console.error(err));

// async/await style (use this): reads like normal code
async function getProduct(id) {
  try {
    const product = await repo.findOne(id);    // pauses this function, NOT the whole server
    return product;
  } catch (err) {
    throw new NotFoundError(id);
  }
}

// run independent calls at the same time
const [product, stock] = await Promise.all([getProduct(id), getStock(id)]);
```

Rules:
- An `async` function **always returns a Promise**.
- **Always `await`** (or return) a Promise. A forgotten `await` is the most common Node.js bug: the
  error is lost and the code keeps going before the work is done. ESLint's
  `@typescript-eslint/no-floating-promises` rule catches it.
- `Promise.all` fails fast if one fails. `Promise.allSettled` waits for all.

### 3.6 Errors

```js
class OutOfStockError extends Error {
  constructor(productId) {
    super(`Product ${productId} is out of stock`);
    this.name = 'OutOfStockError';
  }
}
throw new OutOfStockError('p1');
```
There are no checked exceptions. Anything can be thrown, so `catch (e)` gives you `unknown` in TypeScript.

---

## 4. TypeScript essentials

### 4.1 Basic types and inference

```ts
let qty: number = 2;
let sku = 'ABC-1';                // inferred as string: no need to write the type
const ids: string[] = [];
function lineTotal(unitPrice: number, qty: number): number { return unitPrice * qty; }
```

### 4.2 `type` and `interface`

```ts
interface CartItem { productId: string; qty: number; }
type OrderId = string;
type Currency = 'USD' | 'EUR';      // union of literal types
```
Both describe the **shape** of an object. Use `interface` for object shapes and `type` for unions and
aliases. TypeScript is **structurally typed**: any object with the right fields fits, whatever its class.

### 4.3 Union types and narrowing (very important)

```ts
type OrderStatus = 'PENDING' | 'CONFIRMED' | 'CANCELLED' | 'PARTIALLY_REFUNDED' | 'REFUNDED';

type PaymentResult =
  | { kind: 'completed'; paymentId: string }
  | { kind: 'failed'; reason: string };          // a "discriminated union"

function handle(r: PaymentResult) {
  switch (r.kind) {
    case 'completed': return confirm(r.paymentId); // TS knows paymentId exists here
    case 'failed':    return cancel(r.reason);
    default: { const never: never = r; return never; } // compile error if a case is missing
  }
}
```
You will use this for order statuses, payment results and event types.

### 4.4 Generics

```ts
interface Page<T> { items: T[]; total: number; page: number; }
function first<T>(list: T[]): T | undefined { return list[0]; }
const p: Page<ProductDto> = { items: [], total: 0, page: 1 };
```

### 4.5 Utility types

```ts
type UpdateProduct = Partial<CreateProduct>;          // all fields optional
type ProductSummary = Pick<Product, 'id' | 'name'>;
type Frozen = Readonly<Money>;
type ByStatus = Record<OrderStatus, number>;
```

### 4.6 `any`, `unknown`, `never`

- `any` turns type checking off. Avoid it.
- `unknown` means "could be anything; check before use". Use it for JSON from Kafka or `catch (e)`.
- `never` means "cannot happen" (see the exhaustive `switch` above).

### 4.7 Classes, access modifiers, abstract classes

```ts
export class Order {
  private constructor(                    // force creation through the factory method
    readonly id: string,
    private status: OrderStatus,
    private readonly items: OrderItem[],
  ) {}

  static place(items: OrderItem[]): Order {
    if (items.length === 0) throw new DomainError('Order needs at least one item');
    return new Order(crypto.randomUUID(), 'PENDING', items);
  }
}

export abstract class CatalogApi {              // used as the public API of a module
  abstract reserveStock(productId: string, qty: number): Promise<void>;
}
```
`private` is only checked at compile time. Use `#field` if you need runtime privacy.
**Why abstract classes for module APIs?** Interfaces disappear at runtime, so NestJS cannot use an
interface as an injection token. An abstract class exists at runtime and works as one.

### 4.8 Decorators

`@Something()` above a class, method, property or parameter attaches metadata or wraps behaviour.
NestJS, class-validator and TypeORM are built on them: `@Controller()`, `@Get()`, `@IsInt()`, `@Entity()`.
They look like Java annotations but are functions that run when the class is defined.

### 4.9 `tsconfig.json` settings to understand

| Setting | Meaning |
|---|---|
| `strict: true` | All strict checks, including `strictNullChecks`: `string` cannot be `null` unless you write `string \| null` |
| `target` | Which JS version to output |
| `module` / `moduleResolution` | CommonJS or ES modules (NestJS uses CommonJS by default) |
| `experimentalDecorators`, `emitDecoratorMetadata` | Required by NestJS and TypeORM. `nest new` sets them. |
| `outDir: dist` | Where compiled JS goes |

---

## 5. Node.js essentials

### 5.1 The event loop (the most asked Node.js interview topic)

Node.js runs your JavaScript on **one main thread**. Slow work (database, network, disk) is handed to
the OS or libuv's thread pool, and when it finishes, its callback is queued. The **event loop** takes
callbacks from the queues and runs them one at a time.

```mermaid
flowchart LR
    Code[Your JS on the main thread] -->|await db query| Libuv[OS / libuv thread pool]
    Libuv -->|done| Queue[Callback queues]
    Queue -->|event loop picks next| Code
```

Order of execution:
1. The current synchronous code runs to the end.
2. **Microtasks**: resolved Promises (`await` continuations), `process.nextTick`.
3. **Macrotasks** in phases: timers (`setTimeout`), I/O callbacks, `setImmediate`, close callbacks.

```js
console.log('1');
setTimeout(() => console.log('4'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('2');
// prints 1 2 3 4
```

**Consequences for this project**
- One request's CPU-heavy work (a huge loop, big JSON parse, sync crypto) **blocks every other request**.
  Never use `*Sync` functions (`fs.readFileSync`, `bcrypt.hashSync`) inside request handlers.
- Node handles thousands of concurrent requests well when they are mostly waiting on I/O, which a shop backend is.
- **Race conditions still happen**: between two `await`s, another request can run and change shared
  state. Example: `const p = await find(); if (p.stock >= q) { p.stock -= q; await save(p); }`
  oversells under load. That is why stock uses one conditional `UPDATE` in the database.

### 5.2 Using more than one CPU core

| Tool | What it does | When |
|---|---|---|
| `worker_threads` | Real threads for CPU-heavy JS, communicating by messages | Image processing, heavy calculations |
| `cluster` / several containers | Several Node processes behind a load balancer | Scaling a web server. In Docker/Kubernetes, prefer more containers. |
| `child_process` | Run another program | Calling a CLI tool |

### 5.3 npm and `package.json`

```json
{
  "scripts": { "start:dev": "nest start --watch", "build": "nest build", "test": "jest" },
  "dependencies":    { "@nestjs/core": "^11.0.0" },
  "devDependencies": { "typescript": "^5.0.0", "jest": "^30.0.0" }
}
```
- `npm install <pkg>` adds a dependency. `npm install -D <pkg>` adds a dev dependency (build or test only).
- `package-lock.json` pins exact versions. **Commit it.** Use `npm ci` in CI for a clean, exact install.
- `^11.0.0` means "any 11.x.x" (semantic versioning: MAJOR.MINOR.PATCH).
- `npx <tool>` runs a tool without installing it globally.

### 5.4 Modules: CommonJS vs ES modules

| | CommonJS | ES modules (ESM) |
|---|---|---|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Loading | Synchronous | Asynchronous, supports top-level `await` |
| Used by | Older packages, NestJS's default output | Modern standard |

You write `import`/`export` in TypeScript either way. `tsc` converts to CommonJS for NestJS by default.

### 5.5 Environment, process, shutdown

```ts
const port = Number(process.env.PORT ?? 3000);
process.on('unhandledRejection', err => { logger.fatal(err); process.exit(1); });
app.enableShutdownHooks();   // NestJS: close DB/Kafka connections cleanly on SIGTERM
```

### 5.6 Streams and buffers (know the idea)

Streams process data in chunks instead of loading it all into memory: reading a large CSV, piping a
file to an HTTP response. Backpressure means a slow consumer tells a fast producer to pause.

---

## 6. NestJS essentials

### 6.1 The building blocks

| Concept | What it is | Example in this project |
|---|---|---|
| **Module** (`@Module`) | Groups related providers and controllers. Declares `imports`, `providers`, `controllers`, `exports`. | `CatalogModule`, `OrdersModule` |
| **Provider** (`@Injectable`) | Any class NestJS creates and injects: services, repositories, helpers | `PlaceOrderService` |
| **Dependency injection** | Nest builds providers and passes them into constructors | `constructor(private readonly catalog: CatalogApi) {}` |
| **Controller** (`@Controller`) | Maps HTTP routes to methods | `ProductsController` with `@Get(':id')` |
| **DTO + ValidationPipe** | Request body classes with class-validator decorators, checked automatically | `CreateProductDto` with `@IsString()`, `@IsInt()`, `@Min(0)` |
| **Pipe** | Transforms or validates input before the handler | `ParseUUIDPipe` on `:id` |
| **Guard** | Decides if a request may continue (auth, roles) | `JwtAuthGuard`, `RolesGuard` |
| **Interceptor** | Wraps the handler: logging, timing, mapping responses | Request timing metric |
| **Exception filter** | Turns thrown errors into HTTP responses | `ProblemDetailsFilter` → RFC 7807 JSON |
| **Middleware** | Runs before routing, Express style | Correlation ID |
| **Lifecycle hooks** | `onModuleInit`, `onApplicationShutdown` | Start/stop the Kafka consumer |

### 6.2 A module end to end

```ts
// catalog/api/catalog.api.ts — the ONLY thing other modules import
export abstract class CatalogApi {
  abstract reserveStock(productId: string, qty: number): Promise<void>;
  abstract releaseStock(productId: string, qty: number): Promise<void>;
}

// catalog/application/catalog.service.ts
@Injectable()
export class CatalogService implements CatalogApi {
  constructor(@InjectRepository(ProductEntity) private readonly repo: Repository<ProductEntity>) {}
  async reserveStock(productId: string, qty: number) { /* conditional UPDATE, see doc 02 */ }
  async releaseStock(productId: string, qty: number) { /* ... */ }
}

// catalog/web/create-product.dto.ts
export class CreateProductDto {
  @IsString() @Length(1, 64) sku!: string;
  @IsString() @Length(1, 200) name!: string;
  @IsInt() @Min(0) priceAmount!: number;
  @IsInt() @Min(0) stock!: number;
}

// catalog/web/products.controller.ts
@Controller('products')
export class ProductsController {
  constructor(private readonly service: CatalogService) {}

  @Public()
  @Get(':id')
  get(@Param('id', ParseUUIDPipe) id: string) { return this.service.getById(id); }
}

// catalog/catalog.module.ts
@Module({
  imports: [TypeOrmModule.forFeature([ProductEntity])],
  controllers: [ProductsController, AdminProductsController],
  providers: [CatalogService, { provide: CatalogApi, useExisting: CatalogService }],
  exports: [CatalogApi],                       // other modules can inject CatalogApi, nothing else
})
export class CatalogModule {}

// orders/orders.module.ts
@Module({ imports: [CatalogModule], providers: [PlaceOrderService] })
export class OrdersModule {}
```

### 6.3 Request lifecycle (what runs, in order)

```mermaid
flowchart LR
    R[Request] --> M[Middleware] --> G[Guards] --> I1[Interceptors before] --> P[Pipes] --> H[Controller handler]
    H --> I2[Interceptors after] --> Res[Response]
    H -. throws .-> F[Exception filters] --> Res
```

### 6.4 Global setup in `main.ts`

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule, { bufferLogs: true });
  app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
  app.useGlobalFilters(new ProblemDetailsFilter());
  app.enableShutdownHooks();
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```
`whitelist: true` drops unknown fields, so a client cannot sneak in `userId` or `status`.

### 6.5 Configuration

`@nestjs/config` loads `.env` and environment variables. Validate them at start-up so the app fails
fast with a clear message:
```ts
const Env = z.object({ DATABASE_URL: z.string().url(), PORT: z.coerce.number().default(3000) });
ConfigModule.forRoot({ isGlobal: true, validate: cfg => Env.parse(cfg) });
```

### 6.6 Provider scopes

Default scope is **singleton**: one instance for the whole app (like Spring). `Scope.REQUEST` creates
one per request but is slower and spreads to everything that depends on it. For per-request data
(user, correlation ID), use `AsyncLocalStorage` through `nestjs-cls` instead.

### 6.7 Transactions with `@Transactional()`

TypeORM alone needs you to pass an `EntityManager` into every repository call inside a transaction.
`@nestjs-cls/transactional` stores the transaction in `AsyncLocalStorage`, so a decorator is enough:

```ts
@Injectable()
export class PlaceOrderService {
  constructor(
    private readonly catalog: CatalogApi,
    private readonly orders: OrderRepository,
    private readonly outbox: OutboxWriter,
  ) {}

  @Transactional()                                  // one DB transaction for everything inside
  async placeOrder(userId: string, key: string, cart: CartItem[]) {
    for (const item of cart) await this.catalog.reserveStock(item.productId, item.qty);
    const order = Order.place(userId, key, cart);
    await this.orders.save(order);
    await this.outbox.add('orders', order.id, orderCreated(order));
    return order;
  }
}
```
If anything throws, everything rolls back, including the stock reservation.

### 6.8 Testing in NestJS

```ts
const moduleRef = await Test.createTestingModule({
  providers: [PlaceOrderService, { provide: CatalogApi, useValue: { reserveStock: jest.fn() } }],
}).compile();
const service = moduleRef.get(PlaceOrderService);
```
For HTTP tests, create the app from the testing module and call it with Supertest:
`await request(app.getHttpServer()).get('/products').expect(200)`.

---

## 7. Project patterns in TypeScript

### 7.1 `Money` value object

```ts
export class Money {
  private constructor(readonly amount: number, readonly currency: Currency) {}

  static of(amount: number, currency: Currency = 'USD'): Money {
    if (!Number.isSafeInteger(amount)) throw new DomainError('Money must be an integer number of cents');
    return new Money(amount, currency);
  }
  add(other: Money): Money { this.assertSame(other); return Money.of(this.amount + other.amount, this.currency); }
  times(qty: number): Money { return Money.of(this.amount * qty, this.currency); }
  isGreaterOrEqual(other: Money) { this.assertSame(other); return this.amount >= other.amount; }
  equals(other: Money) { return this.amount === other.amount && this.currency === other.currency; }
  private assertSame(o: Money) { if (o.currency !== this.currency) throw new DomainError('Currency mismatch'); }
}
```
Why not `19.99`? In JavaScript, `0.1 + 0.2 === 0.30000000000000004`. Integers of cents are exact.

### 7.2 Order aggregate with a state machine

```ts
const allowed: Record<OrderStatus, OrderStatus[]> = {
  PENDING: ['CONFIRMED', 'CANCELLED'],
  CONFIRMED: ['PARTIALLY_REFUNDED', 'REFUNDED'],
  PARTIALLY_REFUNDED: ['PARTIALLY_REFUNDED', 'REFUNDED'],
  CANCELLED: [],
  REFUNDED: [],
};

export class Order {
  // ...fields
  confirm()             { this.moveTo('CONFIRMED'); }
  cancel(reason: string){ this.moveTo('CANCELLED'); this.cancelReason = reason; }

  private moveTo(next: OrderStatus) {
    if (!allowed[this.status].includes(next)) throw new InvalidTransitionError(this.status, next);
    this.status = next;
  }
}
```
Status changes only through methods: that is **encapsulation** and protects the **invariants**.

### 7.3 Typed domain events

```ts
interface EventEnvelope<T extends string, P> {
  eventId: string; eventType: T; occurredAt: string; aggregateId: string; payload: P;
}
export type OrderCreated = EventEnvelope<'OrderCreated', { userId: string; totalAmount: number; currency: Currency }>;
export type OrdersEvent = OrderCreated | OrderConfirmed | OrderCancelled;   // consumers switch on eventType
```

### 7.4 Domain errors → HTTP

Domain code throws plain errors (`OutOfStockError`, `InsufficientFundsError`), with no NestJS imports.
One global exception filter maps them: `OutOfStockError` → 409, `NotFoundError` → 404,
validation → 400. The response body follows RFC 7807:
`{ "type": "...", "title": "Out of stock", "status": 409, "detail": "...", "instance": "/orders" }`.

---

## 8. Cheat sheet: Java / Spring → TypeScript / NestJS

| Java / Spring | TypeScript / NestJS |
|---|---|
| JVM, `java -jar app.jar` | Node.js, `node dist/main.js` |
| Maven `pom.xml`, `mvn verify` | `package.json`, `npm ci && npm test` |
| Maven multi-module | Folders under `src/modules/` + NestJS modules (or Nest monorepo libs) |
| `interface` | `interface` (compile time only) or `abstract class` (needed for DI tokens) |
| `record` | `interface`/`type` + `readonly`, or a class with `readonly` fields |
| `enum` | String literal union `'A' \| 'B'` (preferred) or TS `enum` |
| `Optional<T>` | `T \| undefined` with `?.` and `??` |
| `List<T>`, `Map<K,V>` | `T[]`, `Map<K, V>` or `Record<K, V>` |
| `long` money in cents | `number` (safe integer) or `bigint` |
| Checked exceptions | None. Throw `Error` subclasses. `catch (e: unknown)` |
| Threads, `ExecutorService` | Event loop + `async/await`. `worker_threads` for CPU work |
| `CompletableFuture` | `Promise` (`Promise.all`, `Promise.allSettled`) |
| `ThreadLocal` | `AsyncLocalStorage` (`nestjs-cls`) |
| `@SpringBootApplication`, `main()` | `AppModule` + `main.ts` with `NestFactory.create` |
| `@Component`, `@Service`, `@Repository` | `@Injectable()` |
| `@Autowired` / constructor injection | Constructor injection: `constructor(private readonly x: X) {}` |
| `@Qualifier`, `@Primary` | Custom tokens: `@Inject(TOKEN)`, `{ provide, useClass / useExisting / useFactory }` |
| `@Configuration` + `@Bean` | A module with `useFactory` providers |
| `@RestController`, `@RequestMapping` | `@Controller('path')` |
| `@GetMapping("/{id}")`, `@PathVariable` | `@Get(':id')`, `@Param('id')` |
| `@RequestParam`, `@RequestBody`, `@RequestHeader` | `@Query()`, `@Body()`, `@Headers('idempotency-key')` |
| Bean Validation `@Valid`, `@NotBlank` | `ValidationPipe` + class-validator `@IsNotEmpty()`, `@IsInt()` |
| `@RestControllerAdvice` + `@ExceptionHandler` | Exception filter (`@Catch()`, `APP_FILTER`) |
| Servlet filter / `HandlerInterceptor` | Middleware / interceptor |
| AOP aspect | Interceptor or custom decorator |
| Spring Security filter chain | Guards (`JwtAuthGuard`, `RolesGuard`) + Passport strategies |
| `@PreAuthorize("hasRole('ADMIN')")` | `@Roles('ADMIN')` + `RolesGuard` |
| `application.yml`, `@ConfigurationProperties` | `.env` + `@nestjs/config` + zod validation |
| Profiles | `NODE_ENV` + different env files |
| JPA `@Entity`, `JpaRepository` | TypeORM `@Entity`, `Repository<T>` |
| `@Version` | `@VersionColumn()` |
| `@Lock(PESSIMISTIC_WRITE)` | `.setLock('pessimistic_write')` |
| `@Transactional` | `@Transactional()` from `@nestjs-cls/transactional` |
| Flyway `V1__init.sql` | TypeORM migration class with `queryRunner.query(sql)` |
| Spring Kafka `@KafkaListener` | `@confluentinc/kafka-javascript` consumer started in `onModuleInit` |
| `@RetryableTopic` | Your own retry-topic + DLQ layer |
| Spring Cache `@Cacheable` | Cache-aside by hand with `ioredis` (or `@nestjs/cache-manager`) |
| `@Scheduled` | `@Cron()` / `@Interval()` from `@nestjs/schedule` |
| ShedLock | Postgres advisory lock `pg_try_advisory_lock` |
| Actuator health / metrics | `@nestjs/terminus` / `prom-client` |
| Logback + MDC | pino (`nestjs-pino`) + `AsyncLocalStorage` |
| JUnit 5, Mockito | Jest, `jest.fn()`, `jest.spyOn()` |
| `@SpringBootTest`, `@WebMvcTest` | `Test.createTestingModule()`, Supertest |
| ArchUnit | dependency-cruiser or ESLint `import/no-restricted-paths` |
| Testcontainers (Java) | Testcontainers for Node (`@testcontainers/postgresql`, …) |

---

## 9. Learning resources

Official, free, and up to date. Prefer these over random tutorials.

| Topic | Resource |
|---|---|
| JavaScript | MDN "JavaScript Guide" (developer.mozilla.org); javascript.info (parts 1 and the Promises chapter) |
| TypeScript | The TypeScript Handbook (typescriptlang.org/docs/handbook); "TypeScript for Java/C# programmers" page in the same docs |
| Node.js | nodejs.org/learn: "The Node.js Event Loop", "Don't Block the Event Loop", "Asynchronous work" |
| NestJS | docs.nestjs.com: read Overview → Fundamentals → Techniques (Database, Validation, Configuration, Task scheduling) → Security |
| TypeORM | typeorm.io: Entities, Repository API, Query Builder, Migrations, Transactions |
| Testing | jestjs.io "Getting Started"; docs.nestjs.com/fundamentals/testing; node.testcontainers.org |
| Kafka | Confluent's JavaScript client docs; "Kafka: The Definitive Guide" chapters 1–4 |
| Practice | Type Challenges (easy level) for TypeScript; rebuild small parts of this project from scratch |
