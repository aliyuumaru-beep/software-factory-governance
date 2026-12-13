<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-002,SRC-013
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-13
-->

# LAB-SEC-001 — Security: ir.rule and ir.model.access Mechanism

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-13). NOT official Odoo documentation.
**Decision:** DEC-026

## Claim

Odoo 17 security uses two stacked mechanisms: `ir.model.access` (ACL) for model-level CRUD permissions per group, and `ir.rule` (record rules) for row-level filtering. `AccessError` is raised on denial. Record rules may be global (apply to all users) or group-scoped. The `global_` field on `ir.rule` indicates a global rule.

## Evidence

```
# oais_lab shell, 2026-12-13
rules  = env['ir.rule'].search([('model_id.model', '=', 'res.partner')])
acls   = env['ir.model.access'].search([('model_id.model', '=', 'res.partner')])
global_field = 'global_' in env['ir.rule']._fields

len(rules)    = 2
len(acls)     = 4
global_field  = True
check()       = present on ir.model.access
AccessError   importable from odoo.exceptions: OK
```

`ir.rule` has 2 rules scoped to `res.partner`; `ir.model.access` has 4 ACL entries for `res.partner`; the `global_` field confirms global-rule support; `check()` method is present on `ir.model.access`.

## Lab Details

- Instance: oais_lab (isolated, no client data)
- Odoo version: 17.0
- Date: 2026-12-13
- Method: `odoo-bin shell --no-http` (heredoc)
- Evidence level: grandfathered — no log checksum (Phase 5; full protocol applies from Phase 5b per `lab/SETUP.md` §Evidence Capture Protocol)

## Sources

- SRC-002 — `official-docs/v17/architecture/security.rst` lines 84–91 (odoo/documentation@fbf3e3a6)
- SRC-013 — `official-docs/v17/deployment/` — deployment-level security context
