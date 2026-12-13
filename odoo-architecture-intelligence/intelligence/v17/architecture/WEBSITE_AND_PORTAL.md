<!--
oais:version: 17
oais:edition: Community
oais:domain: Architecture
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-003
oais:date: 2026-12-12
oais:lab_verified: false
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Website and Portal (Web Framework)

**Status:** AI_GENERATED — derived from official-docs/v17/architecture/frontend.rst (SRC-002, SRC-003). NOT official Odoo documentation. NOTE: frontend sub-page RSTs were not acquired at pinned commit `fbf3e3a6`; this file summarises the toctree structure and known architecture concepts.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo's web framework is an OWL (Odoo Web Library) + QWeb JavaScript framework for both backend UI and frontend website/portal pages. The official documentation covers the web framework under `content/developer/reference/frontend/` with 12 sub-pages.

The `frontend.rst` file at the pinned commit is a toctree stub listing the sub-pages. Sub-pages were not acquired in Phase 2–4 of OAIS (paths not retrieved). The summary below is derived from the toctree listing and general knowledge of Odoo 17 architecture.

---

## Web framework sub-page index (from toctree at `fbf3e3a6`)

| Sub-page | Topic |
|----------|-------|
| `framework_overview` | High-level OWL + services architecture |
| `assets` | Asset bundles, static file loading |
| `javascript_modules` | ES module system in Odoo |
| `owl_components` | OWL component lifecycle and patterns |
| `registries` | Client-side service/component registries |
| `services` | Built-in services (rpc, notification, dialog, etc.) |
| `hooks` | OWL hooks |
| `patching_code` | monkey-patching classes and components |
| `error_handling` | Client-side error handling |
| `javascript_reference` | JS utility reference |
| `mobile` | Mobile-specific behaviour |
| `qweb` | QWeb templating reference (client-side) |
| `odoo_editor` | Rich-text editor internals |

---

## Key architectural concepts

### OWL (Odoo Web Library)
Odoo 17 uses OWL as its reactive component framework (replaces the legacy Widget system from v14 and earlier). Key concepts:
- Components are ES6 classes extending `Component`.
- Reactive state via `useState`, `useRef`, `onMounted`, etc.
- Templates written in XML using QWeb directives (`t-if`, `t-foreach`, `t-component`).
- Component lifecycle: `setup()` → `willStart()` → mount → `willUpdateProps()` → unmount.

### QWeb (server-side vs client-side)
- **Server-side QWeb** (`ir.qweb`): renders HTML from Python; used for reports, portal pages, website pages.
- **Client-side QWeb** (JavaScript): renders OWL component templates in the browser.

### Asset bundles
Assets are declared in `__manifest__.py` under the `assets` key:
```python
'assets': {
    'web.assets_backend': [
        'module/static/src/js/my_component.js',
        'module/static/src/scss/my_style.scss',
    ],
}
```
Bundle keys: `web.assets_backend` (backend), `web.assets_frontend` (website), `web.assets_common` (both), `web.report_assets_common` (reports).

### Controllers and portal
Portal pages are rendered by controllers inheriting `odoo.http.Controller`. The `portal` module provides `PortalMixin` for models that expose records to portal users. Portal routes use `auth='public'` or `auth='user'` as appropriate. QWeb templates are stored in `ir.ui.view` records with `type='qweb'`.

### Website module
The `website` module adds:
- Multi-website support (multiple virtual sites sharing one DB).
- SEO, page management, website menu builder.
- Building blocks (snippets) for the Website Builder.
- `website=True` on `@route` enables language prefix, website context, and website-specific redirects.

---

## Portal architecture pattern

| Component | Purpose |
|-----------|---------|
| `PortalMixin` | Mixin giving a model a portal URL (`_compute_access_url`) |
| `CustomerPortal` | Base controller for `/my/` portal routes |
| `ir.ui.view` (type=qweb) | QWeb templates for portal pages |
| `portal.access.wizard` | Sends portal access invitations |

---

## SF Project Guidance

- Use `PortalMixin` on any model that customers/vendors should access via the portal.
- OWL components go in `static/src/components/`; QWeb templates in `static/src/xml/`.
- Declare assets in `__manifest__.py` only; never use legacy XML `<template>` asset loading.
- For website pages, use `@route(auth='public', website=True)` and render with `request.render('module.template', values)`.
- Portal pages should use `auth='user'` and validate `record.partner_id == request.env.user.partner_id` before exposing data.

---

## Lab Evidence

Not lab-verified in Phase 5 — requires `website` module installation and a live web server context. Deferred to Phase 5b or Phase 6.

## Sources

- SRC-002: `official-docs/v17/architecture/frontend.rst` — toctree listing of web framework sub-pages
- SRC-003: `official-docs/v17/architecture/` — developer reference index
