<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-008
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-INV-002 — Inventory: stock.move states, warehouse, stock.quant

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

Odoo 17 Inventory uses `stock.move` as the core movement model with 7 states (draft → waiting → confirmed → partially_available → assigned → done → cancel). A fresh install creates 1 default warehouse named after the company. `stock.quant` tracks on-hand quantities with a `quantity` field.

## Evidence

```
CLAIM-A: stock.move model: stock.move
CLAIM-A: state field values: ['draft', 'waiting', 'confirmed', 'partially_available', 'assigned', 'done', 'cancel']
CLAIM-B: warehouses in fresh install: 1
CLAIM-B: first warehouse name: My Company
CLAIM-C: stock.quant model: stock.quant
CLAIM-C: quantity field present: True
DONE
```

## Lab Details

- Instance: oais_lab (isolated, no client data; modules installed: base, account, stock)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: `odoo-bin shell --no-http` (heredoc, tee'd)
- Log file: /tmp/oais_lab_20261214_inventory.log
- SHA-256: 377ef044c647900c0839fd63fafc63dd73cb4c39c32f4cccb3596b5eeba5d5ed
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-008 — `official-docs/v17/functional/inventory/` (odoo/documentation@fbf3e3a6)
