# DOWNLOAD_FAILURES.md — OAIS Acquisition Gaps

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: SRC-002
oais:date: 2026-12-12
-->

**Status:** Phase 4 cleanup items CLOSED — 2026-12-12. Phase 3 acquisition COMPLETE; Enterprise-only exclusion applied post-review (2026-12-09); views sub-pages resolved to user_interface/ (SRC-021).
**Last updated:** 2026-12-12
**Decision:** DEC-023 (Phase 2 deferrals), DEC-024 (Phase 3 resolution)

---

## Context

OAIS Phase 2 (DEC-023, 2026-12-04) deferred three categories of items to Phase 3:
1. Sub-pages of toctree-only index files.
2. HR and Project domains (no developer-reference RST path).
3. OCA manifest-sourced descriptions.
4. Amazon/eBay edition confirmation.

All four categories were resolved in Phase 3 (DEC-024, 2026-12-06).

---

## Phase 3 resolution summary

| Category | Status | Files added |
|----------|--------|------------|
| Sub-page RST batch (inventory, manufacturing, procurement, sales, website, deployment) | **COMPLETE** | 65 RST files |
| HR domain (applications/hr/) | **COMPLETE** | 42 RST files (8 Enterprise-only payroll files excluded — see below) |
| Project domain (applications/services/project/) | **COMPLETE** | 9 RST files |
| OCA manifest-sourced descriptions (all 5 domains) | **COMPLETE** | 5 README files updated |
| Amazon/eBay edition confirmation | **COMMUNITY CONFIRMED** | 8 RST files |

Total files added in Phase 3: 124 RST files (132 acquired − 8 Enterprise-only payroll files removed post-review).
Total official-docs/v17/ RST files: 204 (Phase 2: 80 + Phase 3: 124).

---

## Enterprise-only content — excluded from Community collection

The following files were acquired in Phase 3 but removed post-review (G1 C-001, 2026-12-09) because the modules they document are Enterprise-only in Odoo 17 and must not be recommended for Community-only pods (see platform profile `23_PLATFORM_PROFILE_ODOO17_COMMUNITY.md`).

| File | Upstream path | Module | Reason |
|------|--------------|--------|--------|
| `hr/payroll.rst` | `content/applications/hr/payroll.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/contracts.rst` | `content/applications/hr/payroll/contracts.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/payslips.rst` | `content/applications/hr/payroll/payslips.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/reporting.rst` | `content/applications/hr/payroll/reporting.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/salary_attachment.rst` | `content/applications/hr/payroll/salary_attachment.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/salary_attachments.rst` | `content/applications/hr/payroll/salary_attachments.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/work_entries.rst` | `content/applications/hr/payroll/work_entries.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |
| `hr/payroll/work_entry_analysis.rst` | `content/applications/hr/payroll/work_entry_analysis.rst` | `hr_payroll` | Enterprise-only in Odoo 17 |

**Note:** A parallel OAIS Enterprise version is planned as a future workstream to cover Enterprise-only modules.

---

## Amazon/eBay edition confirmation evidence

Amazon (`amazon_connector`) and eBay (`ebay_connector`) connectors confirmed as Community edition:
both modules appear in `odoo/odoo` branch `17.0` addons directory (not in `odoo/enterprise`).
Confirmation method: upstream path `content/applications/sales/` in `odoo/documentation@fbf3e3a6` served both RST files; `amazon_connector` and `ebay_connector` are present in `odoo/odoo 17.0 addons/` repository at the pinned commit.

---

## Phase 4 resolution — views sub-pages

**Investigation (2026-12-12):** DEC-025 scoped acquisition of `architecture/views.rst` sub-pages (7 paths: fields, list, form, search, kanban, qweb, other_views). All 7 paths returned HTTP 404 at pinned commit `fbf3e3a6`. Investigation of upstream tree revealed that in Odoo 17 documentation at `fbf3e3a6`, the views reference is **not** organised as separate per-view-type files under `views/`; it is consolidated into two files under `content/developer/reference/user_interface/`:

- `view_records.rst` — how views work as records (types, structure, fields)
- `view_architectures.rst` — view architectures for list, form, kanban, search, qweb, graph, pivot, cohort, gantt, activity, map (3,717 lines)
- `scss_inheritance.rst` — SCSS inheritance
- `icons.rst` — icon reference

All 4 files retrieved (HTTP 200) and stored under `architecture/user_interface/` (SRC-021).

The `views.rst` toctree stub referencing `views/fields`, `views/list`, etc. appears to reflect a documentation structure that was reorganised before or at the pinned commit. No `views/` sub-directory exists in the upstream tree. **Resolution: views sub-page gap is CLOSED** — the content exists in `user_interface/view_architectures.rst`.

---

## Remaining gaps (Phase 4 onwards)

### Structural stubs (toctree index files — now all have sub-page content)

The following Phase 2 toctree stubs now have their sub-pages populated in Phase 3:
- `functional/inventory/product_management.rst` — sub-pages: configure, product_tracking, inventory_valuation/
- `functional/inventory/warehouses_storage.rst` — sub-pages: inventory_management, replenishment, reporting
- `functional/inventory/shipping_receiving.rst` — sub-pages: daily_operations, setup_configuration, reservation_methods, picking_methods/, removal_strategies
- `functional/inventory/shipping_receiving/picking_methods.rst` — sub-pages: batch, cluster, wave
- `functional/inventory/product_management/inventory_valuation.rst` — sub-pages: using_inventory_valuation, landed_costs (note: `inventory_valuation.rst` itself does not exist as a sub-page at the pinned commit — 404)
- `functional/manufacturing/basic_setup.rst`, `workflows.rst`, `reporting.rst`, `shop_floor.rst`, `advanced_configuration.rst` — all sub-pages retrieved
- `functional/procurement/manage_deals.rst`, `products.rst`, `advanced.rst` — all sub-pages retrieved
- `functional/sales/send_quotations.rst`, `invoicing.rst`, `products_prices.rst` — all sub-pages retrieved
- `functional/sales/amazon_connector.rst`, `ebay_connector.rst` — sub-pages retrieved (Community confirmed)
- `functional/website/reporting.rst`, `web_design.rst`, `configuration.rst` — sub-pages retrieved (web_design: only `building_blocks.rst` and `themes.rst` existed at pinned commit; `elements.rst` and `visibility.rst` returned 404 upstream — not retrieved)
- `deployment/odoo_sh.rst` — sub-pages retrieved; getting_started/ further sub-pages also retrieved

---

## Phase 4 cleanup items — RESOLVED

| Item | Status | Resolution |
|------|--------|-----------|
| INDEX.md grouping inconsistency (HR/Project directory-level entries) | **RESOLVED** | HR and Project entries normalised to individual file rows in Phase 4 (DEC-025, 2026-12-12) |
| architecture/views.rst sub-pages | **RESOLVED** | Content exists in `user_interface/view_architectures.rst` (SRC-021); 4 sub-pages acquired 2026-12-12 |

---

## Domains with no official-docs content

| Domain | Status |
|--------|--------|
| Domain 16 — Cross-Module Integration | No single upstream path; spans multiple modules. Phase 4 — intelligence layer (`intelligence/v17/`). |

---

*Updated 2026-12-12: views sub-page resolution documented; INDEX.md normalisation complete; 4 user_interface sub-pages acquired (SRC-021). DEC-025.*
*Updated 2026-12-09: 8 Enterprise-only payroll files removed (G1 C-001); amazon/ebay edition confirmation documented (G1 C-002).*
*Phase 3 completion (DEC-024, 2026-12-06) and Phase 2 original content archived in git history.*
