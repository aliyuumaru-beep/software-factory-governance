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

# Odoo 17 — Workflow and Automation (Actions)

**Status:** AI_GENERATED — derived from official-docs/v17/architecture/actions.rst (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo actions define system behaviour in response to user or system events: button clicks, record selections, cron triggers, server-side automation rules. Actions can be stored in the database (returned by XML ID) or returned directly as Python dicts from model methods.

All actions share two mandatory fields: `type` and `name`.

---

## Action types

| Type | Model | Purpose |
|------|-------|---------|
| Window Action | `ir.actions.act_window` | Opens a view (list, form, kanban, etc.) for a model |
| URL Action | `ir.actions.act_url` | Opens an external URL |
| Server Action | `ir.actions.server` | Runs Python code, creates/updates records, or triggers sub-actions |
| Report Action | `ir.actions.report` | Renders a QWeb PDF or HTML report |
| Client Action | `ir.actions.client` | Triggers a purely client-side action by tag |
| Automated Action | `ir.cron` | Scheduled server-side action on a fixed interval |

---

## Window Actions (`ir.actions.act_window`)

The most common action type — opens views for a model.

| Field | Purpose |
|-------|---------|
| `res_model` | The model to present |
| `views` | List of `(view_id, view_type)` pairs; first entry is the default |
| `view_mode` | Comma-separated view types (e.g. `tree,form,kanban`) |
| `target` | `current` (main area), `new` (dialog), `fullscreen`, `main` (clears breadcrumbs) |
| `domain` | Filter domain applied to all searches within the action |
| `context` | Extra context dict passed to views |
| `res_id` | For form-only actions: specific record to open |
| `search_view_id` | Specific search view to use |
| `limit` | Default list page size (default 80) |

Example — open partner list + form filtered to customers:
```xml
<record model="ir.actions.act_window" id="action_customers">
    <field name="name">Customers</field>
    <field name="res_model">res.partner</field>
    <field name="view_mode">tree,form</field>
    <field name="domain">[('customer_rank', '>', 0)]</field>
</record>
```

For multiple specific views, prefer `ir.actions.act_window.view` records (with `sequence`) over `view_ids` on the action.

---

## URL Actions (`ir.actions.act_url`)

Opens a URL in `new` (new tab), `self` (replace current), or `download` mode.

---

## Server Actions (`ir.actions.server`)

| State | Behaviour |
|-------|-----------|
| `code` | Execute a Python code snippet |
| `object_create` | Create a record in `crud_model_id` |
| `object_write` | Update the current record(s) |
| `multi` | Execute multiple sub-actions in `child_ids` |

Evaluation context for `code` state: `model`, `record`/`records`, `env`, `datetime`, `dateutil`, `time`, `timezone`, `log`, `UserError`.

A `code` action can return a next action by assigning a dict to `action`:
```python
action = {
    "type": "ir.actions.act_window",
    "res_model": record._name,
    "res_id": record.id,
    "view_mode": "form",
}
```

---

## Report Actions (`ir.actions.report`)

| Field | Purpose |
|-------|---------|
| `model` | The model the report covers |
| `report_type` | `qweb-pdf` (default) or `qweb-html` |
| `report_name` | External ID of the QWeb template |
| `print_report_name` | Python expression for the downloaded filename |
| `attachment_use` | If True: generate once and cache; use for legal/immutable reports |
| `groups_id` | Restrict report printing to specific groups |

---

## Client Actions (`ir.actions.client`)

Instruct the browser client to execute a client-side action by `tag`. The server has no knowledge of client implementation.

```python
{"type": "ir.actions.client", "tag": "pos.ui"}
```

Used for POS, custom SPAs, complex client flows. The `params` dict passes additional data.

---

## Automated Actions / Cron (`ir.cron`)

| Field | Purpose |
|-------|---------|
| `model_id` | The model `code` runs on |
| `code` | Python expression, e.g. `model.action_cron_cleanup()` |
| `interval_number` + `interval_type` | Frequency (e.g. `1`, `hours`) |
| `numbercall` | Repeat count; `-1` = indefinite |
| `nextcall` | Next scheduled execution time |
| `doall` | Whether to run missed executions on restart |

---

## Bindings

Actions can be surfaced in the **Action** or **Print** contextual menus of a model's views by setting:
- `binding_model_id` — the model to bind to
- `binding_type` — `action` (Action menu) or `report` (Print menu)
- `binding_view_types` — which view types show the binding (default: `list,form`)

---

## Automation Rules (`base_automation`)

The `base_automation` module (included in Odoo Community) provides **Automated Actions** — record-triggered rules (on create, on write, on delete, on timed condition). These use `ir.actions.server` under the hood but are configured from the UI without code.

---

## SF Project Guidance

- For button actions that return a new view, return an `ir.actions.act_window` dict from the method rather than writing a server action XML record.
- Use `target='new'` for wizard popups; `target='current'` for in-place navigation.
- Scheduled cron jobs must use `@api.autovacuum` or be declared as `ir.cron` records in `data/`.
- Use `base_automation` for record-triggered workflows instead of `@api.constrains` / override of `write` where possible — they're configurable without code deployment.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-13 (oais_lab, Odoo 17.0):

- **LAB-ACT-001**: `ir.actions.server` state selection confirmed: `[object_write, object_create, code, webhook, multi]`
- **CLAIM-A**: `base.automation` trigger types confirmed — 18 triggers including `on_create`, `on_write`, `on_time`, `on_webhook`, `on_message_received`, `on_message_sent`

See `verified-findings/lab-verified/LAB-ACT-001.md`.

## Sources

- SRC-002: `official-docs/v17/architecture/actions.rst` — full actions reference
