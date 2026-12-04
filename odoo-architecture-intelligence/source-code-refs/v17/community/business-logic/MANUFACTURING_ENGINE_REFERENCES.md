# Source-Code References — Manufacturing Engine (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Manufacturing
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
| `addons/mrp/models/mrp_production.py` | `MrpProduction` — manufacturing orders |
| `addons/mrp/models/mrp_bom.py` | `MrpBom` / `MrpBomLine` — bill of materials |
| `addons/mrp/models/mrp_workorder.py` | `MrpWorkorder` — work orders and routing steps |
| `addons/mrp/models/mrp_workcenter.py` | `MrpWorkcenter` — workcenters (machines/teams) |
| `addons/mrp/models/mrp_routing.py` | `MrpRoutingWorkcenter` — operations in routing |

---

## `MrpProduction` (`mrp_production.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `MrpProduction(models.Model)` | 24 | Core MO model (`mrp.production`) |
| `MrpProduction.write(vals)` | 846 | Updates MO; handles state transitions |
| `MrpProduction.create(vals_list)` | 915 | Creates MO; generates name sequence |
| `MrpProduction.unlink` | 950 | Only draft/cancelled MOs may be deleted |
| `MrpProduction.action_confirm` | 1416 | Confirms MO; triggers stock reservations |
| `MrpProduction.action_assign` | 1497 | Reserves components from stock |
| `MrpProduction.button_plan` | 1502 | Plans work orders on workcenter calendar |

---

## State flow

`draft` → `confirmed` → `progress` → `to_close` → `done` (or `cancel`)

