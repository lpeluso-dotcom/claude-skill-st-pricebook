# Configurable Equipment, Materials & Vendor Write Shapes

> How ServiceTitan models configurable parent/variant equipment and materials, plus the
> `primaryVendor` / `otherVendors` and `displayName` write contracts.

## Table of Contents

- [Configurable equipment](#configurable-equipment)
- [Configurable materials](#configurable-materials)
- [Vendor fields on materials and equipment](#vendor-fields-on-materials-and-equipment)
- [`displayName` vs `name` and `categories: [<int>]`](#displayname-vs-name-and-categories-int)
- [Anti-patterns](#anti-patterns)

## Configurable equipment

Configurable equipment lets field technicians select a specific model/tonnage variant from a single placeholder line on an estimate or template.

### Parent vs variant flags

- **Parent placeholder item:** set `isConfigurableEquipment: true` on `POST /equipment` or `PATCH /equipment/{id}`. Typically carries `$0` cost/price because a real variant replaces it when selected.
- **Variant items (the real physical units):** standard equipment items (`isConfigurableEquipment: false` or omitted) with real vendor `cost`, model numbers, and dimensions.
- **Wrong field names silently dropped:** `isConfigurable` (missing `Equipment` suffix) returns `200 OK` and does nothing.

### UI-only / Excel-only fields on configurable equipment

Two required pieces **cannot** be written via the public REST v2 API (`POST` and `PATCH` return `200 OK` and silently drop them):
1. **`typeId` (Equipment Type):** `typeId` (as well as guessed names `equipmentTypeId`, `type`, `equipmentType`) is dropped. Every parent and every variant in a configurable group **must share the exact same Equipment Type**; set it in the ServiceTitan UI (`Pricebook -> Equipment -> [item] -> Type`) or via Excel Pricebook Import (`Equipment Type` column on the `Equipment` sheet).
2. **`variationsOrConfigurableEquipment` (parent -> variant links):** read-only on `GET /equipment/{id}`. Link variants either in the ServiceTitan UI (`Configurable Equipment` tab on the parent) or in bulk via ServiceTitan's native `.xlsx` Pricebook Import (`EquipmentVariants` sheet: `Equipment.Id, Equipment.Code, Variant.Id, Variant.Code, ConfidenceLevel`).

### Template and service-kit linking rule

Link **only the configurable parent** to your service's `serviceEquipment` or your estimate template — **never** link both the parent and its variants onto the same kit or template, or technicians will double-bill or bypass the variant selector.

---

## Configurable materials

ServiceTitan's Pricebook v2 material schema also includes first-class configurable materials (verified live 2026-07-18):
- **Parent material:** `isConfigurableMaterial: true`; reads back `variationsOrConfigurableMaterials` array.
- **Variant materials:** independent material SKUs (`isConfigurableMaterial: false`).
- **Bulk variant linking:** public `PATCH` drops `variationsOrConfigurableMaterials`, while native `.xlsx` Pricebook Import (`MaterialVariants` sheet: `Material.Id, Material.Code, Variant.Id, Variant.Code, ConfidenceLevel`) round-trips variant links cleanly.
- Related read-only schema flags: `isCostLocked`, `isPriceLocked`, `chargeableByDefault`, `isOtherDirectCost`, `costTypeId`.

---

## Vendor fields on materials and equipment

On `GET /materials/{id}` and `GET /equipment/{id}`, ServiceTitan may return `primaryVendor`, `otherVendors`, or read-only `vendorPricingLinks`. On `POST` and `PATCH`, **`vendors` and `vendorPricingLinks` are silently dropped** (`vendorPricingLinks` is strictly read-only).

Writable vendor fields (`Pricebook.V2.SkuVendorRequest`):
- **`primaryVendor`** (singular root object — **required on `POST`**, or ServiceTitan returns `400 "There must be exactly one vendor selected as Primary"` and rolls back the create):
  ```json
  {
    "primaryVendor": {
      "vendorId": 95,
      "cost": 21.75,
      "active": true,
      "vendorPart": "ABC-123",
      "memo": null
    }
  }
  ```
- **`otherVendors`** (array of `SkuVendorRequest` objects for secondary vendors).

Always `GET` the live item before updating vendor pricing so you preserve `vendorPart`, `memo`, `primarySubAccount`, `otherSubAccounts`, and existing `otherVendors` entries, then `GET` afterward to verify subaccounts were not cleared.

---

## `displayName` vs `name` and `categories: [<int>]`

- **Materials `POST`:** `name` is silently dropped — send `displayName` (and optionally `PATCH` `name` afterward if needed).
- **Services `POST`:** `name` / `displayName` can land null on some creates; always read back by `GET /services/{id}` and `PATCH {"displayName": "..."}` if null.
- **Categories on items (`POST` & `PATCH`):** send a bare integer array `categories: [456, 789]`. Singular `categoryId` is silently dropped on `POST`, and object arrays `categories: [{"id": 456}]` fail with `400` deserialization errors (even though `GET` returns objects).

---

## Anti-patterns

- Sending `isConfigurable: true` instead of `isConfigurableEquipment: true`.
- Setting `isConfigurableEquipment: true` on child variant SKUs instead of only on the parent placeholder.
- Linking both the configurable parent and its child variants onto a service kit or estimate template.
- Sending `vendorPricingLinks` or `vendors` on `POST`/`PATCH` and trusting `200 OK`.
- Sending `categories: [{"id": 123}]` or singular `categoryId` on item writes.
