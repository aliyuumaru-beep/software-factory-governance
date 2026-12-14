<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-011
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-SAL-002 — Sales: sale.order states, order lines, pricelist

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

Odoo 17 Sales uses `sale.order` with 4 states (draft → sent → sale → cancel). `sale.order.line` carries a `product_id` Many2one field. `product.pricelist` exists as the pricelist model for pricing rules.

## Evidence

```
CLAIM-A: sale.order model: sale.order
CLAIM-A: state field values: ['draft', 'sent', 'sale', 'cancel']
CLAIM-B: sale.order.line model: sale.order.line
CLAIM-B: product_id field present: True
CLAIM-C: product.pricelist model: product.pricelist
DONE
```

## Lab Details

- Instance: oais_lab (isolated, no client data; modules installed: base, account, stock, sale)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: `odoo-bin shell --no-http` (heredoc, tee'd)
- Log file: /tmp/oais_lab_20261214_sales.log
- SHA-256: 7c287f560b4945ed61b450da00f967771a41ce01ec1c9d64c875e7314b573fbc
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-011 — `official-docs/v17/functional/sales/` (odoo/documentation@fbf3e3a6)
