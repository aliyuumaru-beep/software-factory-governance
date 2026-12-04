# Source-Code References — Accounting Engine (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Accounting
oais:status: RETRIEVED
oais:source: SRC-001
oais:date: 2026-12-04
-->

**Status:** RETRIEVED — populated from `odoo/odoo@396bbffbbc89b2db11503feac313c30af8913002`
**Odoo Version:** 17
**Edition:** Community
**Repository:** `https://github.com/odoo/odoo` branch `17.0`
**Commit pin:** `396bbffbbc89b2db11503feac313c30af8913002`
**Decision:** DEC-023
**Source register:** SRC-001

> Source-code references record file paths, class names, and method signatures only.
> Do NOT copy source code into this file. SRC-001 (`odoo/odoo@396bbffbbc89b2db11503feac313c30af8913002`) is the upstream reference.

---

## Core files

| File | Purpose |
|------|---------|
| `addons/account/models/account_move.py` | `AccountMove` — journal entries, invoices, credit notes |
| `addons/account/models/account_move_line.py` | `AccountMoveLine` — individual debit/credit lines |
| `addons/account/models/account_journal.py` | `AccountJournal` — journal configuration |
| `addons/account/models/account_payment.py` | `AccountPayment` — payment records |
| `addons/account/models/account_tax.py` | `AccountTax` — tax computation engine |

---

## `AccountMove` (`account_move.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `AccountMove(models.Model)` | 81 | Core journal entry model (`account.move`) |
| `AccountMove.create(vals_list)` | 2527 | Creates journal entry; generates sequence name |
| `AccountMove.write(vals)` | 2544 | Updates; enforces lock dates and state constraints |
| `AccountMove.unlink` | 2644 | Only draft/cancelled entries may be deleted |
| `AccountMove.action_post` | 4281 | Posts (confirms) journal entry; generates sequence, computes taxes |

---

## Notes

- Journal entries flow: Draft → Posted → (optionally) Reversed
- `action_post()` is the key state transition method
- Posted entries are locked; only reversal entries can balance them

