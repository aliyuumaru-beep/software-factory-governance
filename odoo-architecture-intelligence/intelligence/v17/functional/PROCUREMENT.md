<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-010,SRC-005
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:date: 2026-12-12
-->

# Odoo 17 — Procurement (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/procurement/ (SRC-010), and framework context (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo Purchase (`purchase`) manages procurement: Requests for Quotation (RFQ), Purchase Orders (PO), vendor management, receipt validation, and vendor bill generation. It integrates with Inventory (stock receipts) and Accounting (vendor bills / AP).

---

## Core procurement lifecycle

```
Need identified → RFQ created → Sent to vendor
→ Vendor confirms → RFQ becomes PO
→ Goods received (Inventory receipt validated)
→ Vendor bill created (from PO or receipt)
→ Bill matched → Payment
```

---

## Requests for Quotation (RFQ)

RFQs (`purchase.order` with `state='draft'`/`'sent'`) are documents sent to vendors for pricing. Key setup:

- **Purchasable product**: requires `Can be purchased` checkbox + `Buy` route on the product's Inventory tab.
- **Vendor Pricelist** (`product.supplierinfo`): per-product vendor price, min qty, and delivery lead time — auto-populates RFQs.
- RFQ → PO: on vendor confirmation, click `Confirm Order`. State changes to `purchase`.

---

## Purchase Orders

PO fields: Vendor, Order Date, Expected Arrival (delivery date), Currency, Order Lines (product, qty, price, taxes), Company.

On PO confirmation:
- Inventory receipt (or multiple receipts for 3-step) is created automatically.
- Bill matching: `Create Bill` from the PO generates a vendor bill pre-populated from PO lines.

---

## Blanket Orders

Blanket Orders (`purchase.requisition` with type `blanket_order`) set up a long-term agreement with a vendor for a fixed price/qty over a period. Individual POs are created against the blanket without re-negotiating.

---

## Calls for Tenders (RFQ from multiple vendors)

`Purchase → Orders → Requests for Quotation → New` → add multiple vendors. Odoo creates one RFQ per vendor. Compare responses and select the winner. Alternative: Purchase Agreements (`purchase.requisition` type `purchase_tender`).

---

## Three-way match (invoice control)

Vendor bills can be validated against PO quantities and prices:
- `Billing Policy` on product: `On Ordered Quantities` or `On Received Quantities`.
- `Purchase → Configuration → Settings → Purchase Order → Bill Control` enables three-way matching.
- Bills with quantity/price discrepancies can be flagged before payment.

---

## Reordering and procurement triggers

- **Reordering Rules** (`stock.warehouse.orderpoint`): when stock < min_qty, Odoo can auto-generate RFQs. Enable `Purchase → Configuration → Settings → Purchase Orders → Purchase Order Creation`.
- **MTO route**: triggers PO at SO or MO confirmation (demand-driven procurement).
- **Lead times**: vendor lead time + purchase security lead time = planned receipt date.

---

## Product configuration for purchasing

| Setting | Location | Purpose |
|---------|----------|---------|
| Can be purchased | Product form | Enables Buy route and Purchase tab |
| Vendor pricelist | Product → Purchase tab | Auto-fills price on RFQs |
| Control Policy | Product / Product category | Ordered vs Received qty billing |
| Buy route | Product → Inventory tab | Required for reordering rules to generate POs |

---

## Integration points

| Module | Integration |
|--------|------------|
| Inventory | Receipt picking created on PO confirmation |
| Accounting | Vendor bill created from PO; payable journal entries |
| Manufacturing | Component shortage triggers PO via MTO or reorder rules |
| Quality | Quality checks can be added to receipt operations |

---

## SF Project Guidance

- For raw material procurement (FamOil/NADF): configure vendor pricelists with seasonal prices and delivery lead times; use Blanket Orders for long-term supplier agreements.
- Enable 3-way matching (`On Received Quantities`) for high-value items to prevent paying for undelivered goods.
- Set `Purchase Security Lead Time` (at least 1 day) to buffer against late supplier responses.
- Use `Calls for Tenders` for one-off large purchases; Blanket Orders for recurring suppliers.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-14 (oais_lab, Odoo 17.0):

- **CLAIM-A**: `purchase.order` present; states: draft, sent, to approve, purchase, done, cancel
- **CLAIM-B**: `purchase.order.line` present; product_id field confirmed

See `verified-findings/lab-verified/LAB-PRC-002.md`.

## Sources

- SRC-010: `official-docs/v17/functional/procurement/` (manage_deals, products, advanced sub-trees)
- SRC-005: `official-docs/v17/testing/testing.rst` — framework context
- SRC-002: `official-docs/v17/architecture/` — framework context
