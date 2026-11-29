# Estimate & Proposal Templates

> Two API surfaces: the **public OAuth surface** (`/sales/v2/tenant/{tenantId}/estimate-templates`
> and `/proposal-templates`, shipped ST-77.2, 2026-05-15 — the default path) and the **internal**
> `/app/api/estimates/templates/*` surface (browser cookies — fallback only for proposal `categoryIds`).

## Table of Contents

- [Which surface for which job](#which-surface-for-which-job)
- [The public `/sales/v2/` surface — contract details](#the-public-salesv2-surface--contract-details)
- [Status transitions on estimates (public API)](#status-transitions-on-estimates-public-api)
- [Internal `/app/api/` fallback & read/write asymmetries](#internal-appapi-fallback--readwrite-asymmetries)
- [Anti-patterns](#anti-patterns)

## Which surface for which job

| Operation | Public `/sales/v2/tenant/{tenantId}/...` (OAuth) | Internal `/app/api/` (cookies) |
|---|---|---|
| Read estimate template(s) | `GET /estimate-templates/{id}` · list with `active=Any` | Legacy only |
| Create estimate template | `POST /estimate-templates` (send top-level services; children auto-explode) | Legacy only |
| Patch/rename estimate template | `PATCH /estimate-templates/{id}` (`name`, `internalName`, `summary`, `active`, `items`) | `PUT` (full write-shape rebuild) |
| Soft-delete estimate template | `DELETE /estimate-templates/{id}` (`active=false`, reversible) | — |
| Create proposal template | `POST /proposal-templates` (`name`, `proposalTypeId`, `businessUnitIds`, `estimateAssignments`) | Supported |
| Set proposal `categoryIds` | Silently dropped on public PATCH | Internal `/app/api/` (cookies + `X-CSRF-Token`) |
| Estimate status transition | `PUT /estimates/{id}/sell` · `/dismiss` · `/unsell` | n/a |

## The public `/sales/v2/` surface — contract details

Verified live (2026-06-13 → 2026-08-01):
- **Full-array replacement on `items`:** `GET` the template, filter/build the survivor list in the exact `GET` item shape (`skuId`, `skuType`, `parentItemId`), and `PATCH {"items": [...]}`. Sending `"items": []` deletes all lines (distinct from omitting `items`).
- **`modifiedOn` freezes on item-level `PATCH`:** Item edits persist, but `modifiedOn` does **not** advance (`DELETE` does bump it). Verify by reading back item counts/SKUs, and trigger full (non-date-gated) mirror syncs after template item edits. Also note `/estimate-templates?createdOnOrAfter=...` ignores the date filter and returns old rows.
- **Unique template names (`400` on collision):** Disambiguate bulk renames using real kit attributes (e.g., `(3/4 in)` vs `(1 in)`) rather than arbitrary numbers; deactivate true duplicates.
- **Inactive service SKUs rejected on create:** `POST /estimate-templates` rejects inactive service SKUs with `"SKU not found"` — activate or verify `active=true` first. Also note `"The model field is required"` `400` errors on ASP.NET endpoints indicate whole-body JSON deserialization failure, **not** a missing `"model"` key.
- **Auto-explode model:** Sending a kitted `Service` on `POST /estimate-templates` returns **only** the top-level service in the `POST` response body; ServiceTitan explodes `serviceMaterials`/`serviceEquipment` children asynchronously, visible on a follow-up `GET`. Never hand-patch exploded child lines in place — fix the source service kit and swap the top-level service line so ServiceTitan re-explodes cleanly.

## Status transitions on estimates (public API)

`PATCH /sales/v2/tenant/{tenantId}/estimates/{id}` with `{"status": "Dismissed"}` returns `200 OK` and **silently does nothing** (`modifiedOn` unchanged). Always use the dedicated `PUT` action endpoints:
- `PUT /sales/v2/tenant/{tenantId}/estimates/{id}/sell` — body `{"soldBy": <technicianId>}`
- `PUT /sales/v2/tenant/{tenantId}/estimates/{id}/dismiss` — body `{}`
- `PUT /sales/v2/tenant/{tenantId}/estimates/{id}/unsell` — body `{}`

## Internal `/app/api/` fallback & read/write asymmetries

`/app/api/estimates/templates/*` rejects OAuth Bearer tokens (`401`) and requires browser session cookies + `X-CSRF-Token` captured from an interactive MFA login. When `PUT`ing to the legacy internal endpoint, **do not echo the `GET` object** (`calculation` and `customFields` trigger `500 NullReferenceException`):
- Write `id: -<timestamp>` (negative client temp int on new lines)
- Write `skuReference: {"skuId": <int>, "skuType": "Service"}` (read is flat `skuId`, `skuType`)
- Write `generalLedgerAccountId: <int>` (read is `generalLedgerAccount: {id, name}`)
- Write `taxable` and `isAddon` (read is `isTaxable` and `isAddOn`)
- Write `summary` for customer description (read returns it as `description`; top-level `description` on write is ignored)
- On proposals, write `proposalTypeOptionId` (read returns `optionId`; `POST` returns a bare integer ID, not `{id}`).

## Anti-patterns

- `PATCH`ing `/estimates/{id}` to change `status` instead of `PUT /{id}/sell|dismiss|unsell`.
- Counting items from the `POST /estimate-templates` response instead of a follow-up `GET` after auto-explosion.
- Relying on `modifiedOn` or `createdOnOrAfter` on `/sales/v2/.../estimate-templates`.
- Hand-editing auto-exploded child rows on a template instead of updating the top-level service line.
