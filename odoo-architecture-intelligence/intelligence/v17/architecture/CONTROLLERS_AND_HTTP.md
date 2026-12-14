<!--
oais:version: 17
oais:edition: Community
oais:domain: Architecture
oais:status: AI_GENERATED
oais:source: SRC-002
oais:date: 2026-12-12
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Controllers and HTTP

**Status:** AI_GENERATED — derived from official-docs/v17/architecture/http.rst (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo web controllers handle HTTP requests via Werkzeug. They are defined by inheriting from `odoo.http.Controller` and decorating methods with `@odoo.http.route`. Controllers support inheritance/extension, allowing modules to override routes or add new ones without modifying originals.

---

## Defining a controller

```python
class MyController(odoo.http.Controller):
    @route('/some_url', auth='public', type='http')
    def handler(self):
        return request.render('module.template', {})
```

- Class must inherit `odoo.http.Controller`.
- Methods must be decorated with `@route` to be published.
- If a method is overridden without `@route`, it is **unpublished** (removed from routing).

---

## Extending a controller

```python
class Extension(MyController):
    @route()           # keeps all original route args
    def handler(self):
        do_before()
        return super().handler()

class Restrict(MyController):
    @route(auth='user')   # overrides auth; other args kept from original
    def handler(self):
        return super().handler()
```

Decorator arguments are merged: the overriding method's arguments override the originals; unspecified args are kept. This allows auth changes, method restriction, etc. without full redefinition.

---

## `@route` parameters

| Parameter | Purpose |
|-----------|---------|
| `route` | URL pattern (e.g. `'/web/login'`); supports placeholders like `<int:id>` |
| `auth` | Authentication level: `'user'` (logged in), `'public'` (everyone), `'none'` (bypass auth) |
| `type` | Request type: `'http'` (form/GET/POST) or `'json'` (JSON-RPC) |
| `methods` | HTTP methods list, e.g. `['GET', 'POST']` |
| `csrf` | Whether CSRF token is verified (default True for POST) |
| `cors` | CORS header value |
| `website` | Whether website-specific processing applies |
| `multilang` | Whether URL prefix is language-aware |

---

## Request object (`odoo.http.request`)

The request object is a thread-local singleton available during each request via `odoo.http.request` (not passed as argument).

Key attributes and methods:

| Attribute/Method | Purpose |
|-----------------|---------|
| `request.env` | Current ORM environment |
| `request.session` | Session dict (user_id, uid, context, etc.) |
| `request.params` | Merged GET + POST parameters |
| `request.httprequest` | Underlying Werkzeug request |
| `request.render(template, values)` | Render a QWeb template |
| `request.redirect(url)` | HTTP redirect |
| `request.make_response(data, headers)` | Build a raw HTTP response |

---

## Response types

| Return type | Use case |
|-------------|----------|
| `request.render(template, values)` | QWeb HTML page |
| `request.redirect(url)` | 302 redirect |
| `werkzeug.wrappers.Response` | Custom response with headers |
| `odoo.http.Response` | Odoo-specific response (wraps Werkzeug) |
| `dict` (for `type='json'`) | JSON-RPC auto-serialised response |

---

## JSON-RPC vs HTTP dispatchers

- `JsonRPCDispatcher`: handles `type='json'` routes. Accepts `Content-Type: application/json`, returns JSON envelope `{jsonrpc, id, result/error}`.
- `HttpDispatcher`: handles `type='http'` routes. Standard Werkzeug HTTP request/response.

---

## Authentication levels

| Level | Who can access |
|-------|---------------|
| `auth='user'` | Only authenticated Odoo users |
| `auth='public'` | Anyone including portal/public |
| `auth='none'` | Completely unauthenticated (pre-database, e.g. health checks) |

---

## Architecture Notes

- Controllers are discovered at module load time — unlike models, they do not require database access to be registered. This is why their extension mechanism is separate from the ORM inheritance mechanism.
- The `website` module adds its own layer: `website=True` on `@route` enables multi-website routing, language prefixes, and website-specific request context.
- Avoid using `auth='none'` for business logic routes; it bypasses all session management.

---

## SF Project Guidance

- Use `type='json'` for AJAX/RPC endpoints, `type='http'` for page rendering.
- Always use `auth='user'` for internal backend routes.
- For JSON responses, return a plain dict; Odoo serialises it inside the JSON-RPC envelope.
- Never put business logic in controller methods directly; delegate to model methods.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-13 (oais_lab, Odoo 17.0):

- **LAB-HTTP-001**: `http.route` confirmed as a callable function; `Controller` base class present in `odoo.http`
- **CLAIM-A**: `request` is a `werkzeug.local.LocalProxy` — only valid within an active HTTP request; outside web context raises `RuntimeError` (expected behaviour)

See `verified-findings/lab-verified/LAB-HTTP-001.md`.

LAB_VERIFIED (Phase 5b) — 2026-12-14: Live HTTP dispatch confirmed; `/web/health` returns `{"status": "pass"}` on port 8073. See `verified-findings/lab-verified/LAB-HTTP-002.md`.

## Sources

- SRC-002: `official-docs/v17/architecture/http.rst` — web controller reference
