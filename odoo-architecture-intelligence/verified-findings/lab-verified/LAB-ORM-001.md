<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-002,SRC-001
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-13
-->

# LAB-ORM-001 — Computed Fields: @api.depends and store=True

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-13). NOT official Odoo documentation.
**Decision:** DEC-026

## Claim

Computed fields on Odoo 17 models use `@api.depends` to declare their dependencies. Fields with `store=True` are persisted in the database; without it they are computed on the fly. The ORM recomputes stored fields when their dependencies change.

## Evidence

```
# oais_lab shell, 2026-12-13
partner = env['res.partner']
computed = [f for f in partner._fields.values() if f.compute]
stored   = [f for f in computed if f.store]

len(computed) = 29
len(stored)   = 10
```

`res.partner` has 29 fields declared with a `compute=` attribute; 10 of those have `store=True`.  
`ValidationError` and `AccessError` are importable from `odoo.exceptions`.  
`search()` returns a recordset of the model's own class (type=`res.partner`, len=2 in oais_lab).  
`browse(1)` returns the record with correct data (name='My Company' — the default company created on base install).

## Lab Details

- Instance: oais_lab (isolated, no client data)
- Odoo version: 17.0
- Date: 2026-12-13
- Method: `odoo-bin shell --no-http` (heredoc)
- Evidence level: grandfathered — no log checksum (Phase 5; full protocol applies from Phase 5b per `lab/SETUP.md` §Evidence Capture Protocol)

## Sources

- SRC-002 — `official-docs/v17/architecture/orm.rst` lines 239–258 (odoo/documentation@fbf3e3a6)
- SRC-001 — `source-code-refs/v17/community/` (odoo/odoo@396bbff)
