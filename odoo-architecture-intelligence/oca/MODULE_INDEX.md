# OCA Module Index

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: NONE
oais:date: 2026-12-04
-->

**Status:** RETRIEVED (3 of 5 domains fully populated; 2 partial — rate limited)
**Decision:** DEC-023
**Last updated:** 2026-12-04

This index lists OCA repositories and modules assessed for Software Factory Odoo 17 projects.

---

## Repository index

| Repository | Domain | Commit (17.0) | Status |
|-----------|--------|---------------|--------|
| `OCA/account-financial-tools` | Accounting | `8a83b97d` | RETRIEVED |
| `OCA/stock-logistics-warehouse` | Inventory | `63baf7bb` | RETRIEVED |
| `OCA/manufacture` | Manufacturing | `6bb798c1` | RETRIEVED |
| `OCA/hr` | HR | `f4e0c5e1` | PARTIAL (rate limited) |
| `OCA/project` | Project | `5dd0fcab` | PARTIAL (rate limited) |

---

## Accounting (OCA/account-financial-tools)

| Module | Purpose |
|--------|---------|
| `account_asset_management` | Fixed asset depreciation schedules |
| `account_journal_lock_date` | Per-journal lock dates |
| `account_move_name_sequence` | Per-journal move name sequencing |
| `account_loan` | Loan + amortization management |
| `account_chart_update` | Update chart of accounts from template |
| `account_fiscal_year` | Fiscal year management |
| See `oca/v17/accounting/README.md` | Full module list |

---

## Inventory (OCA/stock-logistics-warehouse)

| Module | Purpose |
|--------|---------|
| `stock_cycle_count` | Periodic cycle count scheduling |
| `stock_demand_estimate` | Demand estimation for replenishment |
| `stock_inventory_discrepancy` | Discrepancy thresholds |
| `stock_location_lockdown` | Locked location enforcement |
| `stock_change_qty_reason` | Reason codes for manual qty changes |
| See `oca/v17/inventory/README.md` | Full module list |

---

## Manufacturing (OCA/manufacture)

| Module | Purpose |
|--------|---------|
| `mrp_multi_level` | Multi-level MRP planning |
| `mrp_bom_tracking` | BoM change tracking |
| `mrp_lot_number_propagation` | Lot propagation from components |
| `mrp_production_back_to_draft` | Reset MO to draft |
| `mrp_bom_hierarchy` | BoM hierarchy navigation |
| See `oca/v17/manufacturing/README.md` | Full module list |

---

## HR (OCA/hr) — partial

Module list pending GitHub API rate limit reset. Commit SHA `f4e0c5e1` recorded.
See `oca/v17/hr/README.md` for retrieval instructions.

---

## Project (OCA/project) — partial

Module list pending GitHub API rate limit reset. Commit SHA `5dd0fcab` recorded.
See `oca/v17/project/README.md` for retrieval instructions.

---

*Identification of modules does not imply suitability. See `solution-assessment/by-domain/` for project-specific assessments.*
