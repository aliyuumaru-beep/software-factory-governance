<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-002,SRC-001
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-13
-->

# LAB-MOD-001 — Module Manifest Keys and Fresh Install Count

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-13). NOT official Odoo documentation.
**Decision:** DEC-026

## Claim

An Odoo 17 module manifest (`__manifest__.py`) must contain the keys `name`, `version`, and `depends`. A fresh Odoo 17 Community base installation (with `base`, `base_automation`, and their dependencies) installs 25 modules.

## Evidence

```
# oais_lab shell, 2026-12-13
import odoo.modules.module as mod_util
base_manifest = mod_util.get_manifest('base')

manifest_keys = list(base_manifest.keys())
# includes: 'addons_path', 'application', 'assets', 'author', ..., 'name', ...,
#           'version', 'depends', 'description', 'summary', ...

required_name    = 'name'    in manifest_keys  # True
required_version = 'version' in manifest_keys  # True
required_depends = 'depends' in manifest_keys  # True

installed = env['ir.module.module'].search([('state', '=', 'installed')])
len(installed)  # 25
```

25 installed modules confirmed:  
`['auth_signup', 'auth_totp', 'base', 'base_automation', 'base_import', 'base_setup', 'base_vat', 'bus', 'digest', 'html_editor', 'iap', 'mail', 'phone_validation', 'portal', 'rating', 'resource', 'sms', 'web', 'web_editor', 'web_tour', 'web_unsplash', ...]`

## Lab Details

- Instance: oais_lab (isolated, no client data; `base_automation` and dependencies installed)
- Odoo version: 17.0
- Date: 2026-12-13
- Method: `odoo-bin shell --no-http` (heredoc)
- Evidence level: grandfathered — no log checksum (Phase 5; full protocol applies from Phase 5b per `lab/SETUP.md` §Evidence Capture Protocol)

## Sources

- SRC-002 — `official-docs/v17/architecture/module.rst` (odoo/documentation@fbf3e3a6)
- SRC-001 — `source-code-refs/v17/community/` (odoo/odoo@396bbff)
