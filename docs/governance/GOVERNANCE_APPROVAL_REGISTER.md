# Governance Approval Register

---

**Document ID:** GAR-SF-GOV-001
**Document Type:** Mandatory Governance Artifact — Software Factory Governance Standard (AOP-015)
**Project Pod:** SF-GOV
**Product / Programme:** Software Factory Governance Repository
**Version:** 1.6
**Date Initialised:** 2026-12-02
**Maintained by:** A1 Master Orchestrator — SF-GOV
**Classification:** Executive — Governance
**Standard Reference:** AOP-015 Governance Approval Register Standard

> This register is the single executive view of every governance approval, architectural
> decision, exception, escalation, and authority decision taken on this product, grouped
> by business department. It is a mandatory Software Factory governance artifact.
>
> **Update rule:** Every Work Package Exit Gate must update this register as a mandatory
> acceptance criterion. No Work Package may close until this register is current.

---

## Executive Summary

| Metric | Count |
|--------|-------|
| **Total Decisions** | 31 |
| Active | 27 |
| Deferred | 0 |
| Open (Escalation) | 0 |
| Closed | 4 |
| Revoked | 0 |
| Superseded | 0 |

**Register period:** 2026-05-29 — Present
**Last updated:** 2026-12-18
**Updated by:** A1 Master Orchestrator / Claude Sonnet 4.6

---

## Department Summary

| Department | Decision Count |
|------------|---------------|
| Executive Governance | 16 |
| Finance | 0 |
| Procurement | 0 |
| HR | 0 |
| Administration | 0 |
| Project Coordination | 0 |
| ICT | 14 |
| Communications | 0 |
| Legal | 0 |
| Operations | 1 |
| Other | 0 |
| **Total** | **31** |

---

## Department Sections

> **Column definitions:**
>
> - **Decision ID** — The unique identifier from `DECISION_LOG.md`.
> - **Work Package** — PR/branch context for this repository.
> - **Approval Type** — Sponsor Decision · Governance Decision · Architecture Decision · Exception · Escalation.
> - **Decision Taken** — Concise executive summary of what was decided.
> - **Business Rationale** — WHY the decision was needed.
> - **Approved By** — Approving authority.
> - **Authority Class** — Pre-AOP-013 for all entries predating AOP-013 activation.
> - **Status** — Active · Deferred · Open · Closed · Revoked · Superseded.
> - **Date** — Date decision was taken.
> - **Source Document** — Primary source.

---

### Executive Governance

*Decisions affecting governance standards, programme structure, strategic direction, and framework adoption.*

| Department | Decision ID | Work Package | Approval Type | Decision Taken | Business Rationale | Approved By | Authority Class | Status | Date | Source Document |
|------------|-------------|--------------|---------------|----------------|-------------------|-------------|-----------------|--------|------|-----------------|
| Executive Governance | DEC-001 | Bootstrap (58ceb8a) | Governance Decision | Establish governance repository structure with 9 standards, 7 templates, 4 onboarding, 4 operations, 2 roadmap, 3 principles, 3 docs files | Provide a shared governance foundation for all Software Factory projects | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-001 |
| Executive Governance | DEC-002 | Bootstrap (58ceb8a) | Architecture Decision | Adopt four-layer governance model (Software Factory → Platform → Template → Client) | Define clear separation of concerns across all Software Factory products | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-002 |
| Executive Governance | DEC-003 | Bootstrap (58ceb8a) | Governance Decision | Adopt 10-dimension Governance Impact Analysis as mandatory pre-PR artifact | Ensure all changes are evaluated for downstream governance impact before merge | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-003 |
| Executive Governance | DEC-004 | Bootstrap (58ceb8a) | Governance Decision | Establish repository memory hierarchy: written files > AI context | Prevent AI agents from contradicting committed decisions with in-context assumptions | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-004 |
| Executive Governance | DEC-006 | Bootstrap (58ceb8a) | Architecture Decision | Separate governance standards from operational procedures into distinct directories | Allow governance standards to evolve independently of operational procedures | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-006 |
| Executive Governance | DEC-007 | Self-compliance PR | Exception | Grant permanent governance exception to bootstrap commit (58ceb8a) — predates governance gate | Bootstrapping paradox: governance files cannot be created under the governance they define | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-007 |
| Executive Governance | DEC-008 | Self-compliance PR | Architecture Decision | Root ROADMAP.md serves as summary-and-delegate; full detail in roadmaps/ | Governance repos may satisfy ROADMAP.md requirement without duplicating full roadmap | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-008 |
| Executive Governance | DEC-009 | FamOil readiness | Governance Decision | Select FamOil as Phase 2 governance adoption pilot | FamOil has highest commercial urgency and most complex migration case | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-009 |
| Executive Governance | DEC-012 | PR #2 | Governance Decision | Set required PR approvals to 0 (solo developer mode) with documented compensating controls | Solo developer repo; requiring self-approval adds friction with no additional safety | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-012 |
| Executive Governance | DEC-014 | PR #6 | Governance Decision | Onboard software-factory-governance repo to SF-GOV pod under gov CLI | Enable governance gate enforcement on the governance repository itself | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-11-25 | DECISION_LOG.md#DEC-014 |
| Executive Governance | DEC-015 | feat/agent-framework-migration | Architecture Decision | Establish AOP-013 Execution Authority Framework — six authority classes (EA-1 to EA-6), approval matrix, authority register | Enable multi-project portfolio delivery by replacing per-task human approval with structured authority model | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-06-25 | DECISION_LOG.md#DEC-015 |
| Executive Governance | DEC-016 | feat/agent-framework-migration | Sponsor Decision | ADOPT AOP-013 WITH CONDITIONS — advisory-mode pilot on NADF WP-03/WP-04; no core modification; no delivery modification | Risk-proportionate adoption: validate framework at advisory level before granting binding authority | Human Sponsor | Pre-AOP-013 | Active | 2026-06-25 | DECISION_LOG.md#DEC-016 |
| Executive Governance | DEC-017 | feat/agent-framework-migration | Governance Decision | Phase B Governance Review: CONDITIONAL PASS — pilot suspended pending G3-CON-001/002 resolution | G3 raised two blocking conditions on register template and A1 protocol; pilot cannot start until resolved | A1 / G1 / G2 / G3 | Pre-AOP-013 | Active | 2026-06-25 | DECISION_LOG.md#DEC-017 |
| Executive Governance | DEC-020 | feat/agent-framework-migration | Governance Decision | ADOPT AOP-015 — Governance Approval Register as mandatory Software Factory artifact; every WP Exit Gate must include GAR update | Provide consolidated executive oversight of all decisions across all products | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-06-26 | DECISION_LOG.md#DEC-020 |
| Executive Governance | DEC-021 | feat/agent-framework-migration | Exception | Grant one-time retroactive governance exception for migration batch (DEC-015–020, 82 files, commit 1716c9b, 2026-11-11) — analogous to DEC-007 | Content pre-dates governance gate enforcement on this machine; content is high-quality and already in use | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-12-02 | DECISION_LOG.md#DEC-021 |
| Executive Governance | DEC-022 | feat/agent-framework-migration | Architecture Decision | Adopt project-level governance enforcement hook (.claude/) as fallback when user-level gateway absent | Protect repository from ungoverned writes if cloned to a machine without the governance gateway installed | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-12-02 | DECISION_LOG.md#DEC-022 |

---

### ICT

*Decisions affecting technology platform, tooling, infrastructure, CI/CD, and system configuration.*

| Department | Decision ID | Work Package | Approval Type | Decision Taken | Business Rationale | Approved By | Authority Class | Status | Date | Source Document |
|------------|-------------|--------------|---------------|----------------|-------------------|-------------|-----------------|--------|------|-----------------|
| ICT | DEC-010 | FamOil readiness | Architecture Decision | FamOil git repository boundary: root at `/Users/mac/odoo17`; `custom_addons/`, `docs/`, `scripts/` committed; Odoo core source, venv, filestore, `odoo.conf` excluded | Define minimum viable and safe git boundary for FamOil before Wave 1 begins | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-010 |
| ICT | DEC-011 | PR #2 | Architecture Decision | Activate GitHub Ruleset `software-factory-governance-v1` (ID 17043434): deletion blocked, force push blocked, PR required, squash-only, linear history | Enforce governance gate at GitHub layer; prevent direct commits to main | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-011 |
| ICT | DEC-013 | PR #6 | Architecture Decision | Establish OAIS (Odoo Architecture Intelligence System) as permanent shared architecture knowledge base — 101 files, 16 domains, 6 epistemic layers | Provide version-isolated Odoo architecture intelligence accessible to all Software Factory projects | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-11-25 | DECISION_LOG.md#DEC-013 |
| ICT | DEC-018 | feat/agent-framework-migration | Architecture Decision | Design AOP-014 Development Environment Trust Profile — three-level command classification for Claude Code sessions (Level A/B/C) | Reduce approval friction for routine read-only commands while maintaining human control over write operations | A1 Master Orchestrator | Pre-AOP-013 | Active | 2026-06-25 | DECISION_LOG.md#DEC-018 |
| ICT | DEC-019 | feat/agent-framework-migration | Sponsor Decision | ADOPT AOP-014 Level A whitelist — NADF ONLY. Deploy to `/nadf_erp/.claude/settings.json` | Validate trust profile in production use before broader rollout | Human Sponsor | Pre-AOP-013 | Active | 2026-06-26 | DECISION_LOG.md#DEC-019 |
| ICT | DEC-023 | feat/oais-phase-2 | Architecture Decision | OAIS Phase 2 — approve ACQUISITION_PLAN.md for execution: 80 RST files (14 domains), 11 source-code refs, 5 OCA domain indexes (SRC-001–SRC-018) | Provide sourced Odoo 17 architecture intelligence to replace AI-only knowledge in all G1/project-agent decisions | Human Sponsor (Aliyu Umaru) | Pre-AOP-013 | Closed | 2026-12-02 | DECISION_LOG.md#DEC-023 |
| ICT | DEC-024 | feat/oais-phase-3 | Architecture Decision | OAIS Phase 3 — documentation acquisition completion: 132 RST sub-pages/HR/Project, OCA manifest descriptions, amazon/ebay gate resolution (total 204 RST files, Community edition; 8 hr_payroll Enterprise-only files excluded post-review) | Complete OAIS coverage for all practical functional domains before Phase 4 lab verification | Human Sponsor (Aliyu Umaru) | Pre-AOP-013 | Active | 2026-12-06 | DECISION_LOG.md#DEC-024 |
| ICT | DEC-025 | feat/oais-phase-4 | Architecture Decision | OAIS Phase 4 — intelligence layer population: 20 AI-generated domain summary files, 4 user_interface RST sub-pages, INDEX.md normalisation, SOURCE_VERIFIED promotions (SRC-002/013/019/020), DEC-023 status correction | Provide AI-generated summaries derived from official-docs/v17/ for all 16 domains; eliminate AI-training-data-only content in OAIS intelligence layer | Human Sponsor (Aliyu Umaru) | Pre-AOP-013 | Closed | 2026-12-12 | DECISION_LOG.md#DEC-025 |
| ICT | DEC-026 | feat/oais-phase-5 | Architecture Decision | OAIS Phase 5 — lab verification: oais_lab (Odoo 17.0 Community, isolated, port 8073); 5 findings: LAB-ORM-001, LAB-SEC-001, LAB-ACT-001, LAB-HTTP-001, LAB-MOD-001; SRC-001/002 LAB_VERIFIED; grandfathered — no ECP | Establish lab evidence tier in OAIS epistemic architecture | Human Sponsor (Aliyu Umaru) | Pre-AOP-013 | Closed | 2026-12-13 | DECISION_LOG.md#DEC-026 |
| ICT | DEC-027 | feat/oais-phase-5b | Architecture Decision | OAIS Phase 5b — functional domain lab verification with full Evidence Capture Protocol (tee-log, SHA-256, SETUP.md commit); 7 findings: LAB-ACC-002, LAB-INV-002, LAB-SAL-002, LAB-PRC-002, LAB-HR-002, LAB-PRJ-002, LAB-HTTP-002; SRC-004/008/010/011/019/020 LAB_VERIFIED | Verify functional domain claims in oais_lab; establish machine-verifiable provenance for all Phase 5b+ findings | Human Sponsor (Aliyu Umaru) | Pre-AOP-013 | Closed | 2026-12-14 | DECISION_LOG.md#DEC-027 |
| ICT | DEC-028 | feat/DEC-028-worktree-support | Architecture Decision | Governance enforcement engine v1.1.0: git worktree support (D1 repo_for detection, D2 ops_root split, D3 gov worktree add, D4 session-start context, D5 backward compat, D6 ensure_dirs fix); four G3-required security controls restored (D7); register() worktree resolution noted (D8) | Enable parallel multi-session development using git worktrees without governance bypass; fix hook_errors.log FileNotFoundError | Human Sponsor (Aliyu Umaru) | Pre-AOP-013 | Active | 2026-12-15 | DECISION_LOG.md#DEC-028 |
| ICT | DEC-029 | feat/DEC-029-tag-push-fix (PR #14) | Architecture Decision | govcore v1.1.1 — tag-push ship-gate fix: `--follow-tags` no longer blocked; combined short-flag bypass fix (-rf and similar) | Allow `git push --follow-tags` without governance block; close combined short-flag bypass | Human Sponsor (Aliyu Umaru) | AOP-013 | Active | 2026-12-18 | DECISION_LOG.md#DEC-029 |
| ICT | DEC-030 | feat/DEC-030-ci-gate-stub (PR #15) | Architecture Decision | governance-gate.yml CI stub: GitHub Actions workflow that always passes, reserving the `governance / gate` check name without running G1/G2/G3; real gate deferred to Phase 4 | Unblock PR merges requiring the `governance / gate` status check while full CI gate is under design | Human Sponsor (Aliyu Umaru) | AOP-013 | Active | 2026-12-18 | DECISION_LOG.md#DEC-030 |
| ICT | DEC-031 | feat/DEC-031-oais-coding-brief (PR #16) | Architecture Decision | OAIS-driven Coding Brief System: `gov brief <WP-ID>` command reads WP spec + OAIS intelligence → produces pre-code architecture brief; G1 REJECTs above-threshold WPs with no brief; BRIEF_STATUS injected into G1 prompt; CC BY-NC-SA path guard | Eliminate architecture mistakes caught too late at review by briefing the coding agent before the first line of code; virtuous cycle between OAIS coverage and brief quality | Human Sponsor (Aliyu Umaru) | AOP-013 | Active | 2026-12-18 | DECISION_LOG.md#DEC-031 |

---

### Operations

*Decisions affecting backup, recovery, data management, and operational continuity.*

| Department | Decision ID | Work Package | Approval Type | Decision Taken | Business Rationale | Approved By | Authority Class | Status | Date | Source Document |
|------------|-------------|--------------|---------------|----------------|-------------------|-------------|-----------------|--------|------|-----------------|
| Operations | DEC-005 | Bootstrap (58ceb8a) | Governance Decision | Establish backup trust principle: a backup is only trusted if it has been restore-tested | Prevent false confidence in untested backups that may fail when needed | Sponsor / Claude Sonnet 4.6 | Pre-AOP-013 | Active | 2026-05-29 | DECISION_LOG.md#DEC-005 |

---

### Finance

*No decisions in this register period.*

---

### Procurement

*No decisions in this register period.*

---

### HR

*No decisions in this register period.*

---

### Administration

*No decisions in this register period.*

---

### Project Coordination

*No decisions in this register period.*

---

### Communications

*No decisions in this register period.*

---

### Legal

*No decisions in this register period.*

---

### Other

*No decisions in this register period.*

---

## Open Escalations

*None — no open escalations at time of initialisation.*

---

## Deferred Decisions

| Deferred Item | Origin Decision | Deferred To | Reason for Deferral | Owner |
|--------------|-----------------|-------------|---------------------|-------|
| AOP-013 binding-mode activation | DEC-016 | Phase C pilot graduation | Advisory mode only until exit criteria (EC-1 to EC-7) met | Human Sponsor |
| AOP-014 broader pod rollout | DEC-019 | Post-NADF review | Evidence from NADF usage required before FamOil/WamaCare adoption | Human Sponsor |
| `gov_bootstrap.sh` pattern hardening | DEC-022 | Phase 4 security hardening | Low risk in solo-developer context; deferred to Phase 4 ICT governance work | G3 / Sponsor |

---

## Superseded Decisions

*None in this register period.*

---

## Authority Decisions (AOP-013)

*AOP-013 is in advisory-mode pilot (Phase C). No binding authority decisions have been issued. Advisory decisions are recorded in `enhancements/AOP-013/phase-c/PHASE_C_PILOT_STATUS_REPORT_001.md`.*

| Authority ID | Authority Class | Work Package | Authorized Actions (Summary) | A1 Decision | Mode | Status | Date |
|-------------|----------------|-------------|------------------------------|-------------|------|--------|------|
| (see PSR-001) | Advisory | NADF WP-03 | Advisory decisions only — non-binding per DEC-016 Condition 3 | Advisory GRANTED | Advisory | Active | 2026-06-25 |

---

## Cross-Reference Index

| Decision ID | Decision Log | PR/Branch | Notes |
|-------------|-------------|-----------|-------|
| DEC-001 to DEC-008 | `DECISION_LOG.md` | Bootstrap / Self-compliance PR | Foundation decisions |
| DEC-009 to DEC-012 | `DECISION_LOG.md` | FamOil readiness / PR #2 | Adoption planning + ruleset |
| DEC-013 to DEC-014 | `DECISION_LOG.md` | PR #6 | OAIS + repo onboarding |
| DEC-015 to DEC-022 | `DECISION_LOG.md` | feat/agent-framework-migration | AOP-013/014/015 + hook |
| DEC-023 | `DECISION_LOG.md` | feat/oais-phase-2 | OAIS Phase 2 — official documentation acquisition |
| DEC-024 | `DECISION_LOG.md` | feat/oais-phase-3 | OAIS Phase 3 — acquisition completion (sub-pages, HR, Project, OCA manifests) |
| DEC-025 | `DECISION_LOG.md` | feat/oais-phase-4 | OAIS Phase 4 — intelligence layer (20 files), SOURCE_VERIFIED, INDEX normalisation |
| DEC-026 | `DECISION_LOG.md` | feat/oais-phase-5 | OAIS Phase 5 — lab verification (oais_lab, 5 findings, grandfathered ECP) |
| DEC-027 | `DECISION_LOG.md` | feat/oais-phase-5b | OAIS Phase 5b — functional domain lab verification (7 findings, full ECP) |
| DEC-028 | `DECISION_LOG.md` | feat/DEC-028-worktree-support | Governance engine v1.1.0 — git worktree support (D1–D8); four G3 security controls restored |
| DEC-029 | `DECISION_LOG.md` | feat/DEC-029-tag-push-fix (PR #14) | govcore v1.1.1 — tag-push ship-gate fix; combined short-flag bypass fix |
| DEC-030 | `DECISION_LOG.md` | feat/DEC-030-ci-gate-stub (PR #15) | governance-gate.yml CI stub — unblocks PR merges; Phase 4 real gate deferred |
| DEC-031 | `DECISION_LOG.md` | feat/DEC-031-oais-coding-brief (PR #16) | OAIS-driven Coding Brief — `gov brief <WP-ID>` command; G1 REJECTs threshold WPs with no brief; approved 2026-12-18 |

---

## Register Maintenance Log

| Date | Updated By | Version | Change Description | Trigger |
|------|-----------|---------|-------------------|---------|
| 2026-12-02 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.0 | Initial creation — DEC-001 through DEC-022 | AOP-015 deployment via feat/agent-framework-migration |
| 2026-12-04 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.1 | Add DEC-023 (OAIS Phase 2); ICT count 5→6; Total 22→23 | feat/oais-phase-2 WP exit gate (G2 C-01) |
| 2026-12-06 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.1 | Correct DEC-023 date 2026-12-04→2026-12-02 (decision date, not execution date); RST count 79→80 | G1/G2/G3 fix commits (v2.2.1) |
| 2026-12-07 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.2 | Add DEC-024 (OAIS Phase 3); ICT count 6→7; Total 23→24 | feat/oais-phase-3 WP exit gate |
| 2026-12-09 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.2 | Correct DEC-024 ICT row: 212→204 RST files (Community; 8 hr_payroll Enterprise-only files excluded per G1 C-001) | feat/oais-phase-3 post-review corrections (G2 F-02) |
| 2026-12-12 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.3 | Add DEC-025 (OAIS Phase 4); ICT count 7→8; Total 24→25 | feat/oais-phase-4 WP exit gate |
| 2026-12-13 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.4 | Backfill DEC-026 (OAIS Phase 5) ICT row — entry was not created at feat/oais-phase-5 merge; ICT count 8→9; Total 25→26 | feat/oais-phase-5b WP exit gate (DEC-026 backfill) |
| 2026-12-14 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.5 | Add DEC-027 (OAIS Phase 5b) ICT row; ICT count 9→10; Total 26→27 | feat/oais-phase-5b WP exit gate |
| 2026-12-16 | A1 Master Orchestrator / Claude Sonnet 4.6 | 1.6 | Add DEC-028 (enforcement engine v1.1.0 — worktree support + security restoration); ICT count 10→11; Total 27→28 | feat/DEC-028-worktree-support WP exit gate (G2 F-03) |
| 2026-12-18 | Human Sponsor (Aliyu Umaru) / Claude Sonnet 4.6 | 1.7 | Add DEC-029 (govcore v1.1.1 tag-push fix, PR #14), DEC-030 (CI stub, PR #15), DEC-031 (OAIS Coding Brief, PR #16 — sponsor approved); ICT count 11→14; Total 28→31 | DEC-031 sponsor approval; DEC-029/030 backfill |

---

*Governance Approval Register — Software Factory Governance Repository*
*Maintained by A1 Master Orchestrator — SF-GOV*
*Software Factory Governance Standard AOP-015 — Mandatory Artifact*
*Deployed: 2026-12-02*
