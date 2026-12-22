---
id: RSM-6
title: Set up Prisma with UUIDv7, Decimal-as-string and the baseline migration
status: todo
created: 2026-12-23
---

`backend/prisma/schema.prisma` with the `shops` table (D2 = A) copied from `docs/database-design.md`, including its protected `phone` and `gstin` as `TEXT` ciphertext columns (D3), first migration via `prisma migrate dev --name baseline`. `common/prisma` `PrismaService` (connect on init, shutdown hooks). A UUIDv7 generator in `common/id` used for every new row. A global serialiser so `Prisma.Decimal` leaves the API as a fixed-decimal string. `/health` pings the DB. Root scripts `db:migrate` and `db:generate`.

**Acceptance criteria:**
- [ ] `npm run db:migrate` applies the baseline to a fresh database
- [ ] IDs created through `common/id` are valid UUIDv7 and time-ordered (unit test)
- [ ] A response containing a Decimal serialises it as a string, never a number (unit test)
- [ ] `/health` reports the database as down when Postgres is stopped

**Depends on:** RSM-4, RSM-5

**Notes from discovery:** P6 in the topic. D2 = A (`shops` only). D3: `shops.phone` and `shops.gstin` are TEXT ciphertext columns.

Discovery: foundation
