# DOWNLOAD_FAILURES.md — OAIS Phase 2 Acquisition

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: SRC-002
oais:date: 2026-12-02
-->

**Status:** Partial — toctree index files and deep sub-pages not retrieved
**Branch:** feat/oais-phase-2
**Last updated:** 2026-12-04
**Decision:** DEC-023

---

## Context

Odoo application documentation is organised 3–4 directory levels deep. Each parent RST file is a
`.. toctree::` index pointing to subdirectories. The OAIS Phase 2 acquisition retrieved:
- Developer reference files (single-file RSTs): complete
- Functional application docs: toctree index files + 1–2 levels of leaf content

Files listed below are either toctree-only index files (no substantive content) or deeper
sub-pages that were not retrieved in this batch.

---

## Toctree-only files (no substantive content — index only)

| File | Upstream path | Reason not populated |
|------|--------------|----------------------|
| `functional/inventory/product_management.rst` | inventory/product_management.rst | Toctree index only (3 sub-pages) |
| `functional/inventory/warehouses_storage.rst` | inventory/warehouses_storage.rst | Toctree index only (3 sub-pages) |
| `functional/inventory/shipping_receiving.rst` | inventory/shipping_receiving.rst | Toctree index only (5 sub-pages) |
| `functional/inventory/shipping_receiving/picking_methods.rst` | .../picking_methods.rst | Toctree index only — batch/cluster/wave sub-pages not retrieved |
| `functional/inventory/product_management/inventory_valuation.rst` | .../inventory_valuation.rst | Toctree index only (sub-pages at 4th level) |
| `functional/manufacturing/basic_setup.rst` | manufacturing/basic_setup.rst | Toctree index only (6 sub-pages) |
| `functional/manufacturing/workflows.rst` | manufacturing/workflows.rst | Toctree index only (9 sub-pages) |
| `functional/manufacturing/reporting.rst` | manufacturing/reporting.rst | Toctree index only |
| `functional/manufacturing/shop_floor.rst` | manufacturing/shop_floor.rst | Toctree index only |
| `functional/manufacturing/advanced_configuration.rst` | manufacturing/advanced_configuration.rst | Toctree index only |
| `functional/procurement/manage_deals.rst` | purchase/manage_deals.rst | Toctree index only (5 sub-pages) |
| `functional/procurement/products.rst` | purchase/products.rst | Toctree index only (4 sub-pages) |
| `functional/procurement/advanced.rst` | purchase/advanced.rst | Toctree index only (3 sub-pages) |
| `functional/sales/send_quotations.rst` | sales/send_quotations.rst | Toctree index only (8 sub-pages) |
| `functional/sales/invoicing.rst` | sales/invoicing.rst | Toctree index only (5 sub-pages) |
| `functional/sales/products_prices.rst` | sales/products_prices.rst | Toctree index only (3 sub-pages) |
| `functional/sales/products_prices/prices.rst` | .../prices.rst | Toctree index → prices/pricing.rst + currencies.rst (both retrieved) |
| `functional/sales/products_prices/products.rst` | .../products.rst | Toctree index only |
| `architecture/views.rst` | content/developer/reference/backend/views.rst | Toctree index only (7 sub-pages: fields, list, form, search, kanban, qweb, other_views) — substantive content accessible via `architecture/frontend.rst` and `architecture/user_interface.rst` |
| `functional/sales/amazon_connector.rst` | sales/amazon_connector.rst | Toctree index only — sub-pages may reference Odoo Enterprise features (Amazon Seller integration); edition status must be confirmed and DEC-023 scope amended before Phase 3 retrieval |
| `functional/sales/ebay_connector.rst` | sales/ebay_connector.rst | Toctree index only — sub-pages may reference Odoo Enterprise features (eBay integration); edition status must be confirmed and DEC-023 scope amended before Phase 3 retrieval |
| `functional/website/reporting.rst` | website/reporting.rst | Toctree index only |
| `functional/website/web_design.rst` | website/web_design.rst | Toctree index only (4 sub-pages — themes/elements/building_blocks/visibility) |
| `functional/website/configuration.rst` | website/configuration.rst | Toctree index only (8 sub-pages) |
| `deployment/odoo_sh.rst` | administration/odoo_sh.rst | Toctree with intro text — sub-pages (getting_started, create_module, advanced) not retrieved |

---

## Sub-pages not retrieved (deeper levels — Phase 3 candidate)

The following content areas exist in the upstream documentation but were not retrieved in Phase 2.
They can be added in a future acquisition batch by following the same pattern (direct curl from
`raw.githubusercontent.com/{upstream-commit}/{path}`).

| Domain | Upstream path prefix | Sub-page count |
|--------|---------------------|---------------|
| Inventory — picking methods | inventory/shipping_receiving/picking_methods/ | 3 (batch, cluster, wave) |
| Inventory — inventory valuation | inventory/product_management/inventory_valuation/ | multiple |
| Manufacturing — shop floor | manufacturing/shop_floor/ | multiple |
| Manufacturing — advanced config | manufacturing/advanced_configuration/ | multiple |
| Procurement — advanced | purchase/advanced/ | 3 (analyze, procurement_expenses, vendor_costs) |
| Sales — optional products | sales/send_quotations/optional_products.rst | 1 |
| Sales — delivery addresses | sales/send_quotations/different_addresses.rst | 1 |
| Sales — time & materials | sales/invoicing/time_materials.rst | 1 |
| Sales — milestone invoicing | sales/invoicing/milestone.rst | 1 |
| Sales — products overview | sales/products_prices/products.rst sub-pages | multiple |
| Sales — e-wallets & gift cards | sales/products_prices/ewallets_giftcards.rst | 1 |
| Website — SEO | website/pages/seo.rst | 1 |
| Website — spam protection | website/configuration/spam_protection.rst | 1 |
| Website — CDN | website/configuration/cdn.rst | 1 |
| Website — cookies bar | website/configuration/cookies_bar.rst | 1 |
| Deployment — Odoo.sh sections | administration/odoo_sh/ | 3+ sub-pages |

---

## Domains with no official-docs content (Phase 3 or separate acquisition)

| Domain | Notes |
|--------|-------|
| Domain 16 — Cross-Module Integration | No single upstream path; spans multiple modules |
| HR / Employees | Not retrieved in Phase 2 — separate acquisition batch needed |
| Project management | Not retrieved in Phase 2 — separate acquisition batch needed |

---

*This file was created as part of OAIS Phase 2 (DEC-023) to document acquisition scope boundaries.*
*Update when additional pages are retrieved.*
