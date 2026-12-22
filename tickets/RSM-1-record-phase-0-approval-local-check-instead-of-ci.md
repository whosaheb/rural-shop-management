---
id: RSM-1
title: Record Phase 0 approval, local check instead of CI, and minimal baseline migration in the docs
status: todo
created: 2026-12-23
---

Docs only, no code. Update `docs/roadmap.md`: mark Phase 0 approved (T1); replace "CI (lint, typecheck, test)" with "local `npm run check` (lint, typecheck, test)" and the exit criterion "CI green" with "`npm run check` green" (T2). Add D-16 to `docs/architecture.md` §2: "Each phase migrates only the tables it needs; Phase 0 is a minimal baseline" (T3), and note that hosted CI is deferred. Mark the `CLAUDE.md` status line so Phase 0 is buildable. (D-17 and the protected-columns rule were already written during `discovery:approve`; leave them.)

**Acceptance criteria:**
- [ ] `docs/roadmap.md` shows Phase 0 as approved and no longer mentions hosted CI for Phase 0
- [ ] `docs/architecture.md` has a D-16 row for the per-phase baseline migration
- [ ] `CLAUDE.md` status no longer forbids Phase 0 code, and still forbids Phase 1+ code until sign-off

**Depends on:** none

**Notes from discovery:** P1 in the topic. T1 (Phase 0 approved), T2 (no hosted CI, local `npm run check`), T3 (minimal baseline, D-16). D-17 already recorded during discovery:approve.

Discovery: foundation
