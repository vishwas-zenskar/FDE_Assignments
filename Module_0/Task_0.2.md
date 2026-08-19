# Task 0.2 — How the objects connect

Zenskar’s billing chain:

```
Customer → Usage Event → Billable Metric → Product → Contract → Invoice → Payment
```

(Credit notes and integrations hang off invoices/customers; they are not in the linear chain but depend on the same IDs.)

Understanding **which link uses an internal UUID vs a client `external_id`** saves a lot of debugging time.

---

## Link-by-link

| From → To | How they link | ID type |
|-----------|---------------|---------|
| **Customer** (standalone) | Created in Zenskar with internal `id` + optional client `external_id` | Both exist on the record |
| **Customer → Usage Event** | Event field `customer_id` must equal the customer’s **`external_id`** (client system id), not the Zenskar UUID | **External** |
| **Usage Event → Billable Metric** | Metric SQL queries the raw-metric table (`api_slug`) and filters `customer_id` / time window
| **Billable Metric → Product** | Metered product / pricing model wires to an aggregate (metric id / slug in product or contract pricing config) | **Internal** (metric UUID / slug) |
| **Product → Contract** | Contract phase attaches `product_id` (and/or `plan_id` that expands to products/prices) | **Internal** |
| **Customer → Contract** | Contract `customer_id` = customer’s Zenskar **UUID** | **Internal** |
| **Contract → Invoice** | Invoice generation runs against a contract id + billing period; billables resolve customer via contract | **Internal** |
| **Invoice → Payment** | Payment maps to invoice id(s); amount applied to open balance | **Internal** |

### Template substitution 

Billable metric SQL usually looks like:

```sql
customer_id = CAST({{customer.external_id}} AS String)
```

At invoice time, the engine loads the **customer UUID from the contract**, then substitutes that customer’s **`external_id`** into the SQL. So:

- Contract → customer uses **UUID**
- Metric → usage uses **external_id**

---

## UUID vs `external_id` cheat sheet

| Object / field | Typical key | Used by |
|----------------|-------------|---------|
| `customer.id` | Zenskar UUID | Contracts, invoices, payments, UI, most REST paths |
| `customer.external_id` | Client’s account id | Usage event `customer_id`, many CRM/ERP joins, bulk scripts that look up by external id |
| `product.id` / `plan.id` / `contract.id` / `invoice.id` | Zenskar UUID | Cross-object FKs inside Zenskar |
| Connector `reference_id` | Stripe / NetSuite / … id | Integrations only (mapping table), not the usage join |

Bulk tooling often looks up customers by **external id** (e.g. contract upload), then POSTs contracts with the resolved **UUID**. If external id is missing, that lookup fails before a contract is ever created.

---

## Why a missing `external_id` breaks several steps down

1. **Usage ingestion** — Events arrive with the client’s account id in `customer_id`. With no matching `external_id` on the Zenskar customer, those events never attach to anyone (or attach only if someone wrongly used the UUID — then UI lookups by client id fail).

2. **Billable metrics** — Even with a perfect contract (UUID link works), aggregate SQL filters on `{{customer.external_id}}`. Empty/null external id → empty quantity → $0 or failed billables.

3. **Invoices** — Generation “succeeds” structurally but lines are wrong/empty; failure messages often blame the metric, not the customer field. You chase products and SQL for hours while the root cause is identity.

4. **Migrations & scripts** — Plan-based bulk contract create does `GET /customers?external_id=...` then `POST /contract_v2` with `customer_id` UUID. No external id → no contract for that row. Connector/CRM sync that keys on external id also cannot match.

5. **Changing it later** — Renaming `external_id` after events are ingested orphans historical usage unless you re-key the lake. The contract still points at the same UUID, so the break appears “suddenly” on the next invoice.

**Bottom line:** UUID keeps Zenskar’s commercial graph consistent; `external_id` is the join key to the client’s world (usage + many syncs). Missing external id looks fine on the customer form and still explodes at metric → invoice time.

---

## Quick debug order when an invoice is empty / failed

1. Contract `customer_id` → does that customer exist?
2. Does that customer have a non-empty `external_id`?
3. Do usage events for the period use that **same string** as `customer_id`?
4. Does the billable metric filter on `external_id` / correct raw slug / window?
5. Is the product’s pricing wired to that metric?
6. Only then: pricing model / prepaid-postpaid / connector.
