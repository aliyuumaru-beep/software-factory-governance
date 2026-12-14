# OAIS Lab — Setup Notes

**Purpose:** Isolated Odoo 17 Community instance for OAIS Phase 5 lab verification (DEC-026).
**Status:** ACTIVE — initialized 2026-12-13
**Decision:** DEC-026

---

## Instance Details

| Field | Value |
|-------|-------|
| Odoo version | 17.0 (same codebase as FamOil) |
| Database name | `oais_lab` |
| PostgreSQL role | `odoo` (local socket, port 5432) |
| Odoo port | 8073 |
| Addons path | `odoo/addons` only (no custom addons) |
| Data dir | `/tmp/oais_lab_data` |
| Client data | NONE — throwaway DB, do not import any client data |
| venv | `$ODOO17_ROOT/venv/` |
| odoo-bin | `$ODOO17_ROOT/odoo-bin` |

Set `ODOO17_ROOT` to the path of your Odoo 17 source checkout (the directory containing `odoo-bin`).

---

## Start Command

```bash
source $ODOO17_ROOT/venv/bin/activate
python $ODOO17_ROOT/odoo-bin \
  -d oais_lab \
  --db_user=odoo \
  --port=8073 \
  --without-demo=all \
  --addons-path=$ODOO17_ROOT/addons \
  --data-dir=/tmp/oais_lab_data
```

## Finding ID Naming Convention

**Registered findings** (formal, file-backed): `LAB-{DOMAIN}-{NNN}.md` in `verified-findings/lab-verified/` — e.g., `LAB-ORM-001`, `LAB-SEC-001`. These are the only findings with epistemic status in the OAIS.

**Informal session claims** (evidence prose in intelligence files): labelled `CLAIM-A`, `CLAIM-B`, etc., within a `## Lab Evidence` section. These are supporting observations recorded during the same session as the formal finding — they are not separate registered findings and do not have their own files.

If you see a label like `LAB-003`, `LAB-007`, or `LAB-015` in an intelligence file, it is a stale informal session counter from before this naming convention was introduced. It refers to an execution step within the named formal finding's session, not a missing registered finding. All updated files use `CLAIM-N` labels instead.

---

## Shell (non-interactive verification)

```bash
source $ODOO17_ROOT/venv/bin/activate
python $ODOO17_ROOT/odoo-bin shell \
  -d oais_lab \
  --db_user=odoo \
  --addons-path=$ODOO17_ROOT/addons \
  --no-http
```

---

## Initialization

```bash
# One-time: install base module to bootstrap the ORM
source $ODOO17_ROOT/venv/bin/activate
python $ODOO17_ROOT/odoo-bin \
  -d oais_lab \
  --db_user=odoo \
  --stop-after-init \
  -i base \
  --without-demo=all \
  --addons-path=$ODOO17_ROOT/addons \
  --data-dir=/tmp/oais_lab_data
```

Completed: 2026-12-13.

---

## Evidence Capture Protocol

**Applies from Phase 5b onwards. Phase 5 findings are grandfathered.**

Each lab session that produces a `LAB_VERIFIED` finding must:

1. **Capture a session log** — tee the shell heredoc output to a named log file:
   ```bash
   python /path/to/odoo-bin shell -d oais_lab ... --no-http 2>&1 <<'PYEOF' | tee /tmp/oais_lab_$(date +%Y%m%d_%H%M%S).log
   # ... verification code ...
   PYEOF
   ```
2. **Record provenance in the finding file** — each `verified-findings/lab-verified/LAB-*.md` must include in its `## Lab Details` section:
   - `Log file:` — the filename of the tee log
   - `SHA-256:` — the SHA-256 checksum of that log file (`shasum -a 256 <logfile>`)
   - `SETUP.md commit:` — the git commit of this SETUP.md at the time the session ran (`git rev-parse HEAD:odoo-architecture-intelligence/lab/SETUP.md`)
3. **Commit the log** only if it contains no personal data or credentials. If the log is too large or contains sensitive paths, omit it and note `log: not committed — size/sensitivity` in the finding file.

This protocol closes the provenance gap identified in G1 Review Round 1 (DEC-026, 2026-12-13).

---

## Safety Rules

- Do not import any file from a client project (FamOil, WamaCare, NADF, CBN, Ferma) into this database.
- Do not expose port 8073 outside localhost.
- This database may be dropped and recreated at any time — `dropdb -U odoo oais_lab`.
- All test modules go in `/tmp/oais_lab_addons/` (not committed to any client repo).

---

## Module Installation History

Modules installed in `oais_lab` database (cumulative, `--stop-after-init`):

| Date | Module | Decision | Finding |
|------|--------|----------|---------|
| 2026-12-13 | base | DEC-026 | LAB-ORM-001, LAB-SEC-001, LAB-ACT-001, LAB-HTTP-001, LAB-MOD-001 |
| 2026-12-13 | base_automation | DEC-026 | LAB-ACT-001 |
| 2026-12-14 | account | DEC-027 | LAB-ACC-002 |
| 2026-12-14 | stock | DEC-027 | LAB-INV-002 |
| 2026-12-14 | sale | DEC-027 | LAB-SAL-002 |
| 2026-12-14 | purchase | DEC-027 | LAB-PRC-002 |
| 2026-12-14 | hr | DEC-027 | LAB-HR-002 |
| 2026-12-14 | project | DEC-027 | LAB-PRJ-002 |

All installs used `--without-demo=all --addons-path=$ODOO17_ROOT/addons --data-dir=/tmp/oais_lab_data`.

---

## Teardown

```bash
dropdb -U odoo oais_lab
rm -rf /tmp/oais_lab_data /tmp/oais_lab_addons
```
