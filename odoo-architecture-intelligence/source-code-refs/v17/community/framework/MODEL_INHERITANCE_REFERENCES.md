# Source-Code References — Model Inheritance (Odoo 17 Community)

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
| `odoo/models.py` | `_inherit`, `_inherits`, `_name` attributes on BaseModel |
| `odoo/addons/base/models/ir_model.py` | `ModelInherit` model (line 1368) records inheritance graph in DB |

---

## Inheritance attributes on `BaseModel` (`odoo/models.py`)

| Attribute | Line | Meaning |
|-----------|------|---------|
| `_name = None` | 557 | Model's technical name in dot-notation (e.g. `account.move`) |
| `_inherit = ()` | 562 | Parent model(s) to extend or copy |
| `_inherits = frozendict()` | 572 | Delegation inheritance: `{'parent.model': 'fk_field_id'}` |

---

## Inheritance patterns

| Pattern | `_inherit` | `_name` | Effect |
|---------|-----------|---------|--------|
| **Classical (extension)** | `_inherit = 'existing.model'` | absent (or same) | Extends model in-place for all modules |
| **Prototype (copy)** | `_inherit = 'existing.model'` | `_name = 'new.model'` | New model starts from parent's fields |
| **Delegation** | `_inherits = {'parent': 'field_id'}` | `_name = 'new.model'` | Fields stored in parent table via FK |

---

## `ir_model.py` — inheritance tracking

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `ModelInherit(models.Model)` | 1368 | Records `_inherit` relationships in `ir.model.inherit` table |

