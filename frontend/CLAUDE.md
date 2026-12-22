# Frontend (React + TypeScript) instructions

Root rules in [../CLAUDE.md](../CLAUDE.md) apply. Design: [../docs/architecture.md](../docs/architecture.md) §6.

## Layout
```
src/
  app/            # router, providers (QueryClient, i18n, auth), layout shells
  components/ui/  # shared primitives: Button, Input, MoneyInput, QtyInput, Sheet, Dialog, EmptyState
  features/<f>/   # api/ (TanStack Query hooks), components/, pages/, schemas/ (Zod)
  lib/            # api client, decimal, formatters (₹ en-IN, IST dates), permissions
  i18n/           # en.json, hi.json (same keys)
```

## Rules
- **Mobile-first.** Design at 360×640 first, then scale up. Bottom navigation on phones,
  sidebar at ≥ 1024 px. Touch targets ≥ 44 px. Primary action at thumb reach (bottom).
- **Money and quantity:** keep them as strings from the API. Use `lib/decimal` for any
  preview maths. Display with `formatINR()` (₹1,23,456.00). Never use `toFixed` on floats for money.
- **Server state** only through TanStack Query hooks in `features/*/api`. No fetch in
  components. Mutations that create records send an `Idempotency-Key` (UUIDv7 generated
  when the form opens, reused on retry).
- **Forms:** React Hook Form + Zod. Required fields only where the business needs them.
  Use numeric keypads (`inputMode="decimal"`).
- **Permissions:** `usePermission('billing.create')` to hide UI and `<RequirePermission>` on
  routes. The server still enforces.
- **i18n:** no hard-coded user-facing strings. Every key goes in both `en.json` and `hi.json`.
  API error codes map to translated messages.
- **Performance:** lazy-load routes. No heavy chart library on the first load. Initial JS < 200 KB gzip.
  Avoid re-rendering the cart on every keystroke.
- **Accessibility:** labels on all inputs, sufficient contrast for outdoor sunlight, no
  colour-only status.
- **Printing:** receipt components have print CSS for 58 mm and 80 mm widths, and A4 for PDF.

## Testing
- Vitest + Testing Library for components and hooks (billing cart maths preview, permission gating).
- Playwright (Phase 2) at a mobile viewport: login → bill → print, credit sale → collection.
