# OAIS — Knowledge Acquisition Plan

**Status:** PHASE 5b COMPLETE — DEC-027 (2026-12-14); 7 new lab-verified findings (LAB-ACC-002, LAB-INV-002, LAB-SAL-002, LAB-PRC-002, LAB-HR-002, LAB-PRJ-002, LAB-HTTP-002); SRC-004/008/010/011/019/020 LAB_VERIFIED; 7 intelligence files updated; full Evidence Capture Protocol applied; prior: Phase 5 — DEC-026 (2026-12-13); 5 lab-verified findings; SRC-001/002 LAB_VERIFIED; 208 RST files (DEC-025)
**Decision:** DEC-013 (established) / DEC-023 (Phase 2 approval) / DEC-024 (Phase 3 approval) / DEC-025 (Phase 4 approval) / DEC-026 (Phase 5 approval) / DEC-027 (Phase 5b approval)
**Last updated:** 2026-12-14
**Coverage target:** Odoo 17 Community — all 16 domains (Domains 1–15 plus Domain 16 — Cross-Module Integration)

This plan defines how official Odoo documentation and source-code references will be acquired, stored, indexed, and verified. No bulk acquisition is to commence until this plan is approved and a Phase 2 work item is created.

---

## 1. Source repositories

### 1.1 Official Odoo documentation

| Item | Detail |
|------|--------|
| Primary source | Odoo official documentation site |
| GitHub repository | `https://github.com/odoo/documentation` |
| Target branch | `17.0` (version-pinned) |
| Format | RST source files in GitHub; rendered HTML on official site |
| Licence | Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) |
| Redistribution restriction | Non-commercial only. Raw RST/HTML must not be redistributed in modified form without attribution. Store locally for internal reference only; do not publish. |
| Repository visibility risk | **Before acquiring any content:** confirm whether `aliyuumaru-beep/software-factory-governance` is private on GitHub. If it is or becomes public, committed `official-docs/v17/` RST/HTML content could constitute prohibited redistribution under CC BY-NC-SA 4.0. If the repository is public, store retrieved content in a private sub-repository or redact to summaries only. This risk must be recorded in the Phase 2 work item. |

### 1.2 Official Odoo source code

| Item | Detail |
|------|--------|
| Community repository | `https://github.com/odoo/odoo` |
| Target branch | `17.0` |
| Licence | LGPL-3 (framework) / LGPL-3 + proprietary addons |
| Acquisition method | File path and class/method references only — do not copy source files. Record module path, class name, method name, and commit SHA. |
| Redistribution | LGPL-3 allows redistribution with source; however, store references only, not copies, to keep the OAIS lightweight. |

### 1.3 OCA repositories

| Item | Detail |
|------|--------|
| Organisation | `https://github.com/OCA` |
| Target branch | `17.0` branch of each module repository |
| Licence | LGPL-3 (most modules); verify per-module |
| Acquisition method | README, manifest, and key source files; store summary in `oca/v17/{domain}/` |

---

## 2. Acquisition method by content type

### 2.1 Official documentation (Domains 1–15)

**Method:** Clone or sparse-checkout the `odoo/documentation` repository at the `17.0` branch.

```
git clone --branch 17.0 --depth 1 https://github.com/odoo/documentation.git
```

Store the RST source files under `official-docs/v17/` organised by domain.
Do not store the full repository — sparse-checkout only the relevant paths.

**Version pinning:** Record the commit SHA at acquisition time in SOURCE_REGISTER.md.

**Incremental updates:** Re-fetch the specific files when a point release is announced. Compare checksums against previous version; create a new SOURCE_REGISTER entry for updated content.

**Failed downloads:** Log any failed or missing documents in a `DOWNLOAD_FAILURES.md` in the relevant version directory. Do not silently omit a domain.

### 2.2 Source-code references (Domains 1, 2, 5–10)

**Method:** Browse the GitHub web interface or clone locally. Record:
- Repository URL
- Branch and commit SHA
- File path relative to repository root
- Class name(s)
- Key method names and signatures (not full implementations)

Store these references in `source-code-refs/v17/{section}/`.

**Do not copy Odoo source code into this repository.** Record pointers only.

### 2.3 OCA module intelligence

**Method:** For each relevant OCA module:
1. Record the module name, repository, and 17.0 branch commit SHA.
2. Retrieve the module's README.md and `__manifest__.py`.
3. Complete the OCA Module Assessment Template.

Store under `oca/v17/{domain}/{module_name}.md`.

---

## 3. Local storage format

| Content type | Location | Format |
|-------------|----------|--------|
| Official docs (RST source) | `official-docs/v17/{domain}/` | `.rst` files, as retrieved |
| Rendered summaries | `official-docs/v17/{domain}/` | `.md` summaries citing the RST source |
| Source-code references | `source-code-refs/v17/{section}/` | `.md` with file paths and method signatures |
| AI-generated intelligence | `intelligence/v17/{architecture\|functional}/` | `.md` with explicit AI-generated label |
| OCA assessments | `oca/v17/{domain}/{module_name}.md` | `.md` using MODULE_ASSESSMENT_TEMPLATE |

All Markdown files must include a frontmatter block:

```
<!--
oais:version: 17
oais:edition: community
oais:domain: [domain name]
oais:status: [verification state]
oais:source: [SRC-xxx]
oais:date: [ISO date]
oais:lab_verified: [true|false — whether claims were reproduced in an isolated Odoo instance]
oais:lab_date: [ISO date — present only when oais:lab_verified: true]
-->
```

---

## 4. Indexing method

1. Every new file must be added to `INDEX.md` in the same commit.
2. The INDEX.md topic→file table is the primary navigation mechanism.
3. No additional search tooling is required at Phase 2; INDEX.md is sufficient for agent navigation.
4. If the index grows beyond 300 rows, split into domain-specific sub-indexes and add a master table pointing to them.

---

## 5. Source verification method

| Verification level | Method |
|--------------------|--------|
| `RETRIEVED` | File downloaded; checksum in SOURCE_REGISTER.md is optional for batch RST acquisition (upstream commit pin is the integrity anchor) |
| `SOURCE_VERIFIED` | A specific technical claim cross-referenced against the retrieved document or source-code reference |
| `LAB_VERIFIED` | Behaviour reproduced in an isolated Odoo 17 Community Docker environment; test script and result stored in `architecture-lab/` |
| `INDEPENDENTLY_REVIEWED` | A technical reviewer (human or independent G1 agent session) confirms the finding |

---

## 6. Licence and redistribution considerations

| Source | Licence | Storage permitted | External publication | Redistribution |
|--------|---------|------------------|----------------------|----------------|
| Odoo official docs | CC BY-NC-SA 4.0 | Yes — internal reference only | No — non-commercial restriction | Attribution required; no commercial use |
| Odoo source code | LGPL-3 | References only (paths, signatures) | References are facts, not protectable | LGPL-3 applies to full source, not references |
| OCA modules | LGPL-3 (mostly) | Yes — summaries and references | With attribution | LGPL-3 |
| Blog / forum posts | Varies | Excerpts with citation | Not without author permission | Cite with URL |

---

## 7. Incremental update mechanism

1. Each source entry in SOURCE_REGISTER.md records its `upstream_commit` and `checksum`.
2. On each Odoo minor/patch release announcement, re-fetch only the affected files.
3. Compare checksums. If changed: update local copy, increment STATUS to RETRIEVED, update `date_accessed`.
4. If previously SOURCE_VERIFIED content changes, downgrade to RETRIEVED and flag for re-verification.
5. Run a quarterly sweep: compare local checksums against the upstream `17.0` branch HEAD.

---

## 8. Coverage measurement

Coverage is tracked per domain in this table. Update after each acquisition sprint.

| Domain | Files identified | Files retrieved | Source-verified | Lab-verified |
|--------|-----------------|----------------|-----------------|--------------|
| ORM and model architecture ³ | 4 | 4 | 1 | 2 |
| Security and access rights | 1 | 1 | 1 | 1 |
| Views and web client | 7 | 7 | 0 | 0 |
| Controllers and HTTP | 1 | 1 | 0 | 2 |
| Business workflows | 3 | 3 | 0 | 1 |
| Accounting | 7 | 7 | 0 | 1 |
| Inventory | 19 | 19 | 0 | 1 |
| Manufacturing | 31 | 31 | 0 | 0 |
| Procurement | 15 | 15 | 0 | 1 |
| Sales | 37 | 37 | 0 | 1 |
| Website and portal | 17 | 17 | 0 | 0 |
| Testing | 1 | 1 | 0 | 0 |
| Performance | 1 | 1 | 0 | 0 |
| Deployment | 12 | 12 | 0 | 0 ² |
| Upgrades | 1 | 1 | 0 | 0 |
| HR | 42 ¹ | 42 | 0 | 1 |
| Project management | 9 | 9 | 0 | 1 |
| Cross-module integration | 0 | 0 | 0 | 0 |
| **Total** | **208** | **208** | **2** | **12** |

¹ HR: 50 files identified upstream; 8 Enterprise-only `hr_payroll` files excluded from Community collection (see DOWNLOAD_FAILURES.md §"Enterprise-only content"); 42 Community files retrieved.
² Deployment: LAB-MOD-001 covers the Module System domain (see ³).
³ ORM and model architecture: 2 lab-verified findings — LAB-ORM-001 (computed fields, recordset operations) and LAB-MOD-001 (module manifest keys, 25-module fresh install). Module System is classified as a sub-domain of ORM/module framework rather than a separate top-level domain. (25 modules in a fresh `base` install). The finding incidentally confirms that `--stop-after-init -i base` runs cleanly, but it verifies no deployment-pipeline claim (odoo.sh, Docker, on-premise multi-instance). Lab-verified count for Deployment is 0; Module System is 1.

---

## 9. Failed-download and missing-document reporting

- Any URL that returns a non-200 response must be logged in `official-docs/v17/DOWNLOAD_FAILURES.md`.
- If an entire domain is missing from the upstream documentation, record it in this file under a "Missing domains" section with the retrieval date and the URL that was attempted.
- Do not silently skip a domain. A missing domain is a coverage gap and must be visible.

---

## 10. Phase 3 scope boundary

Phase 3 is limited to:

- Sub-page RST files for all toctree stubs deferred from Phase 2.
- HR domain application docs (applications/hr/) — 42 RST files (50 acquired; 8 Enterprise-only payroll files excluded post-review).
- Project domain application docs (applications/services/project/) — 9 RST files.
- OCA manifest-sourced descriptions for all 5 OCA domain READMEs.
- Amazon/eBay edition confirmation and sub-page retrieval.

Phase 3 does NOT include:
- Lab verification (Phase 4).
- SOURCE_VERIFIED epistemic layer promotion (Phase 4).
- `intelligence/v17/` population (Phase 4).
- Architecture recommendations (Phase 4 — after SOURCE_VERIFIED content is available).
- Domain 16 Cross-Module Integration (Phase 4 — requires intelligence layer).

---

*This plan requires a Phase 2 work item (WP- or DEC-) before acquisition commences.*
