# Source-Code References — Security Enforcement (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Security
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
| `odoo/addons/base/models/ir_model.py` | `IrModelAccess(models.Model)` at line 1981 — group-based ACL |
| `odoo/addons/base/models/ir_rule.py` | `IrRule(models.Model)` at line 12 — domain-based record rules |

---

## `IrModelAccess` (`ir_model.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `IrModelAccess(models.Model)` | 1981 | `ir.model.access` table — group → model → CRUD permissions |
| `IrModelAccess.check(model, mode, raise_exception)` | 2048 | Called on every ORM operation to enforce access; raises `AccessError` |

---

## `IrRule` (`ir_rule.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `IrRule(models.Model)` | 12 | `ir.rule` table — domain-restricted record visibility |
| `IrRule._eval_context` | 36 | Builds eval context for domain expressions (user, time, etc.) |
| `IrRule._get_failing(for_records, mode)` | 78 | Returns records failing a rule for the current user |
| `IrRule._get_rules(model_name, mode)` | 114 | Fetches applicable rules for a model/mode |
| `IrRule._compute_domain(model_name, mode)` | 141 | Computes combined domain for a model/mode |
| `IrRule._make_access_error(operation, records)` | 204 | Generates descriptive `AccessError` for blocked records |

---

## Notes

- ACLs (`ir.model.access`) are checked first; record rules (`ir.rule`) apply after.
- Record rules only restrict READ/WRITE/CREATE/UNLINK — they do not grant access.
- Global rules (no group) apply to all users; non-global rules apply to group members.
- `self.sudo()` bypasses record rules (and ACL checks when called without a user).

