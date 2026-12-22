# Backend (NestJS) instructions

Root rules in [../CLAUDE.md](../CLAUDE.md) apply. Design: [../docs/architecture.md](../docs/architecture.md),
schema: [../docs/database-design.md](../docs/database-design.md).

## Module layout
```
src/modules/<feature>/
  <feature>.module.ts
  <feature>.controller.ts      # HTTP only: DTO in, DTO out, permissions decorator
  <feature>.service.ts         # business rules, transaction orchestration
  <feature>.repository.ts      # Prisma access only, always filtered by shopId
  domain/                      # pure logic (calculators, policies); no Nest/Prisma imports
  dto/                         # class-validator request/response DTOs
  *.spec.ts                    # unit tests next to code
test/                          # integration & e2e against real Postgres (Testcontainers)
```

## Rules
- **Controllers** have no logic beyond mapping. Every route has `@RequirePermissions(...)`
  or is explicitly `@Public()`.
- **Services** own rules and transactions. A write that touches more than one table runs in
  `prisma.$transaction(async (tx) => …)` and passes `tx` to every repository and
  cross-module service call. A service method that accepts `tx` never opens its own transaction.
- **Repositories** take `shopId` as the first argument of every method. No unscoped queries.
- **Money:** `Prisma.Decimal` only. Helpers live in `common/money` (`add`, `mul`, `roundGst`,
  `roundOff`). Never call `Number()` or `parseFloat` on money or quantity. DTO money fields are
  strings validated with `@IsDecimalString({ scale: 2 })`. Responses serialise Decimal as a string.
- **Locking:** `SELECT … FOR UPDATE` via `tx.$queryRaw` for the invoice sequence, products
  and party balances, in the fixed order from the root rules.
- **Errors:** throw `DomainError(code, details)`. A global filter maps it to
  `{ error: { code, message, details } }`. Codes are UPPER_SNAKE and stable (the client translates them).
- **Validation:** global `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })`.
- **Audit:** call `AuditService.log()` inside the same `tx` for the actions listed in A-50.
- **Idempotency:** POSTs that create sales, payments, purchases, returns or expenses go through
  `IdempotencyInterceptor`.
- **Time:** store UTC. Compute `businessDate` with `common/time.businessDate(now)` (Asia/Kolkata).
- **Migrations:** `prisma migrate dev --name <change>`. Constraints Prisma can't express
  (CHECK, composite FKs, trigram indexes, append-only triggers) go in the same migration's SQL.
  Never edit an applied migration.
- **Config:** env vars are validated at startup (fail fast). No defaults for secrets.
- **Protected columns:** registered in `common/crypto` (the field registry) and handled only by the
  Prisma encryption extension: never call the cipher in a service or repository, never write
  ciphertext by hand. Look up by a protected value through its blind index (`where: { phone }`
  is rewritten for you); `contains`, `startsWith` and `orderBy` on protected fields are refused.
  Add the field name to the pino redact list. `$queryRaw` must not touch these columns.

## Testing
- Unit: every `domain/` function, especially `SaleCalculator` (GST inclusive and exclusive,
  CGST/SGST vs IGST, bill-discount allocation, round-off, composition shop).
- Integration (real Postgres): invoice numbering under 20 concurrent sales has no gaps and
  no duplicates. Stock never drifts from the ledger sum. Cancel and return reverse everything.
  Shop isolation (user of shop A cannot read shop B).
- E2E: auth flow including refresh-token reuse detection.
