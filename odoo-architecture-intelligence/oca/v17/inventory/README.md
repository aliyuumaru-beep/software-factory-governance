# OCA Modules — Odoo 17 Inventory / Stock

<!--
oais:version: 17
oais:edition: Community
oais:domain: Inventory
oais:status: RETRIEVED
oais:source: SRC-015
oais:date: 2026-12-04
-->

**Status:** RETRIEVED — populated from `OCA/stock-logistics-warehouse@63baf7bbe32623ca450a112f35d46bb6103cf1c9`
**Odoo Version:** 17
**Decision:** DEC-023
**Last updated:** 2026-12-04

---

## Repository: OCA/stock-logistics-warehouse

| Module | Description |
|--------|-------------|
| `stock_cycle_count` | Periodic cycle count scheduling |
| `stock_demand_estimate` | Demand estimation for replenishment |
| `stock_exception` | Exception handling on stock pickings |
| `stock_helper` | Utility methods for stock modules |
| `stock_inventory` | Physical inventory management improvements |
| `stock_inventory_count_to_zero` | Reset inventory counting to zero |
| `stock_inventory_discrepancy` | Discrepancy thresholds on inventory |
| `stock_inventory_preparation_filter` | Filter products for inventory preparation |
| `stock_location_lockdown` | Prevent stock moves to/from locked locations |
| `stock_location_position` | XYZ position on stock locations |
| `stock_archive_constraint` | Prevent archiving locations with stock |
| `stock_change_qty_reason` | Reason codes for manual quantity changes |
| `account_move_line_stock_info` | Stock move info on accounting lines |
| `product_route_profile` | Route profiles for automatic assignment |
| `procurement_auto_create_group` | Auto-create procurement groups |
| `base_product_merge` | Merge duplicate products with stock history |

---

## Notes

Modules listed are directory names from `OCA/stock-logistics-warehouse@63baf7bbe32623ca450a112f35d46bb6103cf1c9`.
Module descriptions are inferred from directory names; not sourced from individual module
`README.md` or `__manifest__.py` files. Suitability for specific projects requires individual
assessment. See `solution-assessment/by-domain/inventory/` for project-specific assessments.
