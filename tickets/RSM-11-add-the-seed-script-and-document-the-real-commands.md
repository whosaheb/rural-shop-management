---
id: RSM-11
title: Add the seed script and document the real commands
status: todo
created: 2026-12-23
---

`backend/prisma/seed/` script wired as `prisma db seed` and root `npm run db:seed`, idempotent (upserts by fixed UUIDs), seeding a demo shop in `shops` (D2) through the encrypted client, so its phone and dummy GSTIN are stored encrypted (D3). Then fill the Commands section of root `CLAUDE.md` and `README.md` (prerequisites, setup, run, test) with the real scripts from the `package.json` files only, and update `docs/architecture.md` §7 if the layout drifted.

**Acceptance criteria:**
- [ ] `npm run db:seed` runs twice in a row without errors or duplicate rows
- [ ] `CLAUDE.md` lists only commands that exist in a `package.json`
- [ ] Following `README.md` from a clean clone reaches a running API, frontend and seeded DB

**Depends on:** RSM-10, RSM-9

**Notes from discovery:** P10 in the topic. D2, D3: seed writes through the encrypted client.

Discovery: foundation
