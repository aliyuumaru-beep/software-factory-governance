# Changelog

All notable governance changes to the Software Factory Governance Repository are documented here.

This file follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) conventions.
Governance versions follow semantic versioning: MAJOR.MINOR.PATCH.

- **MAJOR** — breaking changes to governance standards that require project-level action
- **MINOR** — new standards, templates, or significant additions
- **PATCH** — corrections, clarifications, or minor additions

---

## [Unreleased] — DEC-031 DRAFT proposed 2026-12-18

### Proposed
- **OAIS-driven Coding Brief (DEC-031 DRAFT):** `gov brief <WP-ID>` command proposed.
  Reads WP spec + OAIS `intelligence/` + `source-code-refs/` files and produces a
  pre-code architecture brief; G1 post-code review checks compliance and REJECTs
  threshold WPs with no brief. Awaiting sponsor approval; no code changed.

---

## [2.7.2] — 2026-12-18

### Fixed
- **CI deadlock: governance-gate.yml missing (DEC-030):** `governance / gate` required status
  check was activated in the branch ruleset (DEC-028) before `governance-gate.yml` existed,
  blocking all PR merges. Added a stub reusable workflow (REG-015) that always passes; local
  enforcement (`gov review` → `gov verify`) unchanged and remains the primary gate.
  Guard: stub must not be tagged `gate-vN` or made a required check in child repos until
  replaced by full implementation (Phase 4, 2026-Q4). Guard note added to
  `enforcement/templates/caller-workflow.yml` and `enforcement/SPEC.md` §L4.
  Bootstrap: `governance.yml` `uses:` changed to relative path so PR #15 can self-pass;
  Phase 4 must revert to `@main` when the full gate replaces the stub.

---

## [2.7.1] — 2026-12-18

### Fixed
- **Tag-push ship-gate false positive (DEC-029):** `git push origin <tag>` from a governed repo
  was incorrectly blocked by the ship gate ("You are on protected branch 'main'"). Tags point
  to already-merged reviewed commits — ship gate checks are not appropriate.
  - `hook_pre_tool` (Claude pre-tool hook): tag targets verified via `git rev-parse --verify`; ship_problems()
    skipped for tag-only pushes.
  - `cmd_githook pre-push` (git pre-push hook): remote refs starting with `refs/tags/` bypass
    ship_problems(). Force-push remains denied.
  - 19 new regression tests (TC-1–TC-19); 107/109 total pass (2 pre-existing unrelated failures).
  - Both hooks require tagged commit reachable from `origin/main` (exact line match, closes substring bypass).
  - Pre-push hook also requires remote sha all-zeros (new tag only, not overwrite); pre-tool hook relies on git rejecting non-forced tag updates and the force-push check.
  - Combined short flags like `-fd`/`-df` now detected as destructive in pre-tool hook (TC-17/TC-18).
  - `--tags`/`--follow-tags` treated as non-bypass (pushes every local tag, TC-19).

---

## [2.7.0] — 2026-12-15

### Added
- **Git worktree support in governance engine (DEC-028):** enforcement gateway v1.1.0
  - `repo_for()` now follows `--git-common-dir` when `.git` is a file (linked worktree) so sessions started inside a worktree find `.governance.json` in the main working tree
  - `Repo` gains `ops_root` attribute: branch/HEAD/diff queries use the worktree checkout; config loads from main root — both correct simultaneously
  - `hook_session_start` reports worktree context ("started inside a worktree of …")
  - `gov worktree add <WP-ID>` convenience command: creates worktree, checks out feature branch, registers work-item ticket
  - `ensure_dirs()` now called at `main()` start, fixing FileNotFoundError on first hook fire
  - `register()` resolves linked worktrees to main checkout before adding to `config["repos"]`
  - Backward compatible: repos with `.governance.json` tracked in git continue to work unchanged
- **`enforcement/` added to `code_paths`** in `.governance.json` (REG-014 now protected)
- **REG-014** registered: Governance Enforcement Engine (`enforcement/`)

### Changed
- Governance engine version: `1.0.0` → `1.1.0`

### Fixed (security — G3 E3 escalation response)
- **`session_state()` path traversal guard restored** — `os.path.basename()` + character sanitisation prevents crafted `session_id` from writing outside `STATE_DIR` (G3 review 2026-11-13 requirement)
- **R9 write-method detection restored to full set** — adds `touch`, `ln`, `truncate`, `chmod`, `dd`, `install`, `perl`, `ruby`, `node` back to the write-pattern regex; closes gap where governance settings could be cleared via `touch .claude/settings.json`
- **`enforcement/install.sh` AI-execution block restored** — a Claude session cannot self-deploy an unreviewed engine version; user must run install with `! GOV_ALLOW_INSTALL=1 bash enforcement/install.sh`
- **CI `governance-change` label gate restored for `enforcement/`** — future engine-only PRs correctly trigger the sponsor's mandatory review signal in CI

---

## [2.6.0] — 2026-12-14

### Added
- **OAIS Phase 5b (DEC-027):** Functional domain lab verification with full Evidence Capture Protocol
  - 7 new lab-verified findings: LAB-ACC-002, LAB-INV-002, LAB-SAL-002, LAB-PRC-002, LAB-HR-002, LAB-PRJ-002, LAB-HTTP-002
  - Installed account, stock, sale, purchase, hr, project modules in isolated oais_lab instance
  - LAB-HTTP-002: live /web/health endpoint confirmed returning {"status": "pass"}
  - All findings include tee-log SHA-256 checksum and SETUP.md commit pin (full ECP)
  - 7 intelligence files promoted: oais:lab_verified = true, oais:lab_date = 2026-12-14
  - SRC-004, SRC-008, SRC-010, SRC-011, SRC-019, SRC-020 promoted to LAB_VERIFIED
  - lab/SETUP.md: Module Installation History table added
  - ACQUISITION_PLAN: coverage table updated (12 total lab-verified findings)
  - DEC-027 status: COMPLETE

---

## [2.5.0] — 2026-12-13

### Added (OAIS Phase 5 — lab verification, DEC-026)

- `odoo-architecture-intelligence/lab/SETUP.md` — isolated Odoo 17 Community lab instance documentation (oais_lab, port 8073, throwaway DB, no client data)
- `odoo-architecture-intelligence/verified-findings/lab-verified/LAB-ORM-001.md` — computed fields: res.partner 29 computed fields, 10 stored (store=True)
- `odoo-architecture-intelligence/verified-findings/lab-verified/LAB-SEC-001.md` — security: ir.rule (2 rules on res.partner, global_ field) + ir.model.access (4 entries, check() method)
- `odoo-architecture-intelligence/verified-findings/lab-verified/LAB-ACT-001.md` — server actions: 5 state types confirmed; base.automation 18 trigger types confirmed
- `odoo-architecture-intelligence/verified-findings/lab-verified/LAB-HTTP-001.md` — HTTP routing: http.route function + Controller class + request LocalProxy confirmed
- `odoo-architecture-intelligence/verified-findings/lab-verified/LAB-MOD-001.md` — module manifest required keys confirmed; fresh install = 25 modules

### Changed (OAIS Phase 5)

- `SOURCE_REGISTER.md`: SRC-001 and SRC-002 promoted to LAB_VERIFIED; status header updated
- 20 intelligence files (architecture × 10, functional × 9, deployment × 1): `oais:lab_verified` frontmatter added; `## Lab Evidence` section added citing LAB-ORM-001 through LAB-MOD-001 where verified, deferred note where not
- `DECISION_LOG.md`: DEC-026 status → COMPLETE
- `IMPLEMENTATION_HISTORY.md`: IMP-017 added
- `MODULE_REGISTRY.md`: REG-001 updated with Phase 5 completion note
- `ACQUISITION_PLAN.md`: status header updated to PHASE 5 COMPLETE
- `ROADMAP.md`: OAIS Phase 5 roadmap item marked COMPLETE

---

## [2.4.0] — 2026-12-12

### Added

- **OAIS Phase 4 — intelligence layer population (DEC-025)**
  - `intelligence/v17/` populated: 20 AI-generated domain summary files (10 architecture + 10 functional/deployment/cross-module)
  - `official-docs/v17/architecture/user_interface/` sub-pages: 4 RST files acquired (view_records, view_architectures, scss_inheritance, icons) — views reference consolidated here at pinned commit `fbf3e3a6`, not in `views/` sub-directory
  - `INDEX.md` normalised: HR and Project domain entries expanded from directory-level to individual file rows (consistent with Domains 7–11)
  - `SOURCE_REGISTER.md` — SRC-021 added (user_interface sub-pages); selected entries promoted to `SOURCE_VERIFIED`
  - `DOWNLOAD_FAILURES.md` — Phase 4 resolution documented; all Phase 4 cleanup items closed
  - `DEC-023` status corrected to `COMPLETE`

---

## [2.3.7] — 2026-12-10

### Fixed

- `DOWNLOAD_FAILURES.md` frontmatter `oais:date` corrected from `2026-12-06` to `2026-12-09` (G2 Round 11 nit #1)
- `CHANGELOG.md` [2.3.0] parenthetical domain sub-counts restated as Phase-3-only additions: inventory (9), manufacturing (19), procurement (7), sales (15), website (7), deployment (8) = 65 (G2 Round 11 nit #2)
- `INDEX.md` HR/Project domain headings: label corrected from "outside original 15-domain scheme" to "outside Domains 1-15 (Domain 16 Cross-Module preserved)" (G1 Round 12 nit)

---

## [2.3.6] — 2026-12-09

### Fixed
- **OAIS Phase 3 Round 9 (G2 nits)**
  - CHANGELOG.md [2.3.0] total-212 line annotated with cross-reference to [2.3.1] correction (matches HR and ACQUISITION_PLAN annotation pattern)
  - DOWNLOAD_FAILURES.md: added "Phase 4 cleanup items" section documenting INDEX.md sub-page grouping inconsistency between HR/Project (directory-level) and Domains 7-11 (file-level)

---

## [2.3.5] — 2026-12-09

### Fixed
- **OAIS Phase 3 Round 8 (G2 F-01/F-02/F-03 blocking + nits)**
  - Added ~59 missing INDEX.md sub-page entries for Domains 7-11: inventory picking methods/reservation/removal/valuation sub-pages; manufacturing shop_floor/basic_setup/workflows/reporting/advanced_configuration sub-pages; procurement manage_deals/products/advanced sub-pages; sales send_quotations/invoicing/products_prices/amazon/ebay sub-pages; website reporting/configuration sub-pages (G2 F-01 blocking)
  - ACQUISITION_PLAN.md HR coverage row: moved "8 Enterprise-only" from Lab-verified column to footnote ¹; corrected Files-identified 50→42 (G2 F-03)
  - CHANGELOG.md [2.3.0] HR and total lines annotated with cross-reference to [2.3.1] correction (G2 F-02)

---

## [2.3.4] — 2026-12-09

### Fixed
- **OAIS Phase 3 Round 6 nits (G1 C-001; G2 F-01/F-02/F-03/F-04)**
  - ACQUISITION_PLAN.md: `Last updated` 2026-12-07→2026-12-09 (G1 C-001 / G2 F-02)
  - INDEX.md: `oais:date` and `Last updated` 2026-12-06→2026-12-09 (G2 F-03)
  - IMPLEMENTATION_HISTORY.md IMP-015: "132 RST files"→"124 RST files net" (132 acquired − 8 excluded) (G2 F-01)
  - DOWNLOAD_FAILURES.md: document that `web_design/elements.rst` and `web_design/visibility.rst` returned 404 upstream (G2 F-04)

---

## [2.3.3] — 2026-12-09

### Fixed
- **OAIS Phase 3 Round 5 nit (G1 C-001 / G2 F-01):** Update MODULE_REGISTRY.md REG-001 description: 212→204 RST files, note Community edition and Enterprise-only exclusion

---

## [2.3.2] — 2026-12-09

### Fixed
- **OAIS Phase 3 Round 4 post-review nits (G1 C-001/C-002; G2 F-01/F-02/F-03)**
  - Corrected SOURCE_REGISTER.md status header 212→204 and SRC-019 description: removed `payroll`, updated count to 42 RST files with Enterprise-only exclusion note (G1 C-001/C-002)
  - Updated IMPLEMENTATION_HISTORY.md IMP-015: Status `212/212`→`204/204`, HR row `50 RST`→`42 RST`, ACQUISITION_PLAN row `212 total`→`204 total` (G2 F-01)
  - Updated GOVERNANCE_APPROVAL_REGISTER.md DEC-024 ICT row: `212 RST`→`204 RST`; added 2026-12-09 maintenance log entry (G2 F-02)
  - Updated ROADMAP.md `Last Updated` to 2026-12-09 (G2 F-03)

---

## [2.3.1] — 2026-12-09

### Fixed
- **OAIS Phase 3 post-review corrections (G1 C-001, C-002; G2 F-01, F-02; G3 F-01)**
  - Removed 8 Enterprise-only `hr_payroll` RST files from Community collection (`hr/payroll.rst` + 7 sub-pages in `hr/payroll/`) per G1 blocking condition C-001; documented in DOWNLOAD_FAILURES.md under new "Enterprise-only" section
  - Added amazon/ebay Community edition confirmation evidence to DOWNLOAD_FAILURES.md (G1 C-002)
  - Updated `**Source:**` lines in all 5 OCA README files to cite `__manifest__.py` retrieval (G2 F-01)
  - Updated `SOURCE_REGISTER.md` `oais:date` and `**Last updated:**` to 2026-12-09 (G2 F-02 / G3 F-01)
  - Updated HR RST count 50→42 and total 212→204 across INDEX.md, ACQUISITION_PLAN.md, official-docs/v17/README.md, DOWNLOAD_FAILURES.md

---

## [2.3.0] — 2026-12-07

### Added

- **OAIS Phase 3 — documentation acquisition completion (DEC-024)**
  - 65 RST sub-page files for all toctree stubs deferred from Phase 2: inventory (9), manufacturing (19), procurement (7), sales (15), website (7), deployment (8) — Phase 3 additions per domain — `official-docs/v17/functional/` and `official-docs/v17/deployment/odoo_sh/`
  - 50 RST files for HR domain (`official-docs/v17/functional/hr/`): employees, attendances, time_off, payroll, recruitment, appraisals, referrals, fleet — with all sub-pages *(count corrected to 42 Community files in [2.3.1] — 8 Enterprise-only hr_payroll files excluded)*
  - 9 RST files for Project domain (`official-docs/v17/functional/project/`): project index, project_management, project_dashboard, tasks, tasks/ sub-pages
  - 8 RST files for amazon/ebay connectors (`functional/sales/amazon_connector/`, `functional/sales/ebay_connector/`) — edition confirmed Community
  - Total official-docs/v17/ RST files: 212 (Phase 2: 80 + Phase 3: 132) *(corrected to 204 in [2.3.1] — 8 Enterprise-only hr_payroll files excluded)*
  - OCA manifest-sourced descriptions applied to all 5 OCA domain READMEs (`oca/v17/`): accounting (16), inventory (16), manufacturing (15), hr (24), project (40) — replacing AI-inferred directory-name descriptions
  - `SOURCE_REGISTER.md` — SRC-019 (HR official docs) and SRC-020 (Project official docs) added; SRC-014–018 OCA descriptions updated with manifest provenance
  - `ACQUISITION_PLAN.md` — coverage table updated to 212 RST; Phase 3 scope boundary added *(total corrected to 204 in [2.3.1])*
  - `INDEX.md` — HR and Project domain sections added; status PHASE 3 COMPLETE
  - `DOWNLOAD_FAILURES.md` — replaced with Phase 3 resolution summary; remaining gaps (views.rst sub-pages, Domain 16) documented as Phase 4

---

## [2.2.1] — 2026-12-06

### Fixed

- `odoo-architecture-intelligence/official-docs/v17/architecture/views.rst` — added missing toctree-only stub (G1 C-001; file was claimed RETRIEVED in `official-docs/v17/README.md` but not created during Phase 2)
- RST count corrected from 79 to 80 across ACQUISITION_PLAN.md, INDEX.md, IMPLEMENTATION_HISTORY.md, CHANGELOG.md, and GOVERNANCE_APPROVAL_REGISTER.md
- `odoo-architecture-intelligence/official-docs/v17/DOWNLOAD_FAILURES.md` — added views.rst toctree row
- `odoo-architecture-intelligence/INDEX.md` Domain 3 — added views.rst row
- `DECISION_LOG.md` — restored DEC-022 Date/Type/Status header fields (dropped during merge conflict resolution); added DEC-023 scope amendment for frontmatter field rename
- `docs/governance/GOVERNANCE_APPROVAL_REGISTER.md` — corrected DEC-023 date from 2026-12-04 to 2026-12-02 (decision date, not execution date)
- `.markdownlint.yaml` — added MD058: false (pre-existing template table spacing); MD050 false positive resolved by backtick-escaping `__manifest__.py`

---

## [2.2.0] — 2026-12-04

### Added

**OAIS Phase 2 — Official Documentation Acquisition (DEC-023)**
- `odoo-architecture-intelligence/official-docs/v17/architecture/` — 12 RST files from `odoo/documentation 17.0` covering: ORM, HTTP/controllers, security, actions, module structure, mixins, reports, data files, frontend, user interface, backend overview (Domains 1–5; commit `fbf3e3a`)
- `odoo-architecture-intelligence/official-docs/v17/functional/accounting/` — 7 RST files: bank, customer invoices, get started, payments, reporting, taxes, vendor bills (Domain 6)
- `odoo-architecture-intelligence/official-docs/v17/functional/inventory/` — 10 RST files covering product management, tracking, valuation, warehouse management, replenishment, inbound/outbound flow (Domain 7)
- `odoo-architecture-intelligence/official-docs/v17/functional/manufacturing/` — 12 RST files covering BoM configuration, MO workflow, workflows, subcontracting (Domain 8)
- `odoo-architecture-intelligence/official-docs/v17/functional/procurement/` — 8 RST files covering RFQ/PO flow, blanket orders, reordering, UoM (Domain 9)
- `odoo-architecture-intelligence/official-docs/v17/functional/sales/` — 14 RST files covering quotations, invoicing policy, down payments, pricing, currencies (Domain 10)
- `odoo-architecture-intelligence/official-docs/v17/functional/website/` — 10 RST files covering pages, mail groups, configuration, domain names, multi-site, web design (Domain 11)
- `odoo-architecture-intelligence/official-docs/v17/testing/testing.rst` — developer testing reference (Domain 12)
- `odoo-architecture-intelligence/official-docs/v17/performance/performance.rst` — performance reference (Domain 13)
- `odoo-architecture-intelligence/official-docs/v17/upgrades/upgrade.rst` — upgrade reference (Domain 15)
- `odoo-architecture-intelligence/official-docs/v17/deployment/` — 4 RST files: on-premise deployment, hosting overview, Odoo.sh overview, neutralized database (Domain 14)
- `odoo-architecture-intelligence/source-code-refs/v17/community/` — all 11 reference files populated from `odoo/odoo@396bbff`: framework (ORM, model inheritance, module loading, security) and business-logic (accounting, automation/cron, manufacturing, procurement, sales/purchase, stock movements, web client/HTTP)
- `odoo-architecture-intelligence/SOURCE_REGISTER.md` — SRC-001 through SRC-018 registered with upstream commit pins and licence notes
- `odoo-architecture-intelligence/oca/v17/accounting/README.md` — 16 modules from `OCA/account-financial-tools@8a83b97`
- `odoo-architecture-intelligence/oca/v17/inventory/README.md` — 16 modules from `OCA/stock-logistics-warehouse@63baf7b`
- `odoo-architecture-intelligence/oca/v17/manufacturing/README.md` — 15 modules from `OCA/manufacture@6bb798c`
- `odoo-architecture-intelligence/oca/v17/hr/README.md` — 24 modules from `OCA/hr@f4e0c5e1`
- `odoo-architecture-intelligence/oca/v17/project/README.md` — 40 modules from `OCA/project@5dd0fcab`
- `odoo-architecture-intelligence/oca/MODULE_INDEX.md` — master OCA index with 5/5 domains populated
- `odoo-architecture-intelligence/official-docs/v17/DOWNLOAD_FAILURES.md` — created to document toctree-only index files, unretrieved sub-pages, and domains with no official-docs coverage (DEC-023 Deliverable #9)

### Updated

- `CLAUDE.md` — new §11 IP and Licence Constraints added (CC BY-NC-SA 4.0 private-repo constraint, source-code pointer constraint)
- `IMPLEMENTATION_HISTORY.md` — IMP-014 added (OAIS Phase 2 delivery record)
- `MODULE_REGISTRY.md` — REG-001 description updated with Phase 2 delivery summary
- `odoo-architecture-intelligence/ACQUISITION_PLAN.md` — status APPROVED; Phase 2 acquisition complete (80 RST + 11 source-code refs + 5 OCA domains)
- `odoo-architecture-intelligence/official-docs/v17/README.md` — acquisition complete (14 domains, 80 RST files); repo-public licence constraint added (DEC-023)
- `DECISION_LOG.md` — DEC-023 added (OAIS Phase 2 approval) with four scope amendments (OCA HR/Project deferred to Phase 2.1; official-docs 14/16 domain coverage; OCA description provenance; frontmatter field rename)
- `ROADMAP.md` — OAIS Phase 2 active parallel stream marked COMPLETE 2026-12-04
- `.markdownlint.yaml` — MD058 and MD060 disabled (table-style mix from two parallel development branches); MD050 false positive resolved by backtick-escaping `__manifest__.py` in DECISION_LOG.md
- `docs/governance/GOVERNANCE_APPROVAL_REGISTER.md` — DEC-023 row added (ICT category); version bumped to 1.1
- `odoo-architecture-intelligence/official-docs/v17/DOWNLOAD_FAILURES.md` — edition risk notes added to amazon_connector.rst and ebay_connector.rst rows (G1 C-001 Phase 3 pre-condition)

### Governance Records

- DEC-023: OAIS Phase 2 — official Odoo 17 documentation acquisition approved; ACQUISITION_PLAN.md v1.0 approved for execution

### Notes

Acquisition note: Odoo application documentation is 3–4 levels deep (toctree). Deeper pages not
retrieved are documented in `odoo-architecture-intelligence/official-docs/v17/DOWNLOAD_FAILURES.md`.

---

## [2.1.0] — 2026-12-02

### Added

**AOP-013 Execution Authority Framework (DEC-015, DEC-016, DEC-017)**
- `enhancements/AOP-013/` — 20 files: specification, architecture impact, governance impact, design, authority classification standard, approval matrix, authority register, migration plan, risk assessment, pilot plan, validation plan, adoption recommendation; Phase B governance review package (G1/G2/G3 reports, consolidated decision, remediation report); Phase C pilot status and index
- `Autonomous-agent-Team/docs/` — 22 Software Factory operating standards (agent framework, authority matrix, escalation policy, project/pod model, state standard, work package standard, milestone gate, governance review, dashboard, repository, milestone model, platform profile, development principles, release/git governance, reusable asset discovery, governance impact analysis, module registry, implementation history, template extraction, backup/recovery, project template lifecycle, agent operating manual)
- `Autonomous-agent-Team/prompts/claude-code/` — 9 agent prompt templates: A1 Orchestrator, D1–D4 Delivery agents, G1–G3 Governance reviewers, Bootstrap prompt
- `Autonomous-agent-Team/platform-profiles/23_PLATFORM_PROFILE_ODOO17_COMMUNITY.md` — Odoo 17 Community platform profile

**AOP-014 Development Environment Trust Profile (DEC-018, DEC-019)**
- `enhancements/AOP-014/` — 7 files: trust profile overview, command classification matrix, whitelist recommendation, blacklist recommendation, risk assessment, adoption guidance, NADF deployment record
- Level A whitelist deployed to NADF (`/nadf_erp/.claude/settings.json`) per DEC-019

**AOP-015 Governance Approval Register Standard (DEC-020)**
- `templates/GOVERNANCE_APPROVAL_REGISTER_TEMPLATE.md` — blank reusable GAR template; mandatory for all project repositories
- `governance/GOVERNANCE_STANDARD.md` — §3.2 added: Mandatory Governance Documents, GAR as required artifact
- `onboarding/AI_ONBOARDING_STANDARD.md` — Step 7 (read GAR) inserted; former Step 7 renumbered Step 8
- `onboarding/PROJECT_CONTINUITY_BRIEFING_TEMPLATE.md` — §3 (Governance Approval Register) inserted; former §3–§9 renumbered §4–§10; §10 Open Questions added
- `templates/PEF_WORK_PACKAGE_TEMPLATE.md` — Mandatory Exit Gate Requirement section added; AC-GAR row added to completeness checklist; version bumped to v1.1
- `docs/governance/GOVERNANCE_APPROVAL_REGISTER.md` — SF-GOV pod GAR initialised; covers DEC-001 through DEC-022 across Executive Governance (16), ICT (5), and Operations (1) departments

**Governance Infrastructure (DEC-021, DEC-022)**
- `.claude/hooks/gov_bootstrap.sh` — project-level fallback enforcement hook (activates only when user-level governance gateway is absent)
- `.claude/settings.json` — project-level Claude Code hook configuration
- `.markdownlint.yaml` — extended with 5 additional disabled rules (MD041, MD025, MD010, MD029, MD012) to accommodate structural conventions in migration-batch content
- `Autonomous-agent-Team/ACTIVE_AGENT_CONFIGURATION.md` — current agent team configuration
- `Autonomous-agent-Team/templates/24_PROJECT_POD_TEMPLATE.md` — project pod template

### Updated

- `DECISION_LOG.md` — DEC-015 through DEC-022 added
- `IMPLEMENTATION_HISTORY.md` — IMP-010, IMP-011, IMP-012, IMP-013 added
- `ROADMAP.md` — Active Enhancement Streams section added (AOP-013 Phase C, AOP-014 deployed)
- `MODULE_REGISTRY.md` — REG-004 scope note updated; REG-008 through REG-013 added

### Governance Records

- DEC-015: AOP-013 Execution Authority Framework architecture
- DEC-016: AOP-013 conditional adoption (ADOPT WITH CONDITIONS)
- DEC-017: Phase B Governance Review CONDITIONAL PASS
- DEC-018: AOP-014 Development Environment Trust Profile design
- DEC-019: AOP-014 NADF adoption (DEPLOY — NADF ONLY)
- DEC-020: AOP-015 Governance Approval Register Standard
- DEC-021: Retroactive governance exception for migration batch (analogous to DEC-007)
- DEC-022: Project-level governance enforcement hook adoption

### Notes

This release incorporates content originally produced 2026-06-25 to 2026-06-26 that was committed
locally on 2026-11-11 (pre-governance-gate). It is submitted through the full governance gate for
the first time via `feat/agent-framework-migration`. Retroactive governance exception logged
in DEC-021. DEC number collision with OAIS (which independently used DEC-013/014) resolved by
renumbering migration content DEC-013→015 through DEC-018→020.

**Sponsor acknowledgement (G3 C-004):** AOP-013 Phase C advisory pilot and AOP-014 NADF deployment
both pre-dated this governance gate review. This is acknowledged in DEC-021 and IMP-012.
The advisory-mode constraint (DEC-016) remains binding on AOP-013 authority decisions until a
formal binding-mode activation decision is made and logged.

---

## [2.0.0] — 2026-11-25

### Added

**Odoo Architecture Intelligence System (OAIS) — Phase 1 skeleton (DEC-013)**
- `odoo-architecture-intelligence/` — new top-level directory; shared architecture intelligence
  knowledge base for all Software Factory Odoo projects. Version-isolated (v17/v18/v19). Covers
  16 domains (Domains 1–15 plus Domain 16 — Cross-Module Integration).
- `odoo-architecture-intelligence/README.md` — OAIS overview: purpose, consumers, epistemic layers
- `odoo-architecture-intelligence/CLAUDE.md` — agent retrieval protocol; mandatory for all agents
- `odoo-architecture-intelligence/INDEX.md` — master topic→file navigation for all 16 domains
- `odoo-architecture-intelligence/SOURCE_REGISTER.md` — 7-state source registry schema
- `odoo-architecture-intelligence/ACQUISITION_PLAN.md` — Phase 2 acquisition plan (all 16 domains)
- `odoo-architecture-intelligence/official-docs/` — retrieved official Odoo documentation (v17/v18/v19 stubs)
- `odoo-architecture-intelligence/source-code-refs/` — 12 source-code reference stubs (v17 community framework × 4, business-logic × 7, plus REPOSITORY_MAP)
- `odoo-architecture-intelligence/intelligence/` — AI-generated interpretation stubs (all 16 domains)
- `odoo-architecture-intelligence/architecture-recommendations/` — G1-reviewed recommendation store
- `odoo-architecture-intelligence/verified-findings/` — lab-verified and independently-reviewed stores
- `odoo-architecture-intelligence/oca/` — OCA module assessment framework; v17 domain stubs
- `odoo-architecture-intelligence/solution-assessment/` — 4-tier assessment framework by domain
- `odoo-architecture-intelligence/security/` — 4 Odoo security knowledge stubs
- `odoo-architecture-intelligence/patterns/` — 4 pattern stubs + 2 anti-pattern stubs
- `odoo-architecture-intelligence/testing-and-qa/` — 3 testing stubs + 2 QA checklists
- `odoo-architecture-intelligence/case-studies/` — lessons template + per-project stubs (5 projects)
- `odoo-architecture-intelligence/architecture-lab/` — experiment template; placeholder for Phase 3
- `odoo-architecture-intelligence/meta/` — MAINTENANCE_GUIDE, CONTRIBUTION_GUIDE, RETRIEVAL_GUIDE
- `odoo-architecture-intelligence/odoo/cross-version/` — VERSION_COMPATIBILITY_MATRIX, DEPRECATION_TRACKER

**Governance infrastructure — repo onboarding (DEC-013 / DEC-014)**
- `.governance.json` — repo registered with SF-GOV pod; `code_paths` covering 10 authoritative paths;
  `required_doc_updates` list; `briefing_docs` list; backup configuration
- `AGENTS.md` — agent instructions for all tools working in this repository
- `.github/workflows/governance.yml` — governance gate CI stub (Phase 4 deliverable placeholder)
- `MODULE_REGISTRY.md` — OAIS registered as shared intelligence component (IMP-009)

### Governance Records

- `DECISION_LOG.md` — DEC-013: Establish OAIS as permanent shared architecture intelligence
- `DECISION_LOG.md` — DEC-014: Governance infrastructure onboarding for software-factory-governance
- `IMPLEMENTATION_HISTORY.md` — IMP-009: OAIS Phase 1 skeleton delivery

### Breaking Changes

The repository is now governed by `.governance.json` (pod: SF-GOV). All code-path changes require
`gov start <WORK-ITEM>` before work begins. Agents without an active work item will be blocked.

---

## [1.5.0] — 2026-05-29

### Infrastructure
- GitHub Ruleset `software-factory-governance-v1` (ID 17043434) activated on default branch:
  deletion blocked, force push blocked, PR required, squash-only merge, linear history required,
  no bypass actors
- CI workflow set deployed via PR #1 (merge commit `6eddf5fdaf7`): doc-lint, secret-scan,
  governance-validate (required-files + pr-title) — all four checks passing

### Governance Records
- `DECISION_LOG.md` — DEC-011: Ruleset `software-factory-governance-v1` applied; full rule
  inventory, bypass policy, security layer, and open items documented
- `DECISION_LOG.md` — DEC-012: Required approvals set to 0 (solo developer mode); deviation
  from baseline of 1 documented with compensating controls and reversal condition
- `IMPLEMENTATION_HISTORY.md` — IMP-007: Ruleset activation; infrastructure change record
  with exact rule values and pre/post state comparison
- `IMPLEMENTATION_HISTORY.md` — IMP-008: CI workflow merge; check names, first run IDs,
  outstanding `required_status_checks` action documented

### Governance Maturity
Governance maturity advanced from Level 1 (Foundation) to **Level 2 (Active Governance)**
with Level 3 enforcement partially active. One action remains for full Level 3:
add `required_status_checks` to the ruleset.

---

## [1.4.0] — 2026-05-29

### Added
- `governance/GITHUB_RULESET_BASELINE.md` — live audit of `software-factory-governance`
  GitHub settings + recommended baseline for all governed repositories. Covers: branch
  protection, merge strategy (squash-only recommended), repository features, security
  analysis, PR template, configuration instructions (UI + CLI), conditions for change,
  and a compliance checklist for new repository setup
- `IMPLEMENTATION_HISTORY.md` — IMP-006: GitHub ruleset baseline audit and documentation

### Governance Impact
- Every new Software Factory repository now has a defined setup checklist (Section 7)
- Two critical gaps identified on the governance repo itself: `main` is unprotected
  and all merge strategies are enabled — both must be fixed before FamOil setup begins
- Secret scanning and push protection confirmed active on governance repo

---

## [1.3.0] — 2026-05-29

### Added
- `DECISION_LOG.md` — DEC-009: FamOil selected as Phase 2 governance adoption pilot
  (rationale: highest commercial urgency, most complex migration case, no git repo for full
  Wave 1 exercise, WamaCare isolation rules)
- `DECISION_LOG.md` — DEC-010: FamOil git repository boundary defined (root at
  `/Users/mac/odoo17`; `custom_addons/`, `docs/`, `scripts/` committed; Odoo core source,
  venv, filestore, and `odoo.conf` excluded)
- `IMPLEMENTATION_HISTORY.md` — IMP-005: FamOil pre-adoption readiness assessment
  (complete gap analysis: 10 governance file gaps, 6 custom artefacts inventoried, backup
  confirmed untrusted, governance maturity established at Level 0 sub-standard)

### Updated
- `roadmaps/SOFTWARE_FACTORY_ROADMAP.md` — Phase 1 current section restructured: all
  completed items explicitly checked, remaining items broken into FamOil Wave 1–4 + WamaCare
  Wave 1 + phase close criteria; next action identified
- `ROADMAP.md` — root summary updated to match

### Governance Impact
- Two decisions logged that were previously implicit in the adoption strategy document
- FamOil adoption can begin Wave 1 immediately — all planning is now recorded
- Next action is clearly identified in both ROADMAP.md and SOFTWARE_FACTORY_ROADMAP.md

---

## [1.2.0] — 2026-05-29

### Added

- `docs/ADOPTION_STRATEGY.md` — Software Factory adoption strategy: artifact classification
  (Categories A–D), four-wave FamOil adoption plan, 14-step artifact introduction sequence,
  effort estimates (13–20 h for FamOil), risk matrix (8 risks), generalised playbook for
  all future project onboardings, and Phase 2 success criteria

### Updated

- `ROADMAP.md` — Phase 1 remaining items replaced with adoption wave checkboxes; adoption
  strategy item marked complete
- `IMPLEMENTATION_HISTORY.md` — IMP-004 added recording adoption strategy delivery

### Governance Impact
- Phase 2 adoption is now formally planned with a documented, sequenced approach
- FamOil adoption can begin immediately with Wave 1 (git init + CLAUDE.md + PR template)
- No project files were modified

---

## [1.1.0] — 2026-05-29

### Added

**Self-compliance fixes — mandatory root files**
- `DECISION_LOG.md` — 8 bootstrap decision entries (DEC-001 to DEC-008) covering governance repository structure, four-layer model, 10-dimension GIA, repository memory hierarchy, backup trust principle, governance/operations separation, bootstrapping exception, and ROADMAP.md placement decision
- `IMPLEMENTATION_HISTORY.md` — 3 entries: Phase 1 bootstrap (IMP-001), governance maturity review (IMP-002), self-compliance fixes (IMP-003)
- `ROADMAP.md` — root-level summary and phase status table; delegates full detail to `roadmaps/SOFTWARE_FACTORY_ROADMAP.md`
- `.gitignore` — standard exclusions for secrets, OS files, editor files, and temporary artefacts
- `.github/PULL_REQUEST_TEMPLATE.md` — deployed from `templates/pull_request_template.md`; GitHub now auto-loads the PR template on every new pull request

### Fixed

**Conflict C-01 — `governance` commit type missing from canonical list**
- `governance/GOVERNANCE_STANDARD.md` §4.3: added `governance` to the commit types list; added a fourth example commit using `governance` type

**Conflict C-02 — Emergency hotfix GIA resolution was ambiguous**
- `governance/PR_GOVERNANCE_STANDARD.md` §7: replaced "commitment to complete the full GIA within 24 hours, documented in `IMPLEMENTATION_HISTORY.md`" with "Full GIA completed within 24 hours via a follow-up PR. The hotfix deployment and GIA commitment recorded in `IMPLEMENTATION_HISTORY.md` within 24 hours." Now aligned with `operations/CHANGE_MANAGEMENT_STANDARD.md` §2 Type 4.

### Clarified

**Root ROADMAP.md compliance for governance-layer repositories**
- `governance/GOVERNANCE_STANDARD.md` §3.1: added note clarifying that governance-layer repositories may satisfy the root `ROADMAP.md` requirement via a summary-and-delegate file; all project repositories must keep a single `ROADMAP.md` at root. See DEC-008.

### Governance Impact
- Repository now self-compliant with its own mandatory file requirements
- Governance Maturity Level: **Level 0 → Level 1 (Foundation)**
- All 7 mandatory root files now present: `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `DECISION_LOG.md`, `IMPLEMENTATION_HISTORY.md`, `ROADMAP.md`, `.gitignore`
- `.github/PULL_REQUEST_TEMPLATE.md` active on GitHub

---

## [1.0.0] — 2026-05-29

### Added

**Repository Structure**
- `README.md` — governance repository overview, layering model, and usage guide
- `CLAUDE.md` — AI agent operational cockpit and instruction set
- `CHANGELOG.md` — this file

**Governance Standards (`governance/`)**
- `GOVERNANCE_STANDARD.md` — master governance standard for all Software Factory projects
- `PR_GOVERNANCE_STANDARD.md` — PR governance rules and enforcement
- `DECISION_LOG_STANDARD.md` — when and how decisions must be logged
- `IMPLEMENTATION_HISTORY_STANDARD.md` — how milestones and operational changes are recorded
- `REGISTRY_STANDARD.md` — when and how modules/components/services must be registered
- `ROADMAP_STANDARD.md` — separation between factory, platform, template, and client roadmaps
- `DOCUMENTATION_STANDARD.md` — documentation requirements and maintenance standards
- `SECURITY_STANDARD.md` — security governance and access control standards
- `BACKUP_RECOVERY_STANDARD.md` — backup governance and recovery trust standards

**Templates (`templates/`)**
- `pull_request_template.md` — reusable PR checklist with governance impact analysis
- `decision_log_template.md` — decision log entry template
- `implementation_history_template.md` — implementation history entry template
- `module_registry_template.md` — module/component registry entry template
- `roadmap_template.md` — roadmap template for all project layers
- `onboarding_template.md` — project onboarding checklist template
- `project_readme_template.md` — project README template

**Onboarding Standards (`onboarding/`)**
- `AI_ONBOARDING_STANDARD.md` — standard for onboarding AI agents to a project
- `DEVELOPER_ONBOARDING_STANDARD.md` — standard for onboarding developers to a project
- `PROJECT_CONTINUITY_BRIEFING_TEMPLATE.md` — continuity briefing template for project handover

**Operations Standards (`operations/`)**
- `BACKUP_AND_RECOVERY_STANDARD.md` — backup operations and recovery procedures
- `RESTORE_DRILL_STANDARD.md` — restore drill requirements and procedures
- `RELEASE_TAGGING_STANDARD.md` — release tagging conventions and procedures
- `CHANGE_MANAGEMENT_STANDARD.md` — change management procedures and approval gates

**Roadmaps (`roadmaps/`)**
- `SOFTWARE_FACTORY_ROADMAP.md` — initial Software Factory roadmap with 6 phases

**Principles (`principles/`)**
- `ARCHITECTURAL_PRINCIPLES.md` — binding architectural principles for all projects
- `REPOSITORY_MEMORY_PRINCIPLES.md` — principles governing repository memory priority
- `OVERENGINEERING_GUARDRAILS.md` — rules preventing unnecessary abstraction and custom code

**Documentation (`docs/`)**
- `SOFTWARE_FACTORY_STRUCTURE.md` — Software Factory structure and organization
- `PROJECT_LAYERING_MODEL.md` — four-layer model definition and boundary rules
- `GOVERNANCE_IMPACT_ANALYSIS.md` — mandatory pre-PR governance impact analysis definition

### Scope

Governance covers the following projects at initialization:
- FamOil ERP (Odoo 17, soybean oil production)
- WamaCare (Odoo 17, NGO/CBO management)
- NADF ERP (Odoo 17, agricultural development)
- Hospitality ERP (Odoo 17, hotel and hospitality)
- Office ERP (Odoo 17, office administration)
- Power Sector ERP (Odoo 17, power utility)
- Future SaaS, AI, web, mobile, infrastructure, and automation projects

---

*Unreleased changes appear above the most recent version entry.*
