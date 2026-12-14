<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-004,SRC-014
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:date: 2026-12-12
-->

# Odoo 17 — Accounting (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/accounting/ (SRC-004), OCA account-financial-tools index (SRC-014), and framework context (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo Accounting (`account`) is the core financial management module. It implements double-entry bookkeeping: every financial transaction generates at least one debit and one credit journal entry. The module handles accounts receivable, accounts payable, bank reconciliation, taxes, and statutory reporting.

---

## Core concepts

### Chart of Accounts
The chart of accounts is set up during initial configuration and is auto-populated by the **Fiscal Localization Package** matching the company's country. Standard account types: Assets, Liabilities, Equity, Income, Expense. Each account has a code, name, type, and currency.

### Journals
Every financial transaction is recorded in a journal. Key journal types:

| Type | Purpose |
|------|---------|
| Sales | Customer invoices |
| Purchase | Vendor bills |
| Bank | Bank statement entries |
| Cash | Cash transactions |
| Miscellaneous | Manual journal entries |

Each bank account has a dedicated journal created automatically on account setup. Cash journals must be configured manually.

### Journal Entries
Every journal entry contains at least two lines (debit + credit = 0). Lines reference an account, an amount, a partner, and optional analytic accounts.

---

## Invoice lifecycle

**Customer Invoice (Accounts Receivable):**
1. Draft → (create from SO or manually)
2. Confirm → journal entry created; receivable account debited
3. Send to customer
4. Payment registered → reconciliation against receivable
5. Reconciled → invoice marked Paid

**Vendor Bill (Accounts Payable):**
Same flow but payable account credited, payment debits payable.

Invoice fields: Customer/Vendor, Invoice Date, Due Date / Payment Terms, Journal, Currency, Product lines (with Quantity, Price, Taxes).

---

## Taxes

Taxes are configured at `Accounting → Configuration → Taxes`. Key attributes:

| Attribute | Purpose |
|-----------|---------|
| Tax name | Label |
| Tax type | Sales / Purchase |
| Tax computation | Fixed, Percentage of price, Percentage of price incl. tax, Group of taxes |
| Tax account | Account used to post tax amounts |
| Tax group | For reporting grouping |

Default taxes are set at product level and on the company. Fiscal Localization Package pre-configures country taxes. Use Fiscal Positions (`account.fiscal.position`) to remap taxes and accounts for specific partners/countries.

---

## Bank and cash management

- Bank synchronization: automatic import of bank statements via open banking APIs.
- Manual import: OFX, QIF, CAMT, CSV.
- Reconciliation: matches bank statement lines to journal entries or creates new entries.
- Outstanding credits widget on invoices shows available payments/credits for quick reconciliation.

---

## Payments

Payment types: Customer Payment (receipt), Vendor Payment (disbursement), Internal Transfer.

Payment methods: `account.payment.method` — Manual, SEPA, Checks, etc.

Payment terms (`account.payment.term`): define instalment schedules (e.g. 30% on invoice, 70% 30 days). Applied automatically from partner or invoice.

---

## Reporting

Standard financial reports available in all localizations:

| Report | Purpose |
|--------|---------|
| Balance Sheet | Assets vs Liabilities + Equity at a date |
| Profit & Loss | Revenue vs Expenses for a period |
| Executive Summary | KPIs for management |
| General Ledger | All journal entries detail |
| Aged Receivable | Outstanding customer balances by age bracket |
| Aged Payable | Outstanding vendor balances by age bracket |
| Cash Flow Statement | Cash inflows and outflows |
| Tax Report | Tax liability by period |
| Audit Trail | Full accounting audit trail |

Reports support PDF and XLSX export and period comparison.

---

## Fiscal periods

`account.fiscal.year`: defines start/end dates used for automatic period-based reports. Tax Return Periodicity sets the frequency of VAT/GST returns.

---

## Multi-company and multi-currency

- Each company has its own Chart of Accounts and can use a separate currency.
- Multi-currency: exchange rate differences are posted to dedicated gain/loss accounts.
- Intercompany invoicing: Odoo auto-generates vendor bills in the other company.

---

## OCA extensions (SRC-014)

OCA `account-financial-tools 17.0` adds 16 modules including: `account_move_line_search_extension`, `account_fiscal_year`, `account_journal_lock_date`, `account_move_budget`, `account_partner_required`, `account_sequence_option`. Useful for fiscal year management, journal locking, budget tracking.

---

## SF Project Guidance

- Always configure the Fiscal Localization Package on first setup before creating transactions.
- Use Fiscal Positions for multi-country tax mapping rather than manually overriding taxes per invoice.
- Lock journal entries (`Journal Lock Date`) after period close to prevent accidental edits.
- For multi-company setups, enable `account_intercompany_transactions` to auto-generate intercompany entries.
- Analytic Accounting (`account.analytic.line`) must be enabled in settings for cost centre tracking.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-14 (oais_lab, Odoo 17.0):

- **CLAIM-A**: `account.move` present; move_type: entry, out_invoice, out_refund, in_invoice, in_refund
- **CLAIM-B**: `account.account` present; account_type field confirmed
- **CLAIM-C**: 8 journals; types: bank, cash, general, purchase, sale

See `verified-findings/lab-verified/LAB-ACC-002.md`.

## Sources

- SRC-004: `official-docs/v17/functional/accounting/` (7 RST files: bank, customer_invoices, get_started, payments, reporting, taxes, vendor_bills)
- SRC-014: `oca/v17/accounting/README.md` — OCA account-financial-tools module index
- SRC-002: `official-docs/v17/architecture/` — framework context
