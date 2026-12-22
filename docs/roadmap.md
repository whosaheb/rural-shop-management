# Implementation roadmap

Status: **draft, awaiting owner approval**. Each phase ends with a working, tested,
deployable slice. Work inside a phase is split into tickets with
`/fullstack-dev-skills:discovery:create` → `spec:triage` → `spec:create`.

| Phase | Goal | Contents | Exit criteria |
|---|---|---|---|
| **0. Foundation** | Skeleton that builds, runs and tests | npm workspaces, NestJS + Vite apps, Docker Compose Postgres, Prisma setup, config validation, error filter, pino logging, `/health`, Decimal helpers + lint rule against float money, shared package, CI (lint, typecheck, test), seed script | `npm run dev` starts everything; CI green; one e2e test hits the DB |
| **1. Core billing (MVP)** | A shop can bill | Auth (login, refresh, logout), OWNER role, shop profile and settings, financial year, categories, units, tax rates, products (incl. opening stock), `SaleCalculator`, create sale (cash/UPI, walk-in), gap-free invoice numbers, stock deduction, receipt print (58/80 mm) and PDF, sales history, today's sales card, audit log | An owner on a phone creates products and makes a GST-correct bill in < 30 s. Integration tests cover calculator, numbering, concurrency and stock |
| **2. Credit, stock and staff** | Daily operations | Customers and ledger, credit sales and collections, suppliers, purchases (weighted average cost), supplier payments, damage/expiry, stock adjustment, low-stock alerts, movement history, employees, custom roles and permissions, sale cancel, sales return (credit note), Hindi UI, Playwright for billing | The owner runs a full day (purchase → sell → collect udhaar → close) with an employee who sees only billing |
| **3. Money and reports** | Know the business | Expenses + categories + recurring, cash book and day close, dashboard (sales, purchases, gross/net profit, cash, outstanding, low stock), daily/monthly reports, product-wise performance, inventory valuation, CSV/Excel export, WhatsApp share, unit conversion, camera barcode scan, ESC/POS printing | Reports reconcile with transaction totals in tests |
| **4. Hardening** | Production confidence | Backups + restore drill, GST summaries for the accountant, rate limits review, security review (`/security-review`), performance on a low-end phone, Postgres RLS option, staging + production deploy | Restore tested. Lighthouse mobile ≥ 90. No high-severity findings |
| **5. Offline billing** | Bill without internet | PWA install, service worker, IndexedDB catalog cache, offline bill queue with device invoice series, idempotent sync, conflict screen for master data | A bill made in airplane mode syncs exactly once with the correct stock |

Phases 0 and 1 are the first approval gate. Nothing past Phase 0 starts without
sign-off on [requirements-analysis.md](requirements-analysis.md) (assumptions and Q-02,
Q-03, Q-07) and on [database-design.md](database-design.md).
