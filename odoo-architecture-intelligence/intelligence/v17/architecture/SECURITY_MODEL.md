<!--
oais:version: 17
oais:edition: Community
oais:domain: Architecture
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-013
oais:date: 2026-12-12
oais:lab_verified: true
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Security Model

**Status:** AI_GENERATED — derived from official-docs/v17/architecture/security.rst (SRC-002) and security/ir.model.access data pattern (SRC-013). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo security is built on a layered data-driven model: groups → access rights → record rules → field access. Each layer is evaluated in sequence. All mechanisms are linked to users through `res.groups`.

---

## Groups (`res.groups`)

| Field | Purpose |
|-------|---------|
| `name` | Human-readable group label (also the role/purpose) |
| `category_id` | Module category; converts groups into an exclusive selection on user form |
| `implied_ids` | Other groups automatically granted alongside this one (pseudo-inheritance) |

Groups are the junction point for all security: a user's effective access is the union of all permissions granted by their groups.

---

## Access Rights (`ir.model.access`)

**Grants** access to an entire model for a set of CRUD operations.

| Field | Purpose |
|-------|---------|
| `name` | Label for the ACL rule |
| `model_id` | The model being controlled |
| `group_id` | The group granted access; empty = all users (including public/portal) |
| `perm_read` | Allow read |
| `perm_create` | Allow create |
| `perm_write` | Allow write |
| `perm_unlink` | Allow delete |

**Rules:** ACL is **additive** — the user's access is the union of all permissions from all their groups. If a user is in group A (read, create) and group B (write), they have read + create + write.

If no ACL matches for a given operation on a model, access is **denied**.

Stored in `security/ir.model.access.csv` — always load this file before view XMLs in the manifest `data` list.

---

## Record Rules (`ir.rule`)

Record rules are **conditions** evaluated per record, after access rights. They restrict which records a user can operate on.

| Field | Purpose |
|-------|---------|
| `name` | Description |
| `model_id` | Model the rule applies to |
| `groups` | Groups the rule applies to; empty = **global rule** |
| `domain_force` | Python domain expression; evaluates to True/False per record |
| `perm_read/write/create/unlink` | Which operations the rule applies to |

Domain context variables: `user` (singleton recordset), `time`, `company_id` (int), `company_ids` (list of int).

### Global vs Group rules

| Type | Combination logic | Effect |
|------|------------------|--------|
| Global rule (no group) | **Intersect** — all global rules must pass | Adding global rules always **restricts** access |
| Group rule (has group) | **Unify** — any matching group rule can pass | Adding group rules can **expand** access |
| Global + Group | **Intersect** — global ruleset AND group ruleset | First group rule added restricts relative to globals |

**Warning:** Creating overlapping global rules can result in zero-access (non-overlapping domain sets).

---

## Field Access

An ORM field can declare `groups='module.group_xml_id,...'`. If the current user is not in any of the listed groups:
- The field is hidden from views automatically.
- The field is removed from `fields_get` responses.
- Explicit read/write attempts raise an `AccessError`.

---

## Security Pitfalls (from official docs)

### Unsafe Public Methods
Any public method (no leading `_`) is callable via RPC. ACL is only verified during CRUD. Always validate state and permissions explicitly in public methods; use `_private_methods` for internal logic.

### Bypassing the ORM
Using `self.env.cr.execute(...)` bypasses all ORM security (ACL, record rules, field groups, translations). Only use raw SQL when ORM cannot express the query, and always flush/invalidate properly.

### SQL Injection
Never use Python string concatenation or `%` interpolation to build SQL with user input. Always use psycopg2 parameterised queries (`self.env.cr.execute(SQL_string, params_tuple)`) or `odoo.tools.SQL`. Use `odoo.tools.SQL.identifier()` for dynamic table/column names.

### Unescaped content
Rendering user content in JS/XML without escaping creates XSS. Always use the ORM's HTML-sanitised `Html` field type and QWeb's auto-escaping.

---

## Multi-company security

The `company_id` field on a record defines ownership. `company_ids` on the user defines which companies they can access. The global record rule on most core models restricts visibility to `company_ids` automatically. When adding a `company_id` field to a custom model, set `_check_company_auto = True` on the model to enable automatic consistency checks.

---

## Security checklist for SF modules

1. Every new model must have an `ir.model.access.csv` row for each group that needs access.
2. Sensitive models (e.g. financial, HR) must also have record rules scoping to `company_ids`.
3. Never grant `perm_unlink` to non-manager groups without explicit business justification.
4. All public controller routes (`auth='public'`) must be reviewed — they bypass login.
5. Server action `state=code` runs as the calling user's privileges; always check groups before destructive operations.
6. Use `self.env.user.has_group('module.group_xml_id')` for programmatic group checks.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-13 (oais_lab, Odoo 17.0):

- **LAB-SEC-001**: `ir.rule` has 2 record rules on `res.partner`; `global_` field present on model — confirms global rule support
- **LAB-007**: `ir.model.access` has 4 entries for `res.partner`; `check()` method present
- **LAB-009**: `AccessError` importable from `odoo.exceptions` — OK

See `verified-findings/lab-verified/LAB-SEC-001.md`.

## Sources

- SRC-002: `official-docs/v17/architecture/security.rst` — full security reference
- SRC-013: `official-docs/v17/deployment/` — deployment-level security context
