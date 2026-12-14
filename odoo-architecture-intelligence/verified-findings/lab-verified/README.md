# Lab-Verified Findings — Index

**Layer:** OAIS verified-findings / lab-verified
**Decision:** DEC-026 (Phase 5 — 2026-12-13) / DEC-027 (Phase 5b — 2026-12-14)
**Status:** 12 findings registered

---

## Registered Findings

| ID | Domain | Claim | Date | Evidence Level |
|----|--------|-------|------|----------------|
| [LAB-ORM-001](LAB-ORM-001.md) | ORM and Models | Computed fields (`@api.depends`, `store=True`), search/browse, exceptions | 2026-12-13 | grandfathered — no log checksum |
| [LAB-SEC-001](LAB-SEC-001.md) | Security | `ir.rule` + `ir.model.access` + `AccessError` | 2026-12-13 | grandfathered — no log checksum |
| [LAB-ACT-001](LAB-ACT-001.md) | Workflow and Automation | `ir.actions.server` state types (5); `base.automation` trigger types (18) | 2026-12-13 | grandfathered — no log checksum |
| [LAB-HTTP-001](LAB-HTTP-001.md) | Controllers and HTTP | `@http.route`, `Controller`, `request` LocalProxy | 2026-12-13 | grandfathered — no log checksum |
| [LAB-MOD-001](LAB-MOD-001.md) | Module System | Manifest required keys; 25 modules on fresh base install | 2026-12-13 | grandfathered — no log checksum |
| [LAB-ACC-002](LAB-ACC-002.md) | Accounting | account.move move_type; account.account account_type; 8 journals (5 types) | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |
| [LAB-INV-002](LAB-INV-002.md) | Inventory | stock.move states (7); 1 default warehouse; stock.quant quantity | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |
| [LAB-SAL-002](LAB-SAL-002.md) | Sales | sale.order states (4); sale.order.line; product.pricelist | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |
| [LAB-PRC-002](LAB-PRC-002.md) | Procurement | purchase.order states (6); purchase.order.line | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |
| [LAB-HR-002](LAB-HR-002.md) | HR | hr.employee (job_id); hr.department; hr.leave requires hr_holidays | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |
| [LAB-PRJ-002](LAB-PRJ-002.md) | Project | project.project (privacy_visibility); project.task states (6); project.task.type | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |
| [LAB-HTTP-002](LAB-HTTP-002.md) | Controllers and HTTP | /web/health returns {"status": "pass"} (live dispatch) | 2026-12-14 | full ECP — SHA-256 + SETUP.md commit |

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
*Phase 5b findings added: 2026-12-14 — DEC-027*
