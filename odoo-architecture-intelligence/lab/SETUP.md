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
| venv | `/Users/aliyuumaru/OdooFolder/odoo17/odoo/venv/` |
| odoo-bin | `/Users/aliyuumaru/OdooFolder/odoo17/odoo/odoo-bin` |

---

## Start Command

```bash
source /Users/aliyuumaru/OdooFolder/odoo17/odoo/venv/bin/activate
python /Users/aliyuumaru/OdooFolder/odoo17/odoo/odoo-bin \
  -d oais_lab \
  --db_user=odoo \
  --port=8073 \
  --without-demo=all \
  --addons-path=/Users/aliyuumaru/OdooFolder/odoo17/odoo/addons \
  --data-dir=/tmp/oais_lab_data
```

## Shell (non-interactive verification)

```bash
source /Users/aliyuumaru/OdooFolder/odoo17/odoo/venv/bin/activate
python /Users/aliyuumaru/OdooFolder/odoo17/odoo/odoo-bin shell \
  -d oais_lab \
  --db_user=odoo \
  --addons-path=/Users/aliyuumaru/OdooFolder/odoo17/odoo/addons \
  --no-http
```

---

## Initialization

```bash
# One-time: install base module to bootstrap the ORM
source /Users/aliyuumaru/OdooFolder/odoo17/odoo/venv/bin/activate
python /Users/aliyuumaru/OdooFolder/odoo17/odoo/odoo-bin \
  -d oais_lab \
  --db_user=odoo \
  --stop-after-init \
  -i base \
  --without-demo=all \
  --addons-path=/Users/aliyuumaru/OdooFolder/odoo17/odoo/addons \
  --data-dir=/tmp/oais_lab_data
```

Completed: 2026-12-13.

---

## Safety Rules

- Do not import any file from a client project (FamOil, WamaCare, NADF, CBN, Ferma) into this database.
- Do not expose port 8073 outside localhost.
- This database may be dropped and recreated at any time — `dropdb -U odoo oais_lab`.
- All test modules go in `/tmp/oais_lab_addons/` (not committed to any client repo).

---

## Teardown

```bash
dropdb -U odoo oais_lab
rm -rf /tmp/oais_lab_data /tmp/oais_lab_addons
```
