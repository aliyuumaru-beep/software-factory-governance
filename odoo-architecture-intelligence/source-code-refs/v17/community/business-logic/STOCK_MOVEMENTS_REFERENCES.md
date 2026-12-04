# Source-Code References — Stock Movements (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Inventory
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
| `addons/stock/models/stock_move.py` | `StockMove` — individual stock move |
| `addons/stock/models/stock_move_line.py` | `StockMoveLine` — detailed move with lot/serial |
| `addons/stock/models/stock_quant.py` | `StockQuant` — real-time stock level per location |
| `addons/stock/models/stock_picking.py` | `StockPicking` — grouped transfer (delivery/receipt) |
| `addons/stock/models/stock_warehouse.py` | `StockWarehouse` — routes and push/pull rules |

---

## `StockMove` (`stock_move.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `StockMove(models.Model)` | 20 | `stock.move` model — one product's movement |
| `StockMove.create(vals_list)` | 629 | Creates move; normalises UoM |
| `StockMove.write(vals)` | 644 | Updates; propagates demand changes |
| `StockMove._action_confirm(merge=True)` | 1376 | Confirms move; optionally merges similar |
| `StockMove._action_assign(force_qty=False)` | 1670 | Reserves stock quants |
| `StockMove._action_cancel` | 1814 | Cancels move; unreserves quants |
| `StockMove._do_unreserve` | 811 | Removes all reservations |

---

## `StockQuant` (`stock_quant.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `StockQuant(models.Model)` | 21 | `stock.quant` — quantity on hand per location/lot |
| `StockQuant.create(vals_list)` | 258 | Creates or merges quant |
| `StockQuant.write(vals)` | 364 | Updates quant quantity |
| `StockQuant.action_apply_inventory` | 445 | Applies physical inventory count |

---

## Notes

- Stock moves are grouped in `stock.picking` (transfer) records.
- `StockQuant` reflects real on-hand stock; `StockMove` represents planned/done movements.
- Reservation (`_action_assign`) links quants to moves via `stock.move.line`.

