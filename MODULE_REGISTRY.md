# Module Registry — Software Factory Governance

This registry records all components, subsystems, shared capabilities, and infrastructure
elements of the software-factory-governance repository. It follows the standard defined
in `governance/REGISTRY_STANDARD.md`.

---

## Registry Format

| Field | Description |
|-------|-------------|
| ID | Unique registry identifier (REG-NNN) |
| Name | Component name |
| Type | SHARED_CAPABILITY / STANDARD / TEMPLATE / TOOLING / CI |
| Status | ACTIVE / DEPRECATED / PLANNED |
| Path | Root path in this repository |
| Decision | DEC-xxx that authorises this component |
| Added | ISO date of registration |
| Description | One-line description |

---

## Components

| ID | Name | Type | Status | Path | Decision | Added | Description |
|----|------|------|--------|------|----------|-------|-------------|
| REG-001 | Odoo Architecture Intelligence System (OAIS) | SHARED_CAPABILITY | ACTIVE | `odoo-architecture-intelligence/` | DEC-013 | 2026-11-25 | Version-isolated Odoo architecture knowledge base; 16 domains; 6 epistemic layers; Phase 4 COMPLETE (DEC-025): 208 RST files (Community) + 11 source-code refs + OCA index (5/5); 20 intelligence files AI_GENERATED in `intelligence/v17/`; SOURCE_REGISTER SRC-001–SRC-021; SRC-002/013/019/020 SOURCE_VERIFIED; Phase 5 COMPLETE (DEC-026, 2026-12-13): 5 lab-verified findings; SRC-001/002 LAB_VERIFIED; Phase 5b COMPLETE (DEC-027, 2026-12-14): 7 additional findings (LAB-ACC-002, LAB-INV-002, LAB-SAL-002, LAB-PRC-002, LAB-HR-002, LAB-PRJ-002, LAB-HTTP-002); 12 total lab-verified findings; domains now lab-verified: Accounting, Inventory, Sales, Procurement, HR, Project, HTTP live dispatch; SRC-004/008/010/011/019/020 LAB_VERIFIED; full Evidence Capture Protocol (tee-log, SHA-256, SETUP.md commit) applied to all Phase 5b findings |
| REG-002 | Governance Standards | STANDARD | ACTIVE | `governance/` | DEC-001 | 2026-05-29 | Master governance standards for all Software Factory projects |
| REG-003 | Governance Templates | TEMPLATE | ACTIVE | `templates/` | DEC-001 | 2026-05-29 | Reusable document templates for governed repositories |
| REG-004 | Autonomous Agent Team / Platform Profiles | SHARED_CAPABILITY | ACTIVE | `Autonomous-agent-Team/` | DEC-001 | 2026-05-29 | Platform profiles restricting project scope (e.g. Odoo 17 Community only); docs standards (REG-013) and agent prompts (REG-011) registered separately |
| REG-005 | Governance Gate CI Stub | CI | ACTIVE | `.github/workflows/governance.yml` | DEC-014 | 2026-11-25 | Reserves `governance / gate` check name; full G1/G2/G3 CI is Phase 4 |
| REG-006 | Gov Tooling Configuration | TOOLING | ACTIVE | `.governance.json` | DEC-014 | 2026-11-25 | Pod registration and code-path configuration for `gov` CLI tooling |
| REG-007 | Agent Rules (AGENTS.md) | TOOLING | ACTIVE | `AGENTS.md` | DEC-014 | 2026-11-25 | Mandatory agent instructions for all tools working in this repository |
| REG-008 | AOP-013 Execution Authority Framework | SHARED_CAPABILITY | ACTIVE | `enhancements/AOP-013/` | DEC-015 | 2026-06-25 | Agent execution authority levels, approval matrix, authority register, and Phase B/C pilot documentation |
| REG-009 | AOP-014 Development Environment Trust Profile | SHARED_CAPABILITY | ACTIVE | `enhancements/AOP-014/` | DEC-018 | 2026-06-25 | Command classification matrix, whitelist/blacklist recommendations, trust profile; deployed to NADF only (DEC-019) |
| REG-010 | Project-level Governance Enforcement Hook | TOOLING | ACTIVE | `.claude/` | DEC-022 | 2026-12-02 | Fallback write-blocking hook (`hooks/gov_bootstrap.sh` + `settings.json`); activates only when user-level governance gateway is absent |
| REG-011 | Agent Prompts Library | SHARED_CAPABILITY | ACTIVE | `Autonomous-agent-Team/prompts/` | DEC-015 | 2026-06-25 | Claude Code prompt templates for A1 Orchestrator, D1–D4 Delivery agents, G1–G3 Governance reviewers |
| REG-012 | Governance Approval Register Template | TEMPLATE | ACTIVE | `templates/GOVERNANCE_APPROVAL_REGISTER_TEMPLATE.md` | DEC-020 | 2026-06-26 | Blank reusable GAR template; mandatory for all project repositories per AOP-015 standard |
| REG-013 | Autonomous Agent Team Documentation Standards | STANDARD | ACTIVE | `Autonomous-agent-Team/docs/` | DEC-015 | 2026-06-25 | 22 Software Factory operating standards covering authority, escalation, work packages, CI/CD, platform profiles, and agent operating manual |
| REG-014 | Governance Enforcement Engine | TOOLING | ACTIVE | `enforcement/` | DEC-028, DEC-029, DEC-031 | 2026-12-18 | Python governance gateway (govcore.py v1.1.1): Claude Code hooks, `gov` CLI (status/start/review/verify/worktree/onboard/protect), git hooks, CI docs-gate; worktree-aware from v1.1.0; tag-push ship-gate fix from v1.1.1; `gov brief <WP-ID>` command planned (DEC-031 — implementation PR pending) |
| REG-015 | Governance Gate CI Workflow | TOOLING | ACTIVE (STUB) | `.github/workflows/governance-gate.yml` | DEC-030 | 2026-12-18 | Reusable GitHub Actions workflow satisfying `governance / gate` required status check. Currently a stub (always passes). GUARD: must not be tagged `gate-vN` or made a required check in child repos until replaced by full implementation (Phase 4). Full gate will run gov verify in CI. |

---

## Notes

- Components registered here are those that are shared across projects or that represent
  significant infrastructure. Project-specific modules are registered in their own
  pod's `MODULE_REGISTRY.md`.
- The OAIS (REG-001) is the first shared capability registered in this repository.
  Future shared capabilities (reusable modules, shared scripts) will follow.
- `governance/REGISTRY_STANDARD.md` defines what must be registered and how.
