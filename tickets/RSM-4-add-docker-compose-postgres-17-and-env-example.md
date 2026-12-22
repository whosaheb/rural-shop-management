---
id: RSM-4
title: Add Docker Compose Postgres 17 and .env.example
status: todo
created: 2026-12-23
---

`docker-compose.yml` with a `postgres:17` service, a named volume, a health check and port from env. `.env.example` lists every variable with a dummy value (`DATABASE_URL`, `PORT`, `CORS_ORIGIN`, `JWT_*` placeholders marked unused until Phase 1, `LOG_LEVEL`, `TZ`-independent). Root scripts `db:up` / `db:down` call the standalone `docker-compose` binary (D1 = B). `.env.example` also lists `FIELD_ENCRYPTION_KEYS`, `FIELD_ENCRYPTION_ACTIVE_KEY` and `BLIND_INDEX_KEY` with dummy values and a one-line command to generate real ones (D3).

**Acceptance criteria:**
- [ ] `npm run db:up` starts Postgres 17 and the health check passes
- [ ] `.env.example` lists every variable the code reads; `.env` stays git-ignored
- [ ] No secret has a real value anywhere in the repo
- [ ] The encryption key variables are in `.env.example` with dummy values and a generate command

**Depends on:** RSM-2

**Notes from discovery:** P4 in the topic. D1 = B (standalone `docker-compose`). D3: encryption key variables in `.env.example`.

Discovery: foundation
