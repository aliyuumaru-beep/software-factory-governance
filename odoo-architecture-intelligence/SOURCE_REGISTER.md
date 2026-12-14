# OAIS — Source Register

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: NONE
oais:date: 2026-12-12
-->

**Status:** ACTIVE — 21 sources registered (SRC-001 through SRC-021); RST acquisition COMPLETE (208 files, Community edition); source-code refs COMPLETE; OCA index COMPLETE (5/5, manifest-sourced descriptions applied); SOURCE_VERIFIED: SRC-002, SRC-013, SRC-019, SRC-020 (DEC-025 SA-003, 2026-12-12); LAB_VERIFIED: SRC-001, SRC-002 (DEC-026, 2026-12-13); LAB_VERIFIED: SRC-004, SRC-008, SRC-010, SRC-011, SRC-019, SRC-020 (DEC-027, 2026-12-14).
**Decision:** DEC-013 / DEC-026 / DEC-027
**Last updated:** 2026-12-14

This register is the single authoritative record of every source used or identified within the OAIS. Every document in this knowledge base that cites a source must reference an entry here by its SRC-xxx identifier.

---

## Verification status definitions

| State | Meaning |
|-------|---------|
| `REGISTERED` | Source identified by URL or reference; not yet retrieved |
| `RETRIEVED` | Source obtained; raw content stored locally at `local_path` |
| `SOURCE_VERIFIED` | A specific technical claim has been verified against this source |
| `LAB_VERIFIED` | Behaviour described in source has been reproduced in an isolated Odoo environment |
| `INDEPENDENTLY_REVIEWED` | Source and derived content reviewed by an independent technical reviewer |
| `STALE` | Source was previously RETRIEVED or verified; revalidation required |
| `SUPERSEDED` | Source replaced by a newer version; retained for historical reference |

Retrieval alone does not imply technical verification. SOURCE_VERIFIED requires explicit cross-reference to official documentation or source code — not AI training data.

---

## Document type definitions

| Type | Meaning |
|------|---------|
| `OFFICIAL_DOCS` | Official Odoo S.A. documentation |
| `SOURCE_CODE` | Official Odoo source-code repository |
| `OCA_README` | Official OCA module README or documentation |
| `OCA_SOURCE` | OCA module source code |
| `GITHUB_ISSUE` | GitHub issue or PR discussion |
| `FORUM` | Odoo community forum post |
| `BLOG` | Technical blog post |
| `BOOK` | Published technical book |
| `INTERNAL` | Software Factory internal document |

---

## Schema amendment — batch RST acquisition (DEC-023)

For batch RST acquisition from a single upstream repository and commit, the `URL` and
`Licence` fields may be consolidated into a collective footer note rather than repeated
per row. The footer must include: (a) the canonical repository URL, (b) the pinned commit
SHA, (c) the licence identifier, and (d) any redistribution constraints. This amendment
applies only to `OFFICIAL_DOCS` and `SOURCE_CODE` entries within the same commit pin.
Individual entries that cannot be grouped (e.g. OCA repos, blog posts) must include
per-row URL and Licence as the schema requires.

**Amendment date:** 2026-12-04 | **Authority:** G2 condition resolution, DEC-023 execution

---

## Schema — one row per source

| Field | Required | Description |
|-------|----------|-------------|
| `SRC-ID` | Yes | Sequential identifier, e.g. `SRC-001` |
| `Title` | Yes | Full title of the document or page |
| `Publisher` | Yes | Odoo S.A. / OCA / author name / forum |
| `URL` | Yes | Canonical URL; use version-pinned URL where available |
| `Odoo Version` | Yes | 17 / 18 / 19 / All / N/A |
| `Edition` | Yes | Community / Enterprise / Both / N/A |
| `Topic` | Yes | Domain (e.g. Accounting, ORM, Security) |
| `Doc Type` | Yes | One of the type codes above |
| `Date Accessed` | Yes | ISO 8601 date |
| `Licence` | Yes | Licence for redistribution (e.g. CC BY 4.0, LGPL-3, Proprietary) |
| `Upstream Commit` | No | Git commit SHA where applicable |
| `Local Path` | No | Relative path within `official-docs/` or `source-code-refs/` |
| `Checksum` | No | SHA-256 of local file at retrieval time |
| `Status` | Yes | One of the verification states above |
| `OAIS File` | Yes | Which OAIS file(s) cite this source |
| `Notes` | No | Redistribution restrictions, known inaccuracies, review notes |

---

## Source Register

| SRC-ID | Title | Publisher | Odoo Version | Edition | Topic | Doc Type | Date Accessed | Status | OAIS File |
|--------|-------|-----------|--------------|---------|-------|----------|---------------|--------|-----------|
| SRC-001 | Odoo 17.0 Source Code — `odoo` package (models.py, api.py, fields.py, http.py) and `addons` (account, stock, mrp, sale, purchase, base_automation, base) | Odoo S.A. | 17 | Community | ORM / Framework / All domains | `SOURCE_CODE` | 2026-12-04 | `LAB_VERIFIED` — LAB-ORM-001 (computed fields, 2026-12-13); LAB-SEC-001 (security, 2026-12-13); LAB-ACT-001 (automation, 2026-12-13); LAB-HTTP-001 (controllers, 2026-12-13); LAB-MOD-001 (module system, 2026-12-13); oais_lab 2026-12-13 | `source-code-refs/v17/community/` (all 11 reference files) |
| SRC-002 | Odoo 17.0 Official Documentation — developer/reference/backend (orm, http, security, testing, performance, actions, module, mixins, reports, data) | Odoo S.A. | 17 | Community | Architecture | `OFFICIAL_DOCS` | 2026-12-02 | `LAB_VERIFIED` — `orm.rst:239–258` (SOURCE_VERIFIED); lab confirmed LAB-ORM-001 2026-12-13; `security.rst:84–91` (SOURCE_VERIFIED); lab confirmed LAB-SEC-001 2026-12-13; `actions.rst` LAB-ACT-001; `http.rst` LAB-HTTP-001; `module.rst` LAB-MOD-001; oais_lab 2026-12-13 | `official-docs/v17/architecture/` |
| SRC-003 | Odoo 17.0 Official Documentation — developer/reference (frontend, user_interface, backend, upgrades) | Odoo S.A. | 17 | Community | Views / Upgrades | `OFFICIAL_DOCS` | 2026-12-02 | `RETRIEVED` | `official-docs/v17/architecture/frontend.rst`, `official-docs/v17/upgrades/upgrade.rst` |
| SRC-004 | Odoo 17.0 Official Documentation — applications/finance/accounting (bank, customer_invoices, get_started, payments, reporting, taxes, vendor_bills) | Odoo S.A. | 17 | Community | Accounting | `OFFICIAL_DOCS` | 2026-12-02 | `LAB_VERIFIED` — lab confirmed LAB-ACC-002 2026-12-14; oais_lab | `official-docs/v17/functional/accounting/` |
| SRC-005 | Odoo 17.0 Official Documentation — developer/reference/backend/testing.rst | Odoo S.A. | 17 | Community | Testing | `OFFICIAL_DOCS` | 2026-12-02 | `RETRIEVED` | `official-docs/v17/testing/testing.rst` |
| SRC-006 | Odoo 17.0 Official Documentation — developer/reference/backend/performance.rst | Odoo S.A. | 17 | Community | Performance | `OFFICIAL_DOCS` | 2026-12-02 | `RETRIEVED` | `official-docs/v17/performance/performance.rst` |
| SRC-007 | Odoo 17.0 Official Documentation — administration/upgrade.rst | Odoo S.A. | 17 | Community | Upgrades / Deployment | `OFFICIAL_DOCS` | 2026-12-02 | `RETRIEVED` | `official-docs/v17/upgrades/upgrade.rst` |
| SRC-008 | Odoo 17.0 Official Documentation — applications/inventory_and_mrp/inventory (product_management, warehouses_storage, shipping_receiving) | Odoo S.A. | 17 | Community | Inventory | `OFFICIAL_DOCS` | 2026-12-04 | `LAB_VERIFIED` — lab confirmed LAB-INV-002 2026-12-14; oais_lab | `official-docs/v17/functional/inventory/` |
| SRC-009 | Odoo 17.0 Official Documentation — applications/inventory_and_mrp/manufacturing (basic_setup, workflows, subcontracting) | Odoo S.A. | 17 | Community | Manufacturing | `OFFICIAL_DOCS` | 2026-12-04 | `RETRIEVED` | `official-docs/v17/functional/manufacturing/` |
| SRC-010 | Odoo 17.0 Official Documentation — applications/inventory_and_mrp/purchase (manage_deals, products) | Odoo S.A. | 17 | Community | Procurement | `OFFICIAL_DOCS` | 2026-12-04 | `LAB_VERIFIED` — lab confirmed LAB-PRC-002 2026-12-14; oais_lab | `official-docs/v17/functional/procurement/` |
| SRC-011 | Odoo 17.0 Official Documentation — applications/sales/sales (send_quotations, invoicing, products_prices) | Odoo S.A. | 17 | Community | Sales | `OFFICIAL_DOCS` | 2026-12-04 | `LAB_VERIFIED` — lab confirmed LAB-SAL-002 2026-12-14; oais_lab | `official-docs/v17/functional/sales/` |
| SRC-012 | Odoo 17.0 Official Documentation — applications/websites/website (pages, configuration, web_design, mail_groups) | Odoo S.A. | 17 | Community | Website / Portal | `OFFICIAL_DOCS` | 2026-12-04 | `RETRIEVED` | `official-docs/v17/functional/website/` |
| SRC-013 | Odoo 17.0 Official Documentation — administration (on_premise, hosting, odoo_sh, neutralized_database) | Odoo S.A. | 17 | Community | Deployment | `OFFICIAL_DOCS` | 2026-12-04 | `SOURCE_VERIFIED` — `on_premise.rst:22–25` (neutralized database — executes `neutralize.sql` per module — verified in `DEPLOYMENT.md`) | `official-docs/v17/deployment/` |
| SRC-014 | OCA/account-financial-tools 17.0 — 16 modules; descriptions from `__manifest__.py` at 8a83b97d | OCA | 17 | Community | Accounting | `OCA_README` | 2026-12-04 | `RETRIEVED` | `oca/v17/accounting/README.md` |
| SRC-015 | OCA/stock-logistics-warehouse 17.0 — 16 modules; descriptions from `__manifest__.py` at 63baf7bb | OCA | 17 | Community | Inventory | `OCA_README` | 2026-12-04 | `RETRIEVED` | `oca/v17/inventory/README.md` |
| SRC-016 | OCA/manufacture 17.0 — 15 modules; descriptions from `__manifest__.py` at 6bb798c1 | OCA | 17 | Community | Manufacturing | `OCA_README` | 2026-12-04 | `RETRIEVED` | `oca/v17/manufacturing/README.md` |
| SRC-017 | OCA/hr 17.0 — 24 modules; descriptions from `__manifest__.py` at f4e0c5e1 | OCA | 17 | Community | HR | `OCA_README` | 2026-12-04 | `RETRIEVED` | `oca/v17/hr/README.md` |
| SRC-018 | OCA/project 17.0 — 40 modules; descriptions from `__manifest__.py` at 5dd0fcab | OCA | 17 | Community | Project | `OCA_README` | 2026-12-04 | `RETRIEVED` | `oca/v17/project/README.md` |
| SRC-019 | Odoo 17 HR application docs — employees, attendances, time_off, recruitment, appraisals, referrals, fleet (42 RST files, Community; hr_payroll 8 files excluded — Enterprise-only) | Odoo official docs | 17 | Community | HR | `OFFICIAL_DOCS` | 2026-12-06 | `LAB_VERIFIED` — `attendances.rst:18–37` SOURCE_VERIFIED (DEC-025); lab confirmed LAB-HR-002 2026-12-14; oais_lab | `official-docs/v17/functional/hr/` |
| SRC-020 | Odoo 17 Project application docs — project management, dashboard, tasks (9 RST files) | Odoo official docs | 17 | Community | Project | `OFFICIAL_DOCS` | 2026-12-06 | `LAB_VERIFIED` — `project_management.rst:1–5` SOURCE_VERIFIED (DEC-025); lab confirmed LAB-PRJ-002 2026-12-14; oais_lab | `official-docs/v17/functional/project/` |
| SRC-021 | Odoo 17 user interface reference — view_records, view_architectures, scss_inheritance, icons (4 RST files); views sub-pages at `fbf3e3a6` are consolidated here, not in `views/` sub-directory | Odoo official docs | 17 | Community | Architecture | `OFFICIAL_DOCS` | 2026-12-12 | `RETRIEVED` | `official-docs/v17/architecture/user_interface/` |

**Repository commit pins:**
- `odoo/documentation 17.0` — commit `fbf3e3a6ef0bda7c30b28f213848deca17c2a872` (accessed 2026-12-02; SRC-002–SRC-013)
- `odoo/odoo 17.0` — commit `396bbffbbc89b2db11503feac313c30af8913002` (accessed 2026-12-04; SRC-001)
- `OCA/account-financial-tools 17.0` — commit `8a83b97d6180b72dd41249e016d3e171aed47e3a` (accessed 2026-12-04; SRC-014)
- `OCA/stock-logistics-warehouse 17.0` — commit `63baf7bbe32623ca450a112f35d46bb6103cf1c9` (accessed 2026-12-04; SRC-015)
- `OCA/manufacture 17.0` — commit `6bb798c12b0a9cf863914f1d8d1a249275e99523` (accessed 2026-12-04; SRC-016)
- `OCA/hr 17.0` — commit `f4e0c5e141ddfaca9ba909aa39f90bbaf3f1145f` (accessed 2026-12-04; SRC-017)
- `OCA/project 17.0` — commit `5dd0fcabe8b544ffa88423a72a4c8f20f387d552` (accessed 2026-12-04; SRC-018)
- `odoo/documentation 17.0` — commit `fbf3e3a6ef0bda7c30b28f213848deca17c2a872` (Phase 3 acquisition 2026-12-06; SRC-019 HR, SRC-020 Project — same pin as SRC-002–SRC-013; Phase 4 acquisition 2026-12-12; SRC-021 user_interface sub-pages)

**Licence notes (all OFFICIAL_DOCS entries):** CC BY-NC-SA 4.0. Stored internally in a private repository. Do not publish externally without replacing RST/HTML with summaries. See `official-docs/v17/README.md` for the repo-public constraint.

---

*Register every source before or simultaneously with the document that cites it.*
*Update this register when a source's status changes.*
