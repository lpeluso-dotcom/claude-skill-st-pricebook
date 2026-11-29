# Silent-Fail & Broken-Filter Catalog

> Verified fields and query parameters that the ServiceTitan API silently ignores while returning
> `HTTP 200 OK`. Every entry was confirmed against a live production tenant.

## Table of Contents

- [Silent field drops on POST and PATCH](#silent-field-drops-on-post-and-patch)
- [Broken read filters (query params ignored with 200 OK)](#broken-read-filters-query-params-ignored-with-200-ok)
- [Global cross-type `code` uniqueness](#global-cross-type-code-uniqueness)
- [2026-08-01 live verification notes](#2026-08-01-live-verification-notes)
- [Read-after-write hash-compare recipe](#read-after-write-hash-compare-recipe)

## Silent field drops on POST and PATCH

| Endpoint | Field | Drops on POST? | Drops on PATCH? | Working path | Verified |
|---|---|---|---|---|---|
| `/services` | `cost` | yes | yes | ST UI / internal `EditService`, or dynamic `serviceMaterials` cost flow | 2026-04-17, 2026-07-18 |
| `/services` | `useStaticPrice` (singular) | yes | yes | Use plural `useStaticPrices` (create/UI) | 2026-05-08 |
| `/services` (existing) | `useStaticPrices` (plural) | n/a | yes | Set in ST UI; cannot flip post-create via public PATCH | 2026-05-08 |
| `/services` (dynamic) | `price` | n/a | yes | Ignored while `useStaticPrices` is `false` or `null` | 2026-04-17 |
| `/materials` | `name` | yes | accepts | Send `displayName` on POST; `PATCH` `name` later if needed | 2026-04 |
| `/materials` | `categoryId` (singular) | yes | n/a | Send `categories: [<int>]` bare integer array | 2026-08-01 |
| `/materials`, `/equipment` | `vendors`, `vendorPricingLinks` | yes | yes | Use `primaryVendor: {vendorId, cost, active}` + `otherVendors` (`vendorPricingLinks` is read-only) | 2026-04 |
| `/equipment` | `typeId` (`equipmentTypeId`, `type`) | yes | yes | ST UI Equipment Type dropdown or Excel `Equipment Type` import | 2026-04 |
| `/equipment` | `variationsOrConfigurableEquipment` | yes | yes | ST UI Configurable tab or Excel `EquipmentVariants` import (`isConfigurableEquipment` bool works) | 2026-04, 2026-07-17 |
| `/equipment` | `isConfigurable` | yes | yes | Use `isConfigurableEquipment` | 2026-04-22 |
| `/categories/{id}` | `name` | n/a | yes | Rename in ST UI (`active` toggle works via PATCH) | 2026-04-27 |
| `/categories/{id}` (Materials) | `parentId` | n/a | yes | Services `parentId` PATCH works; Materials `parentId` PATCH silently no-ops (POST leaf + move items + deactivate old) | 2026-07-16 |
| `/sales/v2/.../estimates/{id}` | `status` | n/a | yes | `PUT /{id}/sell`, `PUT /{id}/dismiss`, `PUT /{id}/unsell` | 2026-05-10 |
| `/jpm/v2/.../job-types/{id}` | `isSmartDispatched` | yes | yes | ST UI / internal `POST /Settings/EditJobType` | 2026-06-09 |
| `/settings/v2/.../business-units/{id}` | `officialName` | n/a | yes | ST UI (`externalData` only on public PATCH) | 2026-09 |
| `/settings/v2/.../technicians/{id}` | `roleIds: [<int>]` | n/a | yes | Write singular `roleId: <int>` | 2026-04 |
| `/taskmanagement/...` | any field on PATCH/PUT | n/a | yes | Read + create only (note path has no hyphen: `/taskmanagement/`) | 2026-04 |
| Any pricebook endpoint | `categories: [{"id": <int>}]` | 400 error | 400 error | Send bare integer array `categories: [<int>]` | 2026-04 |

## Broken read filters (query params ignored with 200 OK)

| Endpoint | Ignored query param(s) | Honored alternative | Verified |
|---|---|---|---|
| `/pricebook/v2/.../services`, `/materials`, `/equipment` | `search`, `code`, `codes` | Paginate and filter client-side (`createdOnOrAfter` **is** honored on `/services`) | 2026-07-13 |
| `/sales/v2/.../estimate-templates` | `createdOnOrAfter` | Returns historical rows (e.g., 2021) — paginate and filter client-side | 2026-08-01 |

**Pagination scale note:** `active=Any` returns inactive rows first and can be 10–20× larger than `active=True`. Scan `active=True` first; if absent, run a resumable `active=Any` scan before concluding a code is unused.

## Global cross-type `code` uniqueness

`code` is globally unique across **services, materials, equipment, AND discounts & fees combined**, including **inactive** items. Collisions fail loudly on `POST` with `400 {"errors":{"Name":["Please update the Name (code) ... with a unique value..."]}}`. Treat that `400` as authoritative proof an active or inactive holder exists — locate and inspect the holder before inventing a duplicate SKU.

## 2026-08-01 live verification notes

| Behavior | Observed result | Required handling |
|---|---|---|
| Post-create verify `404` / wrapper timeout | 13/13 creates that returned early verify-read `404` or 180s wrapper timeout had landed on subsequent live reads | Treat as ambiguous; re-read with bounded backoff (`2s -> 5s -> 15s -> 30s -> 60s`) before retrying |
| Estimate-template create with inactive SKU | Active service SKU succeeded; inactive SKU returned `"SKU not found"` | Confirm referenced SKUs are `active=true` before template create |
| Material `POST` with `categories: [<int>]` | Retained category on read-back (singular `categoryId` remains dropped) | Use bare integer array and verify on `GET` |
| Category `POST` null proxy response | Category existed on live read despite all-null wrapper body | Verify live before retrying |

## Read-after-write hash-compare recipe

```js
const writable = ['code', 'displayName', 'description', 'price', 'memberPrice',
                  'hours', 'isLabor', 'taxable', 'account', 'paysCommission',
                  'categories', 'serviceMaterials', 'serviceEquipment'];

function hashSlice(obj, keys) {
  const slice = {};
  for (const k of keys) slice[k] = obj[k];
  return crypto.createHash('sha256').update(JSON.stringify(slice)).digest('hex');
}

const preHash = hashSlice(await stGet(`/services/${id}`), writable);
await stPatch(`/services/${id}`, body);
const postHash = hashSlice(await stGet(`/services/${id}`), writable);
if (preHash === postHash && Object.keys(body).length > 0) {
  throw new Error(`PATCH /services/${id} silently dropped: ${Object.keys(body).join(',')}`);
}
```
