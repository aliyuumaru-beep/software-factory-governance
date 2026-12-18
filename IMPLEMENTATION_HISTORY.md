# Implementation History — Software Factory Governance

This file records every significant delivery, operational event, and milestone for the
Software Factory governance repository. It follows the standard defined in
`governance/IMPLEMENTATION_HISTORY_STANDARD.md`.

Entries are listed in reverse chronological order (newest first).

---

## IMP-022

**Date:** 2026-12-18
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE — DEC-031 ACTIVE; approved by Aliyu Umaru 2026-12-18; implementation PR pending

### Summary

DEC-031 OAIS-Driven Coding Brief System proposed, reviewed (10 rounds), and approved by
sponsor. Branch: `feat/DEC-031-oais-coding-brief`. No code changes; governance docs only.

Review round verdicts:
- Round 1: `dc5cdb7` (`chore/post-merge-status-updates`) — G1 AWC, G2 AWC, G3 **ESCALATE** (E1 scope; wrong branch)
- Round 2: `dc5cdb7` branch corrected to `feat/DEC-031-oais-coding-brief` — G1/G2/G3 AWC
- Round 3: `ed887aa` (v3) — G1/G2/G3 AWC
- Round 4: `01f69ac` (v4) — G1/G2/G3 AWC
- Round 5: `48e48a4` (v5) — G1/G2/G3 AWC
- Round 6: `dfbfac4` (v6) — G1/G2/G3 AWC
- Round 7: `722411e` (v7) — G1/G2/G3 AWC
- Round 8: `f3349f9` (v8) — G1/G2/G3 AWC; gov verify READY; pushed; PR #16 opened
- Sponsor approval: 2026-12-18 — status changed DRAFT → ACTIVE
- Rounds 9–10: `046136e`, `f1998bd`, `2fa4b82` — post-approval cosmetic fixes (GAR total row, ICT detail rows, IMP-022 type, D1 step 1 WP path, REG-014 note); all AWC; gov verify READY

### Deliverables

| Deliverable | Status |
|-------------|--------|
| DEC-031 ACTIVE in DECISION_LOG.md (approved 2026-12-18) | COMPLETE |
| ROADMAP.md entry | COMPLETE |
| CHANGELOG.md `[Unreleased]` entry | COMPLETE |
| MODULE_REGISTRY.md REG-014 — DEC-031 ref + gov brief planned note | COMPLETE |
| GOVERNANCE_APPROVAL_REGISTER.md v1.7 — DEC-029/030/031 ICT rows + backfill | COMPLETE |
| IMP-022 this entry | COMPLETE |

**Next step:** Implementation PR — govcore.py `gov brief` command + `templates/CODING_BRIEF_TEMPLATE.md` + `enforcement/reviewers/G1.md` update + tests + MODULE_REGISTRY (REG-014 bump, template entry, G1.md registration).

---

## IMP-021

**Date:** 2026-12-18
**Type:** `BUGFIX`
**Status:** COMPLETE — governance-gate.yml CI stub; CI deadlock resolved

**Decision reference:** DEC-030
**Branch:** feat/DEC-030-ci-gate-stub

**Summary:** Created `.github/workflows/governance-gate.yml` stub (always passes) to resolve
CI deadlock introduced when DEC-028 activated the `governance / gate` required status check
before the reusable workflow existed. Local enforcement (`gov review` → `gov verify`) unchanged.
Guard documented in SPEC.md, DECISION_LOG, and caller-workflow.yml: stub must not be tagged
`gate-vN` or made a required check in child repos until full implementation (Phase 4).

**Deliverables:**
- `.github/workflows/governance-gate.yml` — new stub reusable workflow (REG-015)
- `.github/workflows/governance.yml` — `uses:` changed to relative path (bootstrap fix); revert to `@main` in Phase 4
- `enforcement/SPEC.md` — L4 row updated with stub-state note and guard
- `enforcement/templates/caller-workflow.yml` — DEC-030 guard comment added
- `MODULE_REGISTRY.md` — REG-015 added
- `DECISION_LOG.md` — DEC-030 entry
- `CHANGELOG.md` — [2.7.2]
- `ROADMAP.md` — full CI gate follow-up row

---

## IMP-020

**Date:** 2026-12-18
**Type:** `BUGFIX`
**Status:** COMPLETE — enforcement engine v1.1.1; tag-push ship-gate fix

**Decision reference:** DEC-029
**Branch:** feat/DEC-029-tag-push-fix

**Summary:** Fixed false-positive ship-gate block on `git push origin <tag>`. Two locations
patched in `govcore.py`: the Claude pre-tool hook R7 path and the git pre-push hook. Force-push,
`--delete`, combined flags like `-fd`/`-df`, deletion/cross-push refspecs, branch→tag pushes,
tag overwrites, unreviewed commits, and substring-bypass attempts all remain gated. Both hooks
use an exact line match for `origin/main` ancestry. 19 new regression tests (TC-1–TC-19);
107/109 total pass (2 pre-existing unrelated failures).

**Deliverables:**
- `enforcement/govcore.py` v1.1.1 — tag bypass in hook_pre_tool + cmd_githook pre-push
- `enforcement/tests/test_gov.py` — TC-1–TC-19 (107/109 pass; 2 pre-existing unrelated failures)
- CHANGELOG v2.7.1, DECISION_LOG DEC-029

---

## IMP-019

**Date:** 2026-12-15
**Type:** `TOOLING`
**Status:** COMPLETE — enforcement engine v1.1.0 tracked; worktree support active

**Work item:** DEC-028
**Branch:** feat/DEC-028-worktree-support
**Version:** 2.7.0

**Summary:**
Governance enforcement engine (govcore.py) upgraded to v1.1.0 with full git worktree support. Sessions started inside a linked worktree now correctly identify the governed repository and report the right branch/HEAD. Added `gov worktree add <WP-ID>` convenience command for creating parallel work streams. Fixed ensure_dirs() startup call. Engine source now tracked in `enforcement/` within this repository.

**Deliverables:**
- `enforcement/govcore.py` v1.1.0 — worktree-aware enforcement engine
- DEC-028 decision logged (6 decisions D1–D6)
- REG-014 registered
- CHANGELOG, MODULE_REGISTRY, IMPLEMENTATION_HISTORY, ROADMAP updated
- README "Parallel Workflow with Git Worktrees" section added
- `.governance.json` code_paths updated to include `enforcement/`

**Key decisions:**
- D1: `repo_for()` follows `--git-common-dir` for worktree detection (edge case: untracked `.governance.json`)
- D2: `Repo.ops_root` separates checkout queries from config root
- D3: `gov worktree add` creates worktree + registers ticket in one step
- D4: Session-start context names worktree and main root
- D5: Backward compatible — tracked `.governance.json` repos unchanged
- D6: `ensure_dirs()` called at `main()` start (fixes hook_errors.log FileNotFoundError)
- D7: Four G3-required security controls restored (session_state path traversal, R9 write-method set, install.sh AI-execution block, CI enforcement/ label gate)
- D8: `register()` resolves linked worktrees to main checkout before persisting

---

## IMP-018

**Date:** 2026-12-14
**Type:** `KNOWLEDGE_BASE`
**Status:** PHASE_COMPLETE — 7 lab-verified findings (Phase 5b); SRC-004/008/010/011/019/020 LAB_VERIFIED; 7 intelligence files updated

**Work item:** DEC-027
**Branch:** feat/oais-phase-5b
**Version:** 2.6.0

**Summary:**
OAIS Phase 5b functional domain lab verification complete. Six functional modules (account, stock, sale, purchase, hr, project) installed in isolated oais_lab. Seven new lab-verified findings produced with full Evidence Capture Protocol (tee-log, SHA-256 checksum, SETUP.md commit pin). LAB-HTTP-002 extends Phase 5 HTTP finding with live end-to-end dispatch confirmation.

**Deliverables:**
- 7 new finding files in `verified-findings/lab-verified/`: LAB-ACC-002, LAB-INV-002, LAB-SAL-002, LAB-PRC-002, LAB-HR-002, LAB-PRJ-002, LAB-HTTP-002
- All 7 findings include full ECP provenance: tee-log path, SHA-256, SETUP.md commit `5781b7d9`
- 7 intelligence files updated: ACCOUNTING, INVENTORY, SALES, PROCUREMENT, HR, PROJECT, CONTROLLERS_AND_HTTP
- lab/SETUP.md: Module Installation History table added
- SOURCE_REGISTER: SRC-004, SRC-008, SRC-010, SRC-011, SRC-019, SRC-020 promoted to LAB_VERIFIED

**Governance docs updated:** CHANGELOG v2.6.0, DECISION_LOG DEC-027 COMPLETE, ACQUISITION_PLAN (12 total lab-verified findings), ROADMAP (Last Updated 2026-12-14), SOURCE_REGISTER (SRC-004/008/010/011/019/020 LAB_VERIFIED), MODULE_REGISTRY REG-001 (Phase 5b summary), lab/SETUP.md (Module Installation History), GOVERNANCE_APPROVAL_REGISTER.md v1.5 (DEC-026 backfill + DEC-027 added, Active 23, Closed 4).

---

## IMP-017

**Date:** 2026-12-13
**Type:** `KNOWLEDGE_BASE`
**Status:** PHASE_COMPLETE — lab verification complete (5 findings); SRC-001/SRC-002 LAB_VERIFIED; 20 intelligence files updated

**Work item:** DEC-026
**Branch:** feat/oais-phase-5
**Version:** 2.5.0

**Summary:**
OAIS Phase 5 lab verification complete. An isolated Odoo 17 Community instance (`oais_lab`, port 8073, throwaway DB) was used to reproduce 15 technical claims across 5 architecture domains.

**Deliverables:**
- `lab/SETUP.md` — isolated lab instance documentation
- 5 verified findings in `verified-findings/lab-verified/`: LAB-ORM-001, LAB-SEC-001, LAB-ACT-001, LAB-HTTP-001, LAB-MOD-001
- 20 intelligence files updated with `oais:lab_verified` frontmatter and `## Lab Evidence` sections
- SRC-001 and SRC-002 promoted from RETRIEVED/SOURCE_VERIFIED to LAB_VERIFIED in SOURCE_REGISTER

**Governance docs updated:** CHANGELOG v2.5.0, DECISION_LOG DEC-026 COMPLETE, MODULE_REGISTRY REG-001, ACQUISITION_PLAN, ROADMAP.

---

## IMP-016

**Date:** 2026-12-12
**Type:** `KNOWLEDGE_BASE`
**Status:** PHASE_COMPLETE — intelligence layer populated (20 files); 4 user_interface RST sub-pages acquired; INDEX.md normalised; SRC-021 registered; SOURCE_VERIFIED SRC-002/013/019/020
**Work Item:** DEC-025
**PR Reference:** feat/oais-phase-4
**Delivered By:** Claude Sonnet 4.6

### Summary

OAIS Phase 4 (DEC-025) intelligence layer population. Populated 20 AI-generated domain summary files under `intelligence/v17/` derived exclusively from already-retrieved `official-docs/v17/` RST content. Acquired 4 RST sub-pages for the architecture UI domain (views reference consolidated in `user_interface/` at pinned commit `fbf3e3a6`, not `views/` sub-directory as originally scoped). Normalised HR and Project INDEX.md entries from directory-level to individual file rows. Corrected DEC-023 status to COMPLETE.

### Deliverables

| Deliverable | Status | Notes |
|-------------|--------|-------|
| `intelligence/v17/` population — architecture (7 files) | COMPLETE | MODULE_SYSTEM, ORM_AND_MODELS, VIEWS_AND_UI, CONTROLLERS_AND_HTTP, SECURITY_MODEL, WORKFLOW_AND_AUTOMATION, WEBSITE_AND_PORTAL |
| `intelligence/v17/` population — functional (8 files) | COMPLETE | ACCOUNTING, INVENTORY, MANUFACTURING, SALES, PROCUREMENT, HR, PROJECT, WEBSITE |
| `intelligence/v17/` population — deployment (1 file) | COMPLETE | DEPLOYMENT |
| `intelligence/v17/` population — cross-module (1 file) | COMPLETE | CROSS_MODULE_INTEGRATION |
| `intelligence/v17/` population — Domains 12/13/15 (Testing, Performance, Upgrades) | COMPLETE | TESTING.md, PERFORMANCE.md, UPGRADES.md added in Phase 4 Round 2; closes G1 C-004; DEC-025 SA-002 updated |
| `official-docs/v17/architecture/user_interface/` sub-pages (4 RST files) | COMPLETE | view_records, view_architectures, scss_inheritance, icons — SRC-021; views/ sub-directory paths returned HTTP 404 at fbf3e3a6 |
| INDEX.md HR/Project normalisation | COMPLETE | Individual file rows; consistent with Domains 7–11 |
| SOURCE_REGISTER.md SRC-021 | COMPLETE | user_interface sub-pages registered |
| SOURCE_VERIFIED promotions (SRC-002, SRC-013, SRC-019, SRC-020) | COMPLETE | RST file + line range citations added per DEC-025 §Consequences |
| DEC-025 §Scope Amendments | COMPLETE | Views path change + intelligence file count resolution documented |
| DEC-023 status corrected | COMPLETE | ACTIVE → COMPLETE |
| DOWNLOAD_FAILURES.md Phase 4 resolution | COMPLETE | All Phase 4 cleanup items closed |

### Source references
- `official-docs/v17/`: odoo/documentation@fbf3e3a (CC BY-NC-SA 4.0, private repo only) — SRC-002, SRC-003–SRC-013, SRC-019, SRC-020, SRC-021
- Source-code refs: odoo/odoo@396bbff — SRC-001, SRC-013

---

## IMP-015

**Date:** 2026-12-07
**Type:** `KNOWLEDGE_BASE`
**Status:** PHASE_COMPLETE — RST acquisition COMPLETE (204/204, Community edition); OCA descriptions MANIFEST_SOURCED (5/5)
**Work Item:** DEC-024
**PR Reference:** feat/oais-phase-3
**Delivered By:** Claude Sonnet 4.6

### Summary

OAIS Phase 3 (DEC-024) documentation acquisition completion. Added 124 RST files net (132 acquired − 8 Enterprise-only hr_payroll files excluded post-review) to
`official-docs/v17/`: sub-page content for all toctree stubs deferred from Phase 2, plus
the HR and Project domains which had no developer-reference RST path. Replaced AI-inferred
OCA module descriptions with manifest-sourced text from `__manifest__.py` files.

### Deliverables

| Deliverable | Status | Notes |
|-------------|--------|-------|
| Sub-page RST batch (inventory, manufacturing, procurement, sales, website, deployment) | COMPLETE | 65 RST files |
| HR domain acquisition (`official-docs/v17/functional/hr/`) | COMPLETE | 42 RST files (Community; 8 hr_payroll files excluded — Enterprise-only) |
| Project domain acquisition (`official-docs/v17/functional/project/`) | COMPLETE | 9 RST files |
| Amazon/eBay edition confirmation + sub-page retrieval | COMPLETE | Community confirmed; 8 RST files |
| OCA manifest-sourced descriptions (all 5 domains) | COMPLETE | 111 modules; `__manifest__.py` sourced |
| SOURCE_REGISTER.md SRC-019/020 + OCA provenance update | COMPLETE | 20 entries total |
| ACQUISITION_PLAN.md coverage table | COMPLETE | 204 total (Community); Phase 3 scope boundary added |
| INDEX.md HR/Project domain entries | COMPLETE | Status PHASE 3 COMPLETE |
| DOWNLOAD_FAILURES.md | COMPLETE | Phase 3 resolution summary; Phase 4 gaps documented |

### Source references
- `official-docs/v17/`: odoo/documentation@fbf3e3a (CC BY-NC-SA 4.0, private repo only)
- OCA descriptions: `__manifest__.py` from pinned commits per SRC-014–SRC-018

---

## IMP-014

**Date:** 2026-12-04
**Type:** `KNOWLEDGE_BASE`
**Status:** PHASE_COMPLETE — RST files COMPLETE (80/80); source-code refs COMPLETE (11/11); OCA COMPLETE (5/5 RETRIEVED)
**Delivered By:** A1 Master Orchestrator / Claude Sonnet 4.6
**PR Reference:** feat/oais-phase-2 (not yet merged)
**Work Item:** DEC-023

### Title
OAIS Phase 2 — Official Odoo 17 Documentation Acquisition (batch 1 + batch 2).

### Description
Populates the OAIS knowledge base established in Phase 1 (IMP-009) with official Odoo 17 source
material. Retrieves RST documentation files from `odoo/documentation 17.0` (commit `fbf3e3a`) and
populates source-code reference stubs from `odoo/odoo 17.0` (commit `396bbff`). All content is
version-pinned and registered in SOURCE_REGISTER.md.

### Scope

| Deliverable | Status |
|-------------|--------|
| `official-docs/v17/architecture/` — 12 RST files (ORM, HTTP, security, actions, module, mixins, reports, data, frontend, UI, backend, views index) | COMPLETE |
| `official-docs/v17/functional/accounting/` — 7 RST files | COMPLETE |
| `official-docs/v17/functional/inventory/` — 10 RST files | COMPLETE |
| `official-docs/v17/functional/manufacturing/` — 12 RST files | COMPLETE |
| `official-docs/v17/functional/procurement/` — 8 RST files | COMPLETE |
| `official-docs/v17/functional/sales/` — 14 RST files | COMPLETE |
| `official-docs/v17/functional/website/` — 10 RST files | COMPLETE |
| `official-docs/v17/testing/testing.rst` | COMPLETE |
| `official-docs/v17/performance/performance.rst` | COMPLETE |
| `official-docs/v17/upgrades/upgrade.rst` | COMPLETE |
| `official-docs/v17/deployment/` — 4 RST files | COMPLETE |
| `source-code-refs/v17/community/framework/ORM_REFERENCES.md` — class/method signatures | COMPLETE |
| `SOURCE_REGISTER.md` — SRC-001 through SRC-018 | COMPLETE |
| `source-code-refs/v17/community/` — 10 remaining stubs | COMPLETE |
| `oca/v17/` — 5 domain indexes + MODULE_INDEX.md | COMPLETE (5/5 RETRIEVED) |
| `INDEX.md` — promote all retrieved files to RETRIEVED status | COMPLETE |
| `official-docs/v17/DOWNLOAD_FAILURES.md` — toctree-only files documented | COMPLETE |

### Technical notes
- Odoo application docs are 3-4 directory levels deep (toctree). Both levels retrieved where
  substantive content exists.
- Upstream pinned commits: `odoo/documentation@fbf3e3a`, `odoo/odoo@396bbff`.

### Outstanding Issues

- None outstanding — OCA HR (SRC-017, 24 modules) and Project (SRC-018, 40 modules) retrieved via authenticated `gh api` after rate limit cleared; INDEX.md and SOURCE_REGISTER updated.

### References
DEC-023, IMP-009 (Phase 1), DEC-013

---

## IMP-013

**Date:** 2026-06-26
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** A1 Master Orchestrator / Claude Sonnet 4.6
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)
**Work Item:** DEC-020

### Title
AOP-015 Governance Approval Register Standard — template, governance standard update, onboarding update, continuity template update, work package template update.

### Description
AOP-015 creates a mandatory consolidated executive view of all governance decisions for every Software Factory project. Five files were produced or updated to embed the standard across the governance lifecycle.

### Scope

| Deliverable | Change |
|-------------|--------|
| `templates/GOVERNANCE_APPROVAL_REGISTER_TEMPLATE.md` | New — blank reusable GAR template |
| `governance/GOVERNANCE_STANDARD.md` | §3.2 added — Mandatory Governance Documents; GAR as required artifact |
| `onboarding/AI_ONBOARDING_STANDARD.md` | Step 7 (read GAR) inserted; former Step 7 renumbered Step 8 |
| `onboarding/PROJECT_CONTINUITY_BRIEFING_TEMPLATE.md` | §3 (Governance Approval Register) inserted; subsequent sections renumbered §4–§11 |
| `templates/PEF_WORK_PACKAGE_TEMPLATE.md` | Mandatory Exit Gate Requirement section added; AC-GAR row added to checklist; v1.1 |

### Outstanding Issues
- None — all five deliverables complete and consistent.

### References
DEC-020, IMP-012 (enforcement hook), IMP-010 (AOP-013 Phase A)

---

## IMP-012

**Date:** 2026-06-25
**Type:** `INFRASTRUCTURE`
**Status:** COMPLETE
**Delivered By:** A1 Master Orchestrator / Claude Sonnet 4.6
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)
**Work Item:** DEC-015 / DEC-018 / DEC-022

### Title
AOP-014 Development Environment Trust Profile + Autonomous Agent Team standards library + project-level governance enforcement hook.

### Description
Three infrastructure deliverable groups produced as part of the migration batch:

**AOP-014 (7 files):** Three-level command classification framework (Level A auto-approve, Level B soft-approve, Level C always-confirm) for Claude Code sessions across all Software Factory pods. Level A whitelist deployed to NADF only per DEC-019. Advisory deployment pending evidence review for other pods.

**Autonomous Agent Team (36 files):** 22 Software Factory operating standards (`Autonomous-agent-Team/docs/`), 1 platform profile (Odoo 17 Community), 9 agent prompt templates (A1, D1–D4, G1–G3, Bootstrap), 1 pod template, and active agent configuration. These are factory-wide reusable standards; REG-013 and REG-011.

**Governance enforcement hook (2 files):** `.claude/hooks/gov_bootstrap.sh` and `.claude/settings.json` — project-level fallback layer that blocks writes in Claude Code when the user-level governance gateway is absent. Registered as REG-010 per DEC-022.

### Scope

| Group | Files | Registry |
|-------|-------|----------|
| AOP-014 trust profile | 7 (`enhancements/AOP-014/`) | REG-009 |
| Agent standards library | 24 (`Autonomous-agent-Team/docs/` + `platform-profiles/` + `templates/`) | REG-013 |
| Agent prompts | 9 (`Autonomous-agent-Team/prompts/`) | REG-011 |
| Agent configuration | 1 (`ACTIVE_AGENT_CONFIGURATION.md`) | REG-004 |
| Enforcement hook | 2 (`.claude/`) | REG-010 |

### Post-Delivery Verification
- **Gateway-present test (PASS):** Hook verified on development machine (governance gateway installed). `gov_bootstrap.sh` exits at line 6 without blocking — confirmed during this delivery session. G2 C-02a.
- **Gateway-absent test (PENDING):** Test on a machine without the governance gateway is pending a second machine. Expected behaviour: all Write/Edit/Bash calls blocked; installation message displayed. G2 C-02b.

### Outstanding Issues
- AOP-013 Phase C advisory pilot IN FLIGHT at time of this gate review (pre-dates gate — acknowledged in DEC-021). Advisory-mode constraint (DEC-016) remains binding until formal binding-mode activation decision.
- AOP-014 deployed to NADF before this gate review (pre-dates gate — acknowledged in DEC-021). Development environment only; no production risk. Quarterly trust profile review due 2026-Q3.
- Stub standards in `Autonomous-agent-Team/docs/` (stub notices added per G2 C-002) MUST NOT be referenced as authoritative in any delivery decision until expanded. This constraint is binding on AOP-013 Phase C execution and all subsequent work packages referencing the standards library. G2 C-01.
- `.governance.json` `code_paths` extended to include `enhancements/` (REG-008/009 AOP-013/014) and `.claude/` (REG-010 enforcement hook). Both additions effective from this delivery. G2 C-03.

### References
DEC-015 (AOP-013 framework), DEC-018 (AOP-014 design), DEC-019 (AOP-014 NADF adoption), DEC-022 (enforcement hook), IMP-013 (AOP-015), IMP-011 (AOP-013 Phase B)

---

## IMP-011

**Date:** 2026-06-25
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** A1 Master Orchestrator / Claude Sonnet 4.6
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)
**Work Item:** DEC-016

### Title
AOP-013 Phase B Package produced — Governance Review Package, Pilot Activation Package, Success Metrics Dashboard, Rollback Procedure, Pilot Exit Criteria.

### Description
Following Sponsor Decision AOP-013-SD-001 (ADOPT WITH CONDITIONS / DEC-016), five Phase B deliverables were produced and placed under `enhancements/AOP-013/phase-b/`. The deliverables incorporate all five Sponsor conditions, with advisory mode as the primary safety condition for the pilot.

### Scope

**New directory: `enhancements/AOP-013/phase-b/` (6 files)**

| File | Content |
|------|---------|
| `00_PHASE_B_INDEX.md` | Phase B index and sequence |
| `00_SPONSOR_DECISION.md` | Formal record of ADOPT WITH CONDITIONS decision |
| `01_GOVERNANCE_REVIEW_PACKAGE.md` | G1/G2/G3 review checklists; advisory mode compatibility; OBS-001/002/003 |
| `02_NADF_PILOT_ACTIVATION_PACKAGE.md` | Advisory mode definition; per-WP operating protocol; role assignments |
| `03_SUCCESS_METRICS_DASHBOARD.md` | 10 metrics across 6 sections; baseline set; update protocol |
| `04_ROLLBACK_PROCEDURE.md` | 5 triggers (T-01 to T-05); 7-step procedure; re-pilot conditions |
| `05_PILOT_EXIT_CRITERIA.md` | 7 exit criteria (EC-1 to EC-7); GRADUATE/EXTEND/REVISE/TERMINATE; binding mode activation |

### Outstanding Issues
- ~~G1/G2/G3 must complete Phase B governance reviews before pilot activates~~ **RESOLVED** — Phase B G1/G2/G3 reviews complete; CONDITIONAL PASS issued (DEC-017); see `enhancements/AOP-013/phase-b/`
- ~~Pilot Plan (Phase A document 10) references WP-02; superseded by Sponsor Condition 4 (WP-03/WP-04)~~ **RESOLVED** — Supersession documented in `enhancements/AOP-013/phase-b/00_SPONSOR_DECISION.md`
- EXECUTION_AUTHORITY_REGISTER.md and AUTHORITY_DECISION_LOG.md not yet deployed to NADF project root — **DEFERRED** to Phase C per PSR-001; NADF advisory pilot active, binding mode pending pilot exit criteria

### References
DEC-015, DEC-016 (Sponsor decision), DEC-017 (Phase B CONDITIONAL PASS), IMP-010 (Phase A delivery), PSR-001 (`enhancements/AOP-013/phase-c/PHASE_C_PILOT_STATUS_REPORT_001.md`)

---

## IMP-010

**Date:** 2026-06-25
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** A1 Master Orchestrator / Claude Sonnet 4.6
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)
**Work Item:** DEC-015

### Title
AOP-013 Execution Authority Framework — all 12 design deliverables complete; enhancement package placed under `enhancements/AOP-013/`.

### Description
AOP-013 is a strategic enhancement to Agent OS designed to enable multi-project portfolio delivery by replacing Human Sponsor task-level approval with a formal, governance-driven execution authority model. The complete design package (12 documents, 2,778 lines) was produced in a single session following the AOP-013 program specification.

### Scope

**New directory: `enhancements/AOP-013/` (13 files)**

| File | Content |
|------|---------|
| `00_README.md` | Package index and next-step instructions |
| `01_AOP-013_SPECIFICATION.md` | Core specification: problem, principles, scope, success criteria |
| `02_ARCHITECTURE_IMPACT_ASSESSMENT.md` | Impact on Agent OS v1.0 architecture |
| `03_GOVERNANCE_IMPACT_ASSESSMENT.md` | Impact on governance model and artifacts |
| `04_AGENT_OS_V2_DESIGN.md` | Full v2.0 design: flows, formats, protocols, config |
| `05_AUTHORITY_CLASSIFICATION_STANDARD.md` | EA-1 through EA-6 definitions and classification rules |
| `06_APPROVAL_MATRIX.md` | Reviewer requirements per authority class |
| `07_EXECUTION_AUTHORITY_REGISTER.md` | NADF register template with retrospective pilot entries |
| `08_MIGRATION_PLAN.md` | Phase A–F migration across all three pods |
| `09_RISK_ASSESSMENT.md` | 10 risks identified; all Low/Medium post-mitigation |
| `10_PILOT_PLAN.md` | NADF WP-02 pilot execution plan |
| `11_VALIDATION_PLAN.md` | 7 measurable validation criteria |
| `12_ADOPTION_RECOMMENDATION.md` | A1 recommendation to Human Sponsor |

### Outstanding Issues
- Phase B: G1/G2/G3 must formally review and approve the AOP-013 package
- Phase C: NADF pilot execution required before wider adoption
- Agent prompts (A1, G1, G2, G3, D2) must be updated before Phase C begins

### References
DEC-015 (AOP-013 architecture decision)

---

## IMP-009

**Date:** 2026-11-25
**Type:** `PHASE_COMPLETE`
**Status:** COMPLETE
**Delivered By:** Human Sponsor (Aliyu Umaru) — A1 Architecture Governor / Claude Sonnet 4.6
**PR Reference:** feat/oais-knowledge-base (initial skeleton: 8e892853; final HEAD: 333e4c0 — subsequent fix commits update this count only)
**Work Item:** DEC-013

### Title

OAIS Phase 1 — Odoo Architecture Intelligence System skeleton established (101 files changed, 3 215 insertions).

### Description

Phase 1 of the Odoo Architecture Intelligence System (OAIS) was delivered. The OAIS is a
permanent, shared, version-isolated architecture knowledge base for all Software Factory
Odoo projects. It lives at `odoo-architecture-intelligence/` in the governance repository.

Phase 1 scope was skeleton only: directory structure, protocol files, schema definitions,
stub files, and acquisition plans. No technical content was invented or pulled in.
All files carry `REGISTERED` status. Phase 2 will populate `official-docs/v17/` from
the Odoo 17.0 documentation branch (`github.com/odoo/documentation 17.0`).

In the same delivery, the software-factory-governance repository was itself onboarded to
the `gov` system (pod: SF-GOV) and DEC-014 was logged to cover the resulting infrastructure
additions.

### Scope

**Files created/modified:** 101 files total across this branch (3 215 line insertions, 4 deletions)

| Directory | Description | Files |
|-----------|-------------|-------|
| `odoo-architecture-intelligence/` | Root protocol files (README, CLAUDE.md, INDEX, SOURCE_REGISTER, ACQUISITION_PLAN) | 5 |
| `official-docs/` | v17/v18/v19 stubs | 4 |
| `source-code-refs/` | v17 community framework (4) + business-logic (7) + enterprise stub + v18 stub | 14 |
| `intelligence/` | v17 architecture (7) + functional (6) + v18/v19 stubs | 17 |
| `architecture-recommendations/` | README + template | 2 |
| `verified-findings/` | 3 READMEs (root + lab + independent) | 3 |
| `oca/` | Root README + template + index + v17 domain stubs (5) | 8 |
| `solution-assessment/` | Framework + README + domain stubs (4) | 6 |
| `security/` | 4 security knowledge stubs + README | 5 |
| `patterns/` | 4 pattern stubs + 2 anti-pattern stubs + README | 7 |
| `testing-and-qa/` | 3 testing stubs + 2 QA checklists + README | 6 |
| `case-studies/` | Lessons template + per-project stubs (5) + README | 7 |
| `architecture-lab/` | Experiment template + README | 2 |
| `meta/` | MAINTENANCE_GUIDE + CONTRIBUTION_GUIDE + RETRIEVAL_GUIDE | 3 |
| `odoo/cross-version/` | VERSION_COMPATIBILITY_MATRIX + DEPRECATION_TRACKER | 2 |
| Governance infrastructure | `.governance.json`, `AGENTS.md`, `.github/workflows/governance.yml` | 3 |

**Files modified:**
- `DECISION_LOG.md` — DEC-013 added (OAIS architecture decision)
- `DECISION_LOG.md` — DEC-014 added (repo onboarding decision)
- `CHANGELOG.md` — v2.0.0 entry added (this delivery)
- `IMPLEMENTATION_HISTORY.md` — IMP-009 added (this entry)
- `ROADMAP.md` — OAIS Phase 1 added to current deliverables
- `.governance.json` — corrected `code_paths` from `gov onboard` defaults

### Verification States

All files delivered at `REGISTERED` status. No content marked `SOURCE_VERIFIED`,
`LAB_VERIFIED`, or `INDEPENDENTLY_REVIEWED`. The source register is empty pending Phase 2.

### Key Decisions Logged

- **DEC-013** — OAIS established as permanent shared architecture intelligence; six-layer
  epistemic model; 16 domains; version-isolated directories; non-binding guidance
- **DEC-014** — Governance infrastructure onboarding scope documented; `governance.yml` CI
  stub documented as Phase 4 deliverable

### Outstanding Issues

| Issue | Status |
|-------|--------|
| `governance.yml` stub references missing `governance-gate.yml` reusable workflow | Deferred to Phase 4 (CI Enforcement) |
| `MODULE_REGISTRY.md` created but needs OAIS module entry populated | Complete |
| Stray directory `software-factory-intelligence/` at OdooFolder root | Requires manual `rm -rf` by sponsor |

### Configuration Notes

- All OAIS content is non-binding guidance: it informs architecture decisions but does not
  replace project-level DECISION_LOG entries, MODULE_REGISTRY entries, or the CLAUDE.md
  instruction hierarchy.
- Enterprise features are out of scope for all current projects (see platform profile
  `Autonomous-agent-Team/platform-profiles/23_PLATFORM_PROFILE_ODOO17_COMMUNITY.md`).
- v18 and v19 directories are intentional stubs — they start empty and are populated only
  from their own version's authoritative sources when those versions are adopted.

### Post-Delivery Verification

- `git log` confirms commit `8e892853` on branch `feat/oais-knowledge-base`
- `gov status` confirms work item DEC-013 active
- `gov review` run: G3=APPROVED_WITH_CONDITIONS, G2=REJECTED, G1=ESCALATE
- Fix commit resolves all G1/G2/G3 blocking conditions

### References

DEC-013 (OAIS architecture decision), DEC-014 (governance infrastructure onboarding)

---

## IMP-008

**Date:** 2026-05-29
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6
**PR Reference:** PR #1 — merge commit `6eddf5fdaf748514d8380c28bc691237848097d4`

### Title
CI workflow set merged via PR #1 — four governance checks active on every pull request.

### Description
PR #1 (`chore(ci): add governance workflow set and markdownlint config`) was the first
pull request processed under the enforced ruleset. It passed all four CI checks, was
merged via squash commit, and the feature branch was deleted. This is the first
governance-compliant PR in the repository's history.

PR #1 also exercised the full PR governance process end-to-end for the first time:
the PR template was completed, all 10 GIA dimensions were addressed, and the checks
ran against actual repository content rather than a hypothetical scenario.

### Scope

**Workflows deployed to `.github/workflows/`:**

| Workflow | Job | Trigger | First Result |
|----------|-----|---------|-------------|
| `doc-lint.yml` | `Markdown Lint` | push + PR (`.md` changes) | pass (run ID 26657593560) |
| `secret-scan.yml` | `Gitleaks` | push + PR (all changes) | pass (run ID 26657593585) |
| `governance-validate.yml` | `Required Files and Content` | push + PR (all changes) | pass (run ID 26657593616) |
| `governance-validate.yml` | `PR Title Format` | PR only | pass (run ID 26657593616) |

**`.markdownlint.yaml` deployed:**
Disables 9 rules with inline rationale (MD013, MD022, MD024, MD031, MD032, MD033,
MD036, MD040 — all structural conflicts with governance document conventions).

**Whitespace cleanup:**
141 trailing-whitespace instances stripped from 35 markdown files prior to the PR.
All content unchanged.

### Configuration Notes
CI checks run on every PR but are **not yet required** to pass before merge. The
`required_status_checks` rule has not been added to ruleset `software-factory-governance-v1`.
This is the single remaining action needed to reach Level 3 governance maturity.

Status check names for the ruleset (exact values from the first run):
- `Markdown Lint`
- `Gitleaks`
- `Required Files and Content`
- `PR Title Format`

### Outstanding Issues
Adding `required_status_checks` to the ruleset is the remaining Level 3 completion action.
**CONSTRAINT (added 2026-11-25, DEC-014):** `required_status_checks` must NOT be activated until
`governance-gate.yml` (the Phase 4 reusable workflow) is implemented and passing. Activating it
before that file exists will permanently deadlock all PRs. See DEC-014 §Consequences.
Command to apply (Phase 4 only):
```
gh api repos/aliyuumaru-beep/software-factory-governance/rulesets/17043434 \
  --method PUT <ruleset JSON with required_status_checks added>
```
See `governance/GITHUB_RULESET_BASELINE.md` §4.1 for the recommended configuration and
`governance/GITHUB_RULESET_BASELINE.md` §5.3 for the CLI command.

### Post-Delivery Verification
- PR #1 checks: 4/4 pass confirmed via `gh pr checks 1 --watch`
- Merge commit confirmed: `6eddf5fdaf748514d8380c28bc691237848097d4`
- Squash merge confirmed (linear history maintained)
- Feature branch `feat/ci-governance-workflows` deleted on merge

### References
DEC-011 (ruleset activation), DEC-012 (required approvals = 0), IMP-007 (ruleset applied)

---

## IMP-007

**Date:** 2026-05-29
**Type:** `INFRASTRUCTURE_CHANGE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead
**PR Reference:** Applied directly to GitHub repository settings

### Title
GitHub Ruleset `software-factory-governance-v1` activated — transition from documented governance to enforced governance.

### Description
The governance repository transitioned from a state where governance was fully documented
but entirely unenforced to a state where the core governance controls are enforced at the
GitHub platform level. Direct pushes to `main`, force pushes, merge commits, and branch
deletion are all now blocked by the ruleset. Every change must flow through a pull request.

This is the most significant operational change since the initial bootstrap: governance
documents described the desired behaviour from v1.0.0; this change makes that behaviour
mandatory.

### Scope — Ruleset `software-factory-governance-v1` (ID: 17043434)

**Activated rules:**

| Rule | Effect | Previous State |
|------|--------|----------------|
| `deletion` | Branch deletion blocked | Unrestricted |
| `non_fast_forward` | Force push blocked | Unrestricted |
| `pull_request` | PR required before any merge to main | Unrestricted |
| `required_linear_history` | Merge commits blocked; history always linear | Unrestricted |

**Pull request parameters enforced:**

| Parameter | Value | Notes |
|-----------|-------|-------|
| `required_approving_review_count` | 0 | Solo developer mode — see DEC-012 |
| `dismiss_stale_reviews_on_push` | true | Prior approvals invalidated by new commits |
| `required_review_thread_resolution` | true | All review comments must be resolved |
| `allowed_merge_methods` | `["squash"]` | Only squash merge permitted |

**Bypass policy:**

| Parameter | Value |
|-----------|-------|
| `bypass_actors` | Empty — no bypass actors defined |
| `current_user_can_bypass` | `never` — owner cannot bypass |

**Branch targeting:**
- Condition: `~DEFAULT_BRANCH` — always targets the repository default branch

**Security layer (repository-level, not part of ruleset):**

| Control | Status |
|---------|--------|
| Secret scanning | Enabled |
| Secret scanning push protection | Enabled |
| Dependabot security updates | Disabled (docs-only repo) |

### Configuration Notes
- Ruleset created: 2026-05-29T20:03:45+01:00
- Last updated: 2026-05-29T20:31:08+01:00
- The single open item at ruleset creation: `required_status_checks` rule not yet added.
  CI workflows must pass their first run (PR #1) before being added as required checks.

### Outstanding Issues
`required_status_checks` not yet a required rule. After PR #1 merges and check names
are confirmed, the ruleset must be updated to require the four CI checks. This closes
the gap to Level 3 governance maturity.

### Post-Delivery Verification
- Ruleset ID 17043434 confirmed active via `gh api repos/.../rulesets/17043434`
- Direct push to main rejected with GH013 error — protection confirmed working
- PR #1 opened successfully against the protected branch
- CI checks triggered on PR creation — confirmed via `gh pr checks 1`

### References
DEC-011 (ruleset decision), DEC-012 (required approvals), IMP-008 (CI workflows deployed)

---

## IMP-006

**Date:** 2026-05-29
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6
**PR Reference:** This commit

### Title
GitHub Ruleset Baseline documented — live audit of `software-factory-governance` captured; recommended baseline defined for all governed repositories.

### Description
A live GitHub API audit of `aliyuumaru-beep/software-factory-governance` was performed
to capture the exact repository protection settings currently in place. The findings were
used to produce `governance/GITHUB_RULESET_BASELINE.md`, which documents both the current
state and the recommended baseline configuration for all Software Factory repositories.

### Scope
- `governance/GITHUB_RULESET_BASELINE.md` — new document; audited current state, gap analysis,
  recommended baseline, configuration instructions, conditions for change, compliance checklist

### Key Audit Findings (Current State)
The governance repository is NOT compliant with the recommended baseline it defines:

| Gap | Severity |
|-----|----------|
| `main` branch is unprotected — direct push permitted | Critical |
| No PR required before merging to `main` | Critical |
| Force push to `main` is unrestricted | High |
| All three merge strategies enabled (merge commit, squash, rebase) | High |
| Delete branch on merge is disabled | Medium |
| Wiki is enabled (docs live in repo; wiki is redundant) | Low |
| Dependabot security updates disabled | Medium |

Security controls that are correctly in place:
- Secret scanning: **Enabled** ✓
- Secret scanning push protection: **Enabled** ✓
- PR template: **Active** ✓

### Configuration Notes
The recommended baseline is documented but NOT yet applied. Applying it requires
deliberate action by the repository owner via GitHub UI or CLI (commands provided in
Section 5 of the baseline document). Each change should be recorded as an
`INFRASTRUCTURE_CHANGE` entry in this file.

### Outstanding Issues
The governance repo non-compliance with its own GitHub ruleset baseline is explicitly
documented in Section 8 of `GITHUB_RULESET_BASELINE.md`. These settings should be
applied before FamOil and WamaCare are set up, so that those repositories inherit
the correct configuration from inception.

### Post-Delivery Verification
- Live API audit confirmed via `gh api` commands
- All settings captured with exact values from the GitHub API response
- Gap analysis completed — 5 significant gaps identified
- Recommended baseline complete with rationale, CLI commands, and conditions for change

### References
DEC-009 (FamOil pilot), IMP-005 (FamOil readiness assessment)

---

## IMP-005

**Date:** 2026-05-29
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6
**PR Reference:** This commit

### Title
FamOil ERP pre-adoption readiness assessment completed — governance maturity gap fully characterised.

### Description
A structured readiness assessment of FamOil ERP was performed as the prerequisite step
before executing the four-wave governance adoption plan. The assessment used the project
memory records and filesystem state to establish a complete before-picture, identifying
every governance gap and every pre-existing artefact that requires migration rather than
creation from scratch.

### Scope — FamOil Governance Gap Analysis

**Project identity:**
- Platform: Odoo 17.0.1.3 Community Edition
- Database: `Famoil` (PostgreSQL 16.11)
- Local path: `/Users/mac/odoo17`
- Filestore: `/Users/mac/Library/Application Support/Odoo/filestore/Famoil/`
- Commercialisation readiness: 8.5/10 (Phase 3 complete as of 2026-05-24)

**Mandatory governance file status at assessment:**

| File | Status | Action Required |
|------|--------|----------------|
| `README.md` | Absent at root | Create from `templates/project_readme_template.md` |
| `CLAUDE.md` | Absent | Create, inheriting from governance `CLAUDE.md` |
| `CHANGELOG.md` | Exists — non-standard format (`FamOil-Template-v1.0.0`) | Migrate to governance semantic versioning |
| `DECISION_LOG.md` | Exists in `docs/famoil_erp_template/` — 10 entries, non-standard format | Migrate DEC-001→DEC-010 to governance format at project root |
| `MODULE_REGISTRY.md` | Absent | Create; register 2 modules + 4 scripts |
| `IMPLEMENTATION_HISTORY.md` | Absent (partial coverage in `IMPLEMENTATION_PLAYBOOK.md`) | Create; back-log Phases 1–3 |
| `ROADMAP.md` | Absent | Create; mark Phases 1–3 complete, define Phase 4 scope |
| `.gitignore` | Absent | Create with Odoo-specific exclusions before `git init` |
| `.github/PULL_REQUEST_TEMPLATE.md` | Absent | Deploy after git repo established |
| Git repository | **None** — Known Issue #7 open | Initialize at `/Users/mac/odoo17` |

**Custom code inventory (from project memory):**

| ID | Artifact | Type | Status |
|----|----------|------|--------|
| MOD-001 | `stock_crude_oil_tank_restriction` v17.0.1.1.0 | Custom module | Active |
| MOD-002 | `mrp_component_availability_check` | Custom module | Active |
| SCR-001 | `backup_famoil.sh` | Script | Active |
| SCR-002 | `inspect_famoil_config.sh` | Script | Active |
| SCR-003 | `process_refined_oil_mo.py` | Script (automation) | Active |
| SCR-004 | `fix_locations_and_routing.py` | Script (one-off, run 2026-05-24) | Complete / historical |

**Existing documentation to migrate (not discard):**

| Document | Location | Disposition |
|----------|----------|-------------|
| `DECISION_LOG.md` | `docs/famoil_erp_template/DECISION_LOG.md` | Migrate 10 entries to governance format at root |
| `KNOWN_ISSUES.md` | `docs/famoil_erp_template/KNOWN_ISSUES.md` | Absorb open issues into ROADMAP.md backlog and IMPLEMENTATION_HISTORY.md |
| `IMPLEMENTATION_PLAYBOOK.md` | `docs/famoil_erp_template/` | Preserve; summarise Phase 1–3 completions in IMPLEMENTATION_HISTORY.md |
| `COSTING_VALIDATION.md` | `docs/famoil_erp_template/` | Retain as supporting documentation |
| `CHANGELOG.md` | Project root | Migrate to governance semver format |
| `BACKUP_AND_RESTORE.md` | `docs/famoil_erp_template/Phase 1/` | Reference in IMPLEMENTATION_HISTORY.md; retain |

**Backup state:**
- Last backup: `/Users/mac/odoo_backups/famoil_20260522_1133/` (47 MB, taken 2026-05-22)
- Restore drill: **None on record** — backup is currently **UNTRUSTED** per governance standard
- Age at assessment: 7 days — a fresh backup should be taken before the restore drill

**Open known issues at assessment date:**

| Issue | Severity | Notes |
|-------|----------|-------|
| #1 SoyaBean miscategorised under "All" | Low | Configuration fix; Phase 4 scope |
| #2 Raw Materials category no cost method | Medium | Affects costing accuracy; Phase 4 scope |
| #5 Demo data not cleaned (CHIC1, WH, demo BOMs) | Medium | Must be resolved before first client deployment |
| #8 Spare parts/consumables list_price = ₦1 | Low | Data quality; Phase 4 scope |

**Governance maturity at assessment: Level 0 (sub-standard)**
Pre-existing documentation exists but is located outside the governance-required structure
and uses non-standard formats. This is better than Level 0 with no docs at all, but it
does not satisfy any governance compliance checks.

### Configuration Notes
No FamOil files were created or modified during this assessment. All findings are based
on project memory records and filesystem inspection.

### Outstanding Issues
FamOil Wave 1 adoption is now unblocked. The critical path is:
1. Design and verify the Odoo-specific `.gitignore`
2. `git init` at `/Users/mac/odoo17`
3. Create `CLAUDE.md`
4. Deploy `.github/PULL_REQUEST_TEMPLATE.md`

DEC-009 and DEC-010 log the pilot selection and git boundary decisions made during this assessment.

### Post-Delivery Verification
- Assessment findings cross-checked against project memory (`project_famoil.md`)
- All 6 custom artefacts identified and inventoried
- All 10 existing decision log entries confirmed present in `docs/famoil_erp_template/DECISION_LOG.md`
- Governance maturity level confirmed as Level 0 (sub-standard)

### References
DEC-009 (FamOil as pilot), DEC-010 (git boundary), IMP-004 (adoption strategy)

---

## IMP-004

**Date:** 2026-05-29
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6
**PR Reference:** Adoption strategy commit

### Title
Phase 2 Adoption Strategy created — FamOil as pilot, generalised playbook established.

### Description
A comprehensive Software Factory Adoption Strategy was produced defining artifact
classification (Categories A–D), a four-wave adoption plan for FamOil, effort estimates,
risk assessment, and the generalised adoption playbook for all future projects.

### Scope
- `docs/ADOPTION_STRATEGY.md` — new document, 34 KB, covers all governed projects
- `ROADMAP.md` — Phase 1 remaining item updated
- `CHANGELOG.md` — v1.2.0 entry added

### Configuration Notes
The adoption strategy is the gate document for Phase 2. No FamOil files were modified.
Implementation of Wave 1 (FamOil) is the immediate next action.

### Outstanding Issues
None for this delivery. FamOil adoption has the following prerequisite risks logged in the strategy:
- R-01: .gitignore scope (Critical — must verify before first commit)
- R-04: Backup restore failure risk (High — drill before claiming backup is trusted)
- R-08: Compliance fatigue (High — first PR quality sets the standard)

### Post-Delivery Verification
- `docs/ADOPTION_STRATEGY.md` created and reviewed
- Strategy covers all 4 artifact categories, 4 adoption waves, 14-step artifact sequence, 8 risks
- No FamOil or WamaCare files modified

### References
IMP-003 (self-compliance fixes), DEC-001 (governance as standalone repo)

---

## IMP-003

**Date:** 2026-05-29
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6
**PR Reference:** Self-compliance fix commit (follows 58ceb8a)

### Title
Seven self-compliance fixes applied following the Governance Maturity Review.

### Description
A governance maturity review of all 33 files identified that the governance repository
did not comply with several of its own mandatory requirements. Seven critical fixes were
applied to bring the repository to self-compliance before Phase 2 adoption.

### Scope

| Fix | Action |
|-----|--------|
| M-01: Missing DECISION_LOG.md | Created with 8 bootstrap decision entries (DEC-001 to DEC-008) |
| M-02: Missing IMPLEMENTATION_HISTORY.md | Created with this entry and IMP-001, IMP-002 |
| M-03: Missing .github/PULL_REQUEST_TEMPLATE.md | Deployed from `templates/pull_request_template.md` |
| M-04: Missing .gitignore | Created with standard exclusions |
| M-05: Missing root ROADMAP.md | Created summary-and-delegate ROADMAP.md; DEC-008 logged |
| C-01: `governance` commit type absent | Added to GOVERNANCE_STANDARD.md §4.3 |
| C-02: Hotfix GIA resolution conflict | PR_GOVERNANCE_STANDARD.md §7 aligned with CHANGE_MANAGEMENT_STANDARD.md |

### Configuration Notes
The `.github/PULL_REQUEST_TEMPLATE.md` is now in place and will be auto-loaded by GitHub
when any PR is opened against this repository.

### Outstanding Issues
The following medium and low-priority review findings are deferred to Phase 2:
- D-01: Backup domain content overlap between governance and operations files
- D-02: Layering model described in two docs (SOFTWARE_FACTORY_STRUCTURE.md + PROJECT_LAYERING_MODEL.md)
- M-06: No Testing Standard
- M-07: No Security Audit Standard
- O-01: No lightweight GIA fast-path for trivial `docs` PRs
- O-02: Backup operations procedures are Odoo-specific

### Post-Delivery Verification
- All 7 mandatory root files now present: README.md, CLAUDE.md, CHANGELOG.md,
  DECISION_LOG.md, IMPLEMENTATION_HISTORY.md, ROADMAP.md, .gitignore
- .github/PULL_REQUEST_TEMPLATE.md deployed
- git status clean after commit
- Pushed to GitHub remote (origin/main)

### References
IMP-002 (governance maturity review), DEC-001 through DEC-008

---

## IMP-002

**Date:** 2026-05-29
**Type:** `GOVERNANCE_UPDATE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6
**PR Reference:** N/A (review session, no code change)

### Title
Governance Maturity Review of all 33 bootstrap files completed.

### Description
A full governance maturity review was performed across all 33 files created during
the Phase 1 bootstrap. The review identified duplications, conflicting standards,
overengineering risks, missing standards, merge candidates, and items to keep separate.

### Scope
All 33 files reviewed. Findings categorized by severity.

### Configuration Notes
N/A — review only, no files modified.

### Outstanding Issues
See IMP-003 for the resolution of critical findings.

Key findings from the review:
- 7 duplication patterns identified (D-01 to D-07)
- 3 conflicts identified (C-01 to C-03) — 2 critical, 1 low
- 5 overengineering risks identified (O-01 to O-05)
- 9 missing standards identified (M-01 to M-09) — 2 critical, 2 high, 4 medium, 1 low
- 3 merge candidates identified
- 7 "keep separate" confirmations

### Post-Delivery Verification
Review report produced and reviewed. Critical findings escalated to IMP-003.

### References
IMP-001 (Phase 1 bootstrap), IMP-003 (self-compliance fixes)

---

## IMP-001

**Date:** 2026-05-29
**Type:** `PHASE_COMPLETE`
**Status:** COMPLETE
**Delivered By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a (root commit — governance exception DEC-007 applies)

### Title
Phase 1 — Governance Foundation: Software Factory governance scaffold created and pushed to GitHub.

### Description
The `software-factory-governance` repository was created from scratch and populated with
the full governance scaffold. This is the authoritative governance, standards, continuity,
onboarding, and implementation methodology repository for all current and future Software
Factory projects.

The repository was cloned from the empty GitHub repository `aliyuumaru-beep/software-factory-governance`
and initialized with 33 files across 7 directories in a single bootstrap commit.

### Scope

**Root files (3):**
- `README.md` — governance overview, layering model, usage guide
- `CLAUDE.md` — AI agent operational cockpit
- `CHANGELOG.md` — governance version history (v1.0.0)

**Governance standards — `governance/` (9 files):**
- `GOVERNANCE_STANDARD.md` — master standard with maturity levels
- `PR_GOVERNANCE_STANDARD.md` — PR rules and enforcement
- `DECISION_LOG_STANDARD.md` — decision logging requirements
- `IMPLEMENTATION_HISTORY_STANDARD.md` — milestone and event recording
- `REGISTRY_STANDARD.md` — module and component registration
- `ROADMAP_STANDARD.md` — four-layer roadmap separation
- `DOCUMENTATION_STANDARD.md` — documentation requirements
- `SECURITY_STANDARD.md` — security and access control requirements
- `BACKUP_RECOVERY_STANDARD.md` — backup governance and restore trust principle

**Templates — `templates/` (7 files):**
- `pull_request_template.md` — full PR checklist with GIA
- `decision_log_template.md` — decision log entry form
- `implementation_history_template.md` — implementation history entry form
- `module_registry_template.md` — module registry entry form
- `roadmap_template.md` — roadmap form for all layers
- `onboarding_template.md` — project onboarding checklist
- `project_readme_template.md` — project README template

**Onboarding — `onboarding/` (3 files):**
- `AI_ONBOARDING_STANDARD.md` — mandatory 7-step AI session onboarding
- `DEVELOPER_ONBOARDING_STANDARD.md` — developer onboarding requirements
- `PROJECT_CONTINUITY_BRIEFING_TEMPLATE.md` — handover briefing template

**Operations — `operations/` (4 files):**
- `BACKUP_AND_RECOVERY_STANDARD.md` — pg_dump procedures and recovery steps
- `RESTORE_DRILL_STANDARD.md` — restore drill procedure and checklists
- `RELEASE_TAGGING_STANDARD.md` — tag naming and annotation requirements
- `CHANGE_MANAGEMENT_STANDARD.md` — Type 1–4 change classification and approval gates

**Roadmaps — `roadmaps/` (1 file):**
- `SOFTWARE_FACTORY_ROADMAP.md` — 6-phase factory roadmap

**Principles — `principles/` (3 files):**
- `ARCHITECTURAL_PRINCIPLES.md` — 10 binding architectural principles
- `REPOSITORY_MEMORY_PRINCIPLES.md` — authority hierarchy for information sources
- `OVERENGINEERING_GUARDRAILS.md` — 8 rules against premature abstraction

**Documentation — `docs/` (3 files):**
- `GOVERNANCE_IMPACT_ANALYSIS.md` — 10-dimension GIA with pass/fail criteria
- `PROJECT_LAYERING_MODEL.md` — four-layer model with boundary rules
- `SOFTWARE_FACTORY_STRUCTURE.md` — repository inventory and naming conventions

### Configuration Notes
- Repository: `https://github.com/aliyuumaru-beep/software-factory-governance`
- Default branch: `main`
- Local path: `/Users/mac/software-factory-governance`
- Bootstrap commit: `58ceb8a`
- Note: Bootstrap commit was a direct commit to main (governance exception DEC-007)

### Outstanding Issues
Self-compliance gaps identified in IMP-002 and resolved in IMP-003.

### Post-Delivery Verification
- `git status` confirmed clean after push
- Repository confirmed accessible on GitHub
- All 33 files verified present via `find` command
- Commit `58ceb8a` pushed to `origin/main` successfully

### References
DEC-001 (standalone governance repo decision), DEC-002 (four-layer model),
DEC-003 (10-dimension GIA), DEC-004 (repository memory hierarchy),
DEC-005 (backup trust principle), DEC-006 (governance/operations split)
