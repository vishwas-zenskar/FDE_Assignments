# Task 0.1: Map the platform

Findings from walking through Zenskar end to end. For each area: what it is for, and what breaks if it is misconfigured.

---

## Customers

**What it is for.** The customer is the billable party. Contracts, usage attribution, invoices, payments, and credit notes all hang off this record. Beyond name/email/currency, customers carry custom attributes, addresses, payment methods, business-entity membership, and parent/child hierarchy (bill-parent / subsidiary patterns).

**If misconfigured.** Wrong or missing `external_id` orphans usage (events never match). Wrong hierarchy or bill-parent sends invoices to the wrong party. Soft-deleted or duplicate emails/`external_id`s block sync and create. Bad entity assignment routes docs and connectors to the wrong legal entity.

---

## Usage Events (raw metrics)

**What it is for.** Raw consumption facts ingested via the raw-metric API (`api_slug` + schema). Events do not bill by themselves; they land in the data lake for later aggregation. Typical fields: `customer_id`, `timestamp` (these two are required fields), numeric usage in `data.*`, optional dimensions and `event_id` for dedupe.

**If misconfigured.** Wrong schema (especially **Int64** numerics instead of **Float64**) often previews fine but fails at invoice time. It's alright to use the **Int64** type just make sure to typecast it to **Float64** after aggregation. Events keyed with the internal UUID instead of `external_id` produce empty quantities. Wrong timestamps miss the billing window.

---

## Billable Metrics

**What it is for.** SQL aggregates that turn raw events into billable `quantity` (and for Matrix pricing, a `dimension`). They are the bridge between usage and product pricing. Preview exists in the UI, but invoice/runtime execution is the source of truth.

**If misconfigured.** Bad join (`customer_id` / window / table slug) → empty or wrong quantity. Missing `dimension` on Matrix metrics → pricing cannot look up a unit price. Preview ≠ invoice: type/date/customer binding can fail only at billables generation with vague “check billable metric” errors.

---

## Products

**What it is for.** The catalog of sellable items and their pricing models (flat, per-unit, tiered, volume, matrix, grants/entitlements, etc.). Products (and plans that wrap them) define *how* quantity becomes money. Contracts attach products/prices. 

**If misconfigured.** Wrong model (e.g. treating Matrix as a 2D Region×GB grid when live Matrix is a 1D dimension→price lookup) under/overcharges. Missing metric wiring on metered products → invoices cannot price usage. Bad tax codes or currency assumptions surface later on invoices and connectors.

---

## Contracts

**What it is for.** Where a customer, product(s), and price come together: phases, billing cadence (prepaid vs postpaid), discounts, taxes, payment terms, commitments, grants. Contract V2 is the commercial agreement the invoicing engine executes.

**If misconfigured.** Wrong customer UUID, dates, or anchor → wrong cycles. Prepaid vs postpaid mistakes bill the wrong usage window (first postpaid cycle can legitimately be $0). Bad phase/product attachment or plan choice → wrong SKUs and amounts. Activating with broken metrics/products fails invoice generation downstream.

---

## Invoices

**What it is for.** Generated from contract execution over a billing period: draft → approve/finalize → send. Supports editing (where allowed), voiding, and regeneration paths depending on status. This is the financial document customers and accounting see.

**If misconfigured.** Upstream metric/product/contract errors show up here first as failed billables or $0 lines. Approving/sending a wrong draft locks in money. Voiding carelessly without a replacement leaves gaps in AR and connector state.

---

## Payments

**What it is for.** Recording money against invoices: full/partial payments, payment methods, manual recording, and automated charging (e.g. Stripe). Idempotency matters: double-charge is a real risk.

**If misconfigured.** Missing/wrong payment method → auto-charge fails. Partial payment applied to the wrong invoice skews balances. Connector charge mis-mapping charges the wrong Stripe customer. Non-idempotent retries can double-charge.

---

## Credit Notes

**What it is for.** Issuing credits against invoices (adjustments, refunds, goodwill). Tied to invoice lines/tax where required; can drive refunds back through payment rails.

**If misconfigured.** Credits against the wrong invoice or amount distort AR. Tax mishandling on credits creates compliance issues. Refund destination wrong → money leaves via the wrong rail while Zenskar balances look “fixed.”

---

## Integrations

**What it is for.** Connectors to Stripe (payments/PMs), accounting systems, CRMs (e.g. HubSpot), tax (Avalara), etc. Maintain resource mappings between Zenskar IDs and external `reference_id`s; webhooks/pollers keep systems in sync.

**If misconfigured.** Bad customer `reference_id` syncs invoices/charges to the wrong external account. Missing mappings stall export/import. CRM as source of truth can overwrite local customer fields unexpectedly.

---

## Settings

**What it is for.** Org-level configuration that everything else assumes: **business entities** (legal entities, numbering, branding, connector routing), **senders** (from-address / identity for outbound mail), **email templates** (invoice/reminder copy), and **document templates** (PDF layout for invoices/credit notes). Also house defaults that affect new customers/contracts.

**If misconfigured.** Wrong business entity → wrong legal name, tax id, sequence, and connector routing on invoices. Broken senders/templates → customers never get mail or get the wrong branding. Bad document templates produce unusable PDFs after approval. Settings bugs look like “product bugs” but are config.

---

## One-line mental model

```
Settings (entity / templates)
    └── Customer (+ hierarchy, external_id)
          └── Usage Events → Billable Metric → Product → Contract
                └── Invoice → Payment / Credit Note
                      ↕ Integrations
```

A break at any early link usually presents as an invoice or sync failure several steps later.
