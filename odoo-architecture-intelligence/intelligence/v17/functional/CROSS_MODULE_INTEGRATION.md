<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-004,SRC-008,SRC-009,SRC-010,SRC-011,SRC-019,SRC-020,SRC-012
oais:lab_verified: false
oais:lab_date: 2026-12-13
oais:date: 2026-12-12
-->

# Odoo 17 — Cross-Module Integration

**Status:** AI_GENERATED — synthesis across all OAIS functional and architecture domains (SRC-002, SRC-004, SRC-008–SRC-012, SRC-019, SRC-020). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

This document synthesises the integration points between Odoo 17 Community modules. No single official RST covers this topic; it is derived from the complete set of OAIS sources across all 16 domains. Cross-module integration is the primary risk area in Odoo ERP implementations — misconfigured integrations are the most common source of data inconsistency, duplicate journal entries, and workflow deadlocks.

---

## Core integration architecture

All Odoo modules share:
- A single PostgreSQL database per company (or multi-company instance).
- A common ORM layer (`odoo.models`) — every model is accessible from every other module.
- A single environment (`self.env`) per request — all models are addressable via `self.env['model.name']`.
- Shared identity: `res.partner` (contacts), `res.company` (companies), `res.users` (users), `product.product` / `product.template` (products).

This shared identity means changes to a contact or product propagate automatically across all modules that reference it.

---

## Key integration chains

### Order-to-Cash (Sales → Inventory → Accounting)

```
SO confirmed
  → Delivery Order created (stock.picking type=OUT)
  → Delivery validated
    → Stock moves posted (product.type=storable)
    → Inventory valuation entry (if perpetual valuation)
  → Invoice created (from SO or delivery)
    → Invoice confirmed
      → Journal entry: DR Receivable / CR Revenue + Tax
  → Payment registered
    → Journal entry: DR Bank / CR Receivable
  → Reconciled → Invoice marked Paid
```

**Integration keys:** SO `invoice_policy` controls when invoice is creatable (ordered vs delivered). `product.type` controls whether stock moves are created. `product.invoice_policy` on the product overrides the sale module default.

### Procure-to-Pay (Purchase → Inventory → Accounting)

```
PO confirmed
  → Receipt created (stock.picking type=IN)
  → Receipt validated
    → Stock moves: product enters Internal location
    → Inventory valuation entry (if perpetual)
  → Bill created (from PO or receipt)
    → Bill confirmed
      → Journal entry: DR Stock Input / CR Payable + Tax
  → Payment → DR Payable / CR Bank → Reconciled
```

**Integration key:** `purchase.order.line.product_qty` vs `stock.move.quantity_done` determines whether three-way match warnings trigger.

### Manufacture (Manufacturing → Inventory → Accounting)

```
MO confirmed → Components reserved
  → Production (Work Orders if operations defined)
  → Mark Done
    → Component stock moves: Internal → Production (consumption)
    → Finished goods stock move: Production → Internal (receipt)
    → Valuation: component cost → WIP → finished goods cost
```

**Integration key:** BoM component availability in `stock.quant` determines if reservation succeeds. If perpetual AVCO costing: each consumption updates the finished product's average cost.

### HR → Payroll (Community caveat: Payroll is Enterprise-only)

In Community: `hr.employee` exists but payroll journal entries require `hr_payroll` (Enterprise). OCA payroll localisations (e.g. `l10n_ng_payroll`) can fill this gap in Community.

Attendance → Timesheets → Project: `hr.attendance` records → `account.analytic.line` (Timesheets) → `project.task` time tracking → invoiceable timesheets (if Sales `invoice_policy` = timesheets).

---

## Shared models and what they affect

| Model | Used by |
|-------|---------|
| `res.partner` | Sales (customer), Purchase (vendor), Accounting (AR/AP), HR (employee address), Website (portal access) |
| `product.template` / `product.product` | Sales lines, Purchase lines, BOM components, Inventory moves, Accounting valuation, Website shop |
| `account.move` | All financial documents (invoices, bills, payments, journal entries, inventory valuation) |
| `stock.move` | Inventory, Manufacturing (component consumption, FG receipt), Subcontracting |
| `account.analytic.account` | Projects, Timesheets, Sales (margins), Manufacturing (cost centres), Accounting (analytic reports) |
| `mail.message` | Chatter on every model — shared audit trail |
| `ir.rule` / `res.groups` | Security across all modules |

---

## Multi-company integration

Multi-company (`res.company`) adds record isolation: most models have a `company_id` field. `ir.rule` global rules enforce that users only see records of their current company. Intercompany transactions require `account_intercompany_transactions` or manual journal entries between company books.

---

## Common integration pitfalls

| Pitfall | Root cause | Prevention |
|---------|-----------|------------|
| Duplicate journal entries | Receipt validated twice, or BoM consumption misconfigured | Use `stock_no_negative` (OCA); validate receipts once |
| Invoice not auto-created | `invoice_policy` = `on_delivery` but delivery not fully validated | Check `sale.order.delivery_status` = `full` before expecting invoiceable state |
| Component shortage blocks MO | Reordering rules not configured; MTO not activated | Configure reordering rules for all BOM components |
| Tax discrepancy | Fiscal position remap not applied to partner | Assign Fiscal Position on partner; verify at SO creation |
| Analytic account not propagated | Analytic distribution not set on SO or PO | Set analytic account at product category or SO/PO line level |
| Portal user sees wrong company | Multi-website + multi-company not aligned | Match `website.company_id` to the correct company |

---

## Integration testing checklist (SF governance requirement)

Before any module involving cross-module flows goes to production:

1. **Order-to-Cash**: create SO → deliver → invoice → pay → verify GL entries.
2. **Procure-to-Pay**: create PO → receive → bill → pay → verify GL entries.
3. **MO cycle**: create MO → consume components → complete → verify valuation entries.
4. **Multi-company (if applicable)**: confirm records are isolated; intercompany PO/SO works.
5. **Role matrix**: confirm each role can only do what their group permits (see `feedback_role_matrix_before_shipping.md`).

---

## Sources

- SRC-002: `official-docs/v17/architecture/` — ORM, security, actions (framework mechanics)
- SRC-004: `official-docs/v17/functional/accounting/` — journal entry patterns
- SRC-008: `official-docs/v17/functional/inventory/` — stock move architecture
- SRC-009: `official-docs/v17/functional/manufacturing/` — MO-inventory integration
## Lab Evidence

Not lab-verified in Phase 5 — cross-module integration requires multiple functional modules (`account`, `stock`, `mrp`, `sale`, `purchase`, `hr`, `project`, `website`). Deferred to Phase 5b or Phase 6.

## Sources

- SRC-010: `official-docs/v17/functional/procurement/` — PO-receipt-bill chain
- SRC-011: `official-docs/v17/functional/sales/` — SO-delivery-invoice chain
- SRC-019: `official-docs/v17/functional/hr/` — attendance-timesheets-project integration
- SRC-020: `official-docs/v17/functional/project/` — project-timesheets-invoicing
- SRC-012: `official-docs/v17/functional/website/` — portal multi-company
