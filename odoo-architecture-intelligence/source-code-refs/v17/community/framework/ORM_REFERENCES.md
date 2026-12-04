# Source-Code References — ORM and Models (Odoo 17 Community)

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
| `odoo/models.py` | BaseModel, Model, AbstractModel, TransientModel — all ORM logic |
| `odoo/api.py` | @api decorators (depends, constrains, onchange, model, etc.) |
| `odoo/fields.py` | All field types including v17-new Properties and Command |

---

## `odoo/models.py` — class hierarchy

| Class | Line | Purpose |
|-------|------|---------|
| `MetaModel(api.Meta)` | 193 | Metaclass; registers model in the registry |
| `BaseModel(metaclass=MetaModel)` | 504 | Root ORM class; all models inherit from this |
| `Model(AbstractModel)` | 7169 | Standard persistent model (uses DB table) |
| `TransientModel(Model)` | 7185 | Transient model (auto-cleaned from table) |

---

## `BaseModel` — key methods

| Method | Line | Signature |
|--------|------|-----------|
| `default_get` | 1471 | `def default_get(self, fields_list)` |
| `search_count` | 1605 | `def search_count(self, domain, limit=None)` |
| `search` | 1623 | `def search(self, domain, offset=0, limit=None, order=None)` |
| `search_fetch` *(v17 new)* | 1644 | `def search_fetch(self, domain, field_names, offset=0, limit=None, order=None)` |
| `name_get` | 1694 | `def name_get(self)` |
| `read_group` | 2699 | `def read_group(self, domain, fields, groupby, offset=0, limit=None, orderby=False, lazy=True)` |
| `fields_get` | 3460 | `def fields_get(self, allfields=None, attributes=None)` |
| `read` | 3580 | `def read(self, fields=None, load='_classic_read')` |
| `unlink` | 4233 | `def unlink(self)` |
| `write` | 4334 | `def write(self, vals)` |
| `create` *(v17: list)* | 4579 | `def create(self, vals_list)` |
| `_search` | 5433 | `def _search(self, domain, offset=0, limit=None, order=None, access_rights_uid=None)` |
| `copy` | 5606 | `def copy(self, default=None)` |
| `search_read` | 5783 | `def search_read(self, domain=None, fields=None, offset=0, limit=None, order=None)` |
| `browse` | 5865 | `def browse(self, ids=None)` |
| `ensure_one` | 5907 | `def ensure_one(self)` |
| `with_env` | 5921 | `def with_env(self, env)` |
| `sudo` | 5932 | `def sudo(self, flag=True)` |
| `with_user` | 5961 | `def with_user(self, user)` |
| `with_company` | 5973 | `def with_company(self, company)` |
| `with_context` | 6008 | `def with_context(self, *args, **kwargs)` |
| `mapped` | 6126 | `def mapped(self, func)` |
| `filtered` | 6165 | `def filtered(self, func)` |
| `sorted` | 6340 | `def sorted(self, key=None, reverse=False)` |

---

## `odoo/api.py` — decorators

| Decorator | Line | Purpose |
|-----------|------|---------|
| `@api.constrains(*args)` | 100 | Record validation |
| `@api.ondelete(at_uninstall=)` | 138 | Pre-delete logic |
| `@api.onchange(*args)` | 197 | UI field change callbacks |
| `@api.depends(*args)` | 246 | Computed field dependency |
| `@api.depends_context(*args)` | 271 | Context-dependent computed field |
| `@api.model` | 369 | Class-level (no recordset) |
| `@api.model_create_single` | 413 | create() receives single dict |
| `@api.model_create_multi` | 434 | create() receives list (v17 default) |

---

## `odoo/fields.py` — field types

| Field Type | Note |
|-----------|------|
| `Boolean`, `Integer`, `Float`, `Monetary` | Scalar fields |
| `Char`, `Text`, `Html` | String fields |
| `Date`, `Datetime` | Temporal fields |
| `Selection` | Enum field |
| `Many2one`, `One2many`, `Many2many` | Relational fields |
| `Binary`, `Image` | Binary fields |
| `Reference` | Dynamic relational field |
| `Properties` *(v17 new)* | Line 3333 — per-record configurable properties |
| `Command` *(v17 new)* | Line 4103 — x2many write operations enum |

