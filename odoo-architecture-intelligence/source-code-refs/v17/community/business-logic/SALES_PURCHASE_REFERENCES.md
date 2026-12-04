# Source-Code References — Sales and Purchase (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Sales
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
| `addons/sale/models/sale_order.py` | `SaleOrder` — quotations and sales orders |
| `addons/sale/models/sale_order_line.py` | `SaleOrderLine` — SO line items |
| `addons/purchase/models/purchase_order.py` | `PurchaseOrder` — also relevant for S2P flow |

---

## `SaleOrder` (`sale_order.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `SaleOrder(models.Model)` | 30 | `sale.order` model — quotation/SO lifecycle |
| `SaleOrder.create(vals_list)` | 814 | Creates SO; assigns name sequence |
| `SaleOrder.write(values)` | 837 | Updates; recalculates margin/dates |
| `SaleOrder.action_confirm` | 944 | Confirms SO; creates stock pickings and invoicing tasks |
| `SaleOrder.action_quotation_send` | 871 | Sends quotation email to customer |
| `SaleOrder.action_lock` | 1060 | Locks confirmed SO to prevent editing |
| `SaleOrder.action_cancel` | 1066 | Cancels SO; cancels linked pickings |
| `SaleOrder._prepare_invoice` | 1182 | Builds invoice vals from SO |
| `SaleOrder.action_view_invoice` | 1215 | Smart button to view linked invoices |

---

## State flow

`draft` (Quotation) → `sent` → `sale` (SO confirmed) → `done` (locked) or `cancel`

