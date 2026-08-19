# Task 0.3 — Get familiar with the tooling

Repo: [zenskar/cs_scripts](https://github.com/zenskar/cs_scripts).

These write to a live org via `api.zenskar.com`. None of the five below implement a true undo. Sandbox first; keep the CSV and logs.

---

## 1. `bulk_contract_upload_wth_plan_id.py`

**What it does.** CSV-driven bulk **Contract V2** create from an existing **plan**. For each row it:

1. Looks up the customer with `GET /customers?external_id=...`
2. `POST /contract_v2` with `status: "draft"`, currency, start/anchor dates, resolved `customer_id` (UUID), and `plan_id`

Required CSV columns: `External id`, `plan id`, `start date`, `anchor date` (optional `Currency`, default USD). Contract name becomes `{customer_name} - {external_id}`.

**What it changes.** Creates **new draft contracts** only. Does not edit customers, products, or activate contracts. Pricing comes entirely from the plan already in Zenskar (no per-line amounts in the CSV).

**When to reach for it.** Migration where plans already exist and the extract is “account X starts plan Y on date Z.” Prefer the phase/product CSV converter when you need ramps, mixed products, or explicit unit prices.

**Cannot undo / watch-outs.**

- No delete-contracts script in this repo; cancel drafts in UI/API using log ids.
- **Re-run duplicates** — no ledger of created contracts.
- Input path is often hardcoded (e.g. customer-specific CSV); edit before run.
- Auth: `ZENSKAR_API_KEY` + `ZENSKAR_ORG_ID` at import. Default path is dry-run then confirm `yes` (unless `--no-dry-run`).

---

## 2. `bulk_product_creation/push_products.py`

**What it does.** CSV → catalog products via `POST /products`. Fetches existing names (`GET` limit 1000), skips name collisions (case-insensitive), creates shells with Idempotency-Key = SHA256(lowercased name). Supports `--dry-run`.

**Note:** On current `main` this path may be missing; reviewed copy lives on branch `add-bulk-product-creation-script`. Fetch/show that branch before running.

CSV: `Item name` (required), optional description, Avalara tax code, `type`, `custom_attributes` JSON.

**What it changes.** Creates **product catalog shells** (name, type, description, tax code, custom attributes). Does **not** create pricing models, plans, or billable-metric links.

**When to reach for it.** Early migration: vendor SKU list → Zenskar products, before contracts. Pricing still needs UI / another tool / contract converter.

**Cannot undo / watch-outs.**

- No product-delete script; products attached to contracts are hard to remove cleanly.
- Duplicate detection is **name-only** and may truncate past 1000 products → possible duplicates.
- Idempotency-Key protects retries of the same POST.

---

## 3. `connectors/customers/connector_id_patching.py`

**What it does.** Parallel `PATCH /connectors/customers` to set the **connector-service** mapping for a customer (hardcoded connector name `"stripe"`). CSV columns: `customer_id`, `customer_name`, `reference_id`, `entity_id`. Sends `entity` header = business entity id.

**What it changes.** Overwrites Stripe `reference_id` on the connector side. Does not create Zenskar customers or Stripe customers. Wrong mapping = invoices/charges sync to the wrong Stripe customer.

**When to reach for it.** Customers already exist; you need historical Stripe (or edited connector name) ids patched into the **connector service**. For the customer-migration pipeline PATCH helper (`migration/.../connector_id_patching.py` → `/customer/{id}/connector`), use that playbook instead — they are not the same endpoint.

**Cannot undo / watch-outs.**

- **Overwrites** previous `reference_id`; script does **not** read or save the old value.
- No dry-run, no ledger. Reversible only if you still have prior ids to PATCH back.
- Sync that already ran with a bad id may have created external objects; fixing the map does not delete them.
- Credentials often hardcoded at top of file — easy to point at the wrong org.

---

## 4. `delete_customers_by_id.py`

**What it does.** Bulk `DELETE /customer/{id}` from CSV (`Customer Id`, `Customer Name`). Supports `--dry-run`. Ledger under `logs/` skips ids already recorded as deleted. Auth from `.env` (`TOKEN`, `ORG_ID`).

**What it changes.** Removes customer records. API typically **rejects** delete if dependents (contracts, etc.) still exist — those rows fail and stay. Script does not cascade-delete contracts/invoices/usage.

**When to reach for it.** Sandbox rewind after a bad customer load (once dependents are cleared). Production: almost never without explicit approval — not a general “undo migration.”

**Cannot undo — highest severity.**

- Deleted UUIDs are **gone**; recreate yields a **new** id. All child links to the old id are orphaned or blocked.
- No undelete. No confirmation prompt on the live path (only the separate `--dry-run` flag).
- Wrong org in `.env` + live run = irreversible production damage.

---

## 5. `revrec/refresh_contract_revenue.py`

**What it does.** For each contract `id` in a CSV (`contract_ids_workshop.csv` by default), `POST /contract/{id}/revenue-contract/recalculate-revenue` with empty body. Parallel workers; writes response JSON / failed CSV.

**What it changes.** Rebuilds **revenue recognition schedules** from current contract + usage + policy. Does not change commercial terms. Does not by itself reverse posted GL entries — but Zenskar rev-rec numbers change, so finance exports can go out of sync.

**When to reach for it.** After bulk contract create or usage backfill when rev-rec UI is empty/wrong; CS workshops that need a refresh list.

**Cannot undo / watch-outs.**

- **No before-image**; response file is the recalculate result, not a snapshot.
- Re-run recalculates again from current data — does not restore yesterday’s waterfall.
- If periods were already booked in the ERP, this is an accounting event (reversals needed), not an undelete.
- On `main`, the logger line has historically had a pasted GitHub URL that breaks syntax — strip that before run. Credentials are pasted into `HEADERS`.

---

## Decision cheat sheet

| Situation | Script |
|-----------|--------|
| Vendor SKUs → catalog shells | `push_products.py` (product branch) |
| Plans exist; need draft contracts by external id | `bulk_contract_upload_wth_plan_id.py` |
| Stripe ids into **connector service** | `connectors/customers/connector_id_patching.py` |
| Sandbox customers must disappear | `delete_customers_by_id.py` (`--dry-run` first) |
| Rev rec empty/stale after load | `revrec/refresh_contract_revenue.py` |

**Happy-path order when several apply:** products → customers (elsewhere) → connector patch → contracts → rev rec. **Delete** is only a rewind, never in the happy path.

**Shared rules.** Wrong `ORG_ID`/token hits another tenant. Logs are local. Idempotency is uneven (delete/products skip some re-runs; contract create, connector PATCH, and rev rec do not).
