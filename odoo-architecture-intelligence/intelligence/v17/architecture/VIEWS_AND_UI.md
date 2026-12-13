<!--
oais:version: 17
oais:edition: Community
oais:domain: Architecture
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-021
oais:date: 2026-12-12
oais:lab_verified: false
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Views and UI

**Status:** AI_GENERATED — derived from official-docs/v17/architecture/user_interface/ (SRC-002, SRC-021). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo views define how records are displayed and edited in the web client. Views are stored as `ir.ui.view` records in the database — they are data, not code — making them overridable by any installed module without touching the original. Views are written in XML and interpreted by the JavaScript (OWL) framework.

---

## View record structure

```xml
<record id="module.model_view_form" model="ir.ui.view">
  <field name="name">model.view.form</field>
  <field name="model">model.name</field>
  <field name="arch" type="xml">
    <form>
      <!-- view content -->
    </form>
  </field>
</record>
```

| Field | Purpose |
|-------|---------|
| `name` | Mnemonic label (shown in developer mode) |
| `model` | The Odoo model this view covers |
| `arch` | The XML architecture of the view |
| `priority` | Lower = higher priority (used as default view when multiple match) |
| `inherit_id` | Parent view to extend |
| `mode` | `extension` (default for inherited views) or `primary` |

**View resolution:** When a primary view is requested, Odoo resolves it by: (1) applying the parent's arch, (2) applying all `extension` mode children depth-first. The result is the final rendered view.

---

## Community view types

| View type | Root element | Purpose |
|-----------|-------------|---------|
| Form | `<form>` | Display/edit a single record |
| List (Tree) | `<tree>` | Display/edit multiple records in a table |
| Kanban | `<kanban>` | Card-based record display |
| Search | `<search>` | Filter, group-by, and search controls |
| Graph | `<graph>` | Bar, line, pie charts over aggregated data |
| Pivot | `<pivot>` | Pivot table aggregation |
| Calendar | `<calendar>` | Date-field based calendar |
| QWeb | `<t>` | Templating (reports, website pages) |

Enterprise-only: Cohort, Gantt, Grid, Map, Activity.

---

## Form view

Root element: `<form>`. Optional root attributes:

| Attribute | Default | Effect |
|-----------|---------|--------|
| `create` | True | Show/hide New button |
| `edit` | True | Allow edit mode |
| `delete` | True | Show/hide Delete in Action menu |
| `duplicate` | True | Show/hide Duplicate in Action menu |
| `js_class` | — | Override with a custom OWL component |
| `disable_autofocus` | False | Prevent auto-focus on first field |

Semantic components: `<field>`, `<button>`, `<group>`, `<notebook>` (tabs), `<page>` (tab page), `<separator>`, `<label>`, `<header>` (status bar area).

---

## List (Tree) view

Root element: `<tree>`. Records shown as rows; supports inline editing. Key attributes:

| Attribute | Purpose |
|-----------|---------|
| `editable` | `top`/`bottom` — enable inline record creation |
| `default_order` | Override default model sort |
| `decoration-{class}` | Conditional row colour (e.g. `decoration-danger="state=='cancel'"`) |
| `optional` | Column show/hide by default (`show`/`hide`) |
| `multi_edit` | Enable multi-record editing |

---

## Kanban view

Root element: `<kanban>`. Displays records as configurable card templates. Uses QWeb templating inside `<templates>`. Key attributes:

| Attribute | Purpose |
|-----------|---------|
| `default_group_by` | Field to group cards by |
| `quick_create` | Allow quick-create in columns |
| `group_create`/`group_delete` | Allow column create/delete |
| `archivable` | Show archive toggle |

---

## Search view

Root element: `<search>`. Defines filters, group-bys, and favourites. Components:
- `<field>`: enables a search field
- `<filter>`: predefined domain filter
- `<group>`: visual grouping of filters
- `<separator>`: OR boundary between filters
- `<searchpanel>`: side panel for category/filter navigation

---

## Python expressions in views

View attributes like `readonly`, `invisible`, `required` accept Python expressions evaluated in the browser context:

Available variables: all field names (values), `id`, `parent` (in sub-views), `context`, `uid`, `today`, `now`.

```xml
<field name="amount" readonly="state != 'draft'"/>
<field name="note" invisible="context.get('hide_note')"/>
```

---

## View inheritance

Override views without modifying the original:

```xml
<record id="module.model_view_form_inherit" model="ir.ui.view">
    <field name="model">model.name</field>
    <field name="inherit_id" ref="module.model_view_form"/>
    <field name="arch" type="xml">
        <xpath expr="//field[@name='name']" position="after">
            <field name="new_field"/>
        </xpath>
    </field>
</record>
```

| `position` | Effect |
|-----------|--------|
| `before` | Insert before matched node |
| `after` | Insert after matched node |
| `inside` | Append inside matched node (default) |
| `replace` | Replace matched node entirely |
| `attributes` | Modify XML attributes of matched node |
| `move` | Move matched node to this position |

Locators: `<xpath expr="...">`, `<field name="...">`, or any element matching by tag + attributes.

---

## SCSS inheritance

The `user_interface/scss_inheritance.rst` (SRC-021) documents Odoo's asset bundle SCSS inheritance for theming. Modules override Bootstrap variables and Odoo's own SCSS variables via `primary_variables.scss`. Key bundles: `web.assets_backend`, `web.assets_frontend`.

---

## SF Project Guidance

- Use `inherit_id` + xpath to extend views; never copy-paste base view XML into a module.
- Keep `priority` at default (16) unless intentionally overriding another module's view.
- Use `mode="primary"` only on views for delegated-inherits models.
- For conditional visibility, use Python expression attributes (`invisible=`), not server-side view variants.
- Always declare a Search view for models with large datasets; use `<searchpanel>` for category filtering.

---

## Sources

## Lab Evidence

Not lab-verified in Phase 5 — requires web UI rendering; view XML is loaded by the web client, not by `odoo-bin shell`. Deferred to Phase 5b or Phase 6.

## Sources

- SRC-021: `official-docs/v17/architecture/user_interface/view_records.rst` — view record structure and inheritance
- SRC-021: `official-docs/v17/architecture/user_interface/view_architectures.rst` — per-view-type architecture (3,717 lines)
- SRC-021: `official-docs/v17/architecture/user_interface/scss_inheritance.rst` — SCSS/asset theming
- SRC-021: `official-docs/v17/architecture/user_interface/icons.rst` — icon reference
- SRC-002: `official-docs/v17/architecture/actions.rst` — window actions (how views are opened)
