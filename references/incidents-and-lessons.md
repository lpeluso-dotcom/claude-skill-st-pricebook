# Incidents & Lessons Learned

> Dated postmortems from production ServiceTitan Pricebook API operations, with root causes
> and the safeguards encoded back into this skill. All tenant-specific identifiers are sanitized.

## Table of Contents

- [2026-04-07 — Baseline pricebook audit (with 2026-07-26 equipment retraction)](#2026-04-07--baseline-pricebook-audit-with-2026-07-26-equipment-retraction)
- [2026-04-13 — Mirror staleness from unchanged-row timestamps](#2026-04-13--mirror-staleness-from-unchanged-row-timestamps)
- [2026-04-17 & 2026-05-08 — Service `cost` and `useStaticPrices` silent drops](#2026-04-17--2026-05-08--service-cost-and-usestaticprices-silent-drops)
- [2026-04-22 — Cold-context review catches 10 ST API contract mismatches](#2026-04-22--cold-context-review-catches-10-st-api-contract-mismatches)
- [2026-04-28 — Merge conflict silently reverted schema mapper](#2026-04-28--merge-conflict-silently-reverted-schema-mapper)
- [2026-05-10 — Estimate `status` PATCH silent-fail & gateway write-audit gap](#2026-05-10--estimate-status-patch-silent-fail--gateway-write-audit-gap)
- [2026-07-26 — False "Equipment is always static" doc rule caused false incident](#2026-07-26--false-equipment-is-always-static-doc-rule-caused-false-incident)
- [Core defenses across all incidents](#core-defenses-across-all-incidents)

## 2026-04-07 — Baseline pricebook audit (with 2026-07-26 equipment retraction)

Initial audit of a mature multi-trade tenant surfaced 341 static-priced services at `price = 0` (real `$0` invoice risk), thousands of uncategorized/vendorless materials, and 87 active equipment rows with `cost > 0` and `price = 0`. *(Retraction: the initial audit labeled those 87 equipment rows "~$146K of unbilled cost exposure," falsely assuming equipment is always statically priced — disproven 2026-07-26 below.)*

## 2026-04-13 — Mirror staleness from unchanged-row timestamps

A nightly pricebook mirror sync appeared green in logs while tables were 14–28 days stale because unchanged rows were not updating `synced_at` and pricebook tables were excluded from 2-hour transactional syncs. **Lesson:** store `synced_at` separately from ST's `modified_on`, and run an explicit table sync before any audit or batch write.

## 2026-04-17 & 2026-05-08 — Service `cost` and `useStaticPrices` silent drops

Four newly `POST`ed services returned `200 OK` (even echoing `cost` in the `POST` response), yet independent `GET` reads showed `cost = 0`. Follow-up testing on 2026-05-08 across 4 new install services (`<EXAMPLE-SVC-1>` .. `<EXAMPLE-SVC-4>`) confirmed that `useStaticPrices` (plural) also cannot be flipped via public `PATCH` post-create (`pre_hash === post_hash`), while singular `useStaticPrice` is dropped everywhere. **Lesson:** never trust `POST`/`PATCH` response bodies; always perform an independent `GET` and hash-compare writable fields.

## 2026-04-22 — Cold-context review catches 10 ST API contract mismatches

Independent live API verification caught 10 false assumptions in tool wrappers: dispatch capacity is `POST` (not `GET`), tech assignment uses dedicated unassign/assign endpoints, appointment hold uses `/{id}/hold`, customer notes are append-only, `book_job` requires `campaignId`, estimate `Sold` requires `soldBy`, recurring services require an active membership, configurable equipment uses `isConfigurableEquipment` + `variationsOrConfigurableEquipment`, and invoice balance lives on `/invoices` rather than `/payments/{id}`.

## 2026-04-28 — Merge conflict silently reverted schema mapper

A long-lived branch merge favored an older gateway mapper file, dropping 19 pricebook column mappings without failing deploy because `tsc --noEmit` and unit tests were not gating release. **Lesson:** enforce typecheck + mapper tests in CI preflight.

## 2026-05-10 — Estimate `status` PATCH silent-fail & gateway write-audit gap

`PATCH /sales/v2/.../estimates/{id}` with `{"status": "Dismissed"}` returned `200 OK` on 5 test estimates while leaving all 5 `Open` (`modifiedOn` unchanged); unit tests had only mocked upstream `200` responses. Switching to `PUT /{id}/dismiss` dismissed 258 stale estimates cleanly with 0 errors. Also discovered the proxy auto-audited reads but required explicit `audit()` calls on writes.

## 2026-07-26 — False "Equipment is always static" doc rule caused false incident

Because equipment lacks a `useStaticPrices` field, earlier skill text inferred *"equipment is always statically priced"* — triggering a high-severity false alarm claiming `cost > 0, price = 0` equipment would bill at `$0`. Tracing the highest-cost items proved they were either consumed inside dynamically priced service kits or sitting as unwired vendor catalog imports (0 kits, 0 templates). **Lesson:** never infer pricing behavior from a missing schema flag; date-stamp and live-verify every behavioral claim.

## Core defenses across all incidents

1. **Independent read-after-write `GET` + hash compare** on every write (`200 OK` is never proof).
2. **Live upstream smoke tests** on single records before batching (mocked unit tests miss ST silent drops).
3. **Explicit `synced_at` freshness checks** before trusting any local mirror.
4. **Evidence-dated documentation** separating live-observed facts from unverified hypotheses.
