# Cost, Price, and Dynamic vs Static Pricing

> How ServiceTitan computes prices across services, materials, equipment, and flat-rate templates —
> the `useStaticPrices` tri-state, why `price = 0` on equipment is not automatic `$0` exposure,
> and the API-clone service `cost = 0` margin trap.

## Table of Contents

- [1. Dynamic pricing on services (the default)](#1-dynamic-pricing-on-services-the-default)
- [2. Static pricing on services (`useStaticPrices = true`)](#2-static-pricing-on-services-usestaticprices--true)
- [3. Equipment (no opt-in flag — NOT "always static")](#3-equipment-no-opt-in-flag--not-always-static)
- [4. Materials and state sales-tax rules](#4-materials-and-state-sales-tax-rules)
- [The `useStaticPrices` tri-state](#the-usestaticprices-tri-state)
- [Detecting cost/price problems at scale](#detecting-costprice-problems-at-scale)
- [Flat-rate templates vs the dynamic engine](#flat-rate-templates-vs-the-dynamic-engine)
- [`calculatedPrice` (read-only)](#calculatedprice-read-only)
- [Anti-patterns](#anti-patterns)

## 1. Dynamic pricing on services (the default)

On tenants using Pricebook Pro / dynamic pricing rules, services typically have `useStaticPrices: null` or `false`:
- `price` on the service record is `0` by design — ServiceTitan computes the customer sell price at estimate/invoice time from billable `hours` × labor rate + linked `serviceMaterials` / `serviceEquipment` costs × markup tiers + add-on/member rules.
- `cost` on `/services` is silently dropped on public `POST` and `PATCH`; labor cost on the service record is set in the ST UI or via internal `EditService`, while material cost flows through `serviceMaterials`.

## 2. Static pricing on services (`useStaticPrices = true`)

When `useStaticPrices: true`, `price` (and `memberPrice`) on the service record is billed directly, bypassing dynamic markup rules:
- Use **plural** `useStaticPrices` (singular `useStaticPrice` is silently dropped everywhere).
- Public `PATCH` **cannot** flip an existing dynamic service to `useStaticPrices: true` post-create — set static pricing in the ST UI.
- Active services with `useStaticPrices = true` AND `price = 0` are genuine `$0` billing bugs unless intentionally free (e.g., complimentary inspections).

## 3. Equipment (no opt-in flag — NOT "always static")

> **Corrected 2026-07-26:** Equipment has **no `useStaticPrices` field** on its schema, which previously led to the false inference that *"equipment is always statically priced and `price = 0` will bill at $0."*

On a Pricebook Pro / dynamic-pricing tenant, active equipment with `cost > 0` and `price = 0` is common and does **not** automatically bill at `$0`:

| Path to invoice | What governs sell price |
|---|---|
| Linked inside a **service kit** (`serviceEquipment`) | The parent service's dynamic pricing / markup rules |
| Included on an **estimate/proposal template** | The template line's stored `unitPrice` snapshot |
| **Unwired catalog row** (0 kits, 0 templates) | Not sold — typically an unwired vendor catalog import |
| Added **standalone/ad-hoc** on an estimate | Verify against your tenant's equipment markup rules or set `price` |

**Rule:** Treat `cost > 0 AND price = 0` on active equipment as a **triage query**, never a confirmed `$0` exposure finding. Trace each item's service-kit and template membership first.

## 4. Materials and state sales-tax rules

- Materials stick on both `cost` (`primaryVendor.cost` should match `cost`) and `price` via `POST`/`PATCH`.
- **Sales tax (`taxable`) depends on jurisdiction and contract type — verify with your state DOR / CPA.** For example, in South Carolina, real-property construction/installation contracts generally treat the contractor as the user/consumer of materials taxed at purchase (`SC Code § 12-36-110(1)(e)`; `SC Reg. 117-314.2`), whereas standalone retail sales of tangible personal property without installation are taxed as retail sales (`SC Code § 12-36-910`), with separately stated installation labor incident to retail sales governed by `SC Reg. 117-313.3`.

## The `useStaticPrices` tri-state

`useStaticPrices` on services can be `null` (never explicitly set — defaults to dynamic on dynamic-pricing tenants), `false` (explicitly dynamic), or `true` (explicitly static). Never branch strictly on `=== false` or you will miss `null` rows.

## Detecting cost/price problems at scale

1. **Static `$0` services (real billing risk):** `SELECT id, code, name FROM pb_services WHERE active = 1 AND use_static_prices = 1 AND price = 0;`
2. **Dynamic non-labor services missing links:** `active = 1 AND is_labor = 0 AND use_static_prices IS NOT 1` with empty `serviceMaterials` and `serviceEquipment`.
3. **Materials with `cost = 0` linked into active dynamic kits:** starves dynamic markup calculation unless intentionally zero.
4. **Per-C / Per-M UOM mismatch:** materials priced at a vendor's per-100 (`PER C`) or per-1000 (`PER M`) rate while linked at `quantity: 1` per piece inflate kit cost 100×.

## Flat-rate templates vs the dynamic engine

Verified live (2026-07-18):
- **Template `totalPrice`** equals the sum of stored line `unitPrice × quantity` snapshots on the template — updating a pricebook item does **not** automatically rewrite existing template `unitPrice` snapshots, and dynamic-price recomputation in ServiceTitan runs asynchronously (overnight).
- **Template `totalCost`** sums equipment costs + material costs + each included service's pricebook `cost` field. Because API-created services silently drop `cost` (`cost = 0`), cloning or creating a service via the public API leaves template `totalCost` understated until service labor `cost` is populated in the UI (or internal `EditService`).

## `calculatedPrice` (read-only)

`GET /services/{id}` includes read-only `calculatedPrice` (ServiceTitan's most recently cached computed price). Useful for sanity checks, but laggy after rule or cost edits.

## Anti-patterns

- Treating `useStaticPrices = null` as static or broken.
- Reporting `cost > 0 AND price = 0` equipment as `$0` invoice exposure without checking kit/template links.
- Sending `cost` on `/services` `POST`/`PATCH` or `useStaticPrices` on post-create `PATCH` and trusting `200 OK`.
