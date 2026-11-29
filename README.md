# st-pricebook

A [Claude Code](https://claude.ai/code) / Agent Skills reference for the **ServiceTitan Pricebook v2 API** and **Sales/Estimates v2 Templates API** — schemas, endpoints, the verified silent-fail field catalog, safe-update patterns, configurable items, dynamic vs static pricing, and dated production postmortems.

If you have ever `PATCH`ed a ServiceTitan pricebook item, received `200 OK`, and later discovered the field never changed — this skill documents every verified trap and its working path.

## What it covers

- **Full silent-fail & broken-filter catalog** — fields ST drops on `POST`/`PATCH` (`cost` on services, `useStaticPrice[s]`, `typeId`, `variationsOrConfigurableEquipment`, category `name`, Materials category `parentId`, estimate `status` PATCH) plus ignored list query params (`search`, `code`, `codes`) and global cross-type `code` uniqueness
- **Safe-update architecture** — `dryRun` preview + HMAC confirmation token + independent read-after-write hash comparison with propagation-delay backoff
- **Dynamic vs static pricing** — `useStaticPrices` tri-state (`null`/`false`/`true`), why `price = 0` on active equipment is a triage signal rather than automatic `$0` invoice exposure, and flat-rate template snapshots vs dynamic pricing
- **Configurable equipment & materials** — `isConfigurableEquipment` / `isConfigurableMaterial`, `primaryVendor` + `otherVendors` (`SkuVendorRequest`), `displayName` vs `name`, and `categories: [<int>]`
- **Estimate & proposal templates** — public `/sales/v2/tenant/{tenantId}/estimate-templates` and `/proposal-templates` auto-explode semantics alongside legacy `/app/api/estimates/templates/*` read↔write asymmetries
- **Bulk CSV/JSON batch patterns** — chunking, exponential backoff on 429/5xx, resumable checkpoints, and mirror reconciliation

## Install

```bash
cp -r st-pricebook ~/.claude/skills/
```

Replace `{tenantId}`, `{d1DatabaseId}`, `<your-sync-key>`, and `<your-worker>` with your own environment values (keep credentials in secret storage, never inside git).

## Reference index

| Task | Open this file |
|---|---|
| Endpoint, schema, OAuth (`900s` TTL), pagination, or rate limit (`60/sec`) | [`references/api-reference.md`](references/api-reference.md) |
| Field silently dropped on POST/PATCH or ignored query filter | [`references/silent-fail-catalog.md`](references/silent-fail-catalog.md) |
| Safe-update pattern (preview → confirm → execute → verify → audit) | [`references/write-safety.md`](references/write-safety.md) |
| Bulk CSV/API import pipeline | [`references/excel-import.md`](references/excel-import.md) |
| Configurable equipment or materials & vendor schemas | [`references/configurable-equipment-and-materials.md`](references/configurable-equipment-and-materials.md) |
| Cost vs price, dynamic vs static, equipment `price = 0` triage | [`references/cost-and-pricing.md`](references/cost-and-pricing.md) |
| Batched writes, retries, checkpoints, recovery | [`references/batch-operations.md`](references/batch-operations.md) |
| Category tree, `parentId` split by `categoryType`, consolidation | [`references/category-discovery.md`](references/category-discovery.md) |
| `serviceMaterials` / `serviceEquipment` full-array PATCH | [`references/service-links.md`](references/service-links.md) |
| Estimate & proposal templates (`/sales/v2/` + internal `/app/api/`) | [`references/estimate-and-proposal-templates.md`](references/estimate-and-proposal-templates.md) |
| Dated production incidents & lessons learned | [`references/incidents-and-lessons.md`](references/incidents-and-lessons.md) |

## License

[MIT](LICENSE)
