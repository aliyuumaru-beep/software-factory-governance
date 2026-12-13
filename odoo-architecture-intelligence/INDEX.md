# OAIS — Master Index

<!--
oais:version: 17
oais:edition: Community
oais:domain: ALL
oais:status: RETRIEVED
oais:source: NONE
oais:date: 2026-12-12
-->

**Status:** PHASE 5 COMPLETE — 208 RST + 11 source-code refs + OCA index (5/5) RETRIEVED; 20 intelligence files AI_GENERATED (DEC-025); 5 lab-verified findings (DEC-026, 2026-12-13): ORM, Security, Actions, HTTP, ModuleSystem; SRC-001/SRC-002 LAB_VERIFIED
**Decision:** DEC-013 / DEC-026
**Last updated:** 2026-12-13

Read this file first. Identify the domain and version, then follow the path to the relevant file.

---

## How to read this index

Each row maps a topic to its file location within `odoo-architecture-intelligence/`.
The Status column shows whether content has been acquired:

| Status | Meaning |
|--------|---------|
| `REGISTERED` | File exists; content not yet acquired |
| `RETRIEVED` | Official source obtained and filed |
| `SOURCE_VERIFIED` | Content verified against official source or source code |
| `LAB_VERIFIED` | Behaviour verified in isolated environment |
| `INDEPENDENTLY_REVIEWED` | Reviewed by independent technical reviewer |

---

## Domain 1 — ORM and Model Architecture

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| ORM overview and query API | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| Model inheritance (classical, delegation, prototype) | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| Computed and related fields | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| Onchange and constraints | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| Source-code reference | `source-code-refs/v17/community/framework/ORM_REFERENCES.md` | RETRIEVED | — | — |
| Source-code reference (inheritance) | `source-code-refs/v17/community/framework/MODEL_INHERITANCE_REFERENCES.md` | RETRIEVED | — | — |
| Source-code reference (module loading) | `source-code-refs/v17/community/framework/MODULE_LOADING_REFERENCES.md` | RETRIEVED | — | — |
| Module system overview | `intelligence/v17/architecture/MODULE_SYSTEM.md` | AI_GENERATED | — | — |
| Official documentation (ORM) | `official-docs/v17/architecture/orm.rst` | RETRIEVED | — | — |
| Official documentation (module structure) | `official-docs/v17/architecture/module.rst` | RETRIEVED | — | — |
| Official documentation (mixins) | `official-docs/v17/architecture/mixins.rst` | RETRIEVED | — | — |
| Official documentation (backend overview) | `official-docs/v17/architecture/backend.rst` | RETRIEVED | — | — |

## Domain 2 — Security and Access Rights

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Access rights model (groups, ACL) | `intelligence/v17/architecture/SECURITY_MODEL.md` | AI_GENERATED | — | — |
| Record rules | `intelligence/v17/architecture/SECURITY_MODEL.md` | AI_GENERATED | — | — |
| Portal and API security | `intelligence/v17/architecture/SECURITY_MODEL.md` | AI_GENERATED | — | — |
| Security enforcement in source | `source-code-refs/v17/community/framework/SECURITY_ENFORCEMENT_REFERENCES.md` | RETRIEVED | — | — |
| Security checklist | `intelligence/v17/architecture/SECURITY_MODEL.md` | AI_GENERATED | — | — |
| Official documentation | `official-docs/v17/architecture/security.rst` | RETRIEVED | — | — |

## Domain 3 — Views and Web Client

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| View types and structure | `intelligence/v17/architecture/VIEWS_AND_UI.md` | AI_GENERATED | — | — |
| QWeb templates | `intelligence/v17/architecture/VIEWS_AND_UI.md` | AI_GENERATED | — | — |
| OWL components (v17+) | `intelligence/v17/architecture/VIEWS_AND_UI.md` | AI_GENERATED | — | — |
| Web client source reference | `source-code-refs/v17/community/business-logic/WEB_CLIENT_REFERENCES.md` | RETRIEVED | — | — |
| Official documentation (views toctree index) | `official-docs/v17/architecture/views.rst` | RETRIEVED (toctree-only) | — | — |
| Official documentation — view records | `official-docs/v17/architecture/user_interface/view_records.rst` | RETRIEVED | — | — |
| Official documentation — view architectures | `official-docs/v17/architecture/user_interface/view_architectures.rst` | RETRIEVED | — | — |
| Official documentation — SCSS inheritance | `official-docs/v17/architecture/user_interface/scss_inheritance.rst` | RETRIEVED | — | — |
| Official documentation — icons | `official-docs/v17/architecture/user_interface/icons.rst` | RETRIEVED | — | — |
| Official documentation (OWL/frontend) | `official-docs/v17/architecture/frontend.rst` | RETRIEVED | — | — |
| Official documentation (UI reference toctree) | `official-docs/v17/architecture/user_interface.rst` | RETRIEVED (toctree-only) | — | — |

## Domain 4 — Controllers and HTTP

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| HTTP controllers and routes | `intelligence/v17/architecture/CONTROLLERS_AND_HTTP.md` | AI_GENERATED | — | — |
| JSON-RPC and REST patterns | `intelligence/v17/architecture/CONTROLLERS_AND_HTTP.md` | AI_GENERATED | — | — |
| Source-code reference | `source-code-refs/v17/community/business-logic/WEB_CLIENT_REFERENCES.md` | RETRIEVED | — | — |
| Official documentation | `official-docs/v17/architecture/http.rst` | RETRIEVED | — | — |

## Domain 5 — Business Workflows

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Automated actions | `intelligence/v17/architecture/WORKFLOW_AND_AUTOMATION.md` | AI_GENERATED | — | — |
| Scheduled actions (cron) | `intelligence/v17/architecture/WORKFLOW_AND_AUTOMATION.md` | AI_GENERATED | — | — |
| Server actions | `intelligence/v17/architecture/WORKFLOW_AND_AUTOMATION.md` | AI_GENERATED | — | — |
| Source-code reference | `source-code-refs/v17/community/business-logic/AUTOMATION_SCHEDULED_JOBS_REFERENCES.md` | RETRIEVED | — | — |
| Official documentation (actions/server actions) | `official-docs/v17/architecture/actions.rst` | RETRIEVED | — | — |
| Official documentation (data/XML records) | `official-docs/v17/architecture/data.rst` | RETRIEVED | — | — |
| Official documentation (reports/QWeb) | `official-docs/v17/architecture/reports.rst` | RETRIEVED | — | — |

## Domain 6 — Accounting

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Chart of accounts and journal entries | `intelligence/v17/functional/ACCOUNTING.md` | AI_GENERATED | — | — |
| Tax engine | `intelligence/v17/functional/ACCOUNTING.md` | AI_GENERATED | — | — |
| Reconciliation | `intelligence/v17/functional/ACCOUNTING.md` | AI_GENERATED | — | — |
| Multi-currency | `intelligence/v17/functional/ACCOUNTING.md` | AI_GENERATED | — | — |
| Community vs Enterprise differences | `intelligence/v17/functional/ACCOUNTING.md` | AI_GENERATED | — | — |
| Accounting engine source reference | `source-code-refs/v17/community/business-logic/ACCOUNTING_ENGINE_REFERENCES.md` | RETRIEVED | — | — |
| Official docs — Accounting setup / chart of accounts | `official-docs/v17/functional/accounting/get_started.rst` | RETRIEVED | — | — |
| Official docs — Customer invoices and credit notes | `official-docs/v17/functional/accounting/customer_invoices.rst` | RETRIEVED | — | — |
| Official docs — Vendor bills and payment terms | `official-docs/v17/functional/accounting/vendor_bills.rst` | RETRIEVED | — | — |
| Official docs — Payments and payment matching | `official-docs/v17/functional/accounting/payments.rst` | RETRIEVED | — | — |
| Official docs — Bank accounts and reconciliation | `official-docs/v17/functional/accounting/bank.rst` | RETRIEVED | — | — |
| Official docs — Accounting reports | `official-docs/v17/functional/accounting/reporting.rst` | RETRIEVED | — | — |
| Official docs — Tax configuration and fiscal positions | `official-docs/v17/functional/accounting/taxes.rst` | RETRIEVED | — | — |

## Domain 7 — Inventory

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Stock movements and quants | `intelligence/v17/functional/INVENTORY.md` | AI_GENERATED | — | — |
| Valuation methods (FIFO, AVCO, standard) | `intelligence/v17/functional/INVENTORY.md` | AI_GENERATED | — | — |
| Lot and serial number tracking | `intelligence/v17/functional/INVENTORY.md` | AI_GENERATED | — | — |
| Multi-warehouse and routes | `intelligence/v17/functional/INVENTORY.md` | AI_GENERATED | — | — |
| Stock source reference | `source-code-refs/v17/community/business-logic/STOCK_MOVEMENTS_REFERENCES.md` | RETRIEVED | — | — |
| Official docs — Product management overview (toctree) | `official-docs/v17/functional/inventory/product_management.rst` | RETRIEVED | — | — |
| Official docs — Product configuration | `official-docs/v17/functional/inventory/product_management/configure.rst` | RETRIEVED | — | — |
| Official docs — Lot and serial number tracking | `official-docs/v17/functional/inventory/product_management/product_tracking.rst` | RETRIEVED | — | — |
| Official docs — Inventory valuation (FIFO, AVCO, standard) | `official-docs/v17/functional/inventory/product_management/inventory_valuation.rst` | RETRIEVED | — | — |
| Official docs — Warehouses and storage overview (toctree) | `official-docs/v17/functional/inventory/warehouses_storage.rst` | RETRIEVED | — | — |
| Official docs — Inventory management and counting | `official-docs/v17/functional/inventory/warehouses_storage/inventory_management.rst` | RETRIEVED | — | — |
| Official docs — Replenishment rules | `official-docs/v17/functional/inventory/warehouses_storage/replenishment.rst` | RETRIEVED | — | — |
| Official docs — Shipping and receiving overview (toctree) | `official-docs/v17/functional/inventory/shipping_receiving.rst` | RETRIEVED | — | — |
| Official docs — Shipping setup and configuration | `official-docs/v17/functional/inventory/shipping_receiving/setup_configuration.rst` | RETRIEVED | — | — |
| Official docs — Picking methods overview (toctree) | `official-docs/v17/functional/inventory/shipping_receiving/picking_methods.rst` | RETRIEVED | — | — |
| Official docs — Batch picking | `official-docs/v17/functional/inventory/shipping_receiving/picking_methods/batch.rst` | RETRIEVED | — | — |
| Official docs — Cluster picking | `official-docs/v17/functional/inventory/shipping_receiving/picking_methods/cluster.rst` | RETRIEVED | — | — |
| Official docs — Wave picking | `official-docs/v17/functional/inventory/shipping_receiving/picking_methods/wave.rst` | RETRIEVED | — | — |
| Official docs — Daily receiving and shipping operations | `official-docs/v17/functional/inventory/shipping_receiving/daily_operations.rst` | RETRIEVED | — | — |
| Official docs — Reservation methods | `official-docs/v17/functional/inventory/shipping_receiving/reservation_methods.rst` | RETRIEVED | — | — |
| Official docs — Removal strategies | `official-docs/v17/functional/inventory/shipping_receiving/removal_strategies.rst` | RETRIEVED | — | — |
| Official docs — Warehouse reporting | `official-docs/v17/functional/inventory/warehouses_storage/reporting.rst` | RETRIEVED | — | — |
| Official docs — Using inventory valuation | `official-docs/v17/functional/inventory/product_management/inventory_valuation/using_inventory_valuation.rst` | RETRIEVED | — | — |
| Official docs — Landed costs | `official-docs/v17/functional/inventory/product_management/inventory_valuation/landed_costs.rst` | RETRIEVED | — | — |

## Domain 8 — Manufacturing

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Bill of materials and routing | `intelligence/v17/functional/MANUFACTURING.md` | AI_GENERATED | — | — |
| Work orders and workcenter | `intelligence/v17/functional/MANUFACTURING.md` | AI_GENERATED | — | — |
| By-products and scrap | `intelligence/v17/functional/MANUFACTURING.md` | AI_GENERATED | — | — |
| Manufacturing engine source reference | `source-code-refs/v17/community/business-logic/MANUFACTURING_ENGINE_REFERENCES.md` | RETRIEVED | — | — |
| Official docs — Manufacturing basic setup overview (toctree) | `official-docs/v17/functional/manufacturing/basic_setup.rst` | RETRIEVED | — | — |
| Official docs — Bill of Materials configuration | `official-docs/v17/functional/manufacturing/basic_setup/bill_configuration.rst` | RETRIEVED | — | — |
| Official docs — Configure manufacturing products | `official-docs/v17/functional/manufacturing/basic_setup/configure_manufacturing_product.rst` | RETRIEVED | — | — |
| Official docs — One-step manufacturing | `official-docs/v17/functional/manufacturing/basic_setup/one_step_manufacturing.rst` | RETRIEVED | — | — |
| Official docs — Manufacturing workflows overview (toctree) | `official-docs/v17/functional/manufacturing/workflows.rst` | RETRIEVED | — | — |
| Official docs — Manufacturing backorders | `official-docs/v17/functional/manufacturing/workflows/manufacturing_backorders.rst` | RETRIEVED | — | — |
| Official docs — Master production schedule (MPS) | `official-docs/v17/functional/manufacturing/workflows/use_mps.rst` | RETRIEVED | — | — |
| Official docs — Continuous improvement (Workcenter OEE) | `official-docs/v17/functional/manufacturing/workflows/continuous_improvement.rst` | RETRIEVED | — | — |
| Official docs — Subcontracting | `official-docs/v17/functional/manufacturing/subcontracting.rst` | RETRIEVED | — | — |
| Official docs — Shop floor operations (toctree) | `official-docs/v17/functional/manufacturing/shop_floor.rst` | RETRIEVED | — | — |
| Official docs — Manufacturing reporting (toctree) | `official-docs/v17/functional/manufacturing/reporting.rst` | RETRIEVED | — | — |
| Official docs — Advanced manufacturing configuration (toctree) | `official-docs/v17/functional/manufacturing/advanced_configuration.rst` | RETRIEVED | — | — |
| Official docs — Shop floor overview | `official-docs/v17/functional/manufacturing/shop_floor/shop_floor_overview.rst` | RETRIEVED | — | — |
| Official docs — Shop floor tracking | `official-docs/v17/functional/manufacturing/shop_floor/shop_floor_tracking.rst` | RETRIEVED | — | — |
| Official docs — Manufacturing order costs | `official-docs/v17/functional/manufacturing/basic_setup/mo_costs.rst` | RETRIEVED | — | — |
| Official docs — Two-step manufacturing | `official-docs/v17/functional/manufacturing/basic_setup/two_step_manufacturing.rst` | RETRIEVED | — | — |
| Official docs — Three-step manufacturing | `official-docs/v17/functional/manufacturing/basic_setup/three_step_manufacturing.rst` | RETRIEVED | — | — |
| Official docs — By-products | `official-docs/v17/functional/manufacturing/workflows/byproducts.rst` | RETRIEVED | — | — |
| Official docs — Dismantle products | `official-docs/v17/functional/manufacturing/workflows/dismantle_products.rst` | RETRIEVED | — | — |
| Official docs — Scrap during manufacturing | `official-docs/v17/functional/manufacturing/workflows/scrap_manufacturing.rst` | RETRIEVED | — | — |
| Official docs — Split and merge manufacturing orders | `official-docs/v17/functional/manufacturing/workflows/split_merge.rst` | RETRIEVED | — | — |
| Official docs — Unbuild orders | `official-docs/v17/functional/manufacturing/workflows/unbuild_orders.rst` | RETRIEVED | — | — |
| Official docs — Work center time off | `official-docs/v17/functional/manufacturing/workflows/work_center_time_off.rst` | RETRIEVED | — | — |
| Official docs — Manufacturing allocation report | `official-docs/v17/functional/manufacturing/reporting/allocation.rst` | RETRIEVED | — | — |
| Official docs — Overall Equipment Effectiveness (OEE) | `official-docs/v17/functional/manufacturing/reporting/oee.rst` | RETRIEVED | — | — |
| Official docs — Production analysis report | `official-docs/v17/functional/manufacturing/reporting/production_analysis.rst` | RETRIEVED | — | — |
| Official docs — Kit shipping | `official-docs/v17/functional/manufacturing/advanced_configuration/kit_shipping.rst` | RETRIEVED | — | — |
| Official docs — Manufacturing with product variants | `official-docs/v17/functional/manufacturing/advanced_configuration/product_variants.rst` | RETRIEVED | — | — |
| Official docs — Sub-assemblies | `official-docs/v17/functional/manufacturing/advanced_configuration/sub_assemblies.rst` | RETRIEVED | — | — |
| Official docs — Using work centers | `official-docs/v17/functional/manufacturing/advanced_configuration/using_work_centers.rst` | RETRIEVED | — | — |
| Official docs — Work order dependencies | `official-docs/v17/functional/manufacturing/advanced_configuration/work_order_dependencies.rst` | RETRIEVED | — | — |

## Domain 9 — Procurement

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Purchase orders and approval | `intelligence/v17/functional/PROCUREMENT.md` | AI_GENERATED | — | — |
| Replenishment rules (make-to-order, reorder) | `intelligence/v17/functional/PROCUREMENT.md` | AI_GENERATED | — | — |
| Vendor management | `intelligence/v17/functional/PROCUREMENT.md` | AI_GENERATED | — | — |
| Procurement source reference | `source-code-refs/v17/community/business-logic/PROCUREMENT_REFERENCES.md` | RETRIEVED | — | — |
| Official docs — Manage deals overview (toctree) | `official-docs/v17/functional/procurement/manage_deals.rst` | RETRIEVED | — | — |
| Official docs — Request for quotation and purchase orders | `official-docs/v17/functional/procurement/manage_deals/rfq.rst` | RETRIEVED | — | — |
| Official docs — Manage purchase orders | `official-docs/v17/functional/procurement/manage_deals/manage.rst` | RETRIEVED | — | — |
| Official docs — Blanket orders | `official-docs/v17/functional/procurement/manage_deals/blanket_orders.rst` | RETRIEVED | — | — |
| Official docs — Purchase product management (toctree) | `official-docs/v17/functional/procurement/products.rst` | RETRIEVED | — | — |
| Official docs — Reordering rules | `official-docs/v17/functional/procurement/products/reordering.rst` | RETRIEVED | — | — |
| Official docs — Units of measure | `official-docs/v17/functional/procurement/products/uom.rst` | RETRIEVED | — | — |
| Official docs — Advanced procurement configuration (toctree) | `official-docs/v17/functional/procurement/advanced.rst` | RETRIEVED | — | — |
| Official docs — Calls for tenders | `official-docs/v17/functional/procurement/manage_deals/calls_for_tenders.rst` | RETRIEVED | — | — |
| Official docs — Control purchase bills | `official-docs/v17/functional/procurement/manage_deals/control_bills.rst` | RETRIEVED | — | — |
| Official docs — Vendor pricelist | `official-docs/v17/functional/procurement/products/pricelist.rst` | RETRIEVED | — | — |
| Official docs — Temporary reordering rules | `official-docs/v17/functional/procurement/products/temporary_reordering.rst` | RETRIEVED | — | — |
| Official docs — Analyze procurement activities | `official-docs/v17/functional/procurement/advanced/analyze.rst` | RETRIEVED | — | — |
| Official docs — Procurement expenses report | `official-docs/v17/functional/procurement/advanced/procurement_expenses_report.rst` | RETRIEVED | — | — |
| Official docs — Vendor costs report | `official-docs/v17/functional/procurement/advanced/vendor_costs_report.rst` | RETRIEVED | — | — |

## Domain 10 — Sales

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Sales order lifecycle | `intelligence/v17/functional/SALES.md` | AI_GENERATED | — | — |
| Pricelist and discount | `intelligence/v17/functional/SALES.md` | AI_GENERATED | — | — |
| Sales–purchase–inventory integration | `intelligence/v17/functional/CROSS_MODULE_INTEGRATION.md` | AI_GENERATED | — | — |
| Sales and purchase source reference | `source-code-refs/v17/community/business-logic/SALES_PURCHASE_REFERENCES.md` | RETRIEVED | — | — |
| Official docs — Quotation management overview (toctree) | `official-docs/v17/functional/sales/send_quotations.rst` | RETRIEVED | — | — |
| Official docs — Create quotations and sales orders | `official-docs/v17/functional/sales/send_quotations/create_quotations.rst` | RETRIEVED | — | — |
| Official docs — Quotation templates | `official-docs/v17/functional/sales/send_quotations/quote_template.rst` | RETRIEVED | — | — |
| Official docs — Orders with product variants | `official-docs/v17/functional/sales/send_quotations/orders_and_variants.rst` | RETRIEVED | — | — |
| Official docs — Sales invoicing overview (toctree) | `official-docs/v17/functional/sales/invoicing.rst` | RETRIEVED | — | — |
| Official docs — Invoicing policies | `official-docs/v17/functional/sales/invoicing/invoicing_policy.rst` | RETRIEVED | — | — |
| Official docs — Down payments | `official-docs/v17/functional/sales/invoicing/down_payment.rst` | RETRIEVED | — | — |
| Official docs — Products and prices overview (toctree) | `official-docs/v17/functional/sales/products_prices.rst` | RETRIEVED | — | — |
| Official docs — Sales product management (toctree) | `official-docs/v17/functional/sales/products_prices/products.rst` | RETRIEVED | — | — |
| Official docs — Pricing overview (toctree) | `official-docs/v17/functional/sales/products_prices/prices.rst` | RETRIEVED | — | — |
| Official docs — Pricelists and pricing rules | `official-docs/v17/functional/sales/products_prices/prices/pricing.rst` | RETRIEVED | — | — |
| Official docs — Multi-currency in sales | `official-docs/v17/functional/sales/products_prices/prices/currencies.rst` | RETRIEVED | — | — |
| Official docs — Amazon marketplace connector (toctree) | `official-docs/v17/functional/sales/amazon_connector.rst` | RETRIEVED | — | — |
| Official docs — eBay marketplace connector (toctree) | `official-docs/v17/functional/sales/ebay_connector.rst` | RETRIEVED | — | — |
| Official docs — Quotation deadline | `official-docs/v17/functional/sales/send_quotations/deadline.rst` | RETRIEVED | — | — |
| Official docs — Different invoice and delivery addresses | `official-docs/v17/functional/sales/send_quotations/different_addresses.rst` | RETRIEVED | — | — |
| Official docs — Online payment to confirm orders | `official-docs/v17/functional/sales/send_quotations/get_paid_to_validate.rst` | RETRIEVED | — | — |
| Official docs — Online signature to confirm orders | `official-docs/v17/functional/sales/send_quotations/get_signature_to_validate.rst` | RETRIEVED | — | — |
| Official docs — Optional products | `official-docs/v17/functional/sales/send_quotations/optional_products.rst` | RETRIEVED | — | — |
| Official docs — PDF quote builder | `official-docs/v17/functional/sales/send_quotations/pdf_quote_builder.rst` | RETRIEVED | — | — |
| Official docs — Milestone billing | `official-docs/v17/functional/sales/invoicing/milestone.rst` | RETRIEVED | — | — |
| Official docs — Pro-forma invoices | `official-docs/v17/functional/sales/invoicing/proforma.rst` | RETRIEVED | — | — |
| Official docs — Invoicing based on time and materials | `official-docs/v17/functional/sales/invoicing/time_materials.rst` | RETRIEVED | — | — |
| Official docs — eWallets and gift cards | `official-docs/v17/functional/sales/products_prices/ewallets_giftcards.rst` | RETRIEVED | — | — |
| Official docs — Loyalty programmes and discounts | `official-docs/v17/functional/sales/products_prices/loyalty_discount.rst` | RETRIEVED | — | — |
| Official docs — Returns and refunds | `official-docs/v17/functional/sales/products_prices/returns.rst` | RETRIEVED | — | — |
| Official docs — Import products | `official-docs/v17/functional/sales/products_prices/products/import.rst` | RETRIEVED | — | — |
| Official docs — Product images | `official-docs/v17/functional/sales/products_prices/products/product_images.rst` | RETRIEVED | — | — |
| Official docs — Product variants (sales) | `official-docs/v17/functional/sales/products_prices/products/variants.rst` | RETRIEVED | — | — |
| Official docs — Amazon Fulfillment by Amazon (FBA) | `official-docs/v17/functional/sales/amazon_connector/fba.rst` | RETRIEVED | — | — |
| Official docs — Amazon connector features | `official-docs/v17/functional/sales/amazon_connector/features.rst` | RETRIEVED | — | — |
| Official docs — Amazon order management | `official-docs/v17/functional/sales/amazon_connector/manage.rst` | RETRIEVED | — | — |
| Official docs — Amazon connector setup | `official-docs/v17/functional/sales/amazon_connector/setup.rst` | RETRIEVED | — | — |
| Official docs — eBay listing linking | `official-docs/v17/functional/sales/ebay_connector/linking_listings.rst` | RETRIEVED | — | — |
| Official docs — eBay order management | `official-docs/v17/functional/sales/ebay_connector/manage.rst` | RETRIEVED | — | — |
| Official docs — eBay connector setup | `official-docs/v17/functional/sales/ebay_connector/setup.rst` | RETRIEVED | — | — |
| Official docs — eBay connector troubleshooting | `official-docs/v17/functional/sales/ebay_connector/troubleshooting.rst` | RETRIEVED | — | — |

## Domain 11 — Website and Portal

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Portal access and visibility | `intelligence/v17/architecture/WEBSITE_AND_PORTAL.md` | AI_GENERATED | — | — |
| Website builder | `intelligence/v17/architecture/WEBSITE_AND_PORTAL.md` | AI_GENERATED | — | — |
| eCommerce (Enterprise) | `intelligence/v17/architecture/WEBSITE_AND_PORTAL.md` | AI_GENERATED | — | — |
| Website functional summary (pages, builder, SEO, multi-website, portal) | `intelligence/v17/functional/WEBSITE.md` | AI_GENERATED | — | — |
| Official docs — Website page management | `official-docs/v17/functional/website/pages.rst` | RETRIEVED | — | — |
| Official docs — Website mail groups | `official-docs/v17/functional/website/mail_groups.rst` | RETRIEVED | — | — |
| Official docs — Web design overview (toctree) | `official-docs/v17/functional/website/web_design.rst` | RETRIEVED | — | — |
| Official docs — Building blocks (drag-and-drop editor) | `official-docs/v17/functional/website/web_design/building_blocks.rst` | RETRIEVED | — | — |
| Official docs — Website themes | `official-docs/v17/functional/website/web_design/themes.rst` | RETRIEVED | — | — |
| Official docs — Website configuration overview (toctree) | `official-docs/v17/functional/website/configuration.rst` | RETRIEVED | — | — |
| Official docs — Domain name configuration | `official-docs/v17/functional/website/configuration/domain_names.rst` | RETRIEVED | — | — |
| Official docs — Multi-website setup | `official-docs/v17/functional/website/configuration/multi_website.rst` | RETRIEVED | — | — |
| Official docs — Website translation | `official-docs/v17/functional/website/configuration/translate.rst` | RETRIEVED | — | — |
| Official docs — Website analytics and reporting (toctree) | `official-docs/v17/functional/website/reporting.rst` | RETRIEVED | — | — |
| Official docs — Website analytics | `official-docs/v17/functional/website/reporting/analytics.rst` | RETRIEVED | — | — |
| Official docs — Link tracker | `official-docs/v17/functional/website/reporting/link_tracker.rst` | RETRIEVED | — | — |
| Official docs — Address autocomplete | `official-docs/v17/functional/website/configuration/address_autocomplete.rst` | RETRIEVED | — | — |
| Official docs — Content Delivery Network (CDN) | `official-docs/v17/functional/website/configuration/cdn.rst` | RETRIEVED | — | — |
| Official docs — Cookies bar | `official-docs/v17/functional/website/configuration/cookies_bar.rst` | RETRIEVED | — | — |
| Official docs — Google Search Console | `official-docs/v17/functional/website/configuration/google_search_console.rst` | RETRIEVED | — | — |
| Official docs — Spam protection (reCAPTCHA) | `official-docs/v17/functional/website/configuration/spam_protection.rst` | RETRIEVED | — | — |

## Domain 12 — Testing

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Unit testing framework | `testing-and-qa/UNIT_TESTING.md` | REGISTERED | — | — |
| Tour testing | `testing-and-qa/TOUR_TESTING.md` | REGISTERED | — | — |
| Performance testing | `testing-and-qa/PERFORMANCE_TESTING.md` | REGISTERED | — | — |
| **Testing overview (AI_GENERATED)** | `intelligence/v17/architecture/TESTING.md` | AI_GENERATED | — | — |
| Official documentation | `official-docs/v17/testing/testing.rst` | RETRIEVED | — | — |

## Domain 13 — Performance

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| ORM performance patterns | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| Caching and prefetch | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| Database indexing guidance | `intelligence/v17/architecture/ORM_AND_MODELS.md` | AI_GENERATED | — | — |
| **Performance profiling overview (AI_GENERATED)** | `intelligence/v17/architecture/PERFORMANCE.md` | AI_GENERATED | — | — |
| Official documentation | `official-docs/v17/performance/performance.rst` | RETRIEVED | — | — |

## Domain 14 — Deployment

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Deployment intelligence summary (on-premise, Odoo.sh, upgrade process) | `intelligence/v17/deployment/DEPLOYMENT.md` | AI_GENERATED | — | — |
| Official documentation (on-premise) | `official-docs/v17/deployment/on_premise.rst` | RETRIEVED | — | — |
| Official documentation (hosting) | `official-docs/v17/deployment/hosting.rst` | RETRIEVED | — | — |
| Official documentation (Odoo.sh) | `official-docs/v17/deployment/odoo_sh.rst` | RETRIEVED | — | — |
| Odoo.sh — getting_started (5), create_module, advanced | `official-docs/v17/deployment/odoo_sh/` | RETRIEVED | — | — |
| Official documentation (neutralized DB) | `official-docs/v17/deployment/neutralized_database.rst` | RETRIEVED | — | — |

## Domain 15 — Upgrades

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| **Upgrades overview (AI_GENERATED)** | `intelligence/v17/architecture/UPGRADES.md` | AI_GENERATED | — | — |
| Official documentation (upgrade guide) | `official-docs/v17/upgrades/upgrade.rst` | RETRIEVED | — | — |
| v17 → v18 migration | `odoo/cross-version/VERSION_COMPATIBILITY_MATRIX.md` | REGISTERED | — | — |
| Deprecated APIs and features | `odoo/cross-version/DEPRECATION_TRACKER.md` | REGISTERED | — | — |


## Domain — HR / Human Resources (unnumbered — added Phase 3; outside Domains 1-15; Domain 16 Cross-Module preserved)

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| HR intelligence summary (employees, attendance, time off, recruitment, appraisals, fleet) | `intelligence/v17/functional/HR.md` | AI_GENERATED | — | — |
| Employees (index) | `official-docs/v17/functional/hr/employees.rst` | RETRIEVED | — | — |
| Employees — new employee | `official-docs/v17/functional/hr/employees/new_employee.rst` | RETRIEVED | — | — |
| Employees — departments | `official-docs/v17/functional/hr/employees/departments.rst` | RETRIEVED | — | — |
| Employees — certifications | `official-docs/v17/functional/hr/employees/certifications.rst` | RETRIEVED | — | — |
| Employees — offboarding | `official-docs/v17/functional/hr/employees/offboarding.rst` | RETRIEVED | — | — |
| Employees — retention report | `official-docs/v17/functional/hr/employees/retention_report.rst` | RETRIEVED | — | — |
| Attendances (index) | `official-docs/v17/functional/hr/attendances.rst` | RETRIEVED | — | — |
| Attendances — check in/out | `official-docs/v17/functional/hr/attendances/check_in_check_out.rst` | RETRIEVED | — | — |
| Attendances — hardware | `official-docs/v17/functional/hr/attendances/hardware.rst` | RETRIEVED | — | — |
| Attendances — kiosks | `official-docs/v17/functional/hr/attendances/kiosks.rst` | RETRIEVED | — | — |
| Time Off (index) | `official-docs/v17/functional/hr/time_off.rst` | RETRIEVED | — | — |
| Time Off — allocations | `official-docs/v17/functional/hr/time_off/allocations.rst` | RETRIEVED | — | — |
| Time Off — management | `official-docs/v17/functional/hr/time_off/management.rst` | RETRIEVED | — | — |
| Time Off — my time | `official-docs/v17/functional/hr/time_off/my_time.rst` | RETRIEVED | — | — |
| Time Off — request time off | `official-docs/v17/functional/hr/time_off/request_time_off.rst` | RETRIEVED | — | — |
| Payroll (index + 7 sub-pages) | — | EXCLUDED — Enterprise-only (`hr_payroll`); see DOWNLOAD_FAILURES.md | — | — |
| Recruitment (index) | `official-docs/v17/functional/hr/recruitment.rst` | RETRIEVED | — | — |
| Recruitment — add new applicants | `official-docs/v17/functional/hr/recruitment/add-new-applicants.rst` | RETRIEVED | — | — |
| Recruitment — new job | `official-docs/v17/functional/hr/recruitment/new_job.rst` | RETRIEVED | — | — |
| Recruitment — offer job positions | `official-docs/v17/functional/hr/recruitment/offer_job_positions.rst` | RETRIEVED | — | — |
| Recruitment — recruitment flow | `official-docs/v17/functional/hr/recruitment/recruitment-flow.rst` | RETRIEVED | — | — |
| Recruitment — recruitment analysis | `official-docs/v17/functional/hr/recruitment/recruitment_analysis.rst` | RETRIEVED | — | — |
| Recruitment — refuse applicant | `official-docs/v17/functional/hr/recruitment/refuse_applicant.rst` | RETRIEVED | — | — |
| Recruitment — schedule interviews | `official-docs/v17/functional/hr/recruitment/schedule_interviews.rst` | RETRIEVED | — | — |
| Recruitment — source analysis | `official-docs/v17/functional/hr/recruitment/source_analysis.rst` | RETRIEVED | — | — |
| Recruitment — team performance | `official-docs/v17/functional/hr/recruitment/team_performance.rst` | RETRIEVED | — | — |
| Recruitment — time in stage | `official-docs/v17/functional/hr/recruitment/time_in_stage.rst` | RETRIEVED | — | — |
| Appraisals (index) | `official-docs/v17/functional/hr/appraisals.rst` | RETRIEVED | — | — |
| Appraisals — appraisal analysis | `official-docs/v17/functional/hr/appraisals/appraisal_analysis.rst` | RETRIEVED | — | — |
| Appraisals — goals | `official-docs/v17/functional/hr/appraisals/goals.rst` | RETRIEVED | — | — |
| Appraisals — new appraisals | `official-docs/v17/functional/hr/appraisals/new_appraisals.rst` | RETRIEVED | — | — |
| Appraisals — skills evolution | `official-docs/v17/functional/hr/appraisals/skills_evolution.rst` | RETRIEVED | — | — |
| Referrals (index) | `official-docs/v17/functional/hr/referrals.rst` | RETRIEVED | — | — |
| Referrals — alerts | `official-docs/v17/functional/hr/referrals/alerts.rst` | RETRIEVED | — | — |
| Referrals — points | `official-docs/v17/functional/hr/referrals/points.rst` | RETRIEVED | — | — |
| Referrals — reporting | `official-docs/v17/functional/hr/referrals/reporting.rst` | RETRIEVED | — | — |
| Referrals — rewards | `official-docs/v17/functional/hr/referrals/rewards.rst` | RETRIEVED | — | — |
| Referrals — share jobs | `official-docs/v17/functional/hr/referrals/share_jobs.rst` | RETRIEVED | — | — |
| Fleet (index) | `official-docs/v17/functional/hr/fleet.rst` | RETRIEVED | — | — |
| Fleet — accidents | `official-docs/v17/functional/hr/fleet/accidents.rst` | RETRIEVED | — | — |
| Fleet — models | `official-docs/v17/functional/hr/fleet/models.rst` | RETRIEVED | — | — |
| Fleet — new vehicle | `official-docs/v17/functional/hr/fleet/new_vehicle.rst` | RETRIEVED | — | — |
| Fleet — service | `official-docs/v17/functional/hr/fleet/service.rst` | RETRIEVED | — | — |
| OCA HR module index | `oca/v17/hr/README.md` | RETRIEVED | — | — |

## Domain — Project Management (unnumbered — added Phase 3; outside Domains 1-15; Domain 16 Cross-Module preserved)

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Project intelligence summary (Kanban, tasks, stages, timesheets) | `intelligence/v17/functional/PROJECT.md` | AI_GENERATED | — | — |
| Project (index) | `official-docs/v17/functional/project/project.rst` | RETRIEVED | — | — |
| Project management | `official-docs/v17/functional/project/project_management.rst` | RETRIEVED | — | — |
| Project dashboard | `official-docs/v17/functional/project/project_dashboard.rst` | RETRIEVED | — | — |
| Tasks (index) | `official-docs/v17/functional/project/tasks.rst` | RETRIEVED | — | — |
| Tasks — task creation | `official-docs/v17/functional/project/tasks/task_creation.rst` | RETRIEVED | — | — |
| Tasks — task stages/statuses | `official-docs/v17/functional/project/tasks/task_stages_statuses.rst` | RETRIEVED | — | — |
| Tasks — task dependencies | `official-docs/v17/functional/project/tasks/task_dependencies.rst` | RETRIEVED | — | — |
| Tasks — recurring tasks | `official-docs/v17/functional/project/tasks/recurring_tasks.rst` | RETRIEVED | — | — |
| Tasks — sub-tasks | `official-docs/v17/functional/project/tasks/sub-tasks.rst` | RETRIEVED | — | — |
| OCA Project module index | `oca/v17/project/README.md` | RETRIEVED | — | — |

## Domain 16 — Cross-Module Integration

| Sub-topic | File | Odoo v17 | Odoo v18 | Odoo v19 |
|-----------|------|----------|----------|----------|
| Sales–inventory–manufacturing flow | `intelligence/v17/functional/CROSS_MODULE_INTEGRATION.md` | AI_GENERATED | — | — |
| Accounting integration points | `intelligence/v17/functional/CROSS_MODULE_INTEGRATION.md` | AI_GENERATED | — | — |
| Intercompany transactions | `intelligence/v17/functional/CROSS_MODULE_INTEGRATION.md` | AI_GENERATED | — | — |

---

## OCA Module Index

| Domain | Index file | Status |
|--------|-----------|--------|
| Accounting | `oca/v17/accounting/README.md` | RETRIEVED |
| Inventory | `oca/v17/inventory/README.md` | RETRIEVED |
| Manufacturing | `oca/v17/manufacturing/README.md` | RETRIEVED |
| HR | `oca/v17/hr/README.md` | RETRIEVED |
| Project | `oca/v17/project/README.md` | RETRIEVED |
| All modules | `oca/MODULE_INDEX.md` | RETRIEVED |

---

## Solution Assessment Index

| Domain | Assessment file | Status |
|--------|----------------|--------|
| Framework | `solution-assessment/ASSESSMENT_FRAMEWORK.md` | REGISTERED |
| Accounting | `solution-assessment/by-domain/accounting/README.md` | REGISTERED |
| Inventory | `solution-assessment/by-domain/inventory/README.md` | REGISTERED |
| Manufacturing | `solution-assessment/by-domain/manufacturing/README.md` | REGISTERED |
| HR | `solution-assessment/by-domain/hr/README.md` | REGISTERED |

---

## Lab-Verified Findings (Phase 5, DEC-026)

Reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-13). These are the highest-confidence entries in the OAIS.

| Finding | Domain | File | Status |
|---------|--------|------|--------|
| LAB-ORM-001 — Computed fields (@api.depends, store=True) | ORM | `verified-findings/lab-verified/LAB-ORM-001.md` | LAB_VERIFIED |
| LAB-SEC-001 — ir.rule + ir.model.access security stacking | Security | `verified-findings/lab-verified/LAB-SEC-001.md` | LAB_VERIFIED |
| LAB-ACT-001 — ir.actions.server states + base.automation triggers | Workflow | `verified-findings/lab-verified/LAB-ACT-001.md` | LAB_VERIFIED |
| LAB-HTTP-001 — @http.route + Controller + request LocalProxy | HTTP | `verified-findings/lab-verified/LAB-HTTP-001.md` | LAB_VERIFIED |
| LAB-MOD-001 — Module manifest required keys + fresh install count | Modules | `verified-findings/lab-verified/LAB-MOD-001.md` | LAB_VERIFIED |

---

*Update this file in the same commit as any new OAIS document.*
