# Lab-Verified Findings — Index

**Layer:** OAIS verified-findings / lab-verified
**Decision:** DEC-026 (Phase 5 — 2026-12-13)
**Status:** 5 findings registered

---

## Registered Findings

| ID | Domain | Claim | Date | Evidence Level |
|----|--------|-------|------|----------------|
| [LAB-ORM-001](LAB-ORM-001.md) | ORM and Models | Computed fields (`@api.depends`, `store=True`), search/browse, exceptions | 2026-12-13 | grandfathered — no log checksum |
| [LAB-SEC-001](LAB-SEC-001.md) | Security | `ir.rule` + `ir.model.access` + `AccessError` | 2026-12-13 | grandfathered — no log checksum |
| [LAB-ACT-001](LAB-ACT-001.md) | Workflow and Automation | `ir.actions.server` state types (5); `base.automation` trigger types (18) | 2026-12-13 | grandfathered — no log checksum |
| [LAB-HTTP-001](LAB-HTTP-001.md) | Controllers and HTTP | `@http.route`, `Controller`, `request` LocalProxy | 2026-12-13 | grandfathered — no log checksum |
| [LAB-MOD-001](LAB-MOD-001.md) | Module System | Manifest required keys; 25 modules on fresh base install | 2026-12-13 | grandfathered — no log checksum |

---

## Naming Convention

Registered finding IDs follow the pattern `LAB-{DOMAIN}-{NNN}` and always have a corresponding `.md` file in this directory.

Informal claim labels (`CLAIM-A`, `CLAIM-B`) appear in the `## Lab Evidence` sections of intelligence files. They are supporting observations from the same session as the formal finding — they are not separate registered findings and do not have files here.

See `lab/SETUP.md` §Finding ID Naming Convention for the full explanation.

---

## Evidence Level — Phase 5 Grandfathering

All 5 Phase 5 findings carry `evidence level: grandfathered — no log checksum`. This means no tee-log, SHA-256 checksum, or SETUP.md commit reference was captured for these sessions. The DEC-026 minimum provenance requirement (Odoo version, DB name, command, observed output) is met in each finding file. The full Evidence Capture Protocol (`lab/SETUP.md` §Evidence Capture Protocol) applies from Phase 5b onwards without grandfathering.

---

*Created: 2026-12-13 — DEC-026 Phase 5*
