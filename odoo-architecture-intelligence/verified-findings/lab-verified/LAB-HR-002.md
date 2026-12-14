<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-019
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-HR-002 — HR: hr.employee, hr.department, hr.leave availability

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

Odoo 17 HR module provides `hr.employee` (with `job_id` field) and `hr.department`. `hr.leave` (time off) requires `hr_holidays` and is not available from `hr` alone.

## Evidence

```
CLAIM-A: hr.employee model: hr.employee
CLAIM-A: job_id field present: True
CLAIM-B: hr.department model: hr.department
CLAIM-C: hr.leave not available (requires hr_holidays)
DONE
```

## Lab Details

- Instance: oais_lab (isolated, no client data; modules installed: base, account, stock, sale, purchase, hr)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: `odoo-bin shell --no-http` (heredoc, tee'd)
- Log file: /tmp/oais_lab_20261214_hr.log
- SHA-256: 584478bcb2499e1a6b396796da8c36759e9043dd32322663c4dd9eef4d54b3a0
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-019 — `official-docs/v17/functional/hr/` (odoo/documentation@fbf3e3a6)
