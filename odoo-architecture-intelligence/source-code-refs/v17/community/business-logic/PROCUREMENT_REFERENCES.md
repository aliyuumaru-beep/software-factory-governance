# Source-Code References — Procurement (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Procurement
oais:status: RETRIEVED
oais:source: SRC-001
oais:date: 2026-12-04
-->

**Status:** RETRIEVED — populated from `odoo/odoo@396bbffbbc89b2db11503feac313c30af8913002`
**Odoo Version:** 17
**Edition:** Community
**Repository:** `https://github.com/odoo/odoo` branch `17.0`
**Commit pin:** `396bbffbbc89b2db11503feac313c30af8913002`
**Decision:** DEC-023
**Source register:** SRC-001

> Source-code references record file paths, class names, and method signatures only.
> Do NOT copy source code into this file. SRC-001 (`odoo/odoo@396bbffbbc89b2db11503feac313c30af8913002`) is the upstream reference.

---

## Core files

| File | Purpose |
|------|---------|
| `addons/purchase/models/purchase_order.py` | `PurchaseOrder` — purchase orders and RFQs |
| `addons/purchase/models/purchase_order_line.py` | `PurchaseOrderLine` — PO line items |
| `addons/stock/models/stock_warehouse.py` | `StockWarehouse` — procurement routes per warehouse |

---

## `PurchaseOrder` (`purchase_order.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `PurchaseOrder(models.Model)` | 18 | `purchase.order` model — RFQ/PO lifecycle |
| `PurchaseOrder.write(vals)` | 235 | Updates; recalculates scheduled dates |
| `PurchaseOrder.create(vals_list)` | 245 | Creates PO; assigns name sequence |
| `PurchaseOrder.action_rfq_send` | 436 | Sends RFQ email to vendor |
| `PurchaseOrder.button_approve(force=False)` | 494 | Approves PO (if approval required) |
| `PurchaseOrder.button_confirm` | 504 | Confirms PO; creates stock receipts |
| `PurchaseOrder.button_cancel` | 519 | Cancels PO; cancels linked receipts |
| `PurchaseOrder.action_create_invoice` | 579 | Creates vendor bill from PO |
| `PurchaseOrder._prepare_invoice` | 652 | Builds invoice vals from PO data |

---

## State flow

`draft` (RFQ) → `sent` → `to approve` → `purchase` (PO) → `done` (locked)

