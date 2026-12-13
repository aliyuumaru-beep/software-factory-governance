<!--
oais:version: 17
oais:edition: Community
oais:domain: Upgrades
oais:status: AI_GENERATED
oais:source: SRC-007
oais:date: 2026-12-12
oais:lab_verified: false
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Upgrades

**Status:** AI_GENERATED — derived from `official-docs/v17/upgrades/upgrade.rst` (SRC-007). NOT official Odoo documentation.
**Decision:** DEC-025

---

## Overview

The Odoo 17 upgrades domain covers the process of migrating a database from an older Odoo version to Odoo 17. Official documentation (SRC-007) references two sub-components: `upgrade_scripts` (custom Python migration scripts) and `upgrade_utils` (a shared library of migration helpers). Source: `upgrades/upgrade.rst` toctree (SRC-007).

> **Note:** Only the toctree index was retrieved at pinned commit `fbf3e3a6`. Sub-pages `upgrades/upgrade_scripts` and `upgrades/upgrade_utils` were not acquired in Phase 4. Additional detail below is labelled `[UNVERIFIED — AI training data only]` where it cannot be traced to SRC-007.

---

## Key Concepts

### Upgrade Scripts

Upgrade scripts are Python files that run during the database upgrade process to transform old data to the new schema. They are loaded automatically when upgrading a module.

`[UNVERIFIED — AI training data only]` Upgrade scripts are placed in a module's `migrations/<version>/` directory (e.g., `migrations/17.0.1.0.0/`). The filename convention is `pre-` (runs before ORM update), `post-` (runs after ORM update), and `end-` (runs after all modules).

### Upgrade Utils

`openupgradelib` / `odoo-upgrade-utils` is a helper library providing functions commonly needed in upgrade scripts:
- Renaming models, fields, columns
- Merging records
- XML ID rewriting
- Safe column drops

`[UNVERIFIED — AI training data only]` As of Odoo 17, the official `upgrade_utils` tooling is maintained alongside the upgrade scripts repository. It is available as a dependency for custom migration script authors.

---

## Architecture Notes

- Upgrades apply to both Community and Enterprise; the upgrade path is managed by Odoo S.A.'s upgrade service for hosted instances.
- For self-hosted Community instances, the administrator is responsible for running and validating upgrade scripts.
- The upgrade process is: (1) restore a copy of the database, (2) run `odoo --upgrade-path`, (3) validate data integrity, (4) cut over. This is a non-trivial operation and must not be performed on a live database without a verified backup.
- Custom modules must supply `migrations/` scripts whenever they add, rename, or remove columns that existing data depends on.

---

## SF Project Guidance

- Never run an upgrade on a live database without a full backup confirmed by the sponsor (see `CLAUDE.md §5`, `governance/BACKUP_RECOVERY_STANDARD.md`).
- For SF projects (FamOil, WamaCare, NADF, FERMA, CBN): each project has a staged upgrade protocol — drill copy first, upgrade script dry-run, UAT, then cutover.
- If a custom module changes a field type or renames a column, an upgrade script is mandatory. Record the migration plan in the work item (WP-/DEC-) before coding.
- Phase 5 of OAIS should acquire `upgrades/upgrade_scripts` and `upgrades/upgrade_utils` sub-pages when access is available.

---

## Lab Evidence

Not lab-verified in Phase 5 — upgrade migration scripts require a source version database and a target Odoo binary. Deferred to Phase 5b or Phase 6.

## Sources

- SRC-007 — `official-docs/v17/upgrades/upgrade.rst` (odoo/documentation@fbf3e3a6) — toctree index only
- SRC-013 — `official-docs/v17/deployment/` — deployment context for upgrade lifecycle
