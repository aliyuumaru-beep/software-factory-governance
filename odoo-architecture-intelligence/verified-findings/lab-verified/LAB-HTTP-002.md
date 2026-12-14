<!--
oais:version: 17
oais:edition: Community
oais:status: LAB_VERIFIED
oais:source: SRC-002
oais:lab_instance: oais_lab
oais:lab_date: 2026-12-14
-->

# LAB-HTTP-002 — HTTP: live /web/health endpoint responds {"status": "pass"}

**Status:** LAB_VERIFIED — reproduced in isolated Odoo 17.0 Community instance (`oais_lab`, 2026-12-14). NOT official Odoo documentation.
**Decision:** DEC-027

## Claim

A running Odoo 17 Community instance serves HTTP requests. The `/web/health` endpoint returns `{"status": "pass"}` when the server is operational. This extends LAB-HTTP-001 (structural verification only) to confirm live HTTP dispatch.

## Evidence

```
{"status": "pass"}
```

Curl command: `curl -s http://localhost:8073/web/health`
Server started with: `odoo-bin -d oais_lab --http-port=8073 --addons-path=... --data-dir=...`
Port readiness check: `nc -z localhost 8073` returned 0 after 2 seconds.

## Lab Details

- Instance: oais_lab (isolated, no client data; all 6 functional modules installed)
- Odoo version: 17.0
- Date: 2026-12-14
- Method: background `odoo-bin` server + `curl localhost:8073/web/health` (tee'd)
- Log file: /tmp/oais_lab_20261214_http.log
- SHA-256: 6d84903ceab7b10fc6859ebd774dd6331778dd34a1eaf492f2dce258d78bd719
- SETUP.md commit: 5781b7d9dcb016ffa21f540ec12929b0924e188c

## Sources

- SRC-002 — `official-docs/v17/architecture/http.rst` (odoo/documentation@fbf3e3a6)
