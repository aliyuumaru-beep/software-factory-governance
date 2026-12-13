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

# Odoo 17 — Module System

**Status:** AI_GENERATED — derived from official-docs/v17/ RST content (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

An Odoo module is a Python package that extends the Odoo platform. Every module must contain a `__manifest__.py` file declaring metadata and a `__init__.py`. Modules are discovered by Odoo from the configured `addons_path` directories. The `base` module is always present; all other modules depend on it directly or transitively.

The server framework is defined under `content/developer/reference/backend/` and covers: ORM, data, actions, reports, modules, security, performance, testing, HTTP, and mixins (SRC-002).

---

## Key Concepts

### Manifest (`__manifest__.py`)
The manifest is a Python dict with the following key fields (from `architecture/module.rst` via SRC-002):

| Field | Type | Purpose |
|-------|------|---------|
| `name` | str (required) | Human-readable module name |
| `version` | str | Semver version string (e.g. `17.0.1.0.0`) |
| `depends` | list[str] | Modules that must be installed first |
| `data` | list[str] | XML/CSV data files loaded on install/upgrade |
| `demo` | list[str] | Data files loaded only in demo mode |
| `auto_install` | bool or list[str] | Auto-install when all deps are present |
| `application` | bool | Marks as full app (shown in app menu) |
| `license` | str | LGPL-3 (default), AGPL-3, OPL-1, OEEL-1, etc. |
| `assets` | dict | Static asset bundle configuration |
| `installable` | bool | Whether visible in Apps UI (default True) |
| `{pre_init,post_init,uninstall}_hook` | str | Hooks executed during module lifecycle |
| `external_dependencies` | dict | Python packages or binaries required |

### Module loading order
Odoo loads modules in dependency order. `depends` creates a DAG; circular dependencies are prohibited. `base` is always loaded first.

### `auto_install` modules
Link modules (e.g. `sale_crm`) use `auto_install: True` to activate synergetic behaviour when two independent modules are both installed. This is used by both Odoo core and OCA.

### Version convention
OCA modules follow the `{odoo_version}.{major}.{minor}.{patch}.{fix}` pattern (e.g. `17.0.1.0.0`). Odoo core modules follow a simpler convention.

---

## Architecture Notes

- Module directory structure: `__manifest__.py`, `__init__.py`, `models/`, `views/`, `data/`, `security/`, `static/`, `tests/`, `wizards/`, `report/`.
- The `assets` manifest key replaced the old `web.assets_backend` XML-based asset loading in v16+. Assets are now declared inline in the manifest under bundle keys.
- `external_dependencies.python` entries prevent installation if the Python package is not importable. This guards deployment-time errors.
- Hooks (`post_init_hook`) are the correct pattern for data migrations that cannot be expressed in XML/CSV data files.

---

## SF Project Guidance

- Always declare `17.0.x.x.x` in `version` for Odoo 17 modules; this is enforced by OCA CI.
- Use `auto_install: False` for custom modules unless the link-module pattern is intentional.
- The `license` field defaults to `LGPL-3`; set it explicitly for all SF modules.
- Keep `data` list in load order: `security/ir.model.access.csv` before view XMLs.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-13 (oais_lab, Odoo 17.0):

- **LAB-MOD-001**: `base` manifest confirmed to contain required keys `name`, `version`, `depends`; full key list includes `application`, `assets`, `author`, `description`, `summary`, and many more
- **LAB-013**: Required keys `name`, `version`, `depends` all present — OK
- **LAB-015**: Fresh Odoo 17 base install (with `base_automation` and dependencies) = 25 installed modules

See `verified-findings/lab-verified/LAB-MOD-001.md`.

## Sources

- SRC-002: `official-docs/v17/architecture/module.rst` — manifest field reference
- SRC-002: `official-docs/v17/architecture/backend.rst` — server framework toctree
