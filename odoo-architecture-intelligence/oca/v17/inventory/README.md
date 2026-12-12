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
| `stock_cycle_count` | Schedule and track cycle counts on stock locations |
| `stock_demand_estimate` | Create demand estimates for stock replenishment planning |
| `stock_exception` | Define and raise custom exceptions on stock pickings |
| `stock_helper` | Shared helper methods for OCA stock modules |
| `stock_inventory` | Easier follow-up and management of inventory adjustments |
| `stock_inventory_count_to_zero` | Request inventory counts with quantities set to zero |
| `stock_inventory_discrepancy` | Show discrepancy percentage on each inventory adjustment line |
| `stock_inventory_preparation_filter` | Add extra filters to simplify inventory adjustment preparation |
| `stock_location_lockdown` | Prevent adding stock to locked locations |
| `stock_location_position` | Add coordinate (aisle, row, column) attributes to stock locations |
| `stock_archive_constraint` | Prevent archiving stock locations with on-hand stock |
| `stock_change_qty_reason` | Record a reason when manually changing product quantities |
| `account_move_line_stock_info` | Link stock move lines to accounting journal entry items |
| `product_route_profile` | Define reusable route profiles assignable to products |
| `procurement_auto_create_group` | Automatically propose new procurement groups for orderpoints |
| `base_product_merge` | Merge duplicate product records |

---

**Source:** Module descriptions sourced from each module's `__manifest__.py` `'summary'` key at `OCA/stock-logistics-warehouse@63baf7bbe32623ca450a112f35d46bb6103cf1c9`

