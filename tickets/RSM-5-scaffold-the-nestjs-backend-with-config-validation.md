---
id: RSM-5
title: Scaffold the NestJS backend with config validation, error filter, logging and /health
status: todo
created: 2026-12-23
---

`backend/` NestJS 11 app per `backend/CLAUDE.md`: `src/main.ts`, `app.module.ts`, `config/` (typed config, startup validation that fails fast, no secret defaults), `common/errors` (`DomainError`, global filter producing the error envelope from RSM-3, unknown errors → `INTERNAL_ERROR` without leaking stack), pino logging with a request ID per request (`nestjs-pino`), global `ValidationPipe` with whitelist/forbidNonWhitelisted/transform, pino `redact` paths built from the protected-field registry (RSM-9 fills the registry; RSM-5 wires the redaction with a placeholder list), Helmet, strict CORS from env, env validation for the encryption keys (present, base64, 32 bytes) (D3), Swagger at `/api/docs` in non-production, global prefix `/api/v1`, `GET /api/v1/health` marked `@Public()` returning status and DB reachability once RSM-6 lands.

**Acceptance criteria:**
- [ ] `npm run dev -w backend` starts the API and `GET /api/v1/health` returns 200
- [ ] Missing or invalid required env vars stop startup with a clear message
- [ ] A thrown `DomainError('X', {...})` returns `{ error: { code: 'X', message, details } }` with the mapped status (unit test)
- [ ] Every log line is JSON and carries a request ID

**Depends on:** RSM-2, RSM-3

**Notes from discovery:** P5 in the topic. D3: pino redaction from the protected-field registry; env validation for encryption keys.

Discovery: foundation
