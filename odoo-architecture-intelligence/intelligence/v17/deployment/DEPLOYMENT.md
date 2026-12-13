<!--
oais:version: 17
oais:edition: Community
oais:domain: Deployment
oais:status: AI_GENERATED
oais:source: SRC-002,SRC-013,SRC-012
oais:date: 2026-12-12
oais:lab_verified: false
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Deployment

**Status:** AI_GENERATED — derived from official-docs/v17/deployment/ (SRC-013) and Odoo.sh documentation (SRC-013). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo 17 Community can be deployed in three ways: **On-Premise** (self-hosted), **Odoo.sh** (Odoo's managed PaaS), or **Odoo Online** (SaaS, Enterprise only). The SF environment uses on-premise for active projects and Odoo.sh patterns for CI/staging guidance.

---

## On-Premise deployment

### Database registration
Databases require an Odoo Enterprise subscription code registered via the app dashboard banner. Community edition does not require registration but misses Enterprise features.

### Duplicating databases (drill copies)
Access `/web/database/manager` to duplicate a database. When duplicating, check **Neutralize** to execute `neutralize.sql` scripts per module — this prevents scheduled actions, outgoing email, and payment providers from firing in a test copy.

**SF requirement:** Always use a neutralized drill copy for UAT and testing. Never test on a live production database (CLAUDE.md §5).

### Common on-premise operations
| Operation | Method |
|-----------|--------|
| Install module | Apps menu or `odoo-bin -d DB -i MODULE` |
| Update module | `odoo-bin -d DB -u MODULE` |
| Start server | `odoo-bin -c odoo.conf` |
| Database backup | `pg_dump` + filestore copy |
| Restore | `pg_restore` + filestore restore |

### Configuration file (`odoo.conf`)
Key parameters:

| Parameter | Purpose |
|-----------|---------|
| `db_host`, `db_port`, `db_user`, `db_password` | PostgreSQL connection |
| `addons_path` | Comma-separated paths to addons directories |
| `data_dir` | Filestore and sessions location |
| `xmlrpc_port` | HTTP port (default 8069) |
| `workers` | Number of worker processes (0 = single-thread dev mode) |
| `limit_memory_hard` | Hard RSS memory limit per worker (bytes) |
| `log_level` | `info` / `debug` / `warning` |
| `proxy_mode` | True when behind a reverse proxy (nginx/Apache) |

### Reverse proxy (nginx)

Recommended for production. Key nginx directives:
- `proxy_pass http://localhost:8069`
- `proxy_set_header X-Forwarded-For`
- `proxy_set_header X-Forwarded-Proto`

Enable `proxy_mode = True` in `odoo.conf` when behind a proxy.

---

## Odoo.sh (PaaS)

Odoo.sh is a managed Platform-as-a-Service that integrates with GitHub. Each Odoo.sh project is linked to a GitHub repository. Three environment types:

| Type | Purpose |
|------|---------|
| Production | Live database; protected from accidental changes |
| Staging | Test builds; auto-created from production copy |
| Development | Feature branch builds; isolated from production |

### Branching model
- `main` branch → Production build.
- Merge to `main` → triggers production upgrade.
- Feature branches → Development builds.
- Staging branches → Staging builds (created manually from production).

### Containers
Each build runs in an isolated Ubuntu-based Linux namespace container. The directory structure:
```
/home/odoo/
  backup.daily/        — automated daily backups
  data/
    filestore/         — binary field attachments
    sessions/          — user sessions
  logs/
    odoo.log           — running server log
    install.log        — module installation log
    update.log         — module update log
  src/
    odoo/              — Odoo core
    enterprise/        — Enterprise addons (if applicable)
    <repo>/            — custom modules
```

Python dependencies: add `requirements.txt` at the repository root. Odoo.sh installs them automatically in each build container.

### Submodules
OCA or third-party addons can be added as Git submodules. Odoo.sh recursively resolves `requirements.txt` from submodule parent folders.

### Scheduled actions
Odoo.sh runs scheduled actions (`ir.cron`) only in the **Production** build. Staging and Development builds have cron disabled by default to prevent test data interference.

---

## Hosting modes (SRC-013)

| Mode | Who manages infra | Use case |
|------|------------------|---------|
| On-Premise | Customer / SF | Full control; required for air-gapped or regulated environments |
| Odoo.sh | Odoo S.A. | Managed PaaS; recommended for most SaaS deployments |
| Odoo Online | Odoo S.A. | SaaS; Enterprise only; no custom modules |

---

## Neutralized database

A neutralized database (`neutralize.sql` scripts applied) prevents:
- Scheduled actions from running.
- Outgoing emails from sending.
- Payment provider callbacks from firing.
- External API integrations from triggering.

This is the standard for all test/staging databases. The SF governance standard requires a neutralized drill copy before any live database change.

---

## Upgrade process

Odoo version upgrades (e.g. 16 → 17) require:
1. Database upgrade via Odoo's official upgrade service or `odoo-bin --upgrade-path`.
2. Module upgrades (OCA/custom modules must be migrated to the new version).
3. Test on a staging copy before production.

See `official-docs/v17/upgrades/upgrade.rst` (SRC-007) for the full upgrade reference.

---

## SF Project Guidance

- SF projects (FamOil, WamaCare, NADF, CBN) use on-premise Odoo on Hetzner servers; backup before every live change (CLAUDE.md §5).
- Always neutralize copies used for UAT — this is enforced by the governance hook.
- Use `workers = 0` (single-thread) only for development; set `workers >= 2` for production.
- Enable `proxy_mode = True` when fronting with nginx or Caddy.
- For Odoo.sh projects: treat staging builds as drill copies; never promote to production without governance gate passing.

---

## Lab Evidence

Not lab-verified in Phase 5 — `oais:lab_verified: false`. The observations below are **incidental** to the Module System finding (LAB-MOD-001) and do not constitute verified deployment-pipeline claims. Deployment-specific lab verification (odoo.sh provisioning, on-premise Docker startup, multi-instance Nginx proxy) requires a live deployment environment and is deferred to Phase 5b or Phase 6.

**Incidental observations from LAB-MOD-001 session (oais_lab, Odoo 17.0, 2026-12-13):**
- `--stop-after-init -i base` runs cleanly to completion — confirms the Odoo startup CLI flag works for single-module initialisation
- 25 modules load on a fresh base install (see `verified-findings/lab-verified/LAB-MOD-001.md` for the full module list)

These observations confirm the _installation mechanism_ works; they do not verify deployment topology, reverse proxy configuration, or multi-process setup.

## Sources

- SRC-013: `official-docs/v17/deployment/` (odoo_sh/, on_premise.rst, hosting.rst, neutralized_database.rst)
- SRC-007: `official-docs/v17/upgrades/upgrade.rst` — upgrade reference
- SRC-002: `official-docs/v17/architecture/` — framework context
