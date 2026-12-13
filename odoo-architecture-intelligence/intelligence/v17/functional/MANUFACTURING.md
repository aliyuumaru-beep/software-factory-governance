<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-009,SRC-016
oais:lab_verified: false
oais:lab_date: 2026-12-13
oais:date: 2026-12-12
-->

# Odoo 17 — Manufacturing (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/manufacturing/ (SRC-009), OCA manufacture index (SRC-016), and framework context (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo Manufacturing (`mrp`) manages the full production lifecycle: Bills of Materials (BoM), Manufacturing Orders (MO), Work Orders, Shop Floor operations, Subcontracting, and costing. It integrates tightly with Inventory for component consumption and finished goods receipt, and with Accounting for production cost posting.

---

## Core concepts

### Bill of Materials (BoM)

A BoM (`mrp.bom`) defines what is needed to manufacture one unit of a finished product:
- **Components** tab: list of `product.product` entries with quantities; supports optional components, by-products, and scrap allowances.
- **Operations** tab: work centre tasks with time estimates (used for Work Orders / Shop Floor).
- **BoM Types**:

| Type | Use case |
|------|---------|
| Manufacture this Product | Standard production |
| Kit | Assembly at delivery (no MO created; components picked directly) |
| Subcontracting | Third-party manufacturer produces the finished goods |

BoMs support variants: a single BoM can serve multiple product variants with attribute-conditional components.

### Manufacturing Order (MO)

An MO (`mrp.production`) is the operational document:
1. Draft → Confirm (component reservation)
2. Produce (record actual quantities; Work Orders if operations defined)
3. Mark Done → component `stock.move` lines created; finished product received into stock

MO fields: Finished Product, BoM, Scheduled Date, Quantity, Components (editable), Work Orders, Lot/Serial tracking.

### Manufacturing steps

Odoo supports 1, 2, or 3-step manufacturing:

| Steps | Flow |
|-------|------|
| 1-step | Manufacture: components consumed and finished goods available in one step |
| 2-step | Pick Components → Manufacture |
| 3-step | Pick Components → Manufacture → Store Finished Goods |

Configured per warehouse at `Inventory → Configuration → Warehouses → Manufacturing`.

---

## Work Orders and Shop Floor

If operations are defined on the BoM, each MO generates Work Orders (`mrp.workorder`) for work centres (`mrp.workcenter`). Work Orders track time (setup, production, cleaning) and allow step-by-step quality checks.

Shop Floor (`mrp_workcenter_barcodes` or Enterprise Shop Floor app): tablet interface for operators to log work orders by scanning barcodes.

---

## Subcontracting

Subcontracting BoM type (`mrp.bom.type = subcontract`) assigns a Subcontractor (`res.partner`). When a Purchase Order is confirmed for a subcontracted product:
1. Components can be **not supplied** (subcontractor sources their own) — basic subcontracting.
2. Components **shipped to subcontractor** at PO confirmation — resupply subcontracting.
3. Components **dropshipped** to subcontractor from vendor — dropship subcontracting.

Enable: `Manufacturing → Configuration → Settings → Operations → Subcontracting`.

---

## Cost management

Manufacturing orders accumulate costs:
- **Component costs** (from product valuation — AVCO, FIFO, or Standard Price).
- **Work Centre costs** (time × cost per hour per work centre).
- **Overhead** (configurable cost share).

The final MO cost is posted to the finished product's inventory valuation on Done. Variance between standard cost and actual cost is posted to variance accounts.

---

## Replenishment integration

If a Sales Order triggers an MTO route for a manufactured product:
- An MO is created automatically on SO confirmation.
- Component shortage triggers replenishment (PO or MO for components).

---

## Reporting

| Report | Purpose |
|--------|---------|
| Production Analysis | MO quantity, cost, efficiency |
| Work Order Analysis | Per work centre time and OEE |
| Traceability Report | Lot/serial lineage from raw material to finished good |
| MO Costs | Breakdown of component, operation, and overhead costs per MO |

---

## OCA extensions (SRC-016)

OCA `manufacture 17.0` adds 15 modules including: `mrp_workcenter_capacity`, `mrp_bom_component_menu`, `mrp_production_note`, `mrp_subcontracting_purchase_link`, `quality_control_mrp_workorder`. Useful for advanced workcenter capacity planning, BOM navigation, and production notes.

---

## SF Project Guidance

- For agro/food processing (FamOil, NADF context): use **Lots** on finished goods for batch traceability; configure AVCO on component products for accurate yield costing.
- Use **Kit** BoM type for products assembled at delivery without tracking individual production — avoids unnecessary MO overhead.
- Always define work centres even if not using Shop Floor — time logging on operations enables MO cost analysis.
- For multi-level BoMs: Odoo handles recursive explosion automatically on MO confirmation.

---

## Lab Evidence

Not lab-verified in Phase 5 — requires `mrp` module installation. Deferred to Phase 5b or Phase 6.

## Sources

- SRC-009: `official-docs/v17/functional/manufacturing/` (basic_setup, workflows, subcontracting, reporting, shop_floor, advanced_configuration sub-trees)
- SRC-016: `oca/v17/manufacturing/README.md` — OCA manufacture module index
- SRC-002: `official-docs/v17/architecture/` — framework context
