# Fullstack Developer Coding Assessment

## High-Throughput Online Ordering Platform with Pre-Orders

| | |
|---|---|
| **Estimated time** | 3–4 hours (build) + 30 minutes (review & walkthrough) |
| **Required stack** | NestJS (backend) · Next.js or React.js (frontend) · ORM/ODM of choice · Docker Compose (local dev + database) · Node.js v24+ |
| **Submission** | Private GitHub repository; invite `devsecops-lc` as collaborator and email us that the invitation was sent |

> **Candidate notice:** You may use AI coding assistants during this assessment, provided you fully understand every line of code and architectural decision you submit. During the review, you will be expected to explain your design — not merely that the code compiles.

---

## 1. Product Context & Traffic Reality

You are building an **online ordering platform** where customers browse a product catalog, see current availability, and place orders.

Some products are **pre-order items**: orders are accepted only within a **pre-order window** (a fixed open and close time), against a **limited allocation**, with an expected fulfillment date. The rest are **standard stock items**, orderable whenever units remain.

At announced launch moments (for example, a limited-edition pre-order opening at 10:00:00), traffic can surge abruptly while downstream operations (database commits, downstream ledger/fulfillment calls, or batch catalog updates) experience intermittent slowdowns or contention. Some of the most popular products **sell out within seconds**, while the rest of the catalog sees steady traffic. Your system must remain stable under heavy load: design your request pipeline, stream/event handling, and downstream calls so slow or failing dependencies do not trigger cascading slowdowns ("snowball effects") across healthy parts of the app, and apply flow control ("back pressure") when incoming work exceeds processing capacity.

**What this means in practice:**

- Correctness is never traded for throughput: a fast wrong answer (oversold allocation, orphan orders, double-charged stock) is a failure, not a latency win.
- "Sold out in 3 seconds" is a **success** outcome — as long as exactly the available units were sold and everyone else got a clean, immediate rejection.
- A slow dependency must not convert into unbounded pending work, exhausted connection pools, or memory growth.
- Excess demand must be rejected or queued **predictably**, with a machine-readable response the UI can explain to a user.
- After a surge or a dependency outage, the system must recover on its own — no restart, no manual intervention.

### Repo contents provided to you

- `ASSIGNMENT.md` — this file.
- `docker-compose.yml` — starts a local **Postgres 16** for development (see section 2).
- `fixtures/sample-feed.xml` — the partner catalog feed used for the ingestion scenario. Treat it as authoritative; do not modify it.

---

## 2. Explicit Technical Requirements

You must include **all** of the following in your submission.

| # | Requirement | Details |
|---|---|---|
| 1 | **Frontend & backend** | A **NestJS** backend and a **Next.js or React.js** frontend (TypeScript required) that connects to your API. Swagger endpoint should be provided in NestJS |
| 2 | **ORM/ODM & Docker Compose** | Model data with an ORM or ODM of your choice. Provide a `docker-compose.yml` for local development with your database (Postgres 16 is provided; add supporting services only if you need them) |
| 3 | **DTOs & validation** | **Data Transfer Objects** for request/response boundaries; enforce input validation using validation pipes/schemas so malformed payloads are rejected cleanly before reaching business logic. No `any` inputs |
| 4 | **XML input + JSON REST** | JSON RESTful endpoints for standard client interactions, plus an endpoint/importer that reads and parses **XML** payloads (partner inventory feeds / supplier catalog updates) |
| 5 | **README** | A complete `README.md` covering prerequisites and setup caveats, how to start and run the project, code structure, and stack rationale — see section 5 |
| 6 | **Runtime** | **Node.js v24 or newer**, pinned (e.g. `.nvmrc`) |

**Ports (fixed):** web `3000`, API `3001`. The compose file starts only infrastructure; API and web run via npm scripts.

### Provided database container

| Setting | Value |
|---|---|
| Host / port | `localhost:5432` |
| Database | `ordering` |
| User / password | `app` / `app` |
| Engine | Postgres 16 |

Start with `docker compose up -d`; `docker compose ps` shows health. Data persists in the `pgdata` volume — `docker compose down -v` resets. If `5432` is taken, remap the host port and document it.

---

## 3. Core Functional & Engineering Requirements

### A. Multi-entity atomic ordering & stock allocation

Implement an ordering flow where a customer orders one or more units of one or more products (a mixed cart may contain both standard and pre-order items). A single successful order must, as one unit of work:

1. create an **Order** with its line items,
2. decrement **available** units for every line — stock for standard products, remaining allocation for pre-order products,
3. append an immutable **LedgerEntry / AuditLog** row per stock movement.

Ordering rules by product type:

- **Standard item** — accepted while `available > 0`.
- **Pre-order item** — accepted only when the current time is within `[preOrderOpensAt, preOrderClosesAt)` and `available > 0`. `available` is the remaining allocation. Rejections are `409` with a distinct machine-readable code: `PREORDER_NOT_OPEN`, `PREORDER_CLOSED`, `INSUFFICIENT_STOCK`.

Suggested entities (names and storage are yours; the relationships are not):

| Entity | Key fields |
|---|---|
| `Product` | `sku` (unique), `name`, `type` (`standard` \| `preorder`), `priceCents`, `currency`, `preOrderOpensAt` (nullable), `preOrderClosesAt` (nullable), `expectedShipAt` (nullable) |
| `Inventory` | `sku` (unique), `available` integer, `updatedAt` |
| `Order` | `id`, `reference` (unique), `idempotencyKey` (unique), `status`, `totalCents`, `createdAt` |
| `OrderItem` | `orderId`, `sku`, `quantity`, `unitPriceCents` |
| `LedgerEntry` | `id`, `sku`, `delta` integer, `reason` (`order` \| `import` \| `adjustment`), `orderId` nullable, `createdAt` — append-only |

**Invariants that must hold at all times:**

| # | Invariant |
|---|---|
| I1 | `available >= 0` for every SKU — under any concurrency |
| I2 | A successful order decrements each line's units by exactly its quantity, in the same unit of work as the order, items, and ledger rows |
| I3 | A failed order leaves **nothing** behind: no order, no items, no stock change, no ledger rows — including when a later line in the same cart runs out |
| I4 | Per SKU, `available = SUM(ledger.delta)`; the ledger is append-only (imports record `newStock - previousStock`) |
| I5 | One `idempotencyKey` creates at most one order; retries return the original (no second decrement) |
| I6 | Expected contention never surfaces as `5xx` — a lost race is a clean `409` |
| I7 | Pre-order items are never sold outside their window, and standard/pre-order rules are enforced server-side regardless of what the client sends |

Multiple customers may compete for the last few units simultaneously. A partial failure or contention conflict must never leave orphan orders, negative stock, or mismatched ledger records. Consider how concurrent writes to shared stock rows/documents behave, and how you prevent race conditions and **deadlocks** — especially for multi-item carts that could acquire the same rows in opposite orders — **without holding locks across slow external calls**.

**Acceptance scenarios** (reviewers will run these against a fresh database after importing the sample feed):

| # | Scenario | Expected result |
|---|---|---|
| S1 | 50 concurrent single-unit orders for `PRD-003` (pre-order open, allocation 3), distinct idempotency keys | Exactly **3** succeed; **47** return `409 INSUFFICIENT_STOCK`; final `available` is `0`; ledger sums to `0`; no `5xx`; no orphan rows |
| S2 | The same customer retries a pre-order with the **same** idempotency key N times | Exactly one order exists; allocation decremented exactly once |
| S3 | Two customers order multi-item carts that overlap, in **opposite SKU order**, simultaneously, repeatedly | Both either complete or fail cleanly; no `5xx`; no negative stock; no deadlock surfacing repeatedly as `500` (bounded, documented retry on deadlock is acceptable) |
| S4 | A mixed cart (standard + pre-order) whose second line lacks units | `409`; first line's units unchanged; no order/ledger rows from that request |
| S5 | Orders for `PRD-005` (opens in the future) and `PRD-006` (already closed) | `409 PREORDER_NOT_OPEN` and `409 PREORDER_CLOSED` respectively; no state change |

### B. XML partner feed ingestion under load

Provide an endpoint that accepts an XML document containing multiple item/stock updates — valid records, invalid records, and duplicate or out-of-order entries mixed in.

- The upload must be accepted **quickly** (do not hold the HTTP request for the whole import): respond `202` with a job id, process in the background with **bounded worker concurrency**, and expose job status (`queued` / `processing` / `completed` / `failed`) plus per-row results.
- Validate individual records cleanly rather than letting one bad entry crash the batch. Invalid rows are skipped and reported with their **1-based position**; they do not fail the job.
- Valid rows are upserted by `sku`; a SKU repeated later in the file wins (later row is authoritative and counts as an update). Each accepted row updates inventory **and** appends exactly one ledger row (`reason: "import"`, `delta = newStock - previousStock`); a rejected row leaves no trace.
- Re-importing an unchanged file creates no new products and produces no net stock change.
- Only one import processes at a time; a second upload while one is running is queued or rejected `409` — document your choice.
- **Heavy or bursty ingestion must not starve user-facing ordering or read requests.** Reviewers will run a large feed import while order traffic continues; accepted orders must keep responding without timeouts or `5xx`.

#### Provided fixture — `fixtures/sample-feed.xml`

12 `<product>` rows in fixed order:

| Row | SKU | Notes |
|---|---|---|
| 1 | `PRD-001` | standard, valid |
| 2 | `PRD-002` | standard, valid |
| 3 | `PRD-003` | **pre-order, open window, allocation 3** |
| 4 | `PRD-004` | standard, valid |
| 5 | `PRD-005` | **pre-order, opens in the future** |
| 6 | `PRD-006` | **pre-order, window already closed** |
| 7 | `PRD-007` | standard, valid |
| 8 | `PRD-008` | invalid — missing `<name>` |
| 9 | `PRD-009` | invalid — negative price |
| 10 | `PRD-010` | invalid — non-numeric stock |
| 11 | `PRD-011` | standard, valid |
| 12 | `PRD-002` | duplicate SKU with corrected price `49.99` — later row wins |

Pre-order rows carry optional `type`, `preOrderOpensAt`, `preOrderClosesAt`, and `expectedShipAt` elements; a `preorder` row without valid window fields is an invalid row. Rows without `type` default to `standard`.

| Run against empty DB | total | created | updated | failed |
|---|---|---|---|---|
| First import | 12 | 8 | 1 | 3 (positions 8, 9, 10) |
| Same file again | 12 | 0 | 9 | 3 |

Malformed XML, a non-`<products>` root, or zero `<product>` elements → `400` before any job is created. After the first import, `PRD-003` must have `available: 3` and `PRD-002` must have `priceCents: 4999`.

### C. Resiliency, flow control & modular boundaries

- **Decoupled core.** Keep domain/use-case logic independent of HTTP decorators, ORM/ODM models, and concrete transport/client implementations, so business rules can be tested and swapped without rewriting core workflows. Observable check: ordering rules must be exercisable in tests with in-memory fakes and no Nest/ORM bootstrapping; adding a second feed format (say CSV) later must not require editing the ordering or read paths.
- **Bounded everything.** Downstream calls (if you add any, e.g. a fulfillment webhook) have explicit timeouts; retries are capped with backoff and jitter; concurrency and queues have hard limits; nothing grows without bound during a spike.
- **Load shedding / back-pressure signals.** When capacity is exceeded, respond with a JSON error such as `503` + `Retry-After` (or `429`) instead of buffering indefinitely. Accepted work must have stable latency and must not be starved by rejected work.
- **Graceful degradation and recovery.** If the database is stopped or slowed, endpoints must fail fast with a clear `503`/`504` within a bounded time; pending work must not accumulate; the process must not crash; service must resume automatically when the dependency returns — without a restart. Expose health including database state.
- **No lock-held-across-calls.** Never hold a database lock/transaction open while awaiting a slow external or cross-service call.

### D. Frontend client (Next.js or React.js)

Build a working UI where users can:

1. **Browse products and see current availability** — standard items show units left; pre-order items show their window state (upcoming / open / closed), remaining allocation, and expected fulfillment date. A sold-out popular item must read clearly as sold out.
2. **Place an order**, handling success, sold-out/conflict (`409`, including `PREORDER_NOT_OPEN` / `PREORDER_CLOSED`), validation errors (`400`, mapped to fields), and slow/busy states (`503`/queued) clearly.
3. **Trigger or preview XML catalog updates** (or inspect resulting inventory/order state) and see clear feedback when requests are **throttled, queued, or rejected** under load.

Acceptance checklist:

- Availability is visible per product and refreshes to reflect orders and imports.
- Double-submitting an order cannot create two orders (the client reuses its idempotency key while a request is in flight; the button is disabled).
- Every error state has a human-readable message; a sold-out response names the SKU and the remaining quantity; a closed pre-order explains the window.
- Admin/feed page shows job progress and the per-row error table from the importer.
- Loading, empty, and error states exist; inputs are labelled; layout works at 375 px and 1440 px.

**Bonus (only after the core works):** live availability via SSE/WebSocket, countdown to pre-order open/close, `GET /products/:sku/ledger`, Swagger docs, optimistic UI.

---

## 4. Testing Expectations

Unit tests are strongly encouraged — especially for core ordering rules (window enforcement, allocation), XML parsing/validation, and concurrency/error-handling paths — alongside instructions in your `README.md` on how to run the test suite.

- Tests must not rely on fragile `sleep` timers; assert invariants deterministically (fake repositories with controllable promises, injected clocks for pre-order windows, explicit synchronization).
- A failure-injection test (e.g., ledger write rejects mid-order) demonstrating that no partial state survives is a major plus.
- Automated tests that verify invariants (I1–I7) — including a concurrent ordering check — are a major plus.
- Mock infrastructure in unit tests; when run normally, the application must still work against the real database from the provided compose file.

---

## 5. README Requirements

The repository must include a `README.md` that lets a reviewer go from **clone → running → verified** without asking questions. It must explicitly document the following.

1. **Code structure** — a folder/module tree with a one-line purpose for each meaningful folder and file; which layer owns the domain rules and which layers are HTTP/ORM/transport adapters; and 2–3 sentences tracing an order request end to end (controller → use case → repository → database) and the feed import path.
2. **Solution stack decisions** — the chosen frontend framework, ORM/ODM, validation approach, XML parser, and concurrency/queue mechanism. For each: why it was chosen, what trade-offs were accepted, and how the choice behaves under load and failure.
3. **Prerequisites and setup caveats** — **Node.js v24+** with the exact pinned version, package manager and version, Docker and Docker Compose; all environment variables in a table with defaults plus a committed `.env.example`; ports `3000`, `3001`, and `5432` expected free; how the schema is created or migrated; how to reset the database and volumes; and the caveats that commonly break a first run (e.g. port conflicts and remapping, stale volumes, platform-specific Docker behavior, file permissions). State anything a fresh machine must do before the first successful start.
4. **How to start and run** — the exact command sequence (install → database up → migrate/schema → dev), the single command that starts API and web together, expected URLs, a sample successful startup log line, build/start commands for a production-like run, and how to import the sample feed.
5. **Verification** — an endpoint table, ready-to-paste `curl` commands (feed import, successful order, idempotent replay, sold-out, closed pre-order), a per-page UI walkthrough, and how to reproduce the 50-concurrent S1 burst.
6. **Testing** — the test command(s) from section 4 and what they cover.
7. **Assumptions and trade-offs** — simplifications, known limitations, and what would change at 100× traffic.

The README must contain no secrets; add a `.gitignore` covering `node_modules/`, build output, local database files, and `.env`.

---

## 6. Evaluation Criteria & Review Discussion Points

| Area | What we look for |
|---|---|
| **Correctness & data integrity** | Atomic multi-entity writes, zero oversell under concurrency (including "sold out in seconds"), correct pre-order window enforcement, no orphan orders or ledger drift, strict DTO validation, idempotent retries, deadlock avoidance for mixed carts |
| **Resilience under load** | No snowball effects: bounded queues/connections, timeouts and capped retries, predictable shedding with `Retry-After`, stable latency for accepted work, automatic recovery after dependency failure |
| **Architecture & maintainability** | Clean separation of concerns, domain decoupled from framework/ORM/transport, idiomatic NestJS module boundaries and idiomatic React/Next.js structure |
| **XML & REST API design** | Clean JSON REST contracts (resources, statuses, error codes); reliable XML parsing with per-row error reporting; intuitive UI state handling for upcoming/open/closed/sold-out |
| **Clarity & setup** | Accurate Node.js v24+ prerequisites, working Docker Compose, one-command startup, README that lets a reviewer go from clone → running → verified without questions |
| **Bonus** | Idempotency edge cases, live availability, countdown UI, ledger view, Swagger, deterministic concurrency tests, structured logging with request ids |

Review discussion points: why your allocation update is safe across multiple API instances; where your queue bounds come from; what happens when the DB is stopped mid-spike; how your layering would absorb a new feed format; how you verified I1–I7; what "sold out in seconds" looks like in your logs and metrics.

---

## 7. Submission

- Push to a **private** GitHub repository, invite **`devsecops-lc`** as a collaborator, and email us that the invitation has been sent.
- AI assistants are allowed. You own the code: expect to walk us through any part of it and extend it live.

**Out of scope — do not implement:** authentication or admin roles, payments or deposits for pre-orders, email/notifications, multi-currency, search, caching services, external queue brokers (Redis/BullMQ, Kafka, etc. are not required; use in-process bounded concurrency), CI/CD or deployment, and containerizing the API or web app. The compose file exists for local infrastructure only.

---

## Appendix A — Suggested API surface (non-binding)

You may adapt these shapes; document the final contract in your README.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/products` | List products with `available` and pre-order window state |
| `GET` | `/products/:sku` | Single product |
| `POST` | `/orders` | Place an order (`Idempotency-Key` header required) |
| `GET` | `/orders/:id` | Order lookup |
| `POST` | `/feeds` | Upload XML (`multipart/form-data`, field `file`), `202` + job id |
| `GET` | `/feeds/:jobId` | Import job status + per-row errors |
| `GET` | `/health` | Liveness + database state |

Product payload:

```json
{
  "sku": "PRD-003",
  "name": "Aurora Desk Lamp",
  "type": "preorder",
  "priceCents": 4999,
  "currency": "USD",
  "available": 3,
  "preOrderOpensAt": "2026-01-01T10:00:00.000Z",
  "preOrderClosesAt": "2039-12-31T23:59:59.000Z",
  "expectedShipAt": "2026-03-01T00:00:00.000Z",
  "updatedAt": "2026-01-15T09:30:00.000Z"
}
```

Order request/response:

```json
{ "items": [ { "sku": "PRD-003", "quantity": 1 } ] }
```

```json
{
  "id": "8b1c3d5e-7f90-4a2b-8c4d-1e2f3a4b5c6d",
  "reference": "ORD-000001",
  "status": "confirmed",
  "totalCents": 4999,
  "items": [
    { "sku": "PRD-003", "quantity": 1, "unitPriceCents": 4999 }
  ],
  "createdAt": "2026-01-15T09:31:00.000Z"
}
```

Sold-out / window errors:

```json
{
  "statusCode": 409,
  "error": "Conflict",
  "code": "INSUFFICIENT_STOCK",
  "details": [ { "sku": "PRD-003", "requested": 2, "available": 1 } ]
}
```

```json
{ "statusCode": 409, "error": "Conflict", "code": "PREORDER_NOT_OPEN" }
```

## Appendix B — How reviewers will verify

1. `docker compose up -d`, install, migrate, start API + web, import `fixtures/sample-feed.xml`; confirm the counts in section 3B and `PRD-003` allocation 3.
2. Run the **S1** burst (50 concurrent orders at allocation 3) using the command documented in your README; confirm 3 successes, 47 × `409`, availability 0.
3. Replay **S2**, then run **S3/S4**; inspect the database directly: `available >= 0` everywhere (I1) and `available = SUM(ledger.delta)` per SKU (I4).
4. Check **S5** window enforcement against `PRD-005` (future) and `PRD-006` (closed).
5. Start a large feed import and order concurrently; confirm accepted orders stay responsive with no `5xx`.
6. `docker compose stop` the database mid-traffic: confirm bounded-time `503` JSON, no crash, no unbounded growth; start it again: confirm automatic recovery.
7. Walk through the UI for success, sold-out, upcoming/closed pre-order, validation, and busy/throttled states; then the architecture discussion from section 6.
