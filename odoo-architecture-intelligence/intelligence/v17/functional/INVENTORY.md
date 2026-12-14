<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-008,SRC-015
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:date: 2026-12-12
-->

# Odoo 17 — Inventory (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/inventory/ (SRC-008), OCA stock-logistics-warehouse index (SRC-015), and framework context (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo Inventory (`stock`) manages the physical movement of goods across a double-entry stock system: every stock move has a source location and a destination location, mirroring accounting double-entry. The module covers product management, warehouse structure, replenishment, traceability, and picking operations.

---

## Core architecture

### Locations

Odoo uses a hierarchical location tree. All stock moves record `location_id` (source) and `location_dest_id` (destination).

| Location type | Purpose |
|--------------|---------|
| Vendor | Virtual — products arrive from here on purchase receipts |
| Customer | Virtual — products are sent here on deliveries |
| Internal | Physical storage in a warehouse (shelves, bins, etc.) |
| Transit | In-transit between warehouses |
| Inventory Loss | Discrepancies from inventory adjustments |
| Production | Virtual — components consumed from here; finished goods arrive here |
| View | Structural parent (non-stock; organises the location tree) |

### Warehouses

A warehouse (`stock.warehouse`) represents a physical site with an address. Each warehouse has pre-configured routes and operation types (receipts, delivery orders, internal transfers). Multi-warehouse setups use resupply routes between warehouses.

### Routes and Rules

Routes define how products move in response to demand. Push rules trigger an automatic stock move when product arrives at a location; pull rules (MTO, Make to Order) trigger procurement upstream.

---

## Product configuration

### Units of Measure (UoM)
Products have a base UoM. Purchase UoM and sales UoM can differ — Odoo auto-converts. UoM categories group compatible units (e.g. Length: mm, cm, m).

### Product types

| Type | Inventory tracked | Key behaviour |
|------|------------------|---------------|
| Storable | Yes | Full lot/serial/valuation tracking |
| Consumable | No | No stock moves; always "available" |
| Service | No | No physical stock |

### Packages and Packaging
- **Packages** (`stock.quant.package`): physical containers grouping any products.
- **Packaging** (`product.packaging`): fixed-quantity groupings for the same product (e.g. packs of 6, 12, 24). Defined per product.

---

## Traceability

### Lots
Lots (`stock.lot`) identify a batch of items. Use when: products are manufactured/received in large quantities, have expiry dates, or require group-level recall capability. Many items can share a lot.

### Serial Numbers
Serial numbers are lots with a unique 1:1 product assignment. Use when: each individual item must be trackable across its full lifecycle. Required for after-sales service, warranty tracking, etc.

Enable: `Inventory → Configuration → Settings → Traceability → Lots & Serial Numbers`.

---

## Inventory valuation

Three costing methods (set at product category level):

| Method | Behaviour |
|--------|-----------|
| Standard Price | Fixed cost set manually per product; variance posted at receipt |
| Average Cost (AVCO) | Recalculated on every receipt: (existing qty × existing cost + new qty × new cost) / total qty |
| First In First Out (FIFO) | First units received are valued first at their receipt cost |

Automated valuation (Perpetual) posts accounting entries at every stock move; Manual (Periodic) requires manual journal entries.

---

## Stock moves and pickings

- `stock.picking`: the operational document (receipt, delivery, transfer).
- `stock.move`: one product's movement within a picking.
- `stock.move.line` (stock.lot.track lines): the detailed quant-level record.

Picking types: Receipts (IN), Delivery Orders (OUT), Internal Transfers, Manufacturing Components IN/OUT, Returns.

---

## Replenishment

- **Reordering Rules** (`stock.warehouse.orderpoint`): trigger procurement when stock falls below `min_qty`. Can generate POs or MOs.
- **MTO (Make to Order)**: triggers procurement at order confirmation rather than relying on safety stock.
- **Resupply from another warehouse**: inter-warehouse transit moves.

---

## Shipping and receiving operations

- **Picking methods**: Standard (single order), Batch, Cluster, Wave — controlled by `stock.batch.picking`.
- **Removal strategies**: FIFO, FEFO (First Expiry First Out — requires Lots), LIFO, Closest Location.
- **Reservation methods**: at confirmation, before scheduled date, or manually.
- **Daily operations**: Validate moves, backorders, scrap (`stock.scrap`), landed costs.

---

## OCA extensions (SRC-015)

OCA `stock-logistics-warehouse 17.0` adds 16 modules including: `stock_picking_show_return`, `stock_no_negative`, `stock_inventory_lockdown`, `stock_location_route`, `stock_quant_manual_assign`. Useful for negative stock prevention, manual quant assignment, inventory locking.

---

## SF Project Guidance

- For manufacturing/agro products (FamOil, NADF context): use **Lots** for batch traceability and **AVCO** costing.
- Always configure reordering rules for critical raw materials; set `min_qty > 0`.
- Use **Packages** at receiving for pallet-level tracking; **Serial Numbers** for high-value individual items.
- Route configuration: start with the default warehouse routes before creating custom push/pull rules.
- Enable `stock.quant.package` logging if pallet-level traceability is needed for regulatory compliance.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-14 (oais_lab, Odoo 17.0):

- **CLAIM-A**: `stock.move` present; states: draft, waiting, confirmed, partially_available, assigned, done, cancel
- **CLAIM-B**: 1 warehouse on fresh install ("My Company")
- **CLAIM-C**: `stock.quant` present; quantity field confirmed

See `verified-findings/lab-verified/LAB-INV-002.md`.

## Sources

- SRC-008: `official-docs/v17/functional/inventory/` (product_management, warehouses_storage, shipping_receiving sub-trees)
- SRC-015: `oca/v17/inventory/README.md` — OCA stock-logistics-warehouse module index
- SRC-002: `official-docs/v17/architecture/` — framework context
