# 04 — Interview Question Bank (TypeScript · Node.js · NestJS)

The question bank for a **TypeScript / Node.js / NestJS backend** role, grouped by topic. It was
converted from the original Java/Spring (Antra) list: language-specific questions were replaced
with their JavaScript, TypeScript, Node.js, NestJS and TypeORM equivalents, and topic areas that
don't depend on the language (databases, Kafka, Redis, DDD, payments, system design, behavioral)
were kept.

**Legend**
- 🔨 P2 = you **build** this in Part 2 of the project → answer with your own code as the example
- 🧱 S0 = covered in Stage 0 (foundations) of the roadmap
- 📖 = read-only topic (not in the project, still asked)

**How to answer any concept question (30–90 seconds):**
1. **Definition** in one sentence
2. **How it works** (2–3 points)
3. **Example from my project** ("In my e-commerce project, I used it for…")
4. **Trade-off / pitfall** (shows seniority)

Study plan: follow [03 — Learning roadmap](03-learning-roadmap.md); each part lists which IDs to
study. Concept explanations are in [05 — Concepts](05-typescript-node-nestjs-concepts.md).

---

## 1. JavaScript (JS) 🧱 S0

| ID | Question |
|---|---|
| JS-1 | `var` vs `let` vs `const` |
| JS-2 | Primitive types vs objects; what does `typeof null` return and why? |
| JS-3 | `==` vs `===` |
| JS-4 | `null` vs `undefined` |
| JS-5 | Truthy and falsy values — what bug can `if (stock)` cause? |
| JS-6 | Hoisting and the temporal dead zone |
| JS-7 | Scope and closures — give an example |
| JS-8 | How is `this` decided? Arrow functions vs regular functions |
| JS-9 | `call` vs `apply` vs `bind` |
| JS-10 | Prototypes and prototypal inheritance; is `class` just syntax sugar? |
| JS-11 | Are objects passed by value or by reference? |
| JS-12 | Shallow vs deep copy (spread, `structuredClone`) |
| JS-13 | Destructuring, spread and rest |
| JS-14 | `map` vs `forEach` vs `filter` vs `reduce` vs `find` vs `some`/`every` |
| JS-15 | Which array methods mutate (`push`, `sort`, `splice`) and which return new arrays? |
| JS-16 | `Map`/`Set` vs plain objects; what is a `WeakMap` for? |
| JS-17 | Callbacks and "callback hell" |
| JS-18 | Promises: states (pending, fulfilled, rejected), chaining with `then`/`catch` |
| JS-19 | `async`/`await` — how do you handle errors? |
| JS-20 | What does `await` actually do? Does it block the thread? |
| JS-21 | Optional chaining `?.` and nullish coalescing `??` vs `\|\|` |
| JS-22 | Modules: named vs default exports |
| JS-23 | `const` vs `Object.freeze` — what is really immutable? |
| JS-24 | Why is `0.1 + 0.2 !== 0.3`? How do you store money? 🔨 P1 |
| JS-25 | Built-in error types; writing custom `Error` subclasses 🔨 P1 |
| JS-26 | How do you design errors and map them to HTTP responses? 🔨 P1 |
| JS-27 | `JSON.stringify` pitfalls (`Date`, `bigint`, `undefined`, circular objects) |
| JS-28 | Generators and iterators (know the idea) |
| JS-29 | Debounce vs throttle |
| JS-30 | Which modern JS (ES2015+) features do you use most? |

## 2. TypeScript (TS) 🧱 S0

| ID | Question |
|---|---|
| TS-1 | What is TypeScript and why use it? Do types exist at runtime? |
| TS-2 | `type` vs `interface` |
| TS-3 | `any` vs `unknown` vs `never` |
| TS-4 | Union vs intersection types |
| TS-5 | Literal types; `enum` vs a union of string literals |
| TS-6 | Type narrowing: `typeof`, `instanceof`, `in`, discriminated unions |
| TS-7 | Exhaustiveness checking with `never` 🔨 P2 |
| TS-8 | Generics and constraints (`<T extends …>`) |
| TS-9 | Utility types: `Partial`, `Pick`, `Omit`, `Record`, `Readonly`, `ReturnType` |
| TS-10 | Structural vs nominal typing; branded types (e.g. `OrderId`) |
| TS-11 | `strictNullChecks`; optional property `x?: T` vs `x: T \| undefined` |
| TS-12 | Access modifiers; `private` vs `#private`; `readonly` |
| TS-13 | Abstract class vs interface — and why NestJS needs abstract classes (or tokens) for DI 🔨 P1 |
| TS-14 | What are decorators and how does NestJS use them? |
| TS-15 | Type assertions (`as`) and the non-null operator `!` — why are they risky? |
| TS-16 | User-defined type guards (`value is T`) |
| TS-17 | `keyof`, `typeof`, indexed access types, mapped types |
| TS-18 | Conditional types and `infer` (know the idea) |
| TS-19 | Important `tsconfig.json` options (`strict`, `target`, `module`, `paths`) |
| TS-20 | `.d.ts` declaration files and `@types/*` packages |
| TS-21 | Types are erased at runtime — so how do you validate external input (HTTP, Kafka)? 🔨 P1 P4 |
| TS-22 | Function overloads |
| TS-23 | The `satisfies` operator |
| TS-24 | How would you model a state machine with types? 🔨 P2 |
| TS-25 | Common TypeScript mistakes you have seen |

## 3. Node.js runtime and concurrency (NODE)

| ID | Question |
|---|---|
| NODE-1 | What is Node.js? (V8 + libuv) What is it good and bad at? 🧱 S0 |
| NODE-2 | "Node is single-threaded" — what does that really mean? 🧱 S0 |
| NODE-3 | Explain the event loop and its phases 🧱 S0 |
| NODE-4 | Microtasks vs macrotasks; `process.nextTick` vs `setImmediate` vs `setTimeout(fn, 0)` 🧱 S0 |
| NODE-5 | Blocking vs non-blocking I/O; why never use `*Sync` functions in request handlers 🔨 P5 |
| NODE-6 | The libuv thread pool — what uses it (fs, `dns.lookup`, crypto, zlib)? `UV_THREADPOOL_SIZE` |
| NODE-7 | How do you handle CPU-heavy work? (`worker_threads`) |
| NODE-8 | `cluster` vs `worker_threads` vs `child_process` vs running more containers |
| NODE-9 | CommonJS vs ES modules |
| NODE-10 | `package.json`, `package-lock.json`, semver; `npm ci` vs `npm install` 🔨 P0 |
| NODE-11 | `dependencies` vs `devDependencies` vs `peerDependencies` |
| NODE-12 | Environment variables and the `process` object; how do you validate config? 🔨 P0 |
| NODE-13 | Can race conditions happen in single-threaded Node? Show one and fix it 🔨 P2 |
| NODE-14 | `Promise.all` vs `allSettled` vs `race` vs `any` |
| NODE-15 | Unhandled promise rejections — what happens and how do you handle them? |
| NODE-16 | Floating promises (a forgotten `await`) — what goes wrong and how do you prevent it? |
| NODE-17 | The `EventEmitter` pattern 🔨 P4 |
| NODE-18 | Streams: readable, writable, transform; backpressure; `pipeline` |
| NODE-19 | What is a `Buffer`? |
| NODE-20 | Memory leaks in Node: common causes and how to find them (heap snapshots) 🔨 P9 |
| NODE-21 | How V8 garbage collection works (young and old generations) |
| NODE-22 | Graceful shutdown: SIGTERM, stop accepting requests, drain consumers, close pools 🔨 P4 |
| NODE-23 | What is `AsyncLocalStorage` and why is it useful? 🔨 P2 P9 |
| NODE-24 | How do you profile a slow Node.js app? (`--inspect`, event-loop lag, clinic.js) |
| NODE-25 | Where did you deal with concurrency in your project? 🔨 |

## 4. OOP and SOLID (OOP)

| ID | Question |
|---|---|
| OOP-1 | What is OOP? The 4 pillars: encapsulation, inheritance, polymorphism, abstraction |
| OOP-2 | Encapsulation — example from your code 🔨 P2 (`Order` changes status only through methods) |
| OOP-3 | Polymorphism in TypeScript (method overriding, interfaces, structural typing) |
| OOP-4 | Abstraction vs encapsulation |
| OOP-5 | SOLID principles — one example each (in NestJS terms) |
| OOP-6 | Composition vs inheritance — which do you prefer and why? |

## 5. NestJS (NEST)

| ID | Question |
|---|---|
| NEST-1 | What is NestJS? Why use it instead of plain Express? 🧱 S0 |
| NEST-2 | Express vs Fastify platform adapters |
| NEST-3 | Modules: `imports`, `providers`, `controllers`, `exports`; feature, shared and global modules |
| NEST-4 | What is a provider? What does `@Injectable()` do? |
| NEST-5 | How does Nest's dependency injection resolve constructor parameters? (`emitDecoratorMetadata`, `reflect-metadata`) |
| NEST-6 | Custom providers: `useClass`, `useValue`, `useFactory`, `useExisting`; injection tokens 🔨 P1 P3 |
| NEST-7 | Why can't you inject an interface? Alternatives (abstract class, string or symbol token) 🔨 P1 |
| NEST-8 | Provider scopes: default (singleton), `REQUEST`, `TRANSIENT` — costs of request scope |
| NEST-9 | Circular dependencies: `forwardRef()`, and why redesigning is usually better |
| NEST-10 | Dynamic modules: `forRoot`, `forRootAsync`, `forFeature` |
| NEST-11 | What happens when a Nest app starts? (`NestFactory`, module scan, DI graph, lifecycle hooks, `listen`) 🔨 P0 |
| NEST-12 | Controllers and route decorators; `@Param` vs `@Query` vs `@Body` vs `@Headers` 🔨 P1 |
| NEST-13 | DTOs, class-validator and class-transformer; `ValidationPipe` options (`whitelist`, `transform`) 🔨 P1 |
| NEST-14 | Pipes: built-in (`ParseUUIDPipe`, `ParseIntPipe`) and custom pipes |
| NEST-15 | Guards: what they do, `ExecutionContext`, `Reflector` 🔨 P8 |
| NEST-16 | Interceptors: use cases; why they use RxJS Observables |
| NEST-17 | Exception filters; the `HttpException` hierarchy; a global filter for domain errors 🔨 P1 |
| NEST-18 | Middleware vs guard vs interceptor vs pipe vs filter — order in the request lifecycle |
| NEST-19 | Custom decorators: `createParamDecorator` (`@CurrentUser`), `SetMetadata` (`@Roles`, `@Public`) 🔨 P8 |
| NEST-20 | Configuration with `@nestjs/config`; validating environment variables 🔨 P0 |
| NEST-21 | Transactions in NestJS + TypeORM: `DataSource.transaction`, `QueryRunner`, `@Transactional()` 🔨 P2 |
| NEST-22 | Lifecycle hooks: `onModuleInit`, `onApplicationBootstrap`, `onModuleDestroy`, `onApplicationShutdown` 🔨 P4 |
| NEST-23 | Task scheduling with `@Cron` / `@Interval` — what happens with 3 instances? 🔨 P7 |
| NEST-24 | In-process events (`@nestjs/event-emitter`) vs Kafka — when to use each 🔨 P4 |
| NEST-25 | Caching: `@nestjs/cache-manager`, `CacheInterceptor` vs manual cache-aside 🔨 P3 |
| NEST-26 | Health checks with `@nestjs/terminus` 🔨 P9 |
| NEST-27 | Logging: built-in `Logger` vs pino; structured logs 🔨 P9 |
| NEST-28 | Testing: `Test.createTestingModule`, `overrideProvider`, e2e tests 🔨 P1 |
| NEST-29 | OpenAPI / Swagger with `@nestjs/swagger` |
| NEST-30 | `@nestjs/microservices`: transports; `@MessagePattern` vs `@EventPattern` 📖 |
| NEST-31 | Nest monorepo mode: apps and libs 📖 |
| NEST-32 | How do you structure a large NestJS app? (feature modules, DDD layers) 🔨 |
| NEST-33 | NestJS performance: Fastify, avoiding request scope, compression, connection pools 📖 |
| NEST-34 | How would you upgrade a NestJS major version safely? 📖 |
| NEST-35 | RxJS basics in NestJS: Observable vs Promise |

## 6. REST and HTTP (REST)

| ID | Question |
|---|---|
| REST-1 | HTTP methods |
| REST-2 | HTTP status codes — the main 2xx, 3xx, 4xx, 5xx |
| REST-3 | POST vs PUT vs PATCH |
| REST-4 | RESTful principles |
| REST-5 | Safe vs idempotent methods |
| REST-6 | API versioning options (NestJS `enableVersioning`) |
| REST-7 | Pagination, filtering, sorting 🔨 P1 |
| REST-8 | 401 vs 403; 400 vs 422; when 409? |
| REST-9 | What is an `Idempotency-Key` header and how did you implement it? 🔨 P2 |
| REST-10 | REST vs GraphQL vs gRPC |
| REST-11 | How do you document APIs? (OpenAPI / `@nestjs/swagger`) |
| REST-12 | How would you rate-limit an API? (`@nestjs/throttler`, Redis token bucket) |

## 7. TypeORM and ORMs (ORM)

| ID | Question |
|---|---|
| ORM-1 | What is an ORM? Pros and cons |
| ORM-2 | Raw SQL (`pg`) vs query builder vs ORM; TypeORM vs Prisma vs MikroORM vs Drizzle |
| ORM-3 | Entities and column decorators; mapping an entity to a Postgres schema 🔨 P1 |
| ORM-4 | Repository API vs `EntityManager` vs `QueryBuilder` |
| ORM-5 | `save()` vs `insert()` vs `update()` — what does `save()` actually do? |
| ORM-6 | Find options vs query builder vs raw queries |
| ORM-7 | Selecting only the columns you need; mapping to DTOs |
| ORM-8 | Why migrations instead of `synchronize: true`? 🔨 P1 |
| ORM-9 | Lazy vs eager relations in TypeORM |
| ORM-10 | Relations: `OneToMany` / `ManyToOne`, owning side, `JoinColumn` 🔨 P2 (Order ↔ OrderItem) |
| ORM-11 | How do you find and fix the N+1 problem? 🔨 P2 |
| ORM-12 | Cascade options; orphaned rows |
| ORM-13 | Transactions: `DataSource.transaction`, `QueryRunner`, `@Transactional()` 🔨 P2 |
| ORM-14 | Choosing an isolation level for a TypeORM transaction |
| ORM-15 | Optimistic vs pessimistic locking (`@VersionColumn`, `setLock('pessimistic_write')`) 🔨 P2 P7 |
| ORM-16 | How do you handle `OptimisticLockVersionMismatchError`? (retry) |
| ORM-17 | `SELECT … FOR UPDATE SKIP LOCKED` with TypeORM 🔨 P4 P7 |
| ORM-18 | Batch inserts and updates |
| ORM-19 | Query performance checklist (indexes, joins, projections, pagination) |
| ORM-20 | Why does `pg` return `BIGINT` as a string, and how do you handle it? 🔨 P1 |
| ORM-21 | Why separate the domain model from the persistence entity? 🔨 P1 |
| ORM-22 | Pitfalls: `synchronize` in production, query logging, connection pool size |

## 8. Databases and SQL (DB)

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
| DB-13 | Database deadlocks — cause and prevention |
| DB-14 | `SELECT ... FOR UPDATE` and `SKIP LOCKED` 🔨 P4 (outbox poller) P7 |
| DB-15 | SQL vs NoSQL — when to use each |
| DB-16 | NoSQL types: document, key-value, wide-column, graph |
| DB-17 | CAP theorem |
| DB-18 | Replication and read replicas |
| DB-19 | Sharding vs partitioning |
| DB-20 | Connection pooling (`pg` pool size, PgBouncer) |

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
| DB-29 | 🔨 P7 Completed payments with no ledger entry | `SELECT p.id FROM payments.payments p LEFT JOIN ledger.journal_entries j ON j.reference_type = 'PAYMENT' AND j.reference_id = p.id WHERE p.status = 'COMPLETED' AND j.id IS NULL;` |
| DB-30 | 🔨 Top 5 products by quantity sold | `SELECT product_id, SUM(quantity) q FROM orders.order_items GROUP BY product_id ORDER BY q DESC LIMIT 5;` |

## 9. Domain-Driven Design (DDD) 🔨 whole project

| ID | Question |
|---|---|
| DDD-1 | What is DDD and why use it? |
| DDD-2 | What is a bounded context? Name yours |
| DDD-3 | Ubiquitous language — example |
| DDD-4 | Entity vs value object (`Order` vs `Money`) |
| DDD-5 | Aggregate and aggregate root — rules (one transaction per aggregate, reference by ID) |
| DDD-6 | Domain event — naming, contents |
| DDD-7 | Repository in DDD vs DAO vs a TypeORM `Repository<T>` |
| DDD-8 | Domain service vs application service |
| DDD-9 | Anti-corruption layer |
| DDD-10 | Context map — how do your modules depend on each other? |
| DDD-11 | Modular monolith vs microservices — how DDD helps either |
| DDD-12 | How did you apply DDD in a NestJS project? (your 2-minute answer) |

## 10. Kafka and event-driven architecture (K) 🔨 P4–P6

| ID | Question |
|---|---|
| K-1 | What is Kafka? Typical use cases |
| K-2 | Topic, partition, offset, broker |
| K-3 | Producer, consumer, consumer group |
| K-4 | How does Kafka guarantee ordering? (key → same partition) |
| K-5 | What is rebalancing? |
| K-6 | Auto vs manual offset commit — when do you commit in your consumer? |
| K-7 | At-most-once vs at-least-once vs exactly-once |
| K-8 | Idempotent producer; `acks=all`; `min.insync.replicas` |
| K-9 | Kafka transactions / exactly-once — limits |
| K-10 | Replication factor, leader, ISR |
| K-11 | KRaft vs ZooKeeper |
| K-12 | Retry strategies (blocking vs non-blocking retry topics) |
| K-13 | What is a DLQ? How do you replay it? |
| K-14 | What is a poison message? |
| K-15 | Consumer lag — how to monitor and fix |
| K-16 | Transactional outbox pattern — what problem does it solve? |
| K-17 | Idempotent consumer — how? |
| K-18 | Kafka vs RabbitMQ vs BullMQ (Redis-based job queue, common in Node) |
| K-19 | Schema evolution (Avro / JSON schema, schema registry) |
| K-20 | Event-driven architecture — pros and cons |

## 11. Caching and Redis (RED) 🔨 P3

| ID | Question |
|---|---|
| RED-1 | What is Redis and why is it fast? |
| RED-2 | Redis data types (string, hash, list, set, sorted set, stream) |
| RED-3 | TTL and eviction policies (LRU, LFU) |
| RED-4 | Persistence: RDB vs AOF |
| RED-5 | Cache-aside vs write-through vs write-behind |
| RED-6 | Cache invalidation strategies |
| RED-7 | Cache stampede, penetration, avalanche — and fixes |
| RED-8 | Distributed lock with Redis (`SET NX PX`, Redlock) |
| RED-9 | Redis Sentinel vs Cluster |
| RED-10 | Caching in NestJS: `@nestjs/cache-manager` vs `ioredis` by hand |
| RED-11 | What should you NOT cache? |
| RED-12 | Redis vs Memcached; Redis vs an in-process `Map` cache in Node |

## 12. Security: OAuth2, JWT, RBAC in NestJS (SEC) 🔨 P8

| ID | Question |
|---|---|
| SEC-1 | Authentication vs authorization |
| SEC-2 | How do you implement authentication in a NestJS app? |
| SEC-3 | Guards and Passport strategies — how do they fit together? |
| SEC-4 | Core pieces: Passport strategy, `validate()`, `AuthGuard('jwt')`, `request.user` |
| SEC-5 | Supporting several authentication methods (several strategies; `AuthGuard(['jwt', 'api-key'])`) |
| SEC-6 | Global guard (`APP_GUARD`) + `@Public()` opt-out — why secure by default? |
| SEC-7 | Where does the current user live during a request? (`request.user`, `AsyncLocalStorage`) |
| SEC-8 | How do you add API-key authentication? (custom guard or strategy) |
| SEC-9 | How do you check roles? `RolesGuard` + `Reflector` + `@Roles()` |
| SEC-10 | Guards at app, controller and handler level — how are they combined? |
| SEC-11 | How do you harden a NestJS API? (`helmet`, CORS, `@nestjs/throttler`, `ValidationPipe` whitelist) |
| SEC-12 | How do you secure REST APIs in general? |
| SEC-13 | Where and how do you store passwords? (bcrypt/argon2, async hashing, never plain text) |
| SEC-14 | What is a JWT? Structure (header.payload.signature) |
| SEC-15 | How does JWT authentication work end to end? |
| SEC-16 | How does an API validate a JWT? (issuer, audience, JWKS public key, expiry) |
| SEC-17 | Access token vs refresh token |
| SEC-18 | JWT vs server sessions; how to revoke a JWT |
| SEC-19 | What is OAuth2? Roles: resource owner, client, authorization server, resource server |
| SEC-20 | OAuth2 flows: authorization code + PKCE, client credentials |
| SEC-21 | OAuth2 vs OpenID Connect |
| SEC-22 | How do you integrate Keycloak with NestJS? (`passport-jwt` + `jwks-rsa`) |
| SEC-23 | RBAC vs ABAC |
| SEC-24 | CSRF — why don't stateless bearer-token APIs need CSRF tokens? |
| SEC-25 | CORS |
| SEC-26 | Service-to-service security (client credentials, mTLS) |
| SEC-27 | How do you protect `/metrics` and health endpoints? |
| SEC-28 | OWASP top risks: SQL injection, XSS, broken access control, prototype pollution |
| SEC-29 | How do you make sure a user only sees their own orders? 🔨 P8 |
| SEC-30 | How do you test secured endpoints? |

## 13. Testing (T) 🔨 every part

| ID | Question |
|---|---|
| T-1 | Unit testing vs integration testing |
| T-2 | What tools do you use? (Jest, Supertest, `@nestjs/testing`, Testcontainers, k6) |
| T-3 | What is a mock? (`jest.fn()`) |
| T-4 | Mock vs spy vs stub (`jest.spyOn`) |
| T-5 | `mockReturnValue` vs `mockResolvedValue` vs `mockImplementation` |
| T-6 | `toHaveBeenCalledWith`, `mock.calls` — checking how a mock was used |
| T-7 | Parameterised tests with `test.each` / `describe.each` |
| T-8 | What is TDD? Red–green–refactor |
| T-9 | How do you test a backend API? (Supertest against the Nest app) |
| T-10 | How do you write clean tests? (Arrange–Act–Assert, naming, one behaviour per test) |
| T-11 | Unit test with `Test.createTestingModule` vs a full-app e2e test |
| T-12 | `overrideProvider()` vs passing `useValue` mocks |
| T-13 | Testcontainers — why not SQLite or an in-memory fake? |
| T-14 | How do you test Kafka consumers and producers? |
| T-15 | How do you test concurrency? (two buyers, last item, `Promise.all`) 🔨 P2 |
| T-16 | Test pyramid |
| T-17 | Code coverage (`jest --coverage`) — what's a good number and why it's not enough |
| T-18 | Contract testing (Pact) 📖 |
| T-19 | Flaky and async tests: forgotten `await`, open handles, fake timers |
| T-20 | How do you test an application without code? (Postman, manual/exploratory, black-box) |
| T-21 | Load testing — what did you measure? (k6: req/s, p95) 🔨 P10 |
| T-22 | Testing secured endpoints (sign a test JWT, or override the guard) 🔨 P8 |
| T-23 | Test data management (builders, fixtures, cleaning the DB between tests) |
| T-24 | What tests did you write in your last project? |
| T-25 | Your testing experience overall |

## 14. Microservices and system architecture (MS)

| ID | Question |
|---|---|
| MS-1 | Monolith vs microservices — pros and cons |
| MS-2 | What is a modular monolith? Why did you choose it? 🔨 |
| MS-3 | How do you decompose a system into services? |
| MS-4 | Sync (REST/gRPC) vs async (events) communication |
| MS-5 | Saga: choreography vs orchestration 🔨 P4 |
| MS-6 | Why avoid two-phase commit (2PC)? |
| MS-7 | How do you handle distributed transactions? |
| MS-8 | Eventual consistency — how do you explain it to the business? |
| MS-9 | Database per service |
| MS-10 | Circuit breaker (`opossum` in Node) |
| MS-11 | Timeouts (`AbortController`), retries with backoff, bulkhead |
| MS-12 | Idempotency across services |
| MS-13 | API Gateway |
| MS-14 | Service discovery |
| MS-15 | Centralized configuration and secrets |
| MS-16 | Distributed tracing |
| MS-17 | Security between services |
| MS-18 | Containers and Kubernetes basics |
| MS-19 | Testing microservices |
| MS-20 | When should you NOT use microservices? |

## 15. Microservices tooling in the Node.js world (CLOUD) 📖

| ID | Question |
|---|---|
| CLOUD-1 | Service discovery on Kubernetes (DNS, Services) vs Consul |
| CLOUD-2 | API gateway options (Kong, NGINX, cloud gateways, a NestJS gateway app) |
| CLOUD-3 | Configuration and secrets (ConfigMaps, Secrets, Vault) — how does a Nest app read them? |
| CLOUD-4 | `@nestjs/microservices`: `ClientProxy`, request-response vs event-based messaging |
| CLOUD-5 | Resilience in Node: `opossum` circuit breaker, retries, timeouts, rate limiting |
| CLOUD-6 | OpenTelemetry for Node.js: auto-instrumentation, trace context propagation |
| CLOUD-7 | gRPC in NestJS (proto files, transport) |
| CLOUD-8 | Serverless Node.js (AWS Lambda) — when does it fit, and cold starts |

## 16. Design patterns (DP)

| ID | Question |
|---|---|
| DP-1 | What design patterns have you used? |
| DP-2 | Where are they in your project? (Strategy: notification channels; Observer: domain events; Factory: `Order.place`, `useFactory` providers; Builder: test data; Decorator/Proxy: Nest decorators and interceptors; Chain of Responsibility: middleware and guards) |
| DP-3 | What is the Singleton pattern? Why is a Node module or a Nest provider already a singleton? |
| DP-4 | Write a singleton in TypeScript (private constructor + static instance) |
| DP-5 | Is shared state in a singleton safe in Node? (single thread, but state leaks between requests) |
| DP-6 | When is Singleton an anti-pattern? (testing, hidden global state) |
| DP-7 | Dependency injection vs service locator |
| DP-8 | Factory pattern — why use factories? Where in your app? 🔨 P2 |
| DP-9 | Factory pattern — code example (static factory, Nest `useFactory`) |
| DP-10 | Factory vs Abstract Factory |
| DP-11 | Builder pattern — code example |
| DP-12 | API Gateway pattern |
| DP-13 | Circuit Breaker pattern |
| DP-14 | Observer pattern (relation to `EventEmitter` and Kafka) 🔨 P4 |
| DP-15 | Proxy and Decorator patterns (how Nest decorators and interceptors wrap your code) |
| DP-16 | Strategy pattern 🔨 P5 |
| DP-17 | Chain of Responsibility (Express middleware, Nest guards) |
| DP-18 | Template Method, Adapter, Decorator — one example each |

## 17. Payments domain (PAY) — expect deep follow-ups

| ID | Question |
|---|---|
| PAY-1 | Why never use floating-point numbers for money? (`0.1 + 0.2` in JS) |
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

## 18. Observability (OBS) 🔨 P9

| ID | Question |
|---|---|
| OBS-1 | Metrics vs logs vs traces |
| OBS-2 | What is p95 / p99 latency and why not the average? |
| OBS-3 | `prom-client`, Prometheus, Grafana — how do they fit together? |
| OBS-4 | What business metrics did you add? And Node-specific ones (event-loop lag, heap)? |
| OBS-5 | Correlation / trace IDs with `AsyncLocalStorage` |
| OBS-6 | SLI vs SLO vs SLA |
| OBS-7 | How do you set alerts that aren't noisy? |
| OBS-8 | How did you debug a production issue? (story) |

## 19. Docker, CI/CD, deployment (OPS)

| ID | Question |
|---|---|
| OPS-1 | Image vs container |
| OPS-2 | Write a Dockerfile for a NestJS app (multi-stage, `npm ci --omit=dev`, non-root `node` user) |
| OPS-3 | Multi-stage builds; layer caching (copy `package*.json` before the source) |
| OPS-4 | Docker Compose — what is it for? 🔨 P0 |
| OPS-5 | Volumes and networks |
| OPS-6 | Kubernetes: pod, deployment, service, configmap, secret |
| OPS-7 | Liveness vs readiness probes |
| OPS-8 | How do you pass config and secrets to a container? |
| OPS-9 | What is your CI/CD pipeline? 🔨 P10 |
| OPS-10 | Continuous integration vs delivery vs deployment |
| OPS-11 | Jira → branch → PR → CI → deploy: walk through it |
| OPS-12 | Blue-green vs canary vs rolling deployment |
| OPS-13 | How do you roll back? (including DB migrations) |
| OPS-14 | Environments: dev, staging, prod |
| OPS-15 | Where do secrets live in CI? |
| OPS-16 | What quality gates run in your pipeline? (lint, type check, tests, coverage, `npm audit`) |

## 20. Git and GitHub (GIT)

| ID | Question |
|---|---|
| GIT-1 | Git merge strategies (merge commit, squash, rebase) |
| GIT-2 | `git fetch` vs `git pull` |
| GIT-3 | `git pull` vs `git pull --rebase` |
| GIT-4 | `git add` vs `git commit` |
| GIT-5 | `git stash` |
| GIT-6 | Merge vs rebase — when to use which |
| GIT-7 | `git reset` vs `git revert` |
| GIT-8 | `git cherry-pick` |
| GIT-9 | How do you resolve a merge conflict? |
| GIT-10 | Branching strategies: GitFlow vs trunk-based |

## 21. System design (SD)

Answer framework: **requirements → estimates → API → data model → high-level design → deep dive →
bottlenecks & trade-offs.**

| ID | Question |
|---|---|
| SD-1 | Design an e-commerce checkout (use your project!) 🔨 |
| SD-2 | Design a payment system / wallet |
| SD-3 | Design a URL shortener |
| SD-4 | Design a rate limiter (token bucket, sliding window) |
| SD-5 | Add a caching layer — where and how? |
| SD-6 | Design a notification system |
| SD-7 | How do you scale reads? Writes? |
| SD-8 | How do you scale a database? (indexes → replicas → partitioning → sharding) |
| SD-9 | Design an idempotent API |
| SD-10 | Load balancers: L4 vs L7, algorithms |
| SD-11 | Strong vs eventual consistency — where did you choose each? |
| SD-12 | Back-of-the-envelope estimation (QPS, storage) |

## 22. Behavioral (BQ)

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
| BQ-8 | How do you keep improving your TypeScript, Node.js, NestJS and SQL skills? |
| BQ-9 | Tell me about a production incident you handled |
| BQ-10 | A disagreement with a teammate or manager — what happened? |
| BQ-11 | A time you missed a deadline or made a mistake |
| BQ-12 | A time you improved performance (numbers) |
| BQ-13 | How do you handle unclear requirements? |
| BQ-14 | A time you mentored someone or led a feature |
| BQ-15 | How do you use AI tools in development — and how do you verify their output? |
| BQ-16 | How do you prioritize when everything is urgent? |
| BQ-17 | Questions to ask the interviewer (team, on-call, tech stack, what success looks like in 6 months) |
| BQ-18 | How did you learn a new stack (TypeScript/NestJS) quickly? What was hardest? |

**Stories to prepare:**
1. Refunds module (design + over-refund protection)
2. Kafka retry/DLQ (a failure you made recoverable)
3. Idempotency + reconciliation (a money bug you prevented or found)
4. A framework migration or upgrade done with AI assistance, and how tests proved it was safe (behavioral stories can come from any stack you have worked in)
5. Learning TypeScript, Node.js and NestJS from scratch and shipping this project
6. A conflict or tough trade-off
7. A mistake and what you changed afterwards
