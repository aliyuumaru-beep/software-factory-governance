# Roadmap — Software Factory Governance

**Layer:** Software Factory
**Current Phase:** Phase 1 — Governance Foundation (IN PROGRESS)
**Last Updated:** 2026-12-15

---

## Current Status

| Phase | Name | Status | Target |
|-------|------|--------|--------|
| Phase 1 | Governance Foundation | IN PROGRESS | 2026-Q2 |
| Phase 2 | PR and Repository Memory Enforcement | PLANNED | 2026-Q3 |
| Phase 3 | Project Onboarding Standards Adoption | PLANNED | 2026-Q3/Q4 |
| Phase 4 | CI Enforcement and Automated Governance Checks | PLANNED | 2026-Q4 |
| Phase 5 | Multi-Project Adoption | PLANNED | 2027-Q1 |
| Phase 6 | Software Factory Maturity | PLANNED | 2027-Q2 |

---

## Phase 1 — Governance Foundation

**Status:** IN PROGRESS — OAIS Phase 1 complete; project adoption waves remain
**Completed this phase (highlights):**
- [x] Governance scaffold created (33 files) — 2026-05-29
- [x] Self-compliance fixes applied (v1.1.0) — 2026-05-29
- [x] Adoption strategy created (`docs/ADOPTION_STRATEGY.md`) — 2026-05-29
- [x] FamOil readiness assessment completed — 2026-05-29
- [x] DEC-009, DEC-010 logged (pilot selection, git boundary) — 2026-05-29
- [x] **OAIS Phase 1 skeleton established** (DEC-013, 101 files) — 2026-11-25
- [x] **Governance repo onboarded to gov system** (pod: SF-GOV, DEC-014) — 2026-11-25

**Next action — highest priority:**
- [ ] **Create FamOil `.gitignore` + `git init`** ← Wave 1 begins here

**Active parallel stream:**
- [x] **OAIS Phase 2** (DEC-023) — official docs acquisition, source-code refs, OCA index — COMPLETE 2026-12-04
- [x] **OAIS Phase 3** (DEC-024) — sub-page acquisition, HR/Project domains, OCA manifest descriptions, amazon/ebay gate — COMPLETE 2026-12-12 (merged PR #9)
- [x] **OAIS Phase 4** (DEC-025) — intelligence layer (20 files), SOURCE_VERIFIED promotion, INDEX normalisation, views sub-pages — COMPLETE 2026-12-12
- [x] **OAIS Phase 5** (DEC-026) — lab verification (oais_lab, isolated Odoo 17.0), 5 verified findings, SRC-001/SRC-002 LAB_VERIFIED, 20 intelligence files updated — COMPLETE 2026-12-13
- [x] **OAIS Phase 5b** (DEC-027) — functional domain lab verification; 7 findings (LAB-ACC-002, LAB-INV-002, LAB-SAL-002, LAB-PRC-002, LAB-HR-002, LAB-PRJ-002, LAB-HTTP-002); SRC-004/008/010/011/019/020 LAB_VERIFIED; full Evidence Capture Protocol applied — COMPLETE 2026-12-14
- [x] **DEC-028 Git worktree support** — enforcement engine v1.1.0; `repo_for()` worktree detection; `ops_root` split; `gov worktree add`; `ensure_dirs()` fix; `enforcement/` tracked in repo — COMPLETE 2026-12-15

**Remaining:**
- [ ] FamOil Wave 1: `CLAUDE.md`, `.github/PULL_REQUEST_TEMPLATE.md`
- [ ] FamOil Wave 2: MODULE_REGISTRY, DECISION_LOG (migrate 10 entries), IMPLEMENTATION_HISTORY, ROADMAP
- [ ] FamOil Wave 3: Restore drill, release tag, README
- [ ] FamOil Wave 4: First governed PR
- [ ] WamaCare Wave 1 minimum
- [ ] Phase 1 close: FamOil Level 2 + WamaCare Level 1 confirmed

**Completed:**
- [x] Repository initialized and pushed to GitHub — 2026-05-29
- [x] Full governance scaffold created (33 files) — 2026-05-29
- [x] Governance maturity review completed — 2026-05-29
- [x] Seven self-compliance fixes applied — 2026-05-29
  - DECISION_LOG.md, IMPLEMENTATION_HISTORY.md, ROADMAP.md, .gitignore created
  - .github/PULL_REQUEST_TEMPLATE.md deployed
  - Commit type conflict resolved
  - Hotfix GIA conflict resolved

---

## Active Enhancement Streams

| Enhancement | Name | Status | Target |
|-------------|------|--------|--------|
| AOP-013 | Execution Authority Framework (Agent OS v2.0) | **Phase C ACTIVE** — NADF advisory pilot; WP-03 advisory decisions issued 2026-06-25 | 2026-Q3 |
| AOP-014 | Development Environment Trust Profile | **DEPLOYED — NADF ONLY** (DEC-019, 2026-06-26) | 2026-Q3 |
| Phase 4 — Hook Security Hardening | Tighten `gov_bootstrap.sh` infix pattern allowlist to strict-anchor matching; disallow command chaining bypass (write-via-chaining); close accepted risks C-004/C-005 from DEC-022 | **DEFERRED** — scheduled for Phase 4 (DEC-022) | 2026-Q4 |
| Follow-up: DEC-029 `origin/main` hardcode | Make tag-bypass ancestry check use `repo.protected` instead of hardcoded `origin/main`; restrict pre-tool bypass to `origin` remote; required before onboarding repos with non-`main` default branch or non-`origin` remote | **PENDING** — DEC-029 accepted risk; needs new DEC when triggered | TBD |
| Follow-up: DEC-030 full CI governance gate | Replace `governance-gate.yml` stub with real gate: run `gov verify` (or equivalent) in CI so GitHub enforces the same review checks as local hooks. Phase 4 DEC must include: (a) code-level guard in `gov protect` and `gov onboard` that refuses to activate/copy the check while the stub is live; (b) removal of stub before creating/moving any `gate-vN` tag; (c) revert `governance.yml` `uses:` from relative path back to `@main` reference. Prerequisite: must be done before tagging `gate-vN` or activating as required check in child repos. | **PENDING** — DEC-030 stub; needs new DEC for Phase 4 | 2026-Q4 |
| DEC-031: `gov brief <WP-ID>` command | Add OAIS-driven Coding Brief step: OAIS reads WP + intelligence files and produces a brief for the coding agent before work starts; G1 post-code review checks compliance against brief and REJECTs threshold WPs with no brief. Phase 2 (hard-block `gov start`, automatic domain inference) needs a separate DEC. | **ACTIVE** — approved 2026-12-18; implementation pending | 2027-Q1 |
| Housekeeping: add `DRAFT`/`PROPOSED` to DECISION_LOG_STANDARD | `DECISION_LOG_STANDARD.md` §4 only allows `ACTIVE`, `SUPERSEDED`, `REVERSED`. DEC-031 used `DRAFT` as a pre-approval status. The standard should be updated to allow pre-approval status values for future decisions. | **PENDING** — housekeeping DEC; low priority | TBD |

---

## Full Roadmap Detail

The full multi-phase roadmap with phase objectives, planned deliverables, backlog,
and cross-layer dependencies is maintained in:

**[`roadmaps/SOFTWARE_FACTORY_ROADMAP.md`](roadmaps/SOFTWARE_FACTORY_ROADMAP.md)**

---

*Note: This root `ROADMAP.md` provides the current status summary. The governance
repository keeps its detailed roadmap in `roadmaps/` to support future multi-layer
roadmap files. See DEC-008 in `DECISION_LOG.md` for the rationale.*
