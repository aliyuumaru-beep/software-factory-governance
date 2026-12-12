# Official Odoo 17 Documentation

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: SRC-002
oais:date: 2026-12-12
-->

**Status:** PHASE 4 COMPLETE — 208 RST files (204 Phase 3 + 4 user_interface sub-pages); 16 domains; DEC-025; feat/oais-phase-4
**Odoo Version:** 17
**Edition:** Community (Enterprise differences noted inline where applicable)
**Source:** `https://github.com/odoo/documentation` branch `17.0`
**Licence:** CC BY-NC-SA 4.0

## Coverage plan

| Domain | Upstream path | Local path | Status |
|--------|--------------|------------|--------|
| ORM and models | `content/developer/reference/backend/orm.rst` | `architecture/orm.rst` | RETRIEVED |
| Views | `content/developer/reference/backend/views.rst` | `architecture/views.rst` | RETRIEVED (toctree-only index; view architectures consolidated in user_interface/ — see SA-001) |
| View records | `content/developer/reference/user_interface/view_records.rst` | `architecture/user_interface/view_records.rst` | RETRIEVED — SRC-021 (Phase 4, 2026-12-12) |
| View architectures | `content/developer/reference/user_interface/view_architectures.rst` | `architecture/user_interface/view_architectures.rst` | RETRIEVED — SRC-021 (Phase 4, 2026-12-12; 3,717 lines; covers list/form/kanban/search/qweb/graph/pivot/cohort/gantt/activity/map) |
| SCSS inheritance | `content/developer/reference/user_interface/scss_inheritance.rst` | `architecture/user_interface/scss_inheritance.rst` | RETRIEVED — SRC-021 (Phase 4, 2026-12-12) |
| Icons | `content/developer/reference/user_interface/icons.rst` | `architecture/user_interface/icons.rst` | RETRIEVED — SRC-021 (Phase 4, 2026-12-12) |
| Controllers | `content/developer/reference/backend/http.rst` | `architecture/http.rst` | RETRIEVED |
| Security | `content/developer/reference/backend/security.rst` | `architecture/security.rst` | RETRIEVED |
| Accounting | `content/applications/finance/accounting/` | `functional/accounting/` | RETRIEVED (7 RST files) |
| Inventory | `content/applications/inventory_and_mrp/inventory/` | `functional/inventory/` | RETRIEVED (19 RST files incl. sub-pages) |
| Manufacturing | `content/applications/inventory_and_mrp/manufacturing/` | `functional/manufacturing/` | RETRIEVED (31 RST files incl. sub-pages) |
| Purchase | `content/applications/inventory_and_mrp/purchase/` | `functional/procurement/` | RETRIEVED (15 RST files incl. sub-pages) |
| Sales | `content/applications/sales/sales/` | `functional/sales/` | RETRIEVED (37 RST files incl. sub-pages + amazon/ebay) |
| Website | `content/applications/websites/website/` | `functional/website/` | RETRIEVED (17 RST files incl. sub-pages) |
| HR | `content/applications/hr/` | `functional/hr/` | RETRIEVED (42 RST files; Phase 3; 8 Enterprise-only payroll files excluded) |
| Project | `content/applications/services/project/` | `functional/project/` | RETRIEVED (9 RST files; Phase 3) |
| Testing | `content/developer/reference/backend/testing.rst` | `testing/testing.rst` | RETRIEVED |
| Performance | `content/developer/reference/backend/performance.rst` | `performance/performance.rst` | RETRIEVED |
| Deployment | `content/administration/` | `deployment/` | RETRIEVED (12 RST files incl. odoo_sh sub-pages) |
| Upgrades | `content/administration/upgrade.rst` | `upgrades/upgrade.rst` | RETRIEVED |

## Licence constraint — repository visibility (DEC-023)

> **CONSTRAINT:** If `aliyuumaru-beep/software-factory-governance` is ever made **public**,
> all RST/HTML files under `official-docs/v17/` must be replaced with internal summaries
> before the visibility change. Storing raw CC BY-NC-SA 4.0 content in a public repository
> constitutes prohibited redistribution under that licence.
> Repository is confirmed **private** as of 2026-12-02.

## Download failures log

Acquisition complete for all planned domains (204 RST files, Community edition). HR (42 files; 8 Enterprise-only payroll files excluded) and Project (9 files) added in Phase 3. All toctree sub-pages retrieved. Only gap: Domain 16 Cross-Module Integration (no single upstream path — Phase 4 intelligence layer). See `DOWNLOAD_FAILURES.md` for details.
