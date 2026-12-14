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

HTTP routing in Odoo 17 uses the `@http.route` decorator (a plain Python function) on methods of `Controller` subclasses. The `request` object is a `werkzeug.local.LocalProxy` that is only valid within an active HTTP request context.

**Scope:** This finding verifies the _structural presence_ of the routing mechanism (`http.route` callable, `Controller` class defined, `request` is a LocalProxy). It does not test live HTTP request dispatch (which requires a running Odoo HTTP server). End-to-end routing verification is deferred to Phase 5b.

## Evidence

```
# oais_lab shell (--no-http), 2026-12-13
import odoo.http as http

print("LAB-HTTP-001: http.route type:", type(http.route))
# → <class 'function'>

print("LAB-HTTP-001: Controller base class exists:", bool(http.Controller))
# → True

print("LAB-HTTP-001: http.request is LocalProxy:", "LocalProxy" in str(type(http.request)))
# → True

# Accessing http.request._get_current_object() outside a web context:
# → RuntimeError: object is not bound
# (werkzeug LocalProxy raises this when no request context is active)
```

**Actual output observed (oais_lab, --no-http shell):**
- `type(http.route)` → `<class 'function'>`
- `bool(http.Controller)` → `True`
- `"LocalProxy" in str(type(http.request))` → `True`
- `http.request._get_current_object()` → `RuntimeError: object is not bound` (confirmed expected behaviour per werkzeug `LocalProxy` contract)

## Lab Details

- Instance: oais_lab (isolated, no client data)
- Odoo version: 17.0
- Date: 2026-12-13
- Method: `odoo-bin shell --no-http` (heredoc)
- Evidence level: grandfathered — no log checksum (Phase 5; full protocol applies from Phase 5b per `lab/SETUP.md` §Evidence Capture Protocol)

## Sources

- SRC-002 — `official-docs/v17/architecture/http.rst` (odoo/documentation@fbf3e3a6)
