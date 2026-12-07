# DOWNLOAD_FAILURES.md — OAIS Acquisition Gaps

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: SRC-002
oais:date: 2026-12-06
-->

**Status:** Phase 3 acquisition COMPLETE — all Phase 2 deferred items retrieved.
**Last updated:** 2026-12-06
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
| HR domain (applications/hr/) | **COMPLETE** | 50 RST files |
| Project domain (applications/services/project/) | **COMPLETE** | 9 RST files |
| OCA manifest-sourced descriptions (all 5 domains) | **COMPLETE** | 5 README files updated |
| Amazon/eBay edition confirmation | **COMMUNITY CONFIRMED** | 8 RST files |

Total files added in Phase 3: 132 RST files.
Total official-docs/v17/ RST files: 212 (Phase 2: 80 + Phase 3: 132).

---

## Remaining gaps (Phase 4 candidates)

### Toctree-only stubs with no sub-page content

One toctree stub remains without sub-page content in the repository:

| File | Upstream path | Notes |
|------|--------------|-------|
| `architecture/views.rst` | content/developer/reference/backend/views.rst | Toctree index only (7 sub-pages: fields, list, form, search, kanban, qweb, other_views). Substantive content is accessible via `architecture/frontend.rst` and `architecture/user_interface.rst`. Phase 3 scope did not include architecture/ sub-pages. |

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
- `functional/website/reporting.rst`, `web_design.rst`, `configuration.rst` — all sub-pages retrieved
- `deployment/odoo_sh.rst` — sub-pages retrieved; getting_started/ further sub-pages also retrieved

---

## Domains with no official-docs content

| Domain | Status |
|--------|--------|
| Domain 16 — Cross-Module Integration | No single upstream path; spans multiple modules. Phase 4 — intelligence layer. |

---

*Updated for Phase 3 completion (DEC-024, 2026-12-06).*
*Phase 2 original content archived in git history.*
