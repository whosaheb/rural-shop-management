# Rural Shop Management System

A mobile-first billing, inventory, credit (udhaar), expense and reporting app for small
retail shops in rural India. It starts with grocery stores. Built with NestJS, React +
TypeScript and PostgreSQL.

> **Status: design phase.** No application code yet. The proposed design is in `docs/`
> and is waiting for approval.

## Documents
| Document | Contents |
|---|---|
| [Requirements analysis](docs/requirements-analysis.md) | Business rules, assumptions, open questions |
| [Architecture](docs/architecture.md) | Tech decisions, modules, transactions, API, folder structure |
| [Database design](docs/database-design.md) | Entities, relationships, draft Prisma schema |
| [Roadmap](docs/roadmap.md) | Phases 0–5 with exit criteria |

## Planned modules
Shop & product configuration · Billing & sales · Inventory · Dashboard & reports ·
Customers & suppliers · Expenses · Users & permissions · Settings.

## Prerequisites (from Phase 0)
- Node.js 26 LTS (npm included)
- Docker with Compose (for PostgreSQL)
- Git with SSH access to `git@github.com:whosaheb/rural-shop-management.git`

Setup, run and test commands are added here in Phase 0.

## Repository layout
```
backend/            NestJS API (see backend/CLAUDE.md)
frontend/           React + Vite app (see frontend/CLAUDE.md)
packages/shared/    shared enums, permission codes, types
docs/               design documents
```
