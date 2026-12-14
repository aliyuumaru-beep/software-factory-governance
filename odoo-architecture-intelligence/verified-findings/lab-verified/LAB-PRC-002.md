<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-010
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-PRC-002 — Procurement: purchase.order states and order lines

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

Odoo 17 Purchase uses `purchase.order` with 6 states (draft → sent → to approve → purchase → done → cancel). `purchase.order.line` carries a `product_id` Many2one field.

## Evidence

```
CLAIM-A: purchase.order model: purchase.order
CLAIM-A: state field values: ['draft', 'sent', 'to approve', 'purchase', 'done', 'cancel']
CLAIM-B: purchase.order.line: purchase.order.line
CLAIM-B: product_id present: True
DONE
```

## Lab Details

- Instance: oais_lab (isolated, no client data; modules installed: base, account, stock, sale, purchase)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: `odoo-bin shell --no-http` (heredoc, tee'd)
- Log file: /tmp/oais_lab_20261214_procurement.log
- SHA-256: a6e3d8e7feca777b8981ab24068b1eb4dc119c782f4c4fc93119277850bbfbc7
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-010 — `official-docs/v17/functional/procurement/` (odoo/documentation@fbf3e3a6)
