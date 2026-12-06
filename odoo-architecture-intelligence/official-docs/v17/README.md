# Official Odoo 17 Documentation

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: SRC-002
oais:date: 2026-12-02
-->

**Status:** ACQUISITION COMPLETE — 80 RST files, 14 domains; DEC-023; feat/oais-phase-2
**Odoo Version:** 17
**Edition:** Community (Enterprise differences noted inline where applicable)
**Source:** `https://github.com/odoo/documentation` branch `17.0`
**Licence:** CC BY-NC-SA 4.0

## Coverage plan

| Domain | Upstream path | Local path | Status |
|--------|--------------|------------|--------|
| ORM and models | `content/developer/reference/backend/orm.rst` | `architecture/orm.rst` | RETRIEVED |
| Views | `content/developer/reference/backend/views.rst` | `architecture/views.rst` | RETRIEVED (toctree-only index; sub-pages in `architecture/frontend.rst`, `architecture/user_interface.rst`) |
| Controllers | `content/developer/reference/backend/http.rst` | `architecture/http.rst` | RETRIEVED |
| Security | `content/developer/reference/backend/security.rst` | `architecture/security.rst` | RETRIEVED |
| Accounting | `content/applications/finance/accounting/` | `functional/accounting/` | RETRIEVED (7 RST files) |
| Inventory | `content/applications/inventory_and_mrp/inventory/` | `functional/inventory/` | RETRIEVED (10 RST files) |
| Manufacturing | `content/applications/inventory_and_mrp/manufacturing/` | `functional/manufacturing/` | RETRIEVED (12 RST files) |
| Purchase | `content/applications/inventory_and_mrp/purchase/` | `functional/procurement/` | RETRIEVED (8 RST files) |
| Sales | `content/applications/sales/sales/` | `functional/sales/` | RETRIEVED (14 RST files) |
| Website | `content/applications/websites/website/` | `functional/website/` | RETRIEVED (10 RST files) |
| Testing | `content/developer/reference/backend/testing.rst` | `testing/testing.rst` | RETRIEVED |
| Performance | `content/developer/reference/backend/performance.rst` | `performance/performance.rst` | RETRIEVED |
| Deployment | `content/administration/` | `deployment/` | RETRIEVED (4 RST files; sub-pages in DOWNLOAD_FAILURES.md) |
| Upgrades | `content/administration/upgrade.rst` | `upgrades/upgrade.rst` | RETRIEVED |

## Licence constraint — repository visibility (DEC-023)

> **CONSTRAINT:** If `aliyuumaru-beep/software-factory-governance` is ever made **public**,
> all RST/HTML files under `official-docs/v17/` must be replaced with internal summaries
> before the visibility change. Storing raw CC BY-NC-SA 4.0 content in a public repository
> constitutes prohibited redistribution under that licence.
> Repository is confirmed **private** as of 2026-12-02.

## Download failures log

Acquisition complete for 14 of 14 planned domains (80 RST files, `odoo/documentation@fbf3e3a`). Deeper sub-pages and toctree-only indexes documented in `DOWNLOAD_FAILURES.md`. Domains without RST content (HR, Project, Cross-Module Integration) are Phase 3 candidates.
