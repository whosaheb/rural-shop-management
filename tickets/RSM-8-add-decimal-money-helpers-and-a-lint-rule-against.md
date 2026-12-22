---
id: RSM-8
title: Add Decimal money helpers and a lint rule against float money
status: todo
created: 2026-12-23
---

Backend `common/money` on `Prisma.Decimal`: `add`, `sub`, `mul`, `roundGst` (2 dp, half-up per line), `roundOff` (bill to the rupee, rule from `docs/requirements-analysis.md`), `toApi` (fixed 2-dp string), plus `@IsDecimalString({ scale })` validator. Frontend `lib/decimal` (decimal.js) with `formatINR()` producing `₹1,23,456.00`. ESLint rules in the shared config banning `parseFloat`, `Number(...)` on identifiers matching money/qty names, and `.toFixed(` in app code, with an escape comment for justified cases.

**Acceptance criteria:**
- [ ] Unit tests cover `0.1 + 0.2 = 0.30`, half-up GST rounding, round-off, and `formatINR('123456')` → `₹1,23,456.00`
- [ ] `@IsDecimalString({ scale: 2 })` rejects `"1.234"`, `"abc"` and a JSON number
- [ ] `npm run lint` fails on a sample file that calls `parseFloat(price)` or `amount.toFixed(2)`

**Depends on:** RSM-5, RSM-7

**Notes from discovery:** P7 in the topic. Root rule 1: money is never a JS number.

Discovery: foundation
