<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-004
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-ACC-002 — Accounting: account.move, account.account, journal types

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

Odoo 17 Accounting uses `account.move` as the central journal entry model with a `move_type` field distinguishing invoices, refunds and entries. `account.account` carries an `account_type` field for chart-of-accounts classification. A fresh install creates 8 journals covering 5 types: bank, cash, general, purchase, sale.

## Evidence

```
CLAIM-A: account.move model: account.move
CLAIM-A: move_type field: ['entry', 'out_invoice', 'out_refund', 'in_invoice', 'in_refund']
CLAIM-B: account.account model: account.account
CLAIM-B: account_type field present: True
CLAIM-C: account.journal count in fresh install: 8
CLAIM-C: journal types: ['bank', 'cash', 'general', 'purchase', 'sale']
DONE
```

## Lab Details

- Instance: oais_lab (isolated, no client data; modules installed: base, base_automation, account)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: `odoo-bin shell --no-http` (heredoc, tee'd)
- Log file: /tmp/oais_lab_20261214_accounting.log
- SHA-256: 18ce70492aa4025f7160f1410b74c393697900400715a21ba5d820e2e41a87ad
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-004 — `official-docs/v17/functional/accounting/` (odoo/documentation@fbf3e3a6)
