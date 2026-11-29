---
name: st-pricebook
description: >-
  Provides ServiceTitan Pricebook v2 and Sales/Estimates v2 API reference knowledge: endpoint
  schemas, the silent-fail field catalog, broken query filters, dynamic vs static pricing
  (`useStaticPrices`), configurable equipment and materials, `serviceMaterials`/`serviceEquipment`
  array semantics, estimate/proposal template contracts, D1 mirror sync, and read-after-write
  verification. Use when integrating with the ServiceTitan Pricebook API, debugging a 200 OK
  PATCH that changed nothing, designing bulk API updates, or auditing ST pricebook schemas.
---

# ServiceTitan Pricebook API Reference

A field-tested reference for working against the ServiceTitan Pricebook v2 and Sales/Estimates v2 APIs. Captures production-verified schemas, silent-drop traps, and safe-mutation patterns across multi-trade tenants.

Substitute your own values wherever you see `{tenantId}`, `{d1DatabaseId}`, `<your-sync-key>`, or `<your-worker>`.

## Endpoints at a glance

Base: `https://api.servicetitan.io/pricebook/v2/tenant/{tenantId}`

| Method | Path | Notes |
|---|---|---|
| `GET` | `/services?pageSize=200` | Default `pageSize=50`; `200`–`500` works well; paginate until `hasMore=false` |
| `GET` | `/materials?pageSize=200` | Same (`search`/`code`/`codes` query params are silently ignored — filter client-side) |
| `GET` | `/equipment?pageSize=200` | Same |
| `GET` | `/categories?pageSize=200` | Category tree |
| `GET` | `/{type}/{id}` | Single item |
| `PATCH` | `/{type}/{id}` | Partial update — **always GET after to verify** (see Silent-fail catalog) |
| `POST` | `/{type}` | Create new item |
| `DELETE` | `/{type}/{id}` | Exists in Pricebook v2 (hard delete) — **avoid in production**; prefer `PATCH {"active": false}` to preserve historical invoice/estimate references |

Auth: OAuth2 `client_credentials` at `https://auth.servicetitan.io/connect/token` (`https://auth-integration.servicetitan.io/connect/token` for sandbox). Send `ST-App-Key` header plus `Bearer` token. Access tokens expire in **15 minutes (`expires_in: 900` seconds)** — cache and refresh ~60s before expiry. Published REST rate limit: **60 calls/sec/app/tenant**.

Estimate and proposal templates live on `/sales/v2/tenant/{tenantId}/estimate-templates` and `/proposal-templates` — see [`references/estimate-and-proposal-templates.md`](references/estimate-and-proposal-templates.md).

## Critical safety rules

1. **Every write needs an independent read-after-write `GET`.** ServiceTitan returns `200 OK` (sometimes echoing dropped fields in the response body) for fields it silently ignores. After every `POST`/`PATCH`, `GET` the item and hash-compare writable fields, using bounded backoff (`2s -> 5s -> 15s -> 30s -> 60s`) on post-create `404` propagation lag.
2. **Two-phase writes (`dryRun` + HMAC token) for bulk mutations.** Compute the diff against live state first, skip no-op rows, bind the preview to a short-TTL token, then execute in chunks.
3. **Mirror coverage is not live code uniqueness.** `code` is globally unique across services, materials, equipment, and discounts & fees combined — **including inactive items**. Because list endpoints ignore `search`/`code`/`codes`, pre-create checks must scan `active=Any` client-side; treat a uniqueness `400` as proof an active or inactive holder exists.
4. **Use `displayName` + `primaryVendor` on material/equipment `POST`, and verify `displayName` after service `POST`.**

## Top silent-fail traps

Full catalog in [`references/silent-fail-catalog.md`](references/silent-fail-catalog.md):

| Endpoint | Field / Param | Behavior | Working path |
|---|---|---|---|
| `/services` | `cost` | Dropped on POST & PATCH | ST UI / internal `EditService`, or dynamic `serviceMaterials` cost flow |
| `/services` | `useStaticPrice` (singular) | Dropped everywhere | Plural `useStaticPrices` (still cannot flip post-create via public PATCH) |
| `/services` | `price` when dynamic (`useStaticPrices` false/null) | Dropped on PATCH | Only sticks when `useStaticPrices=true` |
| `/materials` | `name` on POST | Dropped on POST | Send `displayName` on POST; `categories: [<int>]` works on POST & PATCH |
| `/materials`, `/equipment` | `vendors`, `vendorPricingLinks` | Dropped on POST & PATCH | `primaryVendor: {vendorId, cost, active}` + `otherVendors: [...]` (`vendorPricingLinks` is read-only) |
| `/equipment` | `typeId`, `variationsOrConfigurableEquipment`, `isConfigurable` | Dropped on POST & PATCH | `isConfigurableEquipment` (bool) works; `typeId` & variant links require ST UI or Excel `EquipmentVariants` import |
| `/categories/{id}` | `name`, and `parentId` on Materials categories | Dropped on PATCH | Rename in ST UI; for Materials reorg, POST leaf + move items + deactivate old node |
| `/sales/v2/.../estimates/{id}` | `status` | Dropped on PATCH | `PUT /{id}/sell`, `/dismiss`, `/unsell` |

## Dynamic vs static pricing

Most mature ServiceTitan tenants run on **dynamic pricing** (`useStaticPrices` is `null` or `false` on services):
- `price = 0` on a dynamic service is expected — customer price is computed at estimate/invoice time from hours, linked material/equipment costs, and pricing rules.
- Equipment has **no `useStaticPrices` field**, which does **not** mean equipment is always statically priced. Active equipment with `cost > 0` and `price = 0` normally prices through its parent dynamic service kit or flat-rate template line, or sits as an unwired vendor catalog import. Always trace package/template references before calling `price = 0` equipment a billing bug.
- Details: [`references/cost-and-pricing.md`](references/cost-and-pricing.md).

## Reference index

| Task | Open |
|---|---|
| Endpoints, schemas, OAuth (`900s`), pagination, GL accounts, D1 schemas | [`references/api-reference.md`](references/api-reference.md) |
| Full silent-fail & broken-filter catalog + global `code` uniqueness | [`references/silent-fail-catalog.md`](references/silent-fail-catalog.md) |
| Five-phase write safety (`dryRun` + HMAC + verify backoff) | [`references/write-safety.md`](references/write-safety.md) |
| CSV/JSON API bulk-import pipeline | [`references/excel-import.md`](references/excel-import.md) |
| Configurable equipment & materials, `primaryVendor` / `otherVendors` | [`references/configurable-equipment-and-materials.md`](references/configurable-equipment-and-materials.md) |
| Dynamic vs static pricing, `useStaticPrices` tri-state, template snapshots | [`references/cost-and-pricing.md`](references/cost-and-pricing.md) |
| Batched writes — idempotency, 429 retries, checkpoints, recovery | [`references/batch-operations.md`](references/batch-operations.md) |
| Categories — tree walk, `parentId` split, consolidation | [`references/category-discovery.md`](references/category-discovery.md) |
| `serviceMaterials[]` / `serviceEquipment[]` full-array PATCH | [`references/service-links.md`](references/service-links.md) |
| Estimate & proposal templates (`/sales/v2/` + internal `/app/api/`) | [`references/estimate-and-proposal-templates.md`](references/estimate-and-proposal-templates.md) |
| Dated production incidents & lessons learned | [`references/incidents-and-lessons.md`](references/incidents-and-lessons.md) |

## Old patterns

<details>
<summary>Deprecated Make.com module note</summary>

The Make.com `service-titan:makeAnApiCall` module has been observed dropping request bodies on write calls; route ServiceTitan mutations through direct HTTPS / worker tooling with read-after-write verification instead.
</details>
