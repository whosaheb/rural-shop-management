---
id: RSM-9
title: Add the field encryption layer for protected columns
status: todo
created: 2026-12-23
---

Build `backend/src/common/crypto/` as specified in `docs/database-design.md` §6 and D-17: the field registry (one list of `table.column` with ENC or ENC + BIDX, filled with every column in §6 even though only `shops` exists in Phase 0), AES-256-GCM encrypt/decrypt with versioned keys and table + column + shopId AAD, HMAC-SHA256 blind index scoped by `shopId`, normalisers (Indian phone to 10 digits; GSTIN upper-case with format and check-digit validation raising `DomainError('GSTIN_INVALID')`), and a Prisma client extension that encrypts on write, decrypts on read (nested includes too), rewrites equality filters to the blind index, and throws on `contains` / `startsWith` / `orderBy` against protected fields. Export the registry's field names for the pino redact list (RSM-5). Unit tests first.

**Acceptance criteria:**
- [ ] Writing `{ phone: '+91 98765 43210', gstin: '09AAACH7409R1ZZ' }` (valid check digit) to `shops` stores only `v1.`-prefixed ciphertext; reading through the client returns `9876543210` and the GSTIN
- [ ] Ciphertext copied into another column, or into the same column of another shop's row, fails to decrypt (AAD test)
- [ ] With keys `1` and `2` configured and `2` active, rows written under `1` still read back, and new writes use `2`
- [ ] The same phone in two shops gives different blind-index hashes; `where: { phone }` finds the row by hash
- [ ] `contains`, `startsWith` and `orderBy` on a protected field throw a clear error
- [ ] An invalid GSTIN is rejected with `GSTIN_INVALID` before anything is written
- [ ] Request logs show `[Redacted]` for every protected field

**Depends on:** RSM-6

**Notes from discovery:** P11 in the topic. D3 (encrypt + blind index, owner 2026-12-23), D-17, database-design §6. Q3 (addresses) still open; not in scope.

Discovery: foundation
