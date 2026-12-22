# Requirements analysis

Status: **draft, awaiting owner approval**. Nothing here is implemented yet.

This document restates the requirements, lists the business rules the brief leaves
open, and records each assumption I made to fill a gap. Every assumption has an ID
(`A-xx`) so it can be approved, changed or rejected individually. Open questions that
need an owner decision before the relevant phase are marked `Q-xx`.

## 1. Users and context

| Who | Needs |
|---|---|
| Shop owner (often the only user) | Fast billing on a phone, know today's cash and profit, see who owes money (udhaar), reorder before stock runs out |
| Employee / helper | Make bills, maybe receive stock. Must not see profit, purchase prices or other people's data unless allowed |
| Accountant (occasional) | Export sales, purchases and GST totals for filing |

Constraints: low-end Android phones (2–3 GB RAM, 5–6" screens), patchy 2G/3G/4G,
users who are not comfortable with English or with complex forms, shared devices,
power cuts, cheap 58 mm Bluetooth/USB thermal printers.

## 2. Missing business rules and the decisions proposed

### 2.1 Tenancy and shops
- **A-01** One deployment can host many shops (multi-tenant). Every business row
  carries `shopId`, and every query is scoped by the shop in the user's token. The MVP UI
  manages one shop per account. This costs little now and avoids a painful migration later.
- **A-02** "Multiple types of shops" is handled by a `shopType` (GROCERY, GENERAL,
  HARDWARE, MEDICAL, STATIONERY, OTHER) that seeds default categories, units and settings.
  It does not change program behaviour. Medical-shop rules (batch, expiry, drug schedules)
  are out of scope for now. **Q-01:** Which shop types after grocery?

### 2.2 Products, units and pricing
- **A-03** Each product has one **sale unit** (kg, g, l, ml, piece, packet, dozen, box,
  bag, bundle, metre). Quantities are decimals with 3 places, so 0.250 kg of sugar works.
  Unit conversion (buy in bags of 50 kg, sell in kg) is **Phase 3**. Until then
  purchases are entered in the sale unit.
- **A-04** Units are a table, not an enum, so a shop can add local units. Each unit has
  `allowsDecimal` (kg yes, piece no). The billing screen enforces it.
- **A-05** "Default product creation using the category name" means: when the owner
  picks a category, the form suggests common products for it (from a seed catalogue for the
  shop type), and SKU is auto-generated as `<CATEGORY-CODE>-<running number>` when the owner
  does not scan or type one. **Q-02:** Confirm this reading.
- **A-06** Barcode is optional and unique per shop. SKU is required, unique per shop.
- **A-07** Selling price is **GST-inclusive by default** (price on shelf = price paid),
  which matches MRP-style rural retail. A per-product flag `priceIncludesTax` allows
  exclusive pricing. MRP is stored separately and the selling price may not exceed MRP
  (warning, not block, because MRP is sometimes missing or stale).
- **A-08** Price changes are not retroactive: each sale line stores the price, tax rate
  and cost used at the moment of sale.
- **A-09** Product status: ACTIVE, INACTIVE (hidden from billing, kept in history).
  Products are never hard-deleted once used in any transaction.

### 2.3 GST
- **A-10** GST slabs are **data, not code** (`tax_rates` table). Rates changed in the
  2025 GST rationalisation and can change again. Seeded with 0, 5, 18 and 40 %, plus the
  older 12 and 28 % marked inactive. **Q-03:** Confirm the current slabs your products use.
- **A-11** Shop GST mode: `UNREGISTERED`, `COMPOSITION` or `REGULAR`.
  - Unregistered or composition: no GST is charged on the bill, and the document is a
    **Bill of Supply**. Composition shops must not show tax on invoices.
  - Regular: the document is a **Tax Invoice** with GSTIN, HSN and tax breakup.
- **A-12** Sales are treated as **intra-state** (CGST + SGST, each half the rate) by
  default. IGST applies when a registered B2B customer's state differs from the shop's.
  B2B invoices need the customer's GSTIN. B2C is the norm.
- **A-13** GST is calculated **per line** on the value after discount, rounded to
  2 decimals per line. The bill total is rounded to the nearest rupee with a separate
  "Round off" line (configurable: none / nearest 1 / nearest 0.50).
- **A-14** HSN code is stored per product (optional for unregistered shops).
- **A-15** Input GST on purchases is recorded (for the accountant) but the system does
  **not** file returns. Exports for GSTR-1 / GSTR-3B summaries are Phase 4.

### 2.4 Billing
- **A-16** Invoice numbers are sequential **per shop per financial year, with no gaps**,
  for example `RS/25-26/000123` (at most 16 characters, as GST rules require). The
  counter is a locked row incremented inside the sale transaction.
- **A-17** For offline billing later, each device gets its own series
  (`RS/D2/25-26/000045`) so numbers never collide. The data model has `deviceId` from day one.
- **A-18** A **saved bill cannot be edited**. A mistake is corrected by **cancelling**
  it (with a reason, owner permission, stock and payments reversed) or by a **sales return**
  (credit note). Cancelled invoices keep their number. This keeps numbering gap-free and audit-safe.
- **A-19** Draft or "held" bills (customer went to fetch money) are kept on the device.
  They hold no number and do not touch stock until saved.
- **A-20** Discounts: per line (amount or %) and per bill (amount or %). A bill-level
  discount is spread over lines in proportion to their value, so GST is computed on the
  discounted value. Employees have a configurable maximum discount %.
- **A-21** Split payments are allowed (part cash, part UPI). Payment status:
  PAID, PARTIAL or UNPAID (credit).
- **A-22** **Walk-in customers**: customer is optional, and name and phone may be typed
  as free text on the bill without creating a profile. A **credit (udhaar) sale requires a
  customer profile** (at least name and phone), because the debt has to be collectable.
- **A-23** UPI payment is recorded with an optional reference (UTR). There is no
  payment-gateway integration. Showing the shop's UPI QR on screen and receipt is in scope.
- **A-24** Receipts: 58 mm and 80 mm thermal layouts (browser print), A4 PDF, and a
  share-to-WhatsApp action (PDF or text). Direct ESC/POS Bluetooth printing is Phase 3.

### 2.5 Inventory
- **A-25** Stock is an **append-only ledger** (`stock_movements`). The product row
  keeps a cached `currentStock` that is updated in the same transaction. The cache can be
  rebuilt from the ledger.
- **A-26** **Negative stock** is configurable per shop: `BLOCK`, `WARN` (default) or
  `ALLOW`. Rural shops often sell goods before entering the purchase, so blocking by default
  would stop billing. Negative balances show on the dashboard as "fix stock".
- **A-27** Valuation uses **weighted average cost**, updated on every purchase. Profit
  per sale line = (net selling price excluding GST − average cost at sale time) × quantity.
  FIFO and batch costing are out of scope.
- **A-28** Damaged and expired stock are stock-out movements with a reason and an
  optional note, valued at average cost and reported as a loss.
- **A-29** Stock adjustment (physical count differs) records the counted quantity, and
  the system writes the difference as a movement. Employees can request one, and it needs
  owner permission to apply.
- **A-30** Expiry dates are optional on purchase lines and drive a "near expiry" list.
  Full batch-wise stock is out of scope (**Q-04**: needed?).
- **A-31** Products with `trackStock = false` (services, loose items not counted) are
  billable without stock checks.

### 2.6 Customers, suppliers and credit
- **A-32** Customer phone is unique per shop when present. Customers may have an optional
  credit limit. Exceeding it warns the owner and blocks an employee.
- **A-33** Customer and supplier balances come from their **ledger** (debit and credit
  entries), with a cached balance on the profile updated in the same transaction.
- **A-34** A collection (customer pays old dues) is a receipt that is not tied to a
  specific bill. It is applied to the oldest unpaid bills first (FIFO allocation) to
  compute per-bill status.
- **A-35** Purchases from suppliers may be paid, partly paid or on credit. Supplier
  payments work the same way as customer receipts.
- **A-36** Purchase returns to supplier are Phase 3.

### 2.7 Money, cash and expenses
- **A-37** All money is `NUMERIC(14,2)` in PostgreSQL and `Decimal` in code. Quantities
  are `NUMERIC(14,3)`. Money travels over the API as **strings** ("125.50"), never as
  JS numbers. Floating-point arithmetic on money is forbidden by lint rule and review.
- **A-38** A single **payments** table records every money movement in or out (sale
  payment, credit collection, refund, supplier payment, expense, cash adjustment), with
  method CASH, UPI, CARD or BANK. Cash balance = opening cash + cash in − cash out.
- **A-39** Optional **day close**: the owner counts the cash drawer, and the system
  records the expected amount, the counted amount and the difference.
- **A-40** Recurring expenses (rent, salary) are templates that create a **due**
  expense on schedule. They are paid only when the owner confirms, never automatically.
- **A-41** Gross profit = sales (excluding GST) − cost of goods sold. Net profit =
  gross profit − expenses − stock losses. Both are labelled "estimate".

### 2.8 Users and security
- **A-42** Login with **mobile number + password**. An optional 4–6 digit PIN for quick
  re-login on a trusted device is Phase 2. There is no SMS OTP in the MVP (it costs
  money and needs a provider). **Q-05**: OTP needed?
- **A-43** Roles: OWNER (all permissions, cannot be removed, at least one per shop),
  MANAGER and EMPLOYEE (seeded templates). The owner can create custom roles. Permissions
  are fine-grained codes (`billing.create`, `sales.view_all`, `sales.cancel`,
  `products.view_cost`, `reports.view_profit`, …).
- **A-44** Employees see only their own sales unless they have `sales.view_all`.
  Purchase price and profit are hidden without `products.view_cost` and `reports.view_profit`.
- **A-45** Passwords are hashed with Argon2id. Access token: 15 min JWT. Refresh token:
  30 days, rotated on every use, stored hashed, revocable per device. Reuse of an old
  refresh token revokes the whole session family.

### 2.9 Time, language and data
- **A-46** Times are stored as UTC `timestamptz`. The **business date** is computed in
  `Asia/Kolkata`. The financial year runs April–March and is generated automatically.
- **A-47** The UI is translatable from day one (i18next): **English and Hindi** in the
  MVP, and others are added as translation files. **Q-06**: Which regional languages?
- **A-48** Indian number formatting (₹1,23,456.00) everywhere.
- **A-49** Backups: nightly `pg_dump` on the server, plus owner-triggered export
  (CSV/Excel of products, customers, sales). Restore is an admin operation, not a UI button.
- **A-50** Audit log entries are written for: sale create, cancel and return, payment,
  stock adjustment, damage, price change, purchase, expense, user and role changes,
  and settings changes. They are append-only and visible to the owner.

### 2.10 Offline readiness (future phase, designed now)
- **A-51** All primary keys are **UUIDv7**, generated by the client for transactional
  records, so a bill created offline keeps its ID after sync.
- **A-52** Every create endpoint accepts an `Idempotency-Key` header. A retry after a
  dropped connection returns the original result instead of a duplicate bill.
- **A-53** Records carry `clientCreatedAt`, `deviceId` and `version` (optimistic locking).
  Sync rules: transactional records (sales, payments, movements) are insert-only and never
  conflict. Master data (products, customers) uses last-write-wins with conflict review.

## 3. Open questions for the owner

| ID | Question | Needed before |
|---|---|---|
| Q-01 | Which shop types after grocery? | Phase 3 |
| Q-02 | Is the "default product from category" reading in A-05 right? | Phase 1 |
| Q-03 | Which GST slabs do your products use today? | Phase 1 seed |
| Q-04 | Batch-wise stock (expiry per batch) needed? | Phase 3 |
| Q-05 | SMS OTP login needed? Which SMS provider? | Phase 2 |
| Q-06 | Which regional languages besides Hindi? | Phase 2 |
| Q-07 | Hosting: one cloud server you manage, or a managed platform? | Phase 1 deploy |
| Q-08 | Do you need e-invoicing or e-way bills? (Usually no for small B2C shops.) | Phase 4 |

## 4. Out of scope (until requested)
Online payment gateway, e-commerce or online orders, e-invoice IRN generation, GST return
filing, payroll, multi-branch stock transfer, loyalty points, native mobile apps (the
PWA covers phones).
