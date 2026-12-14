<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-020
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-PRJ-002 — Project: project.project, project.task states, task stages

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

Odoo 17 Project provides `project.project` (with `privacy_visibility` field), `project.task` (with `stage_id` and 6 state values), and `project.task.type` for Kanban stage definitions.

## Evidence

```
CLAIM-A: project.project model: project.project
CLAIM-A: privacy_visibility field present: True
CLAIM-B: project.task model: project.task
CLAIM-B: stage_id field present: True
CLAIM-B: state field values: ['01_in_progress', '02_changes_requested', '03_approved', '1_done', '1_canceled', '04_waiting_normal']
CLAIM-C: project.task.type model: project.task.type
DONE
```

## Lab Details

- Instance: oais_lab (isolated, no client data; modules installed: base, account, stock, sale, purchase, hr, project)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: `odoo-bin shell --no-http` (heredoc, tee'd)
- Log file: /tmp/oais_lab_20261214_project.log
- SHA-256: 76e35d462974681a67714d6bc38dd93c71d0529b6d5486dbfe74bd1084e9d59d
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-020 — `official-docs/v17/functional/project/` (odoo/documentation@fbf3e3a6)
