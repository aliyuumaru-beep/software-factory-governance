# OCA Modules — Odoo 17 Project

<!--
oais:version: 17
oais:edition: Community
oais:domain: Project
oais:status: REGISTERED
oais:source: SRC-018
oais:date: 2026-12-04
-->

**Status:** PARTIAL — commit SHA recorded; module list pending GitHub rate limit reset
**Odoo Version:** 17
**Decision:** DEC-023
**Last updated:** 2026-12-04
**Upstream:** `OCA/project@5dd0fcabe8b544ffa88423a72a4c8f20f387d552`

---

## Repository: OCA/project

Module directory listing was not retrieved due to GitHub API rate limiting during
Phase 2 acquisition. Commit SHA is pinned above for reproducibility.

To populate this file, run:
```
curl -s "https://api.github.com/repos/OCA/project/contents?ref=5dd0fcabe8b544ffa88423a72a4c8f20f387d552" | \
  jq -r '.[] | select(.type=="dir") | .name' | sort
```

---

## Known key OCA Project modules (commonly deployed — not yet verified against commit)

| Module | Description | Verification |
|--------|-------------|--------------|
| `project_task_default_stage` | Default stage on new tasks | [UNVERIFIED — pending rate limit] |
| `project_task_milestone` | Milestones on project tasks | [UNVERIFIED — pending rate limit] |
| `project_stage_state` | State field mapped to task stages | [UNVERIFIED — pending rate limit] |

