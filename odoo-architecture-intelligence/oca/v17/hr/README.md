# OCA Modules — Odoo 17 HR

<!--
oais:version: 17
oais:edition: Community
oais:domain: HR
oais:status: REGISTERED
oais:source: SRC-017
oais:date: 2026-12-04
-->

**Status:** PARTIAL — commit SHA recorded; module list pending GitHub rate limit reset
**Odoo Version:** 17
**Decision:** DEC-023
**Last updated:** 2026-12-04
**Upstream:** `OCA/hr@f4e0c5e141ddfaca9ba909aa39f90bbaf3f1145f`

---

## Repository: OCA/hr

Module directory listing was not retrieved due to GitHub API rate limiting during
Phase 2 acquisition. Commit SHA is pinned above for reproducibility.

To populate this file, run:
```
curl -s "https://api.github.com/repos/OCA/hr/contents?ref=f4e0c5e141ddfaca9ba909aa39f90bbaf3f1145f" | \
  jq -r '.[] | select(.type=="dir") | .name' | sort
```

---

## Known key OCA HR modules (commonly deployed — not yet verified against commit)

| Module | Description | Verification |
|--------|-------------|--------------|
| `hr_contract_reference` | Contract reference on employee | [UNVERIFIED — pending rate limit] |
| `hr_expense_tier_validation` | Tiered approval on expense reports | [UNVERIFIED — pending rate limit] |
| `hr_holidays_public` | Public holiday management | [UNVERIFIED — pending rate limit] |
| `hr_leave_type_hr_manager` | HR manager restriction on leave types | [UNVERIFIED — pending rate limit] |

