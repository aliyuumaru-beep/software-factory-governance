# Source-Code References — Web Client and HTTP Controllers (Odoo 17 Community)

<!--
oais:version: 17
oais:edition: Community
oais:domain: Controllers and HTTP
oais:status: RETRIEVED
oais:source: SRC-001
oais:date: 2026-12-04
-->

**Status:** RETRIEVED — populated from `odoo/odoo@396bbffbbc89b2db11503feac313c30af8913002`
**Odoo Version:** 17
**Edition:** Community
**Repository:** `https://github.com/odoo/odoo` branch `17.0`
**Commit pin:** `396bbffbbc89b2db11503feac313c30af8913002`
**Decision:** DEC-023
**Source register:** SRC-001

> Source-code references record file paths, class names, and method signatures only.
> Do NOT copy source code into this file. SRC-001 (`odoo/odoo@396bbffbbc89b2db11503feac313c30af8913002`) is the upstream reference.

---

## Core files

| File | Purpose |
|------|---------|
| `odoo/http.py` | HTTP routing engine — `Controller`, `route()`, `Request`, `Session` |
| `odoo/addons/web/controllers/` | Web module controllers (views, actions, datasets) |
| `addons/web/static/src/` | OWL-based JavaScript frontend (not Python) |

---

## `odoo/http.py` — routing framework

| Class / Function | Line | Purpose |
|-----------------|------|---------|
| `Controller` | 696 | Base class for all HTTP controllers; methods decorated with `@route` |
| `route(route=None, **routing)` | 741 | Decorator to expose a method as an HTTP endpoint |
| `Stream` | 459 | Streaming response object |
| `Session(MutableMapping)` | 987 | Session store with user/uid/context |
| `GeoIP(Mapping)` | 1127 | GeoIP data on the request |
| `dispatch_rpc(service_name, method, params)` | 384 | Dispatches JSON-RPC calls |

---

## `@route` parameters

| Parameter | Values / Notes |
|-----------|---------------|
| `type` | `'http'` (HTML) or `'json'` (JSON-RPC) |
| `auth` | `'public'` / `'user'` / `'none'` |
| `methods` | `['GET']`, `['POST']`, etc. |
| `website` | `True` enables website theme/request context |
| `cors` | CORS header value |
| `csrf` | Default `True`; set `False` for external API calls |

---

## Notes

- Controllers are discovered automatically; no registration needed beyond `@route`.
- JSON-RPC endpoints are called at `/web/dataset/call_kw` for model methods.
- In v17, the OWL JavaScript framework replaces the legacy Widget system.
- Python controllers handle page rendering; OWL handles UI interactions.

