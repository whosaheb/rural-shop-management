---
id: RSM-2
title: Set up npm workspaces, shared TypeScript config, ESLint, Prettier and root scripts
status: todo
created: 2026-12-23
---

Root `package.json` with workspaces `backend`, `frontend`, `packages/shared`, `"engines": { "node": ">=26" }`, `.nvmrc`, `tsconfig.base.json` (strict, `noUncheckedIndexedAccess`), flat ESLint config with typescript-eslint, Prettier aligned with `.editorconfig`. Root scripts that fan out to workspaces: `dev`, `build`, `lint`, `typecheck`, `test`, and `check` running lint, typecheck and test in order (replaces CI, T2). Commit `package-lock.json`.

**Acceptance criteria:**
- [ ] `npm ci` succeeds from a clean clone on Node 26
- [ ] `npm run lint`, `npm run typecheck` and `npm run check` exist at the root and exit 0 on the empty workspaces
- [ ] TypeScript strict mode is inherited by every workspace from `tsconfig.base.json`

**Depends on:** RSM-1

**Notes from discovery:** P2 in the topic. T2: `npm run check` replaces hosted CI.

Discovery: foundation
