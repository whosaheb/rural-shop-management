# System architecture

Status: **draft, awaiting owner approval**. Assumption IDs (`A-xx`) refer to
[requirements-analysis.md](requirements-analysis.md).

## 1. Overview

```mermaid
flowchart LR
  subgraph Device["Phone / desktop browser"]
    PWA["React + TS SPA (PWA-ready)<br>TanStack Query cache<br>IndexedDB (offline, Phase 5)"]
    PR["Thermal printer / PDF / WhatsApp share"]
  end
  subgraph Server["Single VPS or container host"]
    API["NestJS REST API<br>/api/v1"]
    DB[("PostgreSQL 17")]
    JOBS["Scheduled jobs<br>(recurring expenses, backups,<br>low-stock digest)"]
  end
  PWA -- HTTPS JSON, JWT --> API
  API -- Prisma --> DB
  JOBS --> DB
  PWA --> PR
```

It is a **modular monolith**: one NestJS process and one database, with feature
modules that have strict boundaries. Microservices would add operations cost with no benefit
at this scale (a shop makes hundreds of bills a day, not millions).

## 2. Technology decisions

| # | Decision | Why | Alternatives rejected |
|---|---|---|---|
| D-01 | npm workspaces monorepo: `backend/`, `frontend/`, `packages/shared/` | One repo and one PR per feature. Shared enums, permission codes and money helpers. npm ships with Node, so there is nothing extra to install | Separate repos (contract drift). pnpm or Nx (extra tooling for little gain now) |
| D-02 | Node.js 26 LTS, TypeScript strict | Current LTS, already on the dev machine | — |
| D-03 | NestJS 11, REST, OpenAPI via `@nestjs/swagger` | Required. REST is simplest to cache, retry and debug on poor networks | GraphQL (heavier client, harder offline caching) |
| D-04 | PostgreSQL 17 + Prisma ORM, migrations with `prisma migrate` | Required. Prisma `Decimal` maps to `NUMERIC` | TypeORM |
| D-05 | Money as `NUMERIC(14,2)` / Prisma `Decimal` (decimal.js). API sends money as strings | No float errors (A-37). Integer paise was considered, but GST per-line rounding and fractional quantities make Decimal clearer | JS `number`, integer paise |
| D-06 | `class-validator` DTOs in the backend. The shared package holds types, enums and permission codes only | Idiomatic Nest. The shared package stays dependency-free | Zod everywhere (nestjs-zod adds glue) |
| D-07 | Repository classes wrap Prisma per module. Services own business rules. Transactions use Prisma interactive transactions, with a `tx` client passed down | Testable services, explicit transaction scope | Active-record style, implicit CLS transactions (hidden magic) |
| D-08 | UUIDv7 primary keys, client-generatable | Offline sync and merge-friendly IDs, time-ordered for index locality (A-51) | Serial IDs (collide offline) |
| D-09 | JWT access (15 min) + rotating refresh token (30 d) in an httpOnly Secure SameSite=Strict cookie. Argon2id | A-45. The refresh token is never readable by JS | Long-lived JWT in localStorage |
| D-10 | RBAC with permission codes. Roles are data. A `@RequirePermissions()` decorator and guard | A-43. Owners can make custom roles | Hard-coded role checks |
| D-11 | Frontend: Vite + React 19 + TS, React Router, TanStack Query, React Hook Form + Zod, Tailwind CSS 4, Radix primitives | Small bundle, fast on low-end phones, accessible primitives | Next.js (SSR not needed, harder offline), MUI (heavy) |
| D-12 | i18next with English and Hindi | A-47 | — |
| D-13 | Testing: Jest (backend unit), Jest + Testcontainers Postgres (integration), Supertest (API e2e), Vitest + Testing Library (frontend), Playwright (critical flows, Phase 2) | Financial logic needs tests against a real database | SQLite in tests (different numeric and locking behaviour) |
| D-14 | Docker Compose for local Postgres and for deployment | One-command setup. Fits a single small VPS | Kubernetes (overkill) |
| D-15 | Structured JSON logs (pino), request IDs, `/health` endpoint | Debuggable in production without a log platform | — |
| D-17 | Field-level encryption for sensitive columns (GSTIN, phones, `suppliers.name`, `refresh_tokens.device_name`): AES-256-GCM in the app, keyed HMAC blind index where lookup or uniqueness is needed, applied by one Prisma client extension from a single field registry. Keys in env vars. Details: [database-design.md §6](database-design.md#6-protected-columns-field-level-encryption) | A database dump, backup or SQL log alone exposes no GSTIN or phone. Values can still be printed on invoices, and feature code stays plain | Salted one-way hash (GSTIN can't be printed again, lookup breaks). pgcrypto in SQL (key travels to the database and its logs). Full-disk encryption only (doesn't protect dumps) |

## 3. Backend module boundaries

```mermaid
flowchart TB
  auth --> users
  users --> shop
  sales --> catalog
  sales --> inventory
  sales --> parties
  sales --> payments
  purchasing --> catalog
  purchasing --> inventory
  purchasing --> parties
  purchasing --> payments
  expenses --> payments
  inventory --> catalog
  reports -. read only .-> sales & inventory & purchasing & expenses & payments & parties
  audit:::infra
  classDef infra fill:#eee,stroke:#999
```

| Module | Owns (tables) | Exposes to other modules | Must not |
|---|---|---|---|
| `auth` | refresh_tokens | `AuthGuard`, `CurrentUser`, `PermissionsGuard` | Know about business data |
| `users` | users, roles, role_permissions | `UsersService.findById`, role and permission checks | — |
| `shop` | shops, shop_settings, financial_years, invoice_sequences | `ShopContext` (settings, current FY), `InvoiceNumberService.next(tx)` | — |
| `catalog` | categories, units, tax_rates, products | `ProductsService.getForSale(ids, tx)` | Change stock (inventory does) |
| `inventory` | stock_movements, stock_adjustments | `InventoryService.record(movements, tx)`, `valuation()` | Be called outside a transaction for writes |
| `parties` | customers, suppliers, customer_ledger, supplier_ledger | `LedgerService.post(entry, tx)`, `balances()` | Create payments |
| `payments` | payments, cash_closings | `PaymentsService.record(payment, tx)` | Compute invoice totals |
| `sales` | sales, sale_items, sale_returns, sale_return_items | — (top-level use case) | Write another module's tables directly |
| `purchasing` | purchases, purchase_items | — (top-level use case) | Same |
| `expenses` | expense_categories, expenses, recurring_expenses | — | Same |
| `reports` | none (read models, SQL views) | — | Write anything |
| `audit` | audit_logs | `AuditService.log(event, tx)` | Be skipped for financial writes |
| `common` | — | Prisma service, Decimal helpers, pagination, error filter, idempotency interceptor, config | Contain business rules |

**Rule:** a module writes only its own tables. Cross-module writes go through the
owning module's service, with the caller's `tx`. Reports read through SQL views or
read-only repositories.

## 4. Transaction design: create sale

All steps run inside **one** `prisma.$transaction` at `READ COMMITTED`, with row locks
taken in a fixed order (invoice sequence → products by ID ascending → customer) to avoid deadlocks.

1. Check idempotency key. If it was seen before, return the stored response.
2. Load products with `SELECT … FOR UPDATE` (stock, price, cost, tax rate).
3. Calculate lines in `SaleCalculator` (a pure function, unit-tested): line discount,
   bill-discount allocation, taxable value, CGST/SGST/IGST, line total, round-off.
   The server recomputes everything. Client totals are only compared, never trusted.
4. Apply the negative-stock policy (A-26).
5. `InvoiceNumberService.next()` locks and increments the counter row.
6. Insert the sale and sale items, with cost, price and tax snapshots.
7. `InventoryService.record()` writes SALE movements and updates `products.current_stock`.
8. `PaymentsService.record()` writes one row per tender.
9. If unpaid or partly paid, `LedgerService.post()` writes a customer debit and updates the balance.
10. `AuditService.log()`.
11. Commit. Store the idempotency result.

Cancel and return are the mirror image: reversing movements, refund or credit entries,
and audit. No UPDATE or DELETE of financial rows except status fields.

## 5. API conventions
- Base path `/api/v1`. JSON. Money and quantity fields are strings with fixed decimals.
- Shop scope comes from the token, never from the URL or body.
- List endpoints: cursor pagination (`?cursor=&limit=`), filters by date range in IST.
- Errors: `{ "error": { "code": "STOCK_INSUFFICIENT", "message": "...", "details": {...} } }`.
  Codes are stable and translated on the client.
- `Idempotency-Key` header on all POSTs that create financial records.
- Optimistic locking with a `version` field on master-data updates (`409` on conflict).
- Rate limiting on auth endpoints (`@nestjs/throttler`), Helmet, strict CORS.

## 6. Frontend architecture
- **Feature folders** mirror backend modules. Each has `api/` (TanStack Query hooks),
  `components/`, `pages/` and `schemas/` (Zod).
- **Mobile-first layout**: bottom navigation (Bill, Stock, Khata (ledger), Reports, More) on
  phones, a sidebar on ≥ 1024 px. Touch targets ≥ 44 px. Number keypad input for qty and price.
- **Billing screen** is the critical path: product search by name, SKU or barcode
  (Hindi transliteration later), recent and favourite items grid, cart, and a tender sheet.
  Target: a 5-item bill in under 30 s on a mid-range phone, usable on 3G.
- Permissions from `/me` drive the route guards and hide UI. The server always enforces.
- Performance budget: initial JS < 200 KB gzip, lazy-loaded routes, no heavy chart library
  on the first load.
- Offline (Phase 5): service worker caches app shell and catalog. Bills are queued in
  IndexedDB with client UUIDs and idempotency keys, and synced in order.

## 7. Project folder structure

```
rural-shop-management/
├── CLAUDE.md                     # project rules (root)
├── README.md
├── package.json                  # npm workspaces, root scripts
├── docker-compose.yml            # postgres (+ api, web in prod profile)
├── .env.example
├── docs/
│   ├── requirements-analysis.md
│   ├── architecture.md
│   ├── database-design.md
│   ├── roadmap.md
│   └── adr/                      # one file per architectural decision after approval
├── packages/
│   └── shared/                   # enums, permission codes, API types, money format helpers
│       └── src/
├── backend/
│   ├── CLAUDE.md
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── migrations/
│   │   └── seed/                 # shop types, units, tax rates, roles, sample catalogue
│   ├── src/
│   │   ├── main.ts
│   │   ├── app.module.ts
│   │   ├── config/               # typed config, env validation
│   │   ├── common/               # prisma, decimal, errors, guards, interceptors, pagination
│   │   └── modules/
│   │       ├── auth/
│   │       ├── users/
│   │       ├── shop/
│   │       ├── catalog/
│   │       ├── inventory/
│   │       ├── parties/
│   │       ├── payments/
│   │       ├── sales/
│   │       │   ├── sales.module.ts
│   │       │   ├── sales.controller.ts
│   │       │   ├── sales.service.ts
│   │       │   ├── sales.repository.ts
│   │       │   ├── domain/sale-calculator.ts   # pure, no Nest/Prisma imports
│   │       │   ├── dto/
│   │       │   └── sales.service.spec.ts
│   │       ├── purchasing/
│   │       ├── expenses/
│   │       ├── reports/
│   │       └── audit/
│   └── test/                     # integration + e2e (Testcontainers)
└── frontend/
    ├── CLAUDE.md
    ├── index.html
    ├── public/                   # icons, manifest
    └── src/
        ├── main.tsx
        ├── app/                  # router, providers, layout shells
        ├── components/ui/        # buttons, inputs, sheets, money/qty inputs
        ├── features/
        │   ├── auth/  billing/  sales/  products/  inventory/
        │   ├── customers/  suppliers/  purchases/  expenses/
        │   └── reports/  dashboard/  settings/  users/
        ├── lib/                  # api client, decimal, formatters (₹, IST), permissions
        ├── i18n/                 # en.json, hi.json
        └── styles/
```

## 8. Security checklist
- Every query is scoped by `shopId` in the repository layer (tested). Postgres row-level
  security is a Phase 4 hardening option.
- DTO validation with whitelist and `forbidNonWhitelisted`. No raw SQL string building.
- Secrets only in env vars. `.env` is git-ignored. Passwords and tokens are never logged.
- Protected columns (D-17) are encrypted at rest by the Prisma extension and redacted from logs;
  audit and idempotency rows keep only their ciphertext.
- Audit log for financial and permission changes (A-50).
- HTTPS only in production. HSTS. Cookies are Secure.

## 9. Deployment (proposal, see Q-07)
One small VPS (2 vCPU, 4 GB) in an Indian region. Docker Compose with Caddy (auto-HTTPS),
api, Postgres, and nightly `pg_dump` to off-site object storage. Staging uses the same compose file
with a separate database.
