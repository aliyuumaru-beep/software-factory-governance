# Source-Code References — Automation and Scheduled Jobs (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Workflows and Automation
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
| `addons/base_automation/models/base_automation.py` | `BaseAutomation` — automated actions (triggers) |
| `odoo/addons/base/models/ir_cron.py` | `ir_cron` — scheduled cron jobs |
| `addons/base_automation/models/ir_actions_server.py` | `IrActionsServer` — server action execution |

---

## `BaseAutomation` (`base_automation.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `BaseAutomation(models.Model)` | 77 | `base.automation` model — trigger rules |
| `BaseAutomation._check_trigger` | 104 | Validates trigger type configuration |
| `BaseAutomation.create(vals_list)` | 431 | Creates automation; sets up ORM hooks |

Trigger types: `on_create`, `on_write`, `on_create_or_write`, `on_unlink`, `on_change`,
`on_time`, `on_time_created`, `on_time_updated`, `on_stage_set`, `on_user_set`,
`on_state_set`, `on_priority_set`, `on_archival`, `on_unarchival`, `on_message_sent`,
`on_message_received`, `on_ws_message`, `on_button`

---

## `ir_cron` (`ir_cron.py`)

| Class / Method | Line | Purpose |
|---------------|------|---------|
| `ir_cron(models.Model)` | 41 | Scheduled job model (`ir.cron`) |
| `ir_cron.method_direct_trigger` | 102 | Manually triggers a cron job |
| `ir_cron._process_jobs(cls, db_name)` | 114 | Main job runner; called by the cron daemon |
| `ir_cron._get_all_ready_jobs(cls, cr)` | 203 | Fetches due jobs with row-level locking |
| `ir_cron._process_job(cls, db, cron_cr, job)` | 298 | Executes a single job in a savepoint |
| `ir_cron._callback(cron_name, server_action_id, job_id)` | 379 | Runs the linked server action |

