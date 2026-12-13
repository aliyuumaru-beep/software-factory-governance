<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-002
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-13
-->

# LAB-ACT-001 — Server Actions and Automation Triggers

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-13). NOT official Odoo documentation.
**Decision:** DEC-026

## Claim

`ir.actions.server` supports 5 state types: `object_write`, `object_create`, `code`, `webhook`, `multi`. `base.automation` (automated actions) supports 18 trigger types covering lifecycle events, time-based triggers, message events, and webhook.

## Evidence

```
# oais_lab shell, 2026-12-13
server_action_states = [v for v, _ in env['ir.actions.server']._fields['state'].selection]
# ['object_write', 'object_create', 'code', 'webhook', 'multi']

auto_triggers = env['base.automation']._fields['trigger'].selection
# Returns list of 18 entries:
# ['on_stage_set', 'on_user_set', 'on_tag_set', 'on_state_set', 'on_priority_set',
#  'on_archive', 'on_unarchive', 'on_create_or_write', 'on_create', 'on_write',
#  'on_unlink', 'on_change', 'on_time', 'on_time_created', 'on_time_updated',
#  'on_message_received', 'on_message_sent', 'on_webhook']
```

Both confirmations match the intelligence file claims exactly.

## Lab Details

- Instance: oais_lab (isolated, no client data; `base_automation` module installed)
- Odoo version: 17.0
- Date: 2026-12-13
- Method: `odoo-bin shell --no-http` (heredoc)
- Evidence level: grandfathered — no log checksum (Phase 5; full protocol applies from Phase 5b per `lab/SETUP.md` §Evidence Capture Protocol)

## Sources

- SRC-002 — `official-docs/v17/architecture/actions.rst` (odoo/documentation@fbf3e3a6)
