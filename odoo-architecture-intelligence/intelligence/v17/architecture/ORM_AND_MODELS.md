<!--
oais:version: 17
oais:edition: Community
oais:domain: Architecture
oais:status: AI_GENERATED
oais:source: SRC-002
oais:date: 2026-12-12
oais:lab_verified: true
oais:lab_date: 2026-12-13
-->

# Odoo 17 — ORM and Models

**Status:** AI_GENERATED — derived from official-docs/v17/architecture/orm.rst (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo's ORM layer provides an Active Record style interface over PostgreSQL. All business data is accessed through `models.Model` subclasses; direct SQL is reserved for edge cases. The ORM manages field access, caching, prefetching, security rules, and computed field dependency tracking automatically.

---

## Model types

| Class | `_abstract` | `_auto` | `_transient` | Purpose |
|-------|------------|---------|-------------|---------|
| `models.Model` | False | True | False | Standard persistent model (table created) |
| `models.AbstractModel` | True | False | False | Mixin base; no table; inherited by concrete models |
| `models.TransientModel` | False | True | True | Temporary records (wizards); auto-vacuumed by `_transient_vacuum` |

Key `BaseModel` class attributes:

| Attribute | Purpose |
|-----------|---------|
| `_name` | Technical model name (e.g. `sale.order`) |
| `_description` | Human-readable model label |
| `_inherit` | Name(s) of model(s) to extend |
| `_inherits` | Delegation inheritance (`{'res.partner': 'partner_id'}`) |
| `_rec_name` | Field used as display name (default: `name`) |
| `_order` | Default sort field (e.g. `'date desc, id desc'`) |
| `_table` | Override PostgreSQL table name |
| `_sql_constraints` | List of `(name, sql_expression, message)` tuples |
| `_parent_store` | Enable nested-set tree; requires `parent_path` field with `index=True` |
| `_check_company_auto` | Auto-verify `company_id` consistency on `_check_company` fields |

---

## Field types

### Basic fields
`Boolean`, `Char`, `Float`, `Integer`

### Advanced fields
`Binary`, `Html`, `Image`, `Monetary`, `Selection`, `Text`

### Date/Datetime
- Stored as UTC in PostgreSQL (`timestamp without timezone`).
- Never compare date string to datetime string.
- Use `fields.Date.to_date()` / `fields.Datetime.to_datetime()` for conversion.
- Use `fields.Date.context_today(self)` for user-timezone-aware "today".

### Relational fields
- `Many2one` — FK to another model; always returns a singleton recordset or empty.
- `One2many` — inverse of a `Many2one`; always returns a recordset.
- `Many2many` — junction table relation; always returns a recordset.
- `Command` — static methods (`create`, `update`, `delete`, `link`, `unlink`, `set`) for writing relational field values.
- `Reference`, `Many2oneReference` — polymorphic relations.

### Computed fields
```python
total = fields.Float(compute='_compute_total', store=True)

@api.depends('value', 'tax')
def _compute_total(self):
    for record in self:
        record.total = record.value + record.value * record.tax
```
- `store=False` (default) — computed on every read; not searchable by default.
- `store=True` — stored in DB; automatically recomputed when dependencies change.
- `search='_search_method'` — enables domain search on a computed field.
- `inverse='_inverse_method'` — makes a computed field writable.

### Related fields
Proxy fields: `nickname = fields.Char(related='user_id.partner_id.name', store=True)`. Readonly by default; not stored by default; auto-recomputed when chain changes. Cannot chain `Many2many` or `One2many` through `One2many`/`Many2many`.

### Automatic fields
- `id` — primary key
- `display_name` — computed from `_rec_name`
- `create_date`, `create_uid`, `write_date`, `write_uid` — set by `_log_access`

### Reserved field names
| Field | Type | Behaviour |
|-------|------|-----------|
| `name` | Char | Default `_rec_name` |
| `active` | Boolean | Archive/unarchive; `False` → invisible in most searches |
| `state` | Selection | Lifecycle stage; drives `states=` visibility on fields |
| `parent_id` | Many2one | Tree structure; enables `child_of`/`parent_of` domain operators |
| `parent_path` | Char | Nested-set path; requires `index=True` |
| `company_id` | Many2one (res.company) | Multi-company record ownership |

---

## Recordsets

All ORM operations act on recordsets — ordered collections of records of the same model. `self` in model methods is always a recordset (may be empty, singleton, or multi-record).

```python
for record in self:   # iterates singletons
    record.name       # field access on singleton
sum(self.mapped('qty'))  # mapped() for non-relational field aggregation
```

Relational field access always returns a recordset (empty set if unset).

---

## Environment (`self.env`)

| Property/Method | Purpose |
|----------------|---------|
| `env.uid` | Current user ID |
| `env.user` | Current user recordset |
| `env.cr` | PostgreSQL cursor |
| `env.company`, `env.companies` | Active company/companies |
| `env.ref('module.xml_id')` | Lookup by XML ID |
| `env['model.name']` | Empty recordset for another model |
| `env.is_superuser()` | True if running as superuser |

Environment modifiers: `sudo()`, `with_user(uid)`, `with_company(company_id)`, `with_context(**ctx)`, `with_env(env)`.

---

## Common ORM methods

### Create / Update
- `Model.create({'field': value})` — returns new record; use `@api.model_create_multi` for batch
- `record.write({'field': value})` — in-place update on recordset
- `record.copy()` — duplicate with defaults
- `Model.default_get(fields_list)` — get default values

### Search / Read
- `Model.search(domain, limit, offset, order)` — returns recordset
- `Model.search_count(domain)` — integer
- `Model.browse(ids)` — recordset from known IDs (no security check)
- `Model.read(fields)` — dict list (bypasses Python compute logic for stored fields)
- `Model.search_fetch(domain, fields)` — search + populate cache in one call
- `Model._read_group(domain, groupby, aggregates)` — grouping aggregation
- `Model.name_search(name, domain, operator, limit)` — used by Many2one dropdowns

---

## Search domains

Domain: list of `(field_name, operator, value)` triples combined with `'&'` (default), `'|'`, `'!'` prefix operators.

| Operator | Meaning |
|----------|---------|
| `=`, `!=`, `>`, `>=`, `<`, `<=` | Standard comparisons |
| `=like`, `like`, `ilike`, `not like`, `not ilike` | Pattern matching |
| `in`, `not in` | Membership in list |
| `child_of`, `parent_of` | Tree traversal (requires `parent_path`) |
| `=?` | Passes if value is `None`/`False`, otherwise acts like `=` |
| `any`, `not any` | Sub-domain on relational field |

---

## Record cache and prefetching

The ORM maintains a per-request cache. First field access reads from DB; subsequent accesses use cache. When iterating a large recordset, Odoo prefetches all simple stored fields in a single query. Secondary (relational) prefetching follows: accessing `partner.country_id.name` for 1000 partners issues two queries total.

For explicit cache population: `Model.search_fetch(domain, fields)` and `Model.fetch(fields)`.

---

## SQL execution

```python
self.env['model'].flush_model(['partner_id'])   # flush before raw SQL
self.env.cr.execute(SQL("SELECT id FROM model WHERE partner_id IN %s", ids))
self.env['model'].invalidate_model(['state'])   # invalidate after UPDATE/DELETE
records.modified(['state'])                      # notify framework of changes
```

Use `odoo.tools.SQL` builder instead of string concatenation. Never interpolate user input into SQL strings.

---

## Method decorators

| Decorator | Purpose |
|-----------|---------|
| `@api.depends(*fields)` | Declares computed field dependencies |
| `@api.depends_context(*keys)` | Re-compute when context key changes |
| `@api.constrains(*fields)` | Validation called after write |
| `@api.onchange(*fields)` | UI-only reactive handler (not called on direct write) |
| `@api.model` | Method does not operate on a recordset (class-level) |
| `@api.model_create_multi` | Batch create; receives list of dicts |
| `@api.ondelete(at_uninstall=False)` | Pre-delete hook |
| `@api.returns('self', ...)` | Declares return type for `sudo()` chaining |
| `@api.autovacuum` | Scheduled cleanup; called by vacuum cron |

---

## SF Project Guidance

- Prefer `search_fetch` over `search` + field access loop for large datasets.
- Always use `@api.model_create_multi` for performance when overriding `create`.
- `self.env.cr.execute` requires explicit `flush_model` before and `invalidate_model` after any `UPDATE`/`DELETE`.
- Use `active` field + `action_archive`/`action_unarchive` rather than a custom boolean for record activation.
- For tree-structured models (e.g. cost centre hierarchy), set `_parent_store = True` and declare `parent_path = fields.Char(index=True)`.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-13 (oais_lab, Odoo 17.0):

- **LAB-ORM-001**: `res.partner` has 29 computed fields (`@api.depends`); 10 have `store=True` (persisted)
- **LAB-003**: `ValidationError` importable from `odoo.exceptions` — OK
- **LAB-009**: `AccessError` importable from `odoo.exceptions` — OK
- **LAB-004**: `search()` returns a recordset of the model's own class (type=res.partner, len=2)
- **LAB-005**: `browse(1)` returns record with correct data (name='My Company')
- **LAB-014**: All relational field types importable from `odoo.fields` — OK

See `verified-findings/lab-verified/LAB-ORM-001.md`.

## Sources

- SRC-002: `official-docs/v17/architecture/orm.rst` — full ORM API reference
