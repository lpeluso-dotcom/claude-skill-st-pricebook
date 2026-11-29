# Release Notes — v0.2.0 (2026-11-28)

## Critical Corrections & New Coverage

1. **Retracted false "Equipment is always statically priced" rule (`SKILL.md`, `cost-and-pricing.md`, `api-reference.md`, `incidents-and-lessons.md`):**
   - Equipment lacks a `useStaticPrices` boolean, **not** dynamic pricing support. On Pricebook Pro / dynamic-pricing tenants, `price = 0` on active equipment is normal when sold inside dynamic service kits or flat-rate templates, or when imported unwired from a vendor catalog. Always trace package/template membership before reporting `$0` billing exposure.
2. **Public Estimate & Proposal Templates API (`estimate-and-proposal-templates.md`):**
   - Added full contract coverage for `/sales/v2/tenant/{tenantId}/estimate-templates` and `/proposal-templates` (auto-explode on POST, frozen `modifiedOn` on item PATCH, unique-name 400s, soft-deactivate DELETE).
3. **Configurable Materials & Vendor Write Shapes (`configurable-equipment-and-materials.md`):**
   - Added `isConfigurableMaterial` and `variationsOrConfigurableMaterials`, Excel `MaterialVariants`/`EquipmentVariants` bulk-link path, and `otherVendors` alongside `primaryVendor` (`vendorPricingLinks` documented strictly read-only).
4. **Broken Read Filters, Global Code Uniqueness & Propagation Delay (`silent-fail-catalog.md`, `write-safety.md`):**
   - Documented ignored `search`/`code`/`codes` query parameters on `/pricebook/v2/` list endpoints, global cross-type `code` uniqueness across active + inactive items, and post-POST read-lag `404` backoff handling.
5. **ServiceTitan Official Contract Alignment (`SKILL.md`, `api-reference.md`, `batch-operations.md`, `write-safety.md`):**
   - Corrected OAuth2 `access_token` lifetime to **15 minutes (`expires_in: 900`)** (previously misstated as 16 hours).
   - Corrected published REST rate limit to **60 calls/sec/app/tenant** (previously misstated as 120/min).
   - Clarified `DELETE /{type}/{id}` exists in Pricebook v2 API (hard delete — prefer `PATCH {"active": false}` to preserve historical job/invoice FKs) and integer `skuId` types.
   - Added Tables of Contents across all reference files and removed all tenant-identifying examples.
