<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-011
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:date: 2026-12-12
-->

# Odoo 17 — Sales (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/sales/ (SRC-011) and framework context (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo Sales (`sale`) manages the full order-to-cash cycle: Quotations, Sales Orders (SO), delivery integration, invoicing, and payment. It integrates with Inventory (delivery orders), Accounting (customer invoices), and CRM (opportunity to SO).

---

## Core lifecycle

```
Customer inquiry → Quotation (draft SO)
→ Quotation sent → Customer confirms
→ Sales Order confirmed
→ Delivery Order created (if storable products)
→ Delivery validated → Invoice created
→ Invoice sent → Payment received → Reconciled
```

---

## Quotations

A quotation (`sale.order` with `state='draft'`) is a proposed order. Key settings at `Sales → Configuration → Settings → Quotations & Orders`:

| Setting | Purpose |
|---------|---------|
| Quotation Templates | Pre-defined product bundles selectable on quotation form |
| Online Signature | Customer signs the quotation electronically to confirm |
| Online Payment | Customer pays a deposit to confirm |
| Default Quotation Validity | Days before quotation expires |
| PDF Quote Builder | Custom PDF with header/footer pages and product descriptions |
| Lock Confirmed Sales | Prevent editing a confirmed SO |
| Pro-Forma Invoice | Send a pro-forma before the official invoice |

Quotation fields: Customer, Expiration Date, Pricelist, Payment Terms, Order Lines (product, qty, price, discount, taxes), Notes.

---

## Sales Orders

Confirming a quotation creates a Sales Order (`state='sale'`). Actions triggered at confirmation:
- Inventory: delivery order created (based on `product.type` and delivery route).
- MTO products: Manufacturing Order or PO created if stock is insufficient.
- Invoicing: based on `Invoice Policy` (`on_order` or `on_delivery`).

---

## Invoicing policies

| Policy | When to invoice |
|--------|----------------|
| Ordered Quantity | Invoice immediately at SO confirmation |
| Delivered Quantity | Invoice after partial or full delivery validation |

Set at product level (`product.template → invoice_policy`).

---

## Product configuration for sales

| Setting | Purpose |
|---------|---------|
| Can be sold | Enables product on SO lines |
| Sales price | Default unit price on quotations |
| Customer Taxes | Taxes applied on sale lines |
| Invoice Policy | Ordered vs Delivered quantity |
| Optional Products | Cross-sell / upsell suggestions on quotation |

---

## Pricelists

Pricelists (`product.pricelist`) define per-customer or per-segment pricing with multiple rules:
- Fixed price per product.
- Percentage discount from list price.
- Formula (other pricelist + markup).
- Date-bound: active only during a period.

Enable: `Sales → Configuration → Settings → Pricing → Pricelists`.

---

## Quotation templates

Templates (`sale.order.template`) pre-populate quotation lines with standard products, notes, and payment terms. Useful for recurring offer types. Selectable from the quotation form.

---

## Delivery integration

- When an SO contains storable products, a delivery order is auto-created in Inventory.
- Delivery status is visible on the SO via the `Delivery` smart button.
- Partial deliveries create a backorder.
- Once all items are delivered: `delivery_status = 'full'` → invoiceable (if policy = on_delivery).

---

## Reporting

| Report | Purpose |
|--------|---------|
| Sales Analysis | Revenue, margin, volume by salesperson, customer, product, period |
| Quotation / SO list | Filtered pipeline view |
| Activity Report | Follow-up activities on quotations |

---

## Integration points

| Module | Integration |
|--------|------------|
| Inventory | Delivery orders on SO confirmation |
| Accounting | Customer invoices from SO |
| CRM | Opportunity → Quotation transition |
| Purchase | Procurement trigger (MTO) |
| Manufacturing | MO trigger for manufactured products (MTO) |
| eCommerce/Website | Online orders generate SOs automatically |

---

## SF Project Guidance

- Use **Quotation Templates** for standard sales packages (e.g. seasonal commodity offers for FamOil/NADF).
- Enable **Online Signature** for all B2B customers to get a legally-binding digital confirmation.
- Use **Invoice on Delivered Quantity** for physical goods to avoid invoicing before delivery.
- Pricelists for multi-currency or multi-segment pricing (e.g. wholesale vs retail) should be configured before first SO.
- Lock Confirmed Sales to prevent accidental post-confirmation edits.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-14 (oais_lab, Odoo 17.0):

- **CLAIM-A**: `sale.order` present; states: draft, sent, sale, cancel
- **CLAIM-B**: `sale.order.line` present; product_id field confirmed
- **CLAIM-C**: `product.pricelist` model available

See `verified-findings/lab-verified/LAB-SAL-002.md`.

## Sources

- SRC-011: `official-docs/v17/functional/sales/` (send_quotations, invoicing, products_prices, amazon_connector, ebay_connector sub-trees)
- SRC-002: `official-docs/v17/architecture/` — framework context
