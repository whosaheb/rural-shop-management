---
id: RSM-10
title: Set up the test harness with a Testcontainers e2e test that hits the database
status: todo
created: 2026-12-23
---

Backend Jest config for unit (`*.spec.ts` next to code) and `test/` for integration/e2e with Testcontainers Postgres 17, applying migrations before the suite. One Supertest e2e: boot the app against the container, write and read a `shops` row (D2) through the encrypted Prisma client, check with a raw query that `phone` and `gstin` are ciphertext in the database, and hit `/health`. Frontend Vitest + Testing Library with one component test. Root `npm test` runs all; `test:e2e` runs the container suite.

**Acceptance criteria:**
- [ ] `npm test` passes on a machine with Docker running and nothing else started
- [ ] The e2e test writes and reads a row in a real Postgres 17 container, and the raw row shows no plain phone or GSTIN
- [ ] Frontend has at least one passing Vitest component test
- [ ] `npm run check` runs lint, typecheck and every test and exits 0

**Depends on:** RSM-7, RSM-9

**Notes from discovery:** P9 in the topic. D2, D3: e2e proves protected columns are ciphertext at rest.

Discovery: foundation
