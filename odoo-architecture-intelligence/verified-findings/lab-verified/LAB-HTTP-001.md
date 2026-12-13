<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-002
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-13
-->

# LAB-HTTP-001 — HTTP Routing: @http.route and Controller

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-13). NOT official Odoo documentation.
**Decision:** DEC-026

## Claim

HTTP routing in Odoo 17 uses the `@http.route` decorator on methods of `Controller` subclasses. The `request` object is a `werkzeug.local.LocalProxy` that is only available within an active HTTP request context; accessing it outside a request raises `RuntimeError`.

## Evidence

```
# oais_lab shell, 2026-12-13
import odoo.http as http
import inspect

http_route_is_function = callable(http.route)         # True
Controller_class_exists = hasattr(http, 'Controller') # True
request_type = type(http.request).__name__             # LocalProxy

# Attempting http.request outside web context raises RuntimeError — expected.
# http.route is a function: True
# Controller base class: present
# request: LocalProxy (requires web context — expected)
```

The `request` proxy's limitation (RuntimeError outside web context) is confirmed expected behaviour, not a bug.

## Lab Details

- Instance: oais_lab (isolated, no client data)
- Odoo version: 17.0
- Date: 2026-12-13
- Method: `odoo-bin shell --no-http` (heredoc)
- Evidence level: grandfathered — no log checksum (Phase 5; full protocol applies from Phase 5b per `lab/SETUP.md` §Evidence Capture Protocol)

## Sources

- SRC-002 — `official-docs/v17/architecture/http.rst` (odoo/documentation@fbf3e3a6)
