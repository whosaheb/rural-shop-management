# Rural Shop Management System: project instructions

Mobile-first shop management (billing, inventory, credit (udhaar), expenses, reports) for
small retail shops in rural India. Grocery is the default shop type.

> **Status:** design phase. The architecture, database and roadmap in `docs/` are
> **drafts awaiting owner approval**. Do not write application code until the owner
> approves, and then only for the approved phase.

## Read first
- [docs/requirements-analysis.md](docs/requirements-analysis.md): business rules, assumptions `A-xx`, open questions `Q-xx`
- [docs/architecture.md](docs/architecture.md): decisions `D-xx`, module boundaries, transaction design, folder layout
- [docs/database-design.md](docs/database-design.md): entities and the draft Prisma schema
- [docs/roadmap.md](docs/roadmap.md): phases and exit criteria
- [backend/CLAUDE.md](backend/CLAUDE.md) and [frontend/CLAUDE.md](frontend/CLAUDE.md): per-app rules

## Stack
npm workspaces monorepo · Node 26 LTS · TypeScript strict · NestJS 11 · Prisma + PostgreSQL 17 ·
React 19 + Vite · TanStack Query · Tailwind CSS 4 · i18next (en, hi) · Jest / Vitest / Playwright ·
Docker Compose.

## Commands
None exist yet. Phase 0 adds them, and this section must then list the real ones
(`npm run dev`, `npm test`, `npm run lint`, `npm run typecheck`, `npm run db:migrate`, `npm run db:seed`).
Never invent a command that isn't in a `package.json`.

## Non-negotiable rules
1. **Money is never a JS `number`.** Use `Decimal` (backend: Prisma.Decimal / decimal.js;
   frontend: decimal.js) and `NUMERIC` columns. Money and quantities travel over the API as strings.
   Round only where the rules say (per GST line, then bill round-off).
2. **The server is the source of truth for totals.** The client may preview, and the server
   recomputes and stores.
3. **Financial and stock rows are insert-only.** Corrections are reversing entries
   (cancel, return, adjustment), never UPDATE or DELETE of amounts or quantities.
4. **One transaction per business operation.** Sale, payment, stock movement, ledger
   entry and audit log commit together or not at all. Lock rows in a fixed order: invoice
   sequence → products (ID ascending) → customer or supplier.
5. **Every query is scoped by `shopId`** taken from the auth token, never from the request body.
6. **Permissions are checked on the server** with `@RequirePermissions()`. Hiding UI is not security.
7. **Every financial or permission change writes an audit log.**
8. **Offline-ready by design:** UUIDv7 IDs, `Idempotency-Key` on create endpoints,
   `deviceId` and `clientCreatedAt` on transactions.
9. **Document decisions.** A new architectural choice or business-rule assumption is added
   to the docs (new `A-xx` / `D-xx`, or an ADR in `docs/adr/`) **before** it is coded.
   Ask the owner when a rule is a business decision.
10. **Sensitive columns are encrypted from day one** (D-17, database-design §6). GSTIN and
    phone numbers (and the other columns in that table) are stored only as ciphertext, through
    the Prisma encryption extension and its field registry. A new sensitive column is added to
    the registry and to §6 in the same change. Raw SQL never reads or filters protected columns.
    Encryption keys live only in env vars.
11. **Usability for non-technical users:** plain words, Hindi translations for every
    string, big touch targets, few required fields, sensible defaults.

## Module map (backend `src/modules`, frontend `src/features`)
auth · users · shop · catalog · inventory · parties · payments · sales · purchasing · expenses ·
reports · audit. A module writes only its own tables. Cross-module writes go through
the owning service with the caller's transaction (`tx`). See architecture §3.

## Way of working
- Work incrementally: one ticket per change, small PRs, tests first for business logic
  (calculator, numbering, stock, ledger).
- Workflow plugin: `/fullstack-dev-skills:discovery:create` → `spec:triage` → `spec:create` →
  `ticket:execute` / `ticket:complete` → `spec:review` / `spec:complete`.
  `gh` is not installed, so use `"tracker": "text"` and `"codeHost": {"type": "none"}` in the wizard.
- Specs live in `docs/specs/` (the workflow manages them). Keep `.spec.` and `.test.` out of
  non-test file names.
- Git: SSH remote `git@github.com:whosaheb/rural-shop-management.git`. Branch before committing.
  Commit or push only when the owner asks.
- Never commit `.env` or secrets. `.env.example` lists every variable with a dummy value.
