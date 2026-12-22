---
id: RSM-3
title: Create the dependency-free shared package
status: todo
created: 2026-12-23
---

`packages/shared` (`@rsm/shared` or similar) with `src/index.ts` exporting: the error envelope type `{ error: { code, message, details } }`, a `Money` / `Qty` string-brand type, a placeholder permission-code enum and shop-type enum (values from `docs/requirements-analysis.md`), and nothing with runtime dependencies (D-06). Built so both backend (CommonJS/Node) and frontend (Vite ESM) can import it.

**Acceptance criteria:**
- [ ] `packages/shared/package.json` has no `dependencies`
- [ ] Backend and frontend each import one symbol from it and typecheck
- [ ] A unit test covers any runtime helper it exports

**Depends on:** RSM-2

**Notes from discovery:** P3 in the topic. D-06: the shared package stays dependency-free.

Discovery: foundation
