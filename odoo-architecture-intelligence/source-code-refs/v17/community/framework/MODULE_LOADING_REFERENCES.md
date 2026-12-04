# Source-Code References — Module Loading (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: ORM and Framework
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
| `odoo/addons/base/models/ir_module.py` | `Module(models.Model)` — module lifecycle management |
| `odoo/modules/loading.py` | Low-level module load sequence (not a model file) |
| `odoo/addons/base/models/ir_model.py` | `IrModel`, `IrModelData` — data loading and XML ID registry |

---

## `ir_module.py` — `Module` model

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `ModuleCategory(models.Model)` | 80 | Module categories |
| `Module(models.Model)` | 160 | Main module model (`ir.module.module`) |
| `Module.get_module_info(cls, name)` | 169 | Reads `__manifest__.py` |
| `Module._get_modules_to_load_domain` | 359 | Returns domain for loadable modules |
| `Module.check_external_dependencies(cls, name, newstate)` | 364 | Checks pip/bin dependencies |
| `Module.button_install` | 412 | Marks module for installation |
| `Module.button_immediate_install` | 473 | Installs immediately (triggers upgrade) |
| `Module.module_uninstall` | 497 | Removes module and its data |

---

## `ir_model.py` — `IrModelData`

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `IrModelData(models.Model)` | 2140 | XML ID registry — links `module.xml_id` to record IDs |
| `IrModelData.check_object_reference(module, xml_id)` | 2233 | Resolves `module.xml_id` → (model, id) |

