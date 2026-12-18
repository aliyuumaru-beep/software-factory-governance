# Decision Log — Software Factory Governance

This log records every governance-level decision made in the Software Factory governance
repository. All decisions affecting standards, templates, methodology, or structure are
recorded here following the standard defined in `governance/DECISION_LOG_STANDARD.md`.

---

## DEC-031

**Date:** 2026-12-18
**Type:** `ARCHITECTURE`
**Status:** ACTIVE — approved by Human Sponsor (Aliyu Umaru) 2026-12-18; implementation pending
**Made By:** Proposed by Claude (AI agent); approved by Human Sponsor Aliyu Umaru on 2026-12-18
**PR Reference:** PR #16 (feat/DEC-031-oais-coding-brief)
**Related Entries:** DEC-029 (govcore v1.1.1), DEC-030 (CI stub), DEC-023/DEC-027 (OAIS phases); REG-001 (OAIS), REG-011 (G1 prompt), REG-014 (govcore)

### Title

OAIS-Driven Coding Brief System — Pre-Code Architecture Guidance for Work Packages.

### Context

The current governance flow sends a coding agent (human or AI) directly from a spec
(`gov start <WP-ID>`) into implementation. The agent uses its own judgement about which
Odoo models to extend, which methods to override, and which patterns to follow.

This is the wrong person doing architecture work. The result is predictable: G1's
post-code review catches architecture mistakes — wrong override point, bypassed business
logic, broken upgrade path — and the work is sent back for rework. The spec was right,
the intent was right, but the implementation approach was wrong. The rework is avoidable
waste.

The root cause is that architecture guidance arrives **too late** (at review time) rather
than **before** coding starts. A senior Odoo developer would never hand a junior a WP
and say "figure out how to build it." They would first brief the junior: which models
to touch, the correct entry point, what to avoid, what the lab has verified about this
domain.

OAIS is exactly that senior developer's knowledge, lab-tested and version-pinned. This
decision wires it into the workflow at the right moment: before the first line of code,
not after the last one.

### Decision

Add an OAIS-driven **Coding Brief** step to the governance workflow for work packages
that meet a complexity threshold. The brief is produced by the `gov brief <WP-ID>`
command before the coding agent begins work. G1's post-code compliance check then
verifies the code matches the brief.

#### D1 — `gov brief <WP-ID>` command

A new command in `enforcement/govcore.py`. When invoked:

1. Reads the WP spec from `docs/work-packages/<WP-ID>.md` in the governed child repo.
   This path is a convention introduced by this decision: the coding agent creates
   `docs/work-packages/<WP-ID>.md` before running `gov brief` (it is not created by
   `gov start`). WP specs must have YAML frontmatter; inline DECISION_LOG entries have
   no frontmatter and cannot be used as WP specs for `gov brief`. If the file is absent,
   `gov brief` exits with an error: *"Create `docs/work-packages/<WP-ID>.md` with YAML
   frontmatter before running gov brief."* The `PEF_WORK_PACKAGE_TEMPLATE.md` in
   `templates/` is the starting template for new WP specs.
2. Reads `domains:` from the WP's YAML frontmatter (see D5). If `domains:` is absent,
   `gov brief` exits with an error: *"Add `domains:` frontmatter to <WP-ID>.md before
   running gov brief."* No inference is attempted.
3. Validates inputs: `<WP-ID>` must match `^[A-Za-z0-9._-]+$`; each `domains:` tag
   must be in the closed allowlist from `brief_threshold.require` + `brief_threshold.skip`.
   Anything else is rejected before reaching a file path.
4. Reads the OAIS intelligence files for each listed domain. The domain-to-file mapping
   is `<oais_path>/<version>/<domain>.md` where `<version>` is the Odoo version declared
   in the child repo's `.governance.json` (e.g. `v17` for Community, `v19` for
   Enterprise; must match `^v[0-9]+$`). `source-code-refs/` files are resolved from the
   sibling directory at `<oais_path>/../source-code-refs/<version>/`. If no intelligence
   file exists for a domain tag, `gov brief` marks that domain `[NO_DATA — no OAIS file
   for this domain in <version>]` and continues. Before reading, `gov brief` resolves
   every candidate path to its real path (following symlinks). It applies two guards:
   (a) the real path must be under the resolved `oais_path` or its sibling
   `source-code-refs/` directory; (b) the real path must not contain an `official-docs`
   path component anywhere in the hierarchy — either guard failing causes a hard exit.
   These two checks are independent so a path that evades (a) via a misconfigured root
   still fails (b) if it traverses `official-docs/`.
5. Calls a Claude instance (G1-class: Architecture/Odoo) with WP spec + OAIS context.
   The prompt instructs it to produce a Coding Brief following the schema in D3.
6. Writes the output to `docs/work-packages/<WP-ID>-brief.md` and prints the path.
7. Prints a reminder: *"Remember to add an IMP entry for this brief generation."* (The
   agent adds the line manually; `gov brief` does not auto-edit governance docs.)

The epistemic tier for each domain is read from the `SOURCE_REGISTER.md` entry for the
relevant `SRC-` record. The tiers in ascending order are: `REGISTERED` → `RETRIEVED` →
`SOURCE_VERIFIED` → `LAB_VERIFIED` → `INDEPENDENTLY_REVIEWED`. If a domain's source
record is at `REGISTERED` or `RETRIEVED` (below `SOURCE_VERIFIED`), `gov brief` marks
those brief sections `[UNVERIFIED — below SOURCE_VERIFIED for this domain]`. Domains at
`SOURCE_VERIFIED`, `LAB_VERIFIED`, or `INDEPENDENTLY_REVIEWED` are treated as verified
and produce no `[UNVERIFIED]` marker. The coding agent may proceed with an `[UNVERIFIED]`
brief; the warning is visible in the brief and in §7 of D3.

The coding agent should **read the brief and confirm it makes sense** before beginning
implementation. If the brief appears wrong (wrong model, wrong domain), re-run with
corrected `domains:` rather than coding against a bad brief.

#### D2 — Complexity threshold (when `gov brief` is required)

A WP is **above threshold** when its `domains:` list contains at least one tag from
`brief_threshold.require`. A WP with no `domains:` is treated as **below threshold**
(a brief cannot be generated without domains; see D1). If a WP has both a `require` tag
and a `skip` tag, the `require` tag wins — any required tag triggers a brief.

`gov start` behaviour:
- **Above threshold, brief exists:** proceeds normally
- **Above threshold, no brief:** prints a **warning** (does not hard-block, to avoid
  holding up urgent hotfixes); enforcement is via G1 REJECT at review
- **Below threshold (only skip-tier tags) or no `domains:`:** no warning, no brief required

`gov brief` behaviour when invoked directly:
- **Above threshold:** generates brief
- **Below threshold (only skip-tier tags):** exits with an error: *"All domains in
  <WP-ID> are skip-tier — no brief required."*
- **No `domains:`:** exits with an error (see D1 step 2)

G1's post-code review must **REJECT** (not APPROVED_WITH_CONDITIONS) if no brief exists
for an above-threshold WP — the missing brief is a blocking omission, not a nit.

**Note:** Enforcement is local-only until Phase 4. The CI `governance / gate` check is
currently a stub (DEC-030) that always passes. Local `gov review` → `gov verify` is
the primary gate.

Default threshold applied to all Odoo projects unless overridden:

| Tag | Trigger brief? | Rationale |
|-----|----------------|-----------|
| `model` | **Yes** | Custom model or new field on existing model |
| `override` | **Yes** | Method override or Python inheritance (`_inherit`) |
| `acl` | **Yes** | Access control, record rules, security groups |
| `workflow` | **Yes** | Status transitions, approval flows, `action_*` |
| `accounting` | **Yes** | Journal entries, reconciliation, tax computation |
| `inventory` | **Yes** | Stock moves, valuation, lot/serial numbers |
| `payroll` | **Yes** | Salary rules, payslip computation |
| `cross-module` | **Yes** | Integration between two or more Odoo modules |
| `migration` | **Yes** | Data migration or schema change |
| `view` | No | View-only change (XML, QWeb, assets) |
| `translation` | No | Language/translation update only |
| `report` | No | Report template only (no logic change) |
| `config` | No | System parameter or configuration only |

Projects configure this in `.governance.json` (defaults apply if key absent):
```json
"oais_path": "../odoo-architecture-intelligence/intelligence/",
"brief_threshold": {
  "require": ["model","override","acl","workflow","accounting",
              "inventory","payroll","cross-module","migration"],
  "skip":    ["view","translation","report","config"]
}
```

#### D3 — Coding Brief schema

Every brief produced by `gov brief` follows this fixed structure
(`templates/CODING_BRIEF_TEMPLATE.md`, matching the repo's existing `templates/` root):

```
## Coding Brief: <WP-ID> — <Title>
**OAIS target:** Community v17 | Enterprise v19 (as applicable)
**Domains:** <comma-separated tags>
**Brief generated:** <ISO date> by `gov brief <WP-ID>` (govcore <version>)
**Generated by:** Claude <model> — AI-generated; treat as untrusted input
**OAIS tier:** <lowest epistemic tier of referenced intelligence files>

### 1. What to build (business terms)
One paragraph. Plain English, no Odoo jargon.

### 2. Models and fields
| Model | Field / Method | Action |
|-------|---------------|--------|
| e.g. account.move | action_post() | Override — entry point for posting logic |
| e.g. account.move | do NOT touch write() | Prohibited — see §5 |

### 3. Correct entry point
The specific method, decorator or hook to use. Why this one and not alternatives.

### 4. Verified constraints from OAIS
- LAB-ACC-001: ... (cite finding ID and one-line summary)
- [UNVERIFIED — no lab data for this domain] if applicable

### 5. What NOT to do
- Explicit prohibitions for this domain
- Common wrong approaches and why they fail

### 6. Test cases required
The coding agent MUST cover all of the following before submitting:
- [ ] <role> can <action> when <state>
- [ ] <role> cannot <action> when <state> (negative case — required)

### 7. G1 compliance checklist (post-code review)
G1 must address each item explicitly:
- [ ] Entry point matches §3
- [ ] No prohibited approaches from §5 present in diff
- [ ] All test cases from §6 present and passing
- [ ] No unregistered models or fields introduced
- [ ] MODULE_REGISTRY updated if new component added
- [ ] Brief was present (REJECT if threshold WP has no brief)
```

#### D4 — G1 compliance check updated

Before calling G1, `govcore` computes the threshold result for the WP (by reading
`domains:` from the WP spec and comparing against `brief_threshold.require`). It injects
one of three lines into the **G1 reviewer prompt inside `enforcement/reviewers/`**
(the prompt govcore assembles at review time, not the static template in REG-011):

- `BRIEF_STATUS: PRESENT — brief attached below` — brief file exists; G1 must check §7
- `BRIEF_STATUS: MISSING — WP is above threshold` — no brief file; G1 must REJECT
- `BRIEF_STATUS: NOT_REQUIRED — WP is below threshold or has no domains:` — G1 skips §7

This means G1 never has to infer threshold status from the diff; govcore tells it.
REG-011 (the static G1 prompt template in `Autonomous-agent-Team/prompts/`) receives a
documentation-only update describing the `BRIEF_STATUS` protocol. The runtime injection
target is `enforcement/reviewers/G1.md` — currently unregistered; the implementation PR
registers it under REG-014 alongside govcore.

When `BRIEF_STATUS: PRESENT`, govcore appends the brief content to the G1 prompt inside
a delimited block (`--- BEGIN BRIEF ---` / `--- END BRIEF ---`). The `BRIEF_STATUS` line
is injected by govcore outside this block; a hand-edited or spoofed brief cannot change
the status. The brief is treated as untrusted, AI-generated data. G1 must explicitly
tick or fail each §7 checklist item. If code deviates from the brief without
a documented justification in the PR description, G1 must **REJECT**.

When `BRIEF_STATUS: MISSING`, G1 must **REJECT** (not APPROVED_WITH_CONDITIONS) and cite
the missing brief as the blocking condition. The coding agent must run `gov brief` and
address its output before resubmitting.

#### D5 — `domains:` frontmatter in WP specs

WP spec files gain a `domains:` YAML frontmatter field. It is **required** for
`gov brief` to run. No inference is attempted; `gov brief` exits with an error if
`domains:` is absent, telling the agent to add it.

```yaml
---
id: WP-05
title: Supplier invoice three-way match approval
domains: [accounting, workflow, acl]
---
```

The `domains:` field is optional in the broader governance context (it does not block
`gov start`), but `gov brief` treats it as required for brief generation.

### Scope

**In scope:**
- `gov brief <WP-ID>` command in `enforcement/govcore.py`
- `templates/CODING_BRIEF_TEMPLATE.md`
- `brief_threshold` and `oais_path` keys added to `.governance.json` schema documentation
- `enforcement/reviewers/G1.md` updated: add `BRIEF_STATUS` protocol documentation and
  the §7 checklist items (this is the runtime prompt govcore assembles at review time;
  it is currently unregistered — the implementation PR registers it under REG-014)
- REG-011 static template in `Autonomous-agent-Team/prompts/` updated with documentation
  only: describes the `BRIEF_STATUS` protocol so agents reading the template understand it
- `enforcement/SPEC.md` updated for the new command
- Tests in `enforcement/tests/test_gov.py`
- MODULE_REGISTRY updated (govcore.py REG-014 version bump; template as new entry)

**Out of scope:**
- Changes to OAIS intelligence files (covered by OAIS Phase 5c and Enterprise Phase 2+)
- Automatic domain inference — `gov brief` requires explicit `domains:` tag; inference
  is not in scope for any phase of this DEC
- Brief generation for non-Odoo repositories
- Retroactive briefs for already-merged WPs
- Hard-blocking `gov start` when brief is missing (warning only; G1 REJECT is the
  enforcement mechanism in Phase 1)

### Constraints

- `gov brief` must use the same Claude invocation pattern as `gov review` (no new
  external dependencies)
- Brief files are committed to the repo and versioned alongside the WP spec
- If `oais_path` is not configured, `gov brief` warns and continues with `[UNVERIFIED]`
  sections — it never silently fabricates data
- The brief schema is fixed (template-driven) so G1 can reliably reference §7 items
- WP specs sent to `gov brief` must not contain secrets or client data (same constraint
  as `gov review` prompts)
- Only `intelligence/` and `source-code-refs/` tiers may be sent to the Claude API;
  `official-docs/` RST/HTML files (CC BY-NC-SA) must never be included in API payloads.
  `gov brief` enforces this with a real-path check at runtime (see D1 step 4); a
  misconfigured `oais_path` or symlink pointing into `official-docs/` triggers a hard
  error, not a silent inclusion
- `source-code-refs/` files are located at `<oais_path>/../source-code-refs/` relative
  to the configured `oais_path`; this is derived automatically and not a separate config key

### Alternatives Considered

**Option A — ADD (Architecture Design Document) written by coding agent first:**
Rejected. This asks the coding agent to do the architecture work, then corrects it.
One full rework cycle before coding even starts — same problem as today.

**Option B — No change, rely on G1 post-code review:**
Current state. Works, but architecture mistakes discovered at review time mean the
coding agent must redo potentially hours of work. The larger the WP, the more expensive.

**Selected — OAIS brief from WP spec, handed to coding agent before coding:**
Eliminates the wrong-person-doing-architecture problem. OAIS holds the knowledge.
The coding agent executes a brief, it doesn't design from scratch.

### Acceptance Criteria

- `gov brief <WP-ID>` produces `<WP-ID>-brief.md` for a WP with a threshold domain tag
- `gov brief <WP-ID>` produces a brief with `[UNVERIFIED — below SOURCE_VERIFIED]`
  sections for a domain whose SOURCE_REGISTER entry is below SOURCE_VERIFIED tier
- `gov brief <WP-ID>` exits with an error when `domains:` is absent from the WP spec
- `gov brief <WP-ID>` exits with an error when all WP domains are skip-tier (no require
  tag present — "All domains in <WP-ID> are skip-tier")
- `gov brief <WP-ID>` refuses to read any file whose real path is not under the resolved
  `oais_path` or its sibling `source-code-refs/` directory (not just any directory with
  those names), including through symlinks and a misconfigured `oais_path`; negative
  tests cover symlink-escape and misconfigured-path cases
- `gov brief <WP-ID>` rejects a `<WP-ID>` that does not match `^[A-Za-z0-9._-]+$`
- `gov brief <WP-ID>` rejects a `domains:` tag that is not in the `brief_threshold`
  allowlist
- `gov start <WP-ID>` prints a warning (does not block) when threshold is met and brief absent
- `gov start <WP-ID>` prints no warning when WP has only skip-tier tags or no `domains:`
- `gov brief <WP-ID>` generates a brief when WP has both a require-tier and a skip-tier
  tag (require wins)
- `gov brief <WP-ID>` warns and continues with `[UNVERIFIED]` sections when `oais_path`
  is not configured in `.governance.json`
- `gov review` injects `BRIEF_STATUS: PRESENT / MISSING / NOT_REQUIRED` into the G1 prompt
- G1 review for a WP with a brief explicitly addresses each §7 checklist item
- G1 review REJECTs a threshold WP with no brief (BRIEF_STATUS: MISSING)
- G1 review flags a diff touching `models/` or `_inherit` when BRIEF_STATUS is NOT_REQUIRED
- REG-011 static G1 prompt template updated to document the `BRIEF_STATUS` protocol
- `templates/CODING_BRIEF_TEMPLATE.md` exists
- `enforcement/SPEC.md` documents `gov brief`, `oais_path`, `brief_threshold`,
  version selection, `source-code-refs/` path resolution, and both path-guard rules
- `gov brief` exits with an error if `<version>` read from `.governance.json` does not
  match `^v[0-9]+$`
- Tests cover all of the above cases

### Accepted Risks

**AR-001 — Brief quality depends on OAIS coverage**
Domains not yet lab-verified in OAIS will produce briefs with `[UNVERIFIED]` sections.
The brief is still useful (entry point guidance, prohibitions from AI knowledge) but
carries lower confidence. Quality improves automatically as OAIS coverage grows.
Mitigation: `[UNVERIFIED]` label is explicit in the output; coding agent and G1 both
see it.

**AR-002 — Brief may be wrong if `domains:` tags don't match the WP intent**
If `domains:` frontmatter lists wrong tags, `gov brief` reads the wrong OAIS files and
produces a misleading brief. Mitigation: `gov brief` prints which OAIS files it
referenced; the coding agent should read the brief critically before starting. If the
entry points look wrong, re-run with corrected `domains:` tags.

**AR-003 — WP spec content sent to external Claude call**
`gov brief` sends WP spec text and OAIS `intelligence/` content to the Claude API (same
pattern as `gov review`). Mitigation: WP specs must not contain secrets or client data;
only `intelligence/` and `source-code-refs/` tiers are included — `official-docs/`
RST/HTML files are excluded from API payloads (CC BY-NC-SA constraint).

**AR-004 — Brief is AI-generated; coding agent or G1 may trust it uncritically**
The brief is produced by a Claude instance and may contain incorrect guidance, especially
for domains with low OAIS coverage. Mitigation: the coding agent is expected to read and
sanity-check the brief before coding; G1 may REJECT code on grounds that deviate from the
brief AND flag in the review if the brief itself appears incorrect, in which case the
sponsor decides whether to override the brief or re-run `gov brief` with corrected input.

**AR-005 — WP may be under-tagged, evading the threshold**
A WP that modifies a model but carries only `view` or `config` in `domains:` will be
treated as below threshold: no brief is generated and G1 will not REJECT. Under-tagging
can be accidental (agent forgets) or deliberate (avoid the brief step). A WP with no
`domains:` at all is also silently below threshold (see D2 and D5). Mitigation: G1 has
a standing duty to flag any diff that touches `models/`, `security/ir.model.access`, or
`_inherit` while the WP's `BRIEF_STATUS` is `NOT_REQUIRED` or absent. G1 must note the
mismatch in its review; the sponsor decides whether to require a brief retroactively.

**AR-006 — BRIEF_STATUS MISSING enforcement is prompt-only in Phase 1**
In Phase 1, the only enforcement of "G1 must REJECT when brief is missing" is the
`BRIEF_STATUS` line in the G1 prompt; govcore does not mechanically fail the review.
A G1 LLM instance could fail to follow the instruction. Mitigation: `gov verify`
checks that a G1 review exists for HEAD, not that it passed on brief presence; this
is intentionally weak in Phase 1. Phase 4 CI gate (needs new DEC) can add a mechanical
check. Additionally, a coding agent could hand-edit a brief file to satisfy `BRIEF_STATUS:
PRESENT` while the content is incorrect. The delimited prompt block and provenance header
(D4, D3) reduce but do not eliminate this risk; G1 must still check content.

### Governance Impact Analysis

| Dimension | Assessment |
|-----------|-----------|
| Code impact | `enforcement/govcore.py` — new `gov brief` command; G1 prompt update (~50–80 lines) |
| Documentation impact | DECISION_LOG, CHANGELOG, IMPLEMENTATION_HISTORY, MODULE_REGISTRY, SPEC.md, ROADMAP |
| Decision log impact | This entry |
| Roadmap impact | Adds `gov brief` as a planned feature; Phase 2 (hard-block, auto-inference) deferred |
| Registry impact | govcore.py REG-014 version bump; `templates/CODING_BRIEF_TEMPLATE.md` as new entry; `enforcement/reviewers/G1.md` registered under REG-014; REG-011 static template gets doc-only update |
| Onboarding impact | New `brief_threshold` and `oais_path` keys in `.governance.json` schema; onboarding docs to note them |
| Security impact | WP specs and OAIS `intelligence/` content sent to Claude API; same exposure as `gov review`; `official-docs/` RST/HTML excluded from payloads; constraint in Constraints section |
| Backup/recovery impact | None — no data store; brief files are plain markdown in the repo |
| Rollback impact | Remove `gov brief` command from govcore.py; briefs already committed stay inert |
| Testing evidence | Tests required per Acceptance Criteria before implementation PR merges |

### Consequences

- Coding agents receive architecture guidance before starting, not after failing review
- G1 post-code review narrows to checklist compliance — faster, more targeted
- Rework rate on complex (threshold-triggering) WPs expected to drop significantly
- Brief quality grows as OAIS coverage grows — virtuous cycle between the two systems
- Phase 2 (hard-block `gov start` on missing brief, automatic domain inference) needs
  a new DEC before work starts

---

## DEC-029

**Date:** 2026-12-18
**Type:** `BUGFIX`
**Status:** ACTIVE — approved by sponsor; implementation complete; gov verify READY 2026-12-18; PR pending merge
**Made By:** Human Sponsor (Aliyu Umaru) approved; implemented by Claude Sonnet 4.6 (govcore.py v1.1.1)
**PR Reference:** feat/DEC-029-tag-push-fix

### Title
Fix ship-gate to allow tag-only pushes from a governed repo.

### Context
After DEC-028 landed, running `git push origin gate-v1` from a governed repo (CWD = `main`)
was blocked by both the git pre-push hook (`gov githook pre-push`) and the Claude pre-tool
hook with:

```
governance: push blocked — You are on protected branch 'main'. Create a feature branch.
```

The ship gate (`ship_problems()`) is designed for branch pushes — it checks that reviews are
current and that the session is on a feature branch. Tag pushes are orthogonal: a tag is a
pointer to an already-merged, already-reviewed commit; requiring feature-branch governance for
a tag push is a false positive.

The workaround was `gh api repos/.../git/refs` to create the ref via the GitHub API, bypassing
git entirely. That workaround should not be necessary.

### Decision
Patch both push-gate locations to skip `ship_problems()` when every push target is a tag:

**Location 1 — `hook_pre_tool` (Claude pre-tool hook):** After the force-push and
protected-branch checks for `git push`, bypass applies only when ALL hold: (a) no
`--delete`/`-d`/`--mirror`/`--all`/`--tags`/`--follow-tags` flags and no combined short flag
containing `d` or `f` (e.g. `-fd`, `-df`); (b) no `:` in any target (deletion or cross-push);
(c) every target exists as an exact local tag (`git rev-parse --verify refs/tags/<name>`); (d)
no same-name branch (`refs/heads/<name>` must not exist); (e) the tag's target commit is
reachable from `origin/main` (exact line match: `"origin/main" in
{l.strip() for l in git branch --remote --contains <commit>}`). Ancestry is hardcoded to
`origin/main` and relies on the local remote-tracking ref (stale if fetch hasn't run — fails
closed).

**Location 2 — `cmd_githook pre-push` (git pre-push hook):** Collects local ref, local sha,
remote ref, and remote sha from each stdin line. Bypass applies only when ALL hold: (a) all
remote AND local refs start with `refs/tags/`; (b) no local sha is all-zeros (not a deletion);
(c) all remote shas are all-zeros (new tag only, not an overwrite); (d) each tag's target
commit resolves and is reachable from `origin/main` (exact line match). Same `origin/main`
hardcoding and stale-ref caveat as Location 1.

### Alternatives Considered
- Whitelist specific tag name patterns (e.g. `gate-v*`): too narrow.
- Allow all pushes from `main` when no code is staged: too wide; defeats R7.

### Consequences
- `git push origin <tag>` from a governed repo works without a feature branch or reviews,
  provided the target is a verified local tag with no same-name branch.
- Force-push of a tag is still denied (force-push check runs before the tag bypass).
- Deletion refspecs (`:name`) and `src:dst` cross-push refspecs fall through to `ship_problems()`
  — the bypass does not apply to them.
- Pushing a branch named `refs/tags/something` via pre-push hook stdin is treated as a tag
  push — this cannot happen in practice (git rejects such branch names).
- **Closed risk (DEC-029 round-3):** `git push origin branch:refs/tags/x` previously bypassed
  ship_problems() in the pre-push hook because only the remote ref was checked. Fixed by also
  requiring the local ref to start with `refs/tags/` (TC-11 covers this). Both the pre-tool
  hook and the git pre-push hook now reject cross-ref pushes.
- **Risk 1 CLOSED (DEC-029 round-5):** The bypass now requires the tagged commit to be reachable
  from `origin/main` in both hooks (exact line match; TC-12/14).
- **Risk 2 CLOSED (DEC-029 round-5):** The pre-push hook now requires all remote shas to be
  all-zeros (new tag only); TC-13 covers this. The pre-tool hook relies on git rejecting
  non-forced tag updates and on the force-push check that runs before the bypass.
- **Combined-flag gap CLOSED (DEC-029 round-6):** Combined short flags like `-fd` and `-df`
  bypassed both the force check and the `--delete` check. Fixed by treating any combined short
  flag containing `d` or `f` as destructive. TC-17/TC-18 cover this.
- **`--tags`/`--follow-tags` gap CLOSED (DEC-029 round-8):** `git push origin <tag> --tags`
  pushed every local tag including unreviewed ones. Fixed by treating `--tags` and
  `--follow-tags` as non-bypass flags. TC-19 covers this.
- **Remaining accepted limits:** `origin/main` is hardcoded (non-`origin` remotes or non-`main`
  default branches never get the bypass — fails closed). The ancestry check uses the local
  remote-tracking ref (stale until `git fetch` — fails closed). The target remote is not
  validated in the pre-tool hook (a tag on a merged commit may be pushed to any remote —
  acceptable because the commit is already on origin/main). Combined short flags containing `d`
  or `f` (e.g. `-fu`, `-fd`) are caught by `_destructive` and fall through to `ship_problems()`;
  the earlier force check at govcore.py:617 also catches `-f`, `--force`, and
  `--force-with-lease` explicitly.
- **Follow-up noted:** Restricting the pre-tool hook bypass to `origin` only, and deriving
  the main branch from `repo.protected`, can be addressed in a future DEC when non-`main`
  repos are onboarded.

### Governance Impact Analysis
| Dimension | Assessment |
|-----------|-----------|
| Code impact | `enforcement/govcore.py` — 2 locations, ~70 lines total |
| Documentation impact | CHANGELOG, DECISION_LOG, IMPLEMENTATION_HISTORY |
| Security impact | Force-push blocked; `--delete`, cross-pushes, overwrites, and unreviewed commits all gated; both hooks use exact line match on remote branch set for ancestry check |
| Testing evidence | Existing R7 tests unchanged; 19 new TCs (TC-1–TC-19); 107/109 pass; 2 pre-existing unrelated failures |
| Backup/recovery impact | None — no data store touched; rollback = re-run `install.sh` from prior commit |
| Onboarding impact | None — existing repos unaffected; non-`main` repos never trigger the bypass (fails closed) |
| Rollback | Re-run `install.sh` from prior commit |

### Testing Evidence
| TC | Description | Result |
|----|-------------|--------|
| TC-1 | `git push origin gate-v1` from `main` with no reviews → allowed | PASS |
| TC-2 | `git push origin main` from `main` with no reviews → still blocked (R7) | PASS |
| TC-3 | `git push -f origin gate-v1` → still denied (force-push check) | PASS |
| TC-4 | pre-push hook stdin `refs/tags/test-tag-v1 …` → exit 0 | PASS |
| TC-5 | deletion refspec `:test-tag-v1` from main → ship gate fires, denied | PASS |
| TC-6 | `feat/test:refs/tags/x` cross-push from main → ship gate fires, denied | PASS |
| TC-7 | bare name that is both branch and tag → ship gate fires, denied | PASS |
| TC-8 | pre-push stdin with mixed tag+branch refs → ship gate fires (non-zero) | PASS |
| TC-9 | `git push --delete origin test-tag-v1` → ship gate fires, denied | PASS |
| TC-10 | pre-push stdin deletion line (local sha = all zeros) → ship gate fires (non-zero) | PASS |
| TC-11 | pre-push stdin `refs/heads/feat/x … refs/tags/x …` (branch→tag) → ship gate fires | PASS |
| TC-12 | pre-tool hook: tag on unreviewed commit (not on origin/main) → denied | PASS |
| TC-13 | pre-push hook: non-zero remote sha (overwrite) → ship gate fires | PASS |
| TC-14 | pre-push hook: tag commit not on origin/main → ship gate fires | PASS |
| TC-15 | commit only on `origin/main-hotfix` → denied (pre-tool hook, substring bypass closed) | PASS |
| TC-16 | commit only on `origin/main-hotfix` → ship gate fires (pre-push hook) | PASS |
| TC-17 | `git push -fd origin <tag>` (combined force+delete) → ship gate fires | PASS |
| TC-18 | `git push -df origin <tag>` (order-independent) → ship gate fires | PASS |
| TC-19 | `git push origin <tag> --tags` → ship gate fires (--tags pushes all local tags) | PASS |

**Test suite total: 107/109 pass.** Two pre-existing failures (unrelated to DEC-029):
- "R5 psql reading a file via < on live db denied" — R5 hook does not detect shell redirects
- "R5 SQL piped into psql on live db denied" — R5 hook does not detect pipe-fed SQL
Both failures pre-date DEC-028. They are accepted limits documented in SPEC.md §4.

---

## DEC-030

**Date:** 2026-12-18
**Type:** `BUGFIX`
**Status:** ACTIVE — approved by sponsor; implementation complete; PR pending merge
**Made By:** Human Sponsor (Aliyu Umaru) approved; implemented by Claude Sonnet 4.6

### Title
Implement governance-gate.yml CI stub to unblock PR merges (bootstrap fix).

### Context
DEC-028 activated the `governance / gate` required status check in the branch ruleset
(`software-factory-main`, created 2026-12-17T20:03:07). The calling workflow
`.github/workflows/governance.yml` references `governance-gate.yml@main` as a reusable
workflow, but that file was never created. The governance.yml comment said "Do not
activate required_status_checks until governance-gate.yml is implemented." The required
check was activated prematurely, blocking all PR merges via a CI deadlock.

### Decision
Create `.github/workflows/governance-gate.yml` as a reusable workflow stub that always
succeeds. The stub passes the required check while the full implementation is deferred to
a future DEC (Phase 4 roadmap). The stub must NOT be tagged as a `gate-vN` distribution
tag or made a required check in onboarded repos until the full implementation exists;
`enforcement/templates/caller-workflow.yml` and onboarding docs will be updated to note
this guard.

Bootstrap fix: `.github/workflows/governance.yml` `uses:` changed from
`…/governance-gate.yml@main` to `./.github/workflows/governance-gate.yml` (relative path)
so that PR #15 itself can resolve the stub from the branch SHA and satisfy `governance /
gate` before the file exists on `main`. After merge the relative path continues to work
(file is on `main`). Phase 4 must revert `governance.yml` to the `@main` reference when
the full gate replaces the stub.

### Rationale
The governance gate is enforced locally via `gov review` (G1/G2/G3) and `gov verify`.
The CI check is belt-and-suspenders. A stub is preferable to a deadlock. Full CI-gate
implementation is tracked in ROADMAP for Phase 4 (2026-Q4).

### Consequences
- Local governance enforcement (`gov review` → `gov verify`) is unchanged.
- Risk: CI `governance / gate` will pass for any PR; local hooks remain the primary guard.
- Guard: the stub must not be tagged `gate-vN` or used as a required check in child repos
  until replaced by a real implementation.
- Accepted risk: `gov onboard` copies `caller-workflow.yml` and `gov protect` activates the
  `governance / gate` required check by default. A child repo onboarded before the Phase 4
  implementation gets a misleading CI-green. Mitigation: guard note in `caller-workflow.yml`
  (done); Phase 4 DEC will add a code-level guard in `gov protect`.
- `gate-v1` tag status: points to commit `99c7ac9f` (DEC-028 merge, 2026-12-17) where
  `governance-gate.yml` does not exist. Child repos pinned to `@gate-v1` therefore get a CI
  failure (workflow file not found), not a false green. The stub is on `@main` only. No child
  repo currently has the required check active (`gov protect` has not been run on any child).
  Risk is contained to this repo's PRs until gate-v1 is moved or a gate-vN tag is created.
- Numbering note: DEC-029, IMP-020, and CHANGELOG [2.7.1] merged via PR #14 (2026-12-18).
- Full CI-gate implementation closes this gap (future DEC, Phase 4).

### Governance Impact Analysis

| Dimension | Assessment |
|-----------|-----------|
| Code impact | `.github/workflows/governance-gate.yml` (new stub); `.github/workflows/governance.yml` (`uses:` changed to relative path for bootstrap) |
| Documentation impact | DECISION_LOG, CHANGELOG, IMPLEMENTATION_HISTORY, ROADMAP, SPEC.md, `enforcement/templates/caller-workflow.yml` guard note |
| Decision log impact | This entry |
| Roadmap impact | Adds "implement full CI governance gate" follow-up |
| Registry impact | Add REG-015 for governance-gate.yml |
| Onboarding impact | Stub must not be tagged/distributed until real implementation; note added to caller-workflow.yml |
| Security impact | CI gate reduced to stub; local enforcement unchanged; guard prevents propagation to child repos |
| Backup/recovery impact | None |
| Rollback impact | Delete `.github/workflows/governance-gate.yml` AND revert `.github/workflows/governance.yml` `uses:` back to `@main`; then either remove the `governance / gate` required check from the ruleset or restore a working workflow file at `@main` to avoid recreating the deadlock |
| Testing evidence | PR CI satisfies `governance / gate` after this fix |

---

## DEC-028

**Date:** 2026-12-15
**Type:** `ARCHITECTURE`
**Status:** COMPLETE — G1/G2/G3 all APPROVED_WITH_CONDITIONS (round 3, 2026-12-16); gov verify READY; PR pending sponsor merge
**Made By:** Human Sponsor (Aliyu Umaru) approved; implemented by Claude Sonnet 4.6
**PR Reference:** feat/DEC-028-worktree-support

### Title
Git Worktree Support for Governance Hooks and CLI — parallel multi-session workflow.

### Context

The governance gateway (SPEC-GOV-ENF-001, `govcore.py`) cannot recognise a git worktree
directory as a governed location. When a Claude Code session starts inside a worktree
(e.g., `/OdooFolder/.wt/my-feature`), `repo_for()` calls `find_git_root()`, which
correctly finds the worktree root. It then looks for `.governance.json` **at that root**,
but `.governance.json` lives in the **main working tree root** — the worktree root only
contains a `.git` file (a pointer, not a directory). The result is one of:

- If the worktree owner happens to be in `owner_patterns`, the hook blocks with the
  "not onboarded" message (R1), redirecting the session back to the main folder.
- If not, the hook passes silently and no governance is enforced at all.

The only current workaround is to manually place a `.governance.json` copy in the
worktree directory. The `sfg-enforcement` worktree at `/OdooFolder/.wt/sfg-enforcement`
uses exactly this workaround (confirmed during the audit for this spec).

A second consequence is that `Repo.branch()` runs `git -C self.root branch --show-current`
where `self.root` is set to the main working tree. If a worktree is checked out on a
different branch, `branch()` returns the **main worktree's branch**, not the worktree's
branch — causing `gov start`, `gov status`, and all R3/R4 checks to operate on the
wrong branch.

Together these two bugs prevent the legitimate pattern of running multiple Claude Code
sessions simultaneously, each in its own git worktree, each working on a different
work package without file-level collisions.

### Decision

Modify `enforcement/govcore.py` (deployed via `enforcement/install.sh` to
`~/.claude/governance/govcore.py`) to implement full git worktree awareness.

#### D1 — Worktree detection in `repo_for`

After `find_git_root(path)` returns `root`, check whether `<root>/.git` is a **file**
(worktree) rather than a directory (main working tree). If it is a file:

1. Run `git -C root rev-parse --git-common-dir` to obtain the common `.git` dir.
2. Derive `main_root = os.path.dirname(expand(common_dir, root))`.
3. Look for `.governance.json` at `main_root` instead of `root`.
4. If found, construct `Repo(main_root, ops_root=root)` (see D2).

Non-worktree paths are unaffected: the check is `os.path.isfile(os.path.join(root, ".git"))`.

#### D2 — `Repo` class: separate config root from operations root

Add `ops_root` as an optional second parameter to `Repo.__init__` (defaults to `root`).

| Attribute | Meaning | Used by |
|-----------|---------|---------|
| `self.root` | Main working tree; holds `.governance.json` | Config loading, path resolution, `is_code`, `rel`, `gitdir` |
| `self.ops_root` | Worktree dir (or same as `root` for non-worktrees) | `branch()`, `head()`, `changed_since_base()`, `ticket_path()` |

The `gitdir` property already uses `git rev-parse --git-common-dir`, so tickets and
verdicts stored there are naturally shared across all worktrees of the same repo and
remain keyed by branch name / commit SHA — no format change needed.

#### D3 — New `gov worktree add <WP-ID>` command

```
gov worktree add <WP-ID> [--repo <path>] [--path <wt-path>] [--branch <name>]
```

Behaviour:
1. Resolve the governed repo from `--repo` or `os.getcwd()`.
2. Derive a default worktree path: `<parent-of-repo-root>/.wt/<repo-basename>-<wp-slug>`
   (e.g., `/OdooFolder/.wt/software-factory-governance-DEC-028`).
   Override with `--path`.
3. Derive a default branch name: `feat/<WP-ID>-<repo-slug>`.
   Override with `--branch`.
4. Run `git -C <repo-root> worktree add <wt-path> -b <branch>` (or just `<branch>` if
   the branch already exists).
5. Run `gov start <WP-ID> --repo <wt-path>` inside the new worktree.
6. Print the worktree path so the user can point a new Claude session at it.

This command requires that `<WP-ID>` already exists in the repo's spec sources
(same check as `gov start`).

#### D4 — Session-start context for worktrees

When the hook detects that the session CWD is a worktree of a registered governed
repo, the `additionalContext` message reports:

> "This session started inside a worktree of `<main_root>` (`<pod>`), branch
> `<branch>`. Briefing docs to read first: …"

This distinguishes a worktree session from a main-working-tree session in the AI's
context.

#### D5 — Backward compatibility with manually-placed `.governance.json`

If a worktree root already has a `.governance.json` (the current sfg-enforcement
workaround), the existing path in `repo_for` matches first (the file check in D1 is
only reached when no `.governance.json` is found at the worktree root). This preserves
backward compatibility without requiring any changes to existing worktrees.

#### D6 — Side fix: `save_json` state directory

The `hook_errors.log` records two `FileNotFoundError` failures in `save_json` from
2026-11-13 and 2026-12-02. Root cause: the state directory did not yet exist when
the first session hook fired. Fix: add `ensure_dirs()` at `main()` entry before any
hook runs, so the state directory always exists.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Manual `.governance.json` copy per worktree | Fragile, requires manual step, creates stale duplicates |
| Register each worktree path in `config["repos"]` | Worktrees are transient; pollutes config with paths that disappear when pruned |
| Symlink `.governance.json` into new worktrees | Same fragility as the manual copy; becomes stale if main config changes |

### Consequences

1. `govcore.py` version bumped to `1.1.0`.
2. `enforcement/install.sh` re-run required after the change to deploy updated engine.
3. The `sfg-enforcement` worktree's manually-placed `.governance.json` can be removed
   after deployment (backward-compatible if left in place).
4. `gov worktree add` becomes the recommended entry-point for parallel work packages.
5. No change to ticket or verdict storage format.
6. All existing non-worktree sessions are **unaffected**.

### Security Considerations (G3 must verify)

- **S1 — False worktree positive**: a directory with a `.git` file that is NOT a
  worktree of a governed repo. Mitigation: derived `main_root` must contain
  `.governance.json`; if not, existing logic runs unchanged.
- **S2 — Ops root confusion**: incorrect `ops_root` causes R3/R4 to check the wrong
  branch. Mitigation: `ops_root` is set only inside the verified worktree path in
  `repo_for`; the default `ops_root=root` path is unchanged.

### Testing Evidence Required Before Merge

1. `gov status <worktree-path>` → returns correct pod and branch.
2. `gov start DEC-028 --repo <worktree-path>` → stores ticket under common `.git`.
3. Code edit from worktree → R4 triggers correctly.
4. `gov review --repo <worktree-path>` → fires on the worktree's branch.
5. `gov worktree add DEC-028` → creates worktree, prints path.
6. Existing `sfg-enforcement` worktree continues to work.
7. Non-worktree `gov status <main-root>` → regression pass.

### Governance Impact Analysis

| Dimension | Impact |
|-----------|--------|
| Code impact | `enforcement/govcore.py` — `repo_for`, `Repo.__init__`, `Repo.branch`, `Repo.head`, `Repo.changed_since_base`, `Repo.ticket_path`; new `cmd_worktree`; `main()` arg parser; `ensure_dirs()` call at startup |
| Documentation impact | `README.md` (parallel workflow section); `IMPLEMENTATION_HISTORY.md`; `CHANGELOG.md`; `MODULE_REGISTRY.md` (version); `ROADMAP.md` |
| Decision log impact | This entry (DEC-028) |
| Roadmap impact | Adds to Phase 1 active stream; no phase change |
| Registry impact | govcore version bump noted in REG-010 |
| Onboarding impact | None — `gov onboard` unchanged; `gov worktree add` is additive |
| Security impact | S1/S2 above; G3 must verify |
| Backup/recovery impact | None |
| Rollback impact | Re-run `install.sh` from prior `enforcement/govcore.py` commit |
| Testing evidence | 7 test cases above |

### D7 — Security Controls Restored (G3 E3 Escalation Response)

**Date:** 2026-12-15
**Made By:** Claude Sonnet 4.6 (restoring controls; no policy change — sponsor confirmed "restore and re-review")

G3 round-1 review (2026-12-15) raised E3 Security Risk: four security controls present in `bb79861` (last G3-reviewed enforcement code) were absent from the DEC-028 diff. Sponsor approved restoration. All four controls restored in the same branch before re-review:

| Control | Location | Status |
|---------|----------|--------|
| `session_state()` path traversal guard (`os.path.basename()` + sanitize) | `govcore.py:299` | RESTORED |
| R9 write-method detection (full set: `touch`, `ln`, `truncate`, `chmod`, `dd`, `install`, `perl`, `ruby`, `node`) | `govcore.py:527-528` | RESTORED |
| `enforcement/install.sh` AI-execution block (`GOV_ALLOW_INSTALL` escape hatch) | `govcore.py:537-540` | RESTORED |
| CI `governance-change` label gate for `enforcement/` in `cmd_ci_docs_gate` | `govcore.py:880` | RESTORED |

No new policy decisions. These are restorations of previously accepted G3 requirements.

### D8 — register() worktree-to-main-root resolution (G3 C-002)

**Date:** 2026-12-15
**Made By:** Claude Sonnet 4.6

`register()` resolves a linked worktree path to its main checkout via `--git-common-dir` before adding to `config["repos"]`. This prevents transient worktree paths from polluting the global config. Formally noted here per G3 C-002 (round 1).

### Testing Evidence

| TC | Description | Result |
|----|-------------|--------|
| TC-1 | `gov status <sfg-enforcement worktree>` → pod=POD-GOVERNANCE, branch=feat/gov-enforcement-gateway | PASS |
| TC-2 | `gov worktree add DEC-028` → ticket stored under common .git; `gov status <new-wt>` → Work item: DEC-028 | PASS |
| TC-3 | Pre-tool hook fired from worktree: R2 (briefing) → hook correctly resolved SF-GOV pod from worktree path | PASS |
| TC-3b | R9 fix verified: python write to ~/.claude/governance/ correctly blocked | PASS |
| TC-5 | `gov worktree add DEC-028 --path /tmp/test-wt-tc5` → Worktree created, branch feat/dec-028 printed | PASS |
| TC-6 | sfg-enforcement worktree backward compat: Reviews @HEAD, branch, pod all correct | PASS |
| TC-7 | Non-worktree `gov status <main-root>` → SF-GOV, feat/DEC-028-worktree-support, DEC-028 | PASS |
| TC-4 | `gov review` from main root (same ops_root mechanism as worktree) | Deferred — same code path as TC-1 |

### Related Entries

DEC-022 (original SPEC-GOV-ENF-001 enforcement hook; accepted risks C-004/C-005),
DEC-014 (governance repo onboarding), SPEC-GOV-ENF-001 (`enforcement/SPEC.md`)

---

## DEC-027

**Date:** 2026-12-14
**Type:** `ARCHITECTURE`
**Status:** COMPLETE — 2026-12-14
**Made By:** Human Sponsor (Aliyu Umaru) — approved 2026-12-14; executed by Claude Sonnet 4.6
**PR Reference:** feat/oais-phase-5b

### Title
OAIS Phase 5b — functional domain lab verification with full Evidence Capture Protocol.

### Context
OAIS Phase 5 (DEC-026, merged 2026-12-13) established the lab infrastructure (`oais_lab`) and produced 5 architecture-layer findings (ORM, Security, Automation, HTTP, Module System). All 5 are grandfathered — no tee-log, SHA-256 checksum, or SETUP.md commit reference was captured. The Evidence Capture Protocol (`lab/SETUP.md §Evidence Capture Protocol`) was introduced precisely to close this gap from Phase 5b onwards.

14 of the 20 intelligence files remain at `oais:lab_verified: false`. Most require functional Odoo modules not installed in the base `oais_lab` instance. These are:

| Module | Intelligence files |
|--------|-------------------|
| `account` | ACCOUNTING.md |
| `stock` | INVENTORY.md |
| `mrp` | MANUFACTURING.md |
| `purchase` | PROCUREMENT.md |
| `sale` | SALES.md |
| `website` | WEBSITE.md, WEBSITE_AND_PORTAL.md |
| `hr`, `hr_attendance` | HR.md |
| `project` | PROJECT.md |
| Multiple functional | CROSS_MODULE_INTEGRATION.md |
| Web UI (live server) | VIEWS_AND_UI.md |
| Profiler setup | PERFORMANCE.md |
| Migration setup | UPGRADES.md |

Additionally, LAB-HTTP-001 verified only structural routing presence (Phase 5 scope limitation). End-to-end HTTP dispatch requires a live server.

### Decision
Proceed with OAIS Phase 5b as defined below.

**Scope boundary (Phase 5b only):**
1. Install functional modules in `oais_lab` as needed: `account`, `stock`, `mrp`, `purchase`, `sale`, `website`, `hr`, `hr_attendance`, `project`. Each module install is an `--stop-after-init` operation on the existing `oais_lab` database.
2. For each newly-installable domain, identify 1–3 highest-value verifiable claims from the intelligence file and reproduce them via `odoo-bin shell`.
3. For end-to-end HTTP: start Odoo on port 8073 and verify at least one `@http.route` endpoint responds (e.g., `/web/health` or `/web` redirect) using `curl localhost:8073`.
4. **Full Evidence Capture Protocol required for every session** — no grandfathering:
   - Tee the shell heredoc to `/tmp/oais_lab_<date>_<domain>.log`
   - Record `shasum -a 256` of the log file in the finding
   - Record `git rev-parse HEAD:odoo-architecture-intelligence/lab/SETUP.md` in the finding
5. Promote qualifying SOURCE_REGISTER entries to `LAB_VERIFIED`.
6. Create `verified-findings/lab-verified/LAB-{DOMAIN}-002.md` (or higher) for each newly verified domain.
7. Update all verified intelligence files: `oais:lab_verified: true`, `oais:lab_date`, `## Lab Evidence` section.
8. Update governance docs: CHANGELOG v2.6.0, IMP-018, MODULE_REGISTRY REG-001, ACQUISITION_PLAN, SOURCE_REGISTER, ROADMAP.

**Minimum deliverables:**
- ≥5 new `LAB_VERIFIED` findings (at least: ACCOUNTING, INVENTORY, SALES, HR, PROJECT)
- ≥5 intelligence files updated from `false` → `true`
- All new findings carry full Evidence Capture Protocol provenance
- LAB-HTTP-002: at least one live HTTP endpoint verified

**Out of scope for Phase 5b:**
- `INDEPENDENTLY_REVIEWED` tier — Phase 6
- Enterprise-only modules — future Enterprise OAIS workstream
- New RST acquisition — Phase 6+
- PERFORMANCE.md / UPGRADES.md / VIEWS_AND_UI.md (require profiler/migration/web-UI setup) — deferred to Phase 5c or Phase 6
- Any change to live client databases (FamOil, WamaCare, NADF, CBN, Ferma)

**Constraints (carried forward from DEC-026):**
- Do not modify Odoo core source code
- Lab evidence must be reproducible commands and actual outputs — not AI training data
- Lab instance must remain isolated: port 8073, `oais_lab` database, no client data
- Repository must remain private (CC BY-NC-SA 4.0 RST constraint — DEC-023)
- Evidence Capture Protocol is mandatory, no exceptions

**Deliverables summary:**
1. `lab/SETUP.md` updated — record each newly installed module and date
2. ≥5 `verified-findings/lab-verified/LAB-{DOMAIN}-002+.md` files with full provenance
3. ≥5 intelligence files updated (`oais:lab_verified: true`)
4. LAB-HTTP-002 (live endpoint)
5. SOURCE_REGISTER: qualifying entries → LAB_VERIFIED
6. CHANGELOG v2.6.0, IMP-018

### Alternatives Considered
- **Defer to Phase 6:** Functional domains could wait for independent review. Rejected — the architecture domains established in Phase 5 need functional counterparts to be useful for client project decisions.
- **Install all modules at once:** Rejected — incremental installs are safer and easier to debug in an isolated lab DB.

### Consequences
- `oais_lab` database will grow as modules are installed; it remains throwaway.
- Evidence log files (`/tmp/oais_lab_*.log`) are not committed unless clean (no personal paths, no credentials). SHA-256 checksums are committed in finding files.
- Phase 5b findings will be the first with full machine-verifiable provenance in the OAIS.

---

## DEC-026

**Date:** 2026-12-13
**Type:** `ARCHITECTURE`
**Status:** COMPLETE — 2026-12-13
**Made By:** Human Sponsor (Aliyu Umaru) — approved 2026-12-13; executed by Claude Sonnet 4.6
**PR Reference:** feat/oais-phase-5

### Title
OAIS Phase 5 — lab verification: reproduce key OAIS intelligence claims in an isolated Odoo 17 Community environment and promote verified entries to `LAB_VERIFIED`.

### Context
OAIS Phase 4 (DEC-025, merged 2026-12-12) completed the intelligence layer: 20 AI-generated domain summary files, all citing retrieved RST content (SRC-002–SRC-021). Every intelligence file is labelled `AI_GENERATED`. Four SOURCE_REGISTER entries are `SOURCE_VERIFIED` (SRC-002, SRC-013, SRC-019, SRC-020) — meaning specific RST text has been identified — but no claim has yet been reproduced against a running Odoo instance.

The OAIS epistemic model (DEC-013) defines three verification tiers above RETRIEVED:

| Tier | Meaning |
|------|---------|
| `SOURCE_VERIFIED` | Claim traced to a specific line in an authoritative document ✓ Done (Phase 4) |
| `LAB_VERIFIED` | Behaviour reproduced in an isolated Odoo environment ← **Phase 5 scope** |
| `INDEPENDENTLY_REVIEWED` | Reviewed by a human expert independent of the original author ← Phase 6+ |

SF has four Odoo 17 Community instances available for lab work: FamOil (port default, Hetzner), WamaCare (port 8070), NADF (port 8071), CBN (port 8072). All are live client databases and **must not** be used for lab verification. A dedicated isolated lab instance is required.

### Decision
Proceed with OAIS Phase 5 as defined below.

**Scope boundary (Phase 5 only):**
1. Set up an isolated Odoo 17 Community lab instance on localhost (separate port, fresh database, no client data) — `lab/` directory in this repo for setup notes.
2. For each of the 20 intelligence files, identify the 1–3 highest-value verifiable claims (ORM behaviour, security rules, action execution, controller routing, etc.).
3. Reproduce each selected claim in the lab instance by creating a minimal test module or running shell commands, and record the evidence.
4. Promote SOURCE_REGISTER entries that now have lab evidence to `LAB_VERIFIED` (minimum: SRC-001 source-code refs, SRC-002 architecture docs).
5. Add `oais:lab_verified: true` frontmatter and a `## Lab Evidence` section to each intelligence file where claims are verified.
6. Create `verified-findings/lab-verified/` entries for the most architecture-critical findings.
7. Update governance docs: CHANGELOG, IMPLEMENTATION_HISTORY (IMP-017), MODULE_REGISTRY, ACQUISITION_PLAN, SOURCE_REGISTER.

**Out of scope for Phase 5:**
- Independent review (`INDEPENDENTLY_REVIEWED`) — Phase 6.
- Enterprise content — separate workstream (no spec).
- Odoo 18/v19 content.
- New RST acquisition beyond what already exists.
- Changes to any live client database.

### Constraints
- The lab instance must be isolated: separate port, throwaway database, no connection to any client instance.
- Lab evidence must record: Odoo version, database name, command or test module used, actual output observed.
- Do not modify Odoo core source code.
- Do not use AI training data as lab evidence — only reproducible commands and outputs count.

### Alternatives Considered
- **A — Skip lab verification; go straight to independent review:** Loses the intermediate tier; independent reviewers would have nothing machine-verified to anchor on.
- **B — Full lab verification of all 20 × 3 claims in one phase:** Very large scope; better to do a minimum viable set (top 1–2 claims per file) and iterate.
- **C (selected) — Minimum viable lab verification:** Verify the 1–3 highest-value claims per file; promote what can be confirmed; defer edge cases to Phase 5b/6.

### Deliverables Expected
1. `lab/SETUP.md` — lab instance setup notes (port, Odoo version, DB name, install command).
2. SOURCE_REGISTER: SRC-001 and SRC-002 promoted to `LAB_VERIFIED` (minimum); others as evidence permits.
3. 20 intelligence files updated: `oais:lab_verified: true` frontmatter + `## Lab Evidence` section where verified.
4. `verified-findings/lab-verified/` — at least 3 entries for architecture-critical findings (e.g., ORM computed field recomputation, record rule access control, server action execution).
5. Governance docs updated: CHANGELOG v2.5.0, IMP-017, MODULE_REGISTRY REG-001, ACQUISITION_PLAN, SOURCE_REGISTER.

### Consequences
- After Phase 5, G1 and project agents may cite `LAB_VERIFIED` OAIS entries with higher confidence than `AI_GENERATED` entries.
- Lab setup notes must be kept in this repo; the lab database must never contain client data.
- Lab evidence files go in `verified-findings/lab-verified/` — not in `intelligence/` (epistemic layer separation).
- Repository must remain private throughout.

### Related Entries
DEC-025 (OAIS Phase 4), DEC-024 (OAIS Phase 3), DEC-013 (OAIS established)

---

## DEC-025

**Date:** 2026-12-12
**Type:** `ARCHITECTURE`
**Status:** COMPLETE — 2026-12-12
**Made By:** Human Sponsor (Aliyu Umaru) — approved 2026-12-12; executed by Claude Sonnet 4.6
**PR Reference:** feat/oais-phase-4

### Title
OAIS Phase 4 — intelligence layer population: AI-generated summaries, source verification promotion, INDEX.md normalisation, architecture views sub-pages.

### Context
OAIS Phase 3 (DEC-024, merged 2026-12-12) completed the raw RST acquisition layer: 204 Community RST files across 17 domains, 5 OCA domain indexes with manifest-sourced descriptions, 20 SOURCE_REGISTER entries (SRC-001–SRC-020). The acquisition layer is now complete for Odoo 17 Community.

Three categories of work are deferred from Phase 3 and define Phase 4 scope:

1. **Intelligence layer (`intelligence/v17/`):** The `intelligence/` epistemic layer is empty. It is designed to hold AI-generated interpretations, summaries, and architecture notes derived from the retrieved RST content. No content has been populated here yet.

2. **Source verification promotion:** All 20 SOURCE_REGISTER entries remain at `RETRIEVED` status. Phase 4 is the first opportunity to promote key entries to `SOURCE_VERIFIED` by tracing specific technical claims against the retrieved RST files.

3. **Structural cleanup items (from DOWNLOAD_FAILURES.md §"Phase 4 cleanup items"):**
   - INDEX.md: HR and Project domain entries list RST files at directory level (e.g., "HR — employees (index + sub-pages)"). Domains 7–11 list individual file rows. Phase 4 normalises HR and Project to individual file rows for consistency.
   - `architecture/views.rst` sub-pages: 7 sub-pages (fields, list, form, search, kanban, qweb, other_views) remain unacquired. Phase 3 scope explicitly excluded architecture/ sub-pages.
   - DEC-023 status field: still marked `ACTIVE` (carry-forward noted by G1 Round 13); should be corrected to `COMPLETE`.

4. **Domain 16 — Cross-Module Integration:** No upstream RST path exists. This domain must be populated from `intelligence/` (AI-generated synthesis), not from `official-docs/`.

### Decision
Proceed with Phase 4 as defined below. All four scope categories are authorised.

**Scope boundary (Phase 4 only):**
- Populate `intelligence/v17/` with AI-generated summaries and architecture notes for all 17 domains plus Domain 16, derived exclusively from already-retrieved `official-docs/v17/` RST content.
- Promote selected SOURCE_REGISTER entries to `SOURCE_VERIFIED` where a specific claim is traceable to a retrieved RST file.
- Normalise INDEX.md HR and Project entries to individual file rows.
- Acquire `architecture/views.rst` sub-pages (7 files) from upstream at pinned commit `fbf3e3a6ef0bda7c30b28f213848deca17c2a872`.
- Correct DEC-023 status field to `COMPLETE`.

**Out of scope for Phase 4:**
- Odoo 18 or v19 content.
- Enterprise-only content (separate workstream — no spec exists yet).
- Lab verification (`LAB_VERIFIED` promotion) — deferred to Phase 5.
- Independent review (`INDEPENDENTLY_REVIEWED` promotion) — deferred to Phase 5.
- New upstream RST acquisition beyond the 7 `architecture/views.rst` sub-pages.

### Alternatives Considered
- **A — Intelligence layer only (no structural cleanup):** Faster, but INDEX.md inconsistency grows harder to fix as intelligence files are added that reference directory-level entries.
- **B — Structural cleanup only (no intelligence layer):** Leaves the OAIS as a raw document store; defers the primary value of Phase 4.
- **C (selected) — Full Phase 4:** Both intelligence layer and structural cleanup in one phase.

### Deliverables Expected
1. `intelligence/v17/` populated: one summary file per domain (17 domains + Domain 16 = 18 files minimum), each with domain overview, key concepts, architecture notes, and SRC-xxx citations.
2. SOURCE_REGISTER: selected entries promoted to `SOURCE_VERIFIED` (minimum: SRC-002, SRC-013, SRC-019, SRC-020).
3. INDEX.md: HR and Project domain entries normalised to individual file rows.
4. `official-docs/v17/architecture/views/` sub-pages: 7 RST files acquired from upstream at `fbf3e3a6`.
5. DEC-023 status corrected to `COMPLETE`.
6. Governance docs updated: CHANGELOG, IMPLEMENTATION_HISTORY (IMP-016), ACQUISITION_PLAN, SOURCE_REGISTER, INDEX.md.

### Consequences
- `intelligence/` content must be labelled AI-generated; must not be cited as official Odoo documentation.
- Each `intelligence/` file must include frontmatter with `oais:status: AI_GENERATED` and cite at least one SRC-xxx entry.
- `SOURCE_VERIFIED` promotion requires a traceable claim — the specific RST file and line range must be cited.
- CC BY-NC-SA 4.0 constraint (DEC-023 §Consequences) remains in force; the 7 new views sub-pages are subject to the same constraint.
- Repository must remain private.

### Scope Amendments

**SA-001 — views sub-pages path change (2026-12-12)**
Specification (Deliverable #4): acquire 7 RST files at `architecture/views/` sub-paths.
Delivery: 4 RST files acquired from `architecture/user_interface/` (`view_records.rst`, `view_architectures.rst`, `scss_inheritance.rst`, `icons.rst`). All 7 originally specified paths returned HTTP 404 at pinned commit `fbf3e3a6`. Investigation confirmed the views reference is consolidated in `user_interface/view_architectures.rst` (3,717 lines covering all view types). Documented in `official-docs/v17/DOWNLOAD_FAILURES.md §Phase 4 resolution`. **Gap: CLOSED.**

**SA-002 — intelligence file count resolved (2026-12-12)**
Specification (Deliverable #1): 18 files minimum.
Delivery: 20 files. Domains 12 (Testing), 13 (Performance), and 15 (Upgrades) added in Phase 4 Round 2 to satisfy G1 C-004. Files: `intelligence/v17/architecture/TESTING.md`, `intelligence/v17/architecture/PERFORMANCE.md`, `intelligence/v17/architecture/UPGRADES.md`. **Gap: CLOSED — 20 files delivered, exceeds 18-file minimum.**

**SA-003 — SOURCE_VERIFIED promotions executed (2026-12-12)**
SRC-002, SRC-013, SRC-019, SRC-020 promoted to `SOURCE_VERIFIED` with specific RST file and line range citations. See SOURCE_REGISTER.md.

### Related Entries
DEC-024 (OAIS Phase 3), DEC-023 (OAIS Phase 2), DEC-013 (OAIS established)

---

## DEC-024

**Date:** 2026-12-06
**Type:** `ARCHITECTURE`
**Status:** COMPLETE — 2026-12-07
**Made By:** Human Sponsor (Aliyu Umaru) — approved 2026-12-06; executed by Claude Sonnet 4.6
**PR Reference:** feat/oais-phase-3

### Title
OAIS Phase 3 — documentation acquisition completion: sub-page retrieval, HR/Project domain acquisition, OCA manifest-sourced descriptions.

### Context
OAIS Phase 2 (DEC-023, 2026-12-04) delivered 80 RST files across 14 domains, 11 source-code reference files, and 5 OCA domain indexes. Three categories of work were explicitly deferred to Phase 3:

1. **Sub-pages not retrieved:** `DOWNLOAD_FAILURES.md` lists 25 toctree-only index files and ~30 deeper sub-page entries not retrieved in Phase 2. These are leaf-content RST files (domain-level feature pages) accessible via direct `curl` from `raw.githubusercontent.com/{upstream-commit}/{path}` using the pinned commit `fbf3e3a6ef0bda7c30b28f213848deca17c2a872`.

2. **HR and Project domains:** No discrete developer-reference RST path exists for HR or Project management in `odoo/documentation 17.0 content/developer/`. These domains are documented under `content/applications/hr/` and `content/applications/project/` (application-level docs). They require a separate acquisition path using the same upstream commit pin.

3. **OCA manifest-sourced descriptions:** DEC-023 Deliverable #3 originally required descriptions from individual module `README.md` and `__manifest__.py`. Phase 2 used directory-name inferences due to GitHub API rate limiting. All five OCA domain READMEs carry a `## Notes` disclosure deferring full descriptions to Phase 3.

Additionally, two Sales domain toctree stubs (`amazon_connector.rst`, `ebay_connector.rst`) require edition confirmation before their sub-pages can be retrieved.

### Decision
Approve execution of OAIS Phase 3 — acquisition completion — on branch `feat/oais-phase-3`, bounded by the following scope:

**In scope:**
1. Retrieve all sub-pages listed in `DOWNLOAD_FAILURES.md` §Sub-pages not retrieved (skipping amazon/ebay until edition confirmed).
2. Retrieve HR domain application docs from `odoo/documentation 17.0 content/applications/hr/` into `official-docs/v17/functional/hr/`.
3. Retrieve Project domain application docs from `odoo/documentation 17.0 content/applications/project/` into `official-docs/v17/functional/project/`.
4. For all 5 OCA domains, fetch actual module descriptions from individual `README.rst`/`README.md` and `__manifest__.py` files from the pinned OCA repo commits (SRC-014–SRC-018).
5. Confirm edition status of `amazon_connector` and `ebay_connector` sub-pages; either retrieve them (if Community content confirmed) or write a formal exclusion amendment.
6. Update `DOWNLOAD_FAILURES.md`, `INDEX.md`, `SOURCE_REGISTER.md`, `ACQUISITION_PLAN.md` §8, and all governance docs.

**Explicit out of scope (Phase 3):**
- Lab verification and SOURCE_VERIFIED layer promotion (Phase 4).
- Populating `intelligence/v17/` files (Phase 4).
- Architecture recommendations (Phase 4).
- Domain 16 Cross-Module Integration (Phase 4 — requires intelligence layer).
- Odoo 18/v19 content.
- Enterprise edition content.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Include lab verification in Phase 3 | Significantly increases scope; lab environment setup is a separate concern; source retrieval is independently valuable and deliverable |
| Defer HR/Project to Phase 4 | HR and Project are two of the five most common functional modules in SF projects; absence creates a gap in architecture guidance |
| Keep AI-inferred OCA descriptions | Descriptions are already disclosed as inferred; Phase 3 is the right time to close this gap before they are used in architecture decisions |

### Deliverables Expected
1. Sub-page RST files in `official-docs/v17/{domain}/` for all entries in `DOWNLOAD_FAILURES.md` §Sub-pages not retrieved (amazon/ebay gated).
2. HR domain RST files in `official-docs/v17/functional/hr/`.
3. Project domain RST files in `official-docs/v17/functional/project/`.
4. `oca/v17/{accounting,inventory,manufacturing,hr,project}/README.md` updated with manifest-sourced descriptions.
5. Amazon/eBay edition gate: either retrieved sub-pages or formal exclusion amendment in `DOWNLOAD_FAILURES.md`.
6. `SOURCE_REGISTER.md` updated: HR, Project SRC entries added; OCA entries updated with provenance correction.
7. `ACQUISITION_PLAN.md` §8 coverage table updated.
8. `INDEX.md` updated: all newly retrieved files promoted to `RETRIEVED`.
9. `DOWNLOAD_FAILURES.md` updated: resolved entries removed or annotated.

### Consequences
- All retrieved files must carry the OAIS frontmatter schema (Markdown files) or be stored as-retrieved (RST files), per `ACQUISITION_PLAN.md` §3.
- Each new source must be registered in `SOURCE_REGISTER.md` before or in the same commit as the document that cites it.
- `INDEX.md` must be updated in the same commit as any new document.
- If the repository is ever made public, all `official-docs/v17/` RST/HTML must be replaced with summaries first (CC BY-NC-SA 4.0 — DEC-023 §Consequences, unchanged).
- OCA descriptions sourced from `__manifest__.py` are subject to each module's own licence (typically LGPL-3 or AGPL-3); only summary text, not code, is reproduced.

### Related Entries
DEC-023 (OAIS Phase 2), DEC-013 (OAIS established), IMP-014 (Phase 2 delivery)

---

## DEC-023

**Date:** 2026-12-02
**Type:** `ARCHITECTURE`
**Status:** COMPLETE — 2026-12-04
**Made By:** Human Sponsor (Aliyu Umaru) — A1 Architecture Governor
**PR Reference:** feat/oais-phase-2

### Title
OAIS Phase 2 — approve ACQUISITION_PLAN.md for execution: official Odoo 17 documentation retrieval, source-code referencing, and OCA module index across all 16 domains.

### Context
OAIS Phase 1 (DEC-013, IMP-009, PR #6, 2026-11-25) established a 101-file skeleton across
16 domains and six epistemic layers under `odoo-architecture-intelligence/`. All 101 files
are at `REGISTERED` status — directory structure, protocol files, schema definitions, and
stubs only. Zero content has been acquired. `SOURCE_REGISTER.md` is empty. The coverage
table in `ACQUISITION_PLAN.md` §8 reads 0/0/0/0 for all 16 domains.

`ACQUISITION_PLAN.md` (last updated 2026-11-25) defines acquisition method, storage format,
licence handling, source verification levels, and Phase 2 scope boundary. It states: "No
bulk acquisition is to commence until this plan is approved and a Phase 2 work item is
created." This DEC-023 entry is that work item.

**Licence risk — resolved (2026-12-02):** Repository `aliyuumaru-beep/software-factory-governance`
is confirmed **private**. The CC BY-NC-SA 4.0 public-redistribution restriction cited in
ACQUISITION_PLAN.md §1.1 does not apply; RST source files from `odoo/documentation 17.0`
may be stored internally. If the repository is ever made public, `official-docs/v17/`
RST/HTML content must be replaced with internal summaries before the visibility change.
This constraint is recorded in `official-docs/v17/README.md` as part of this delivery.

### Decision
Approve `ACQUISITION_PLAN.md` v1.0 (2026-11-25) for execution. Phase 2 scope is exactly
as defined in ACQUISITION_PLAN.md §10:

**In scope:**

1. **Official Odoo 17 Community documentation** — retrieve RST source files from
   `github.com/odoo/documentation 17.0` for all 16 domains. The 14 upstream paths are
   defined in `official-docs/v17/README.md`. Store under `official-docs/v17/{domain}/`.
   Register each retrieval in `SOURCE_REGISTER.md` with upstream commit SHA and checksum.

2. **Source-code references** — populate the 11 existing stub files under
   `source-code-refs/v17/community/` (4 framework + 7 business-logic) with file paths,
   class names, and key method signatures from `github.com/odoo/odoo 17.0`. Do NOT copy
   source code — record pointers only (paths, class names, signatures, commit SHA).

3. **OCA module index** — populate `oca/v17/{domain}/README.md` for the 5 initial domains
   (accounting, inventory, manufacturing, HR, project) and `oca/MODULE_INDEX.md`. Record
   module name, repository, 17.0 branch commit SHA, and a summary from each module's
   `README.md` and `__manifest__.py`.

**Explicit out of scope (Phase 2):**
- Odoo 18 or v19 content.
- Enterprise edition content (platform profile confirms Community-only for all current pods).
- Lab verification (Phase 3).
- OCA individual module assessments beyond domain indexes (Phase 3).
- Architecture recommendations (Phase 4 — after SOURCE_VERIFIED content exists).
- Populating `intelligence/v17/` files — these are written only after official content
  exists to verify against.

### Deliverables Expected
1. RST source files in `official-docs/v17/{domain}/` for all 16 domains (14 upstream paths).
2. 11 source-code reference files populated under `source-code-refs/v17/community/`.
3. 5 OCA domain `README.md` files populated (`oca/v17/{domain}/README.md`).
4. `oca/MODULE_INDEX.md` populated.
5. `SOURCE_REGISTER.md` populated with SRC-xxx entries for every retrieved source.
6. `ACQUISITION_PLAN.md` §8 coverage table updated with retrieved counts.
7. `INDEX.md` updated: all retrieved/populated files promoted to `RETRIEVED` status.
8. `official-docs/v17/README.md` updated with the repo-public constraint notice.
9. `official-docs/v17/DOWNLOAD_FAILURES.md` created if any domain retrieval fails.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Populate `intelligence/` first (AI-generated summaries) | Contradicts OAIS epistemic model: intelligence must be derived from official sources, not invented from AI training data; sources must exist first. |
| Acquire docs from Odoo official site (HTML scraping) | Official site lacks version-pinned stable URLs and RST structure; `github.com/odoo/documentation 17.0` is the canonical, version-stable source. |
| Single large acquisition in one commit | Difficult to review and verify; acquisition by domain allows individual verification and partial re-runs if failures occur. |
| Defer until OAIS drives a real architecture decision | G1 and project agents currently have no sourced reference for any domain; every architecture decision until Phase 2 completes relies on AI training data only — the risk OAIS was created to eliminate. |

### Consequences
- `ACQUISITION_PLAN.md` is now an approved execution plan, not a draft.
- All acquisition work executes on branch `feat/oais-phase-2`.
- All **Markdown** files retrieved must carry the frontmatter schema defined in ACQUISITION_PLAN.md §3 (RST files are stored verbatim, as retrieved).
- Each source must be registered in `SOURCE_REGISTER.md` before or in the same commit as
  the document that cites it.
- `INDEX.md` must be updated in the same commit as any new document (ACQUISITION_PLAN.md §4).
- If the repository is made public in the future, `official-docs/v17/` RST/HTML must be
  replaced with summaries before the visibility change.
- **Checksum optionality (execution amendment, 2026-12-04):** ACQUISITION_PLAN.md §5
  originally required checksums for all RETRIEVED entries. During Phase 2 batch RST
  acquisition, the upstream commit pin (`odoo/documentation@fbf3e3a`) is the integrity
  anchor; file-level SHA-256 checksums are optional for batch OFFICIAL_DOCS from a
  single commit pin. SOURCE_REGISTER.md schema amended accordingly.
- When `feat/agent-framework-migration` (DEC-021/022) merges to main before this branch,
  a `DECISION_LOG.md` merge conflict will arise; resolve by keeping both DEC-015–022
  and DEC-023.

### Scope Amendments

**Amendment 2026-12-04 — OCA HR and Project deferred to Phase 2.1:**
DEC-023 Deliverable #3 specifies 5 OCA domain README files. Three are
fully delivered (accounting: SRC-014, inventory: SRC-015, manufacturing:
SRC-016). Two remain incomplete due to GitHub API rate limiting:
- `oca/v17/hr/README.md` — commit SHA `f4e0c5e1` recorded; module list
  pending. See `oca/v17/hr/README.md` for retrieval command.
- `oca/v17/project/README.md` — commit SHA `5dd0fcab` recorded; module
  list pending. See `oca/v17/project/README.md` for retrieval command.

These two deliverables are formally deferred to Phase 2.1. A new IMP entry
(IMP-015) must be created when the retrieval is completed. The current
INDEX.md status for both is `REGISTERED` (commit SHA recorded; content
not yet retrieved). This is consistent with the ACQUISITION_PLAN §5
seven-state schema.

This amendment does not change the DEC-023 scope boundary — both domains
remain in-scope. It only records that the Phase 2 branch delivers 3/5 OCA
indexes with 2 deferred due to an external constraint.

**Resolution 2026-12-04:** OCA HR and Project were subsequently delivered
within Phase 2 on the same branch. `oca/v17/hr/README.md` and
`oca/v17/project/README.md` are now marked RETRIEVED with commit SHAs pinned
(SRC-017: `f4e0c5e1`, SRC-018: `5dd0fcab`). The Phase 2.1 deferral is
**VOID**. IMP-015 is not required; completion is recorded in IMP-014
§Outstanding Issues. DEC-023 Deliverable #3 is complete (5/5).

**Amendment 2026-12-04 — Official-docs domain coverage (Deliverable #1):**
DEC-023 Deliverable #1 specifies "RST source files for all 16 domains." Of
the 16 OAIS domains, 14 upstream documentation paths exist in
`odoo/documentation 17.0` and are fully retrieved (79 RST files). Two domains
have no dedicated upstream RST path:
- **HR** (no assigned OAIS domain number) — Odoo 17 Community HR functional docs are embedded in
  application-specific pages without a discrete developer-reference RST path.
- **Domain 16 — Cross-Module Integration** — by definition has no discrete
  upstream path; it is derived from other domains.
These two domains are deferred to Phase 3 (source verification and
intelligence population). `DOWNLOAD_FAILURES.md` documents the gap.

**Amendment 2026-12-04 — OCA module description provenance:**
DEC-023 Deliverable #3 specifies "a summary from each module's README.md
and `__manifest__.py`." Due to GitHub API rate limiting and time constraints
during Phase 2, all five OCA domain indexes were acquired from GitHub
directory listings (`gh api repos/OCA/{repo}/contents`) rather than from
individual module `README.md` or `__manifest__.py` files. Module descriptions
in `oca/v17/*/README.md` are therefore inferred from directory names, not
extracted from official module documentation. Each OCA README carries a
`## Notes` disclosure. Full manifest-sourced descriptions are deferred to
Phase 3 (OCA module assessments).

**Amendment 2026-12-06 — ACQUISITION_PLAN.md frontmatter field rename:**
During Phase 2 execution, the OAIS file frontmatter schema field was renamed
from `oais:retrieved:` to `oais:date:` in `ACQUISITION_PLAN.md` (line 106) to
better reflect that the field records the retrieval/last-updated date rather than
a boolean flag. All new files created in Phase 2 use `oais:date:`. The change is
additive and backward-compatible; existing files are unaffected.

### Related Entries
DEC-013 (OAIS established), DEC-014 (governance infrastructure), IMP-009 (Phase 1 delivery)

---

## DEC-022
**Date:** 2026-12-02
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Human Sponsor / Claude Sonnet 4.6
**Work Item:** DEC-021 (governing retroactive exception)
**PR Reference:** feat/agent-framework-migration

### Title
Adopt project-level governance enforcement hook as a fallback layer for machines where the user-level governance gateway is not installed.

### Context
The Software Factory governance gateway is installed at the user level on the sponsor's development machine. If this repository is cloned on a machine where the gateway is absent, the governance write-block would not activate. The migration batch (DEC-015 through DEC-020) introduced `.claude/settings.json` and `.claude/hooks/gov_bootstrap.sh` as a project-level fallback: when the user-level gateway is absent, the project-level hook blocks all write operations and displays installation instructions.

### Decision
Formally adopt `.claude/hooks/gov_bootstrap.sh` and `.claude/settings.json` as registered governance infrastructure for this repository (REG-010). The hook implements two-layer guard logic: (1) if the user-level governance gateway is detected, the hook exits quietly — the user-level layer handles enforcement; (2) if the gateway is absent, all writes are blocked and the contributor is directed to install the governance gateway.

**Security notes (per G3 conditions C-004 and C-005):**
- **Environment variable path override (lines 5–6):** The `GOV_HOME` variable allows governance gateway installation at a non-default path. This is an intentional design provision for non-standard installations. No production concern on this solo-developer repository. Risk accepted by sponsor.
- **Case-pattern allowlist breadth / write-via-chaining (line 18):** Read-only command patterns use infix matching (e.g., `*install.sh*`), which is broader than strict anchored matching. A command string containing an allowed infix pattern followed by a chained operator and a write command (e.g., `ls; rm -rf /`) would match and pass the hook's block. Write-via-chaining is therefore an accepted risk. The project-level hook is a defence-in-depth fallback; the user-level governance gateway is the primary enforcement layer and applies independent checking. Pattern tightening is deferred to Phase 4 security hardening. Risk accepted by sponsor.

### Deliverables Produced
1. `.claude/hooks/gov_bootstrap.sh` — project-level fallback enforcement hook
2. `.claude/settings.json` — project-level Claude Code hook configuration

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| User-level hook only | Does not protect the repository if cloned on an ungoverned machine |
| README instruction only | Passive; a contributor can proceed without reading it |

### Consequences
- Any machine cloning this repository without the governance gateway will be blocked from making writes in Claude Code sessions.
- Two accepted security risks are formally documented (see above) and will be revisited at Phase 4.

### Related Entries
DEC-021 (retroactive batch exception), DEC-014 (governance infrastructure onboarding)

---

## DEC-021

**Date:** 2026-12-02
**Type:** `GOVERNANCE_EXCEPTION`
**Status:** ACTIVE
**Made By:** Human Sponsor / Claude Sonnet 4.6
**PR Reference:** feat/agent-framework-migration

### Title
Migration batch (DEC-015 through DEC-020, 82 files, original commit 2026-11-11) is retroactively governed under a one-time exception, analogous to DEC-007.

### Context
Between 2026-06-25 and 2026-06-26, the sponsor produced a substantial body of work: AOP-013 Execution Authority Framework, AOP-014 Development Environment Trust Profile, AOP-015 Governance Approval Register Standard, the Autonomous Agent Team standards library, associated templates, and onboarding updates. This work was committed locally on 2026-11-11 (commit `1716c9b`) before the governance gate was enforced on this machine. The commit was never pushed to `origin/main`.

When the OAIS Phase 1 work was merged (PR #6, 2026-11-25), it created a DEC number collision — the OAIS session independently assigned DEC-013 and DEC-014. The migration content has now been placed on a proper feature branch (`feat/agent-framework-migration`) with renumbered entries (DEC-013→015 through DEC-018→020) and is passing through the full governance gate for the first time.

This situation is structurally analogous to DEC-007 (the bootstrap paradox): the work pre-dates the enforcement mechanism that now governs it.

### Decision
The migration batch (original commit `1716c9b`, 2026-11-11, covering DEC-015 through DEC-020, 82 files) is granted a one-time retroactive governance exception. The exception covers the following enhancements only: AOP-013, AOP-014, AOP-015, Autonomous Agent Team standards library. No further content may be introduced under this exception. All subsequent changes must go through the full governance standard from inception.

This exception does not set a precedent for future ungoverned work. Any future migration of ungoverned content requires a fresh exception decision logged before the PR is opened.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Discard the migration content | Loss of substantial, high-quality governance work (AOP-013 through AOP-015) with no compensating benefit |
| Force-merge to main without governance review | Contravenes the gate established to prevent exactly this pattern |
| Split into 6 separate governed work items retroactively | Artificial overhead; the work was produced as a coherent batch; splitting adds no governance value |

### Consequences
- All 82 files and 6 decisions in the migration batch are now under governance and traceable.
- The process gap identified by G3 (E1) is closed. No retroactive exception remains open after this PR merges.
- Future development on AOP-013 (Phase C), AOP-014, and AOP-015 proceeds under full governance.

### Related Entries
DEC-007 (bootstrap exception precedent), DEC-015 through DEC-020, DEC-022 (enforcement hook decision)

---

## DEC-020

**Date:** 2026-06-26
**Type:** `GOVERNANCE_STANDARD`
**Status:** ACTIVE
**Made By:** A1 Master Orchestrator — Human Sponsor ratified
**Enhancement Ref:** AOP-015
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)

### Title
AOP-015 Governance Approval Register Standard — new mandatory Software Factory governance artifact providing single executive view of all decisions, grouped by business department.

### Context
Governance decisions are distributed across DECISION_LOG.md, IMPLEMENTATION_HISTORY.md, GOVERNANCE_GATE_REPORT.md, Work Package Exit Gate Reports, Governance Review Reports, and AOP-013 Authority Registers. This makes it difficult for the Sponsor or Executive Management to understand what decisions have been taken, why, which department they affect, and whether they remain active.

### Decision
Create and adopt the Governance Approval Register as a mandatory Software Factory governance standard. Every Software Factory product must contain `docs/governance/GOVERNANCE_APPROVAL_REGISTER.md`, initialised from `templates/GOVERNANCE_APPROVAL_REGISTER_TEMPLATE.md`. The register provides a single consolidated executive view grouped by department. Every Work Package Exit Gate must include "Update Governance Approval Register" as a mandatory acceptance criterion.

### Deliverables Produced
1. `templates/GOVERNANCE_APPROVAL_REGISTER_TEMPLATE.md` — blank reusable template
2. `governance/GOVERNANCE_STANDARD.md` — updated to include GAR as mandatory artifact (§3.2)
3. `onboarding/AI_ONBOARDING_STANDARD.md` — updated to include GAR in mandatory onboarding sequence (Step 7)
4. `onboarding/PROJECT_CONTINUITY_BRIEFING_TEMPLATE.md` — updated to reference GAR
5. `templates/PEF_WORK_PACKAGE_TEMPLATE.md` — updated to include GAR update as mandatory exit gate AC

### Consequences
- All new Software Factory projects automatically include the GAR in their repository scaffold
- No Work Package may close without updating the GAR
- AI agents must read the GAR during the mandatory onboarding sequence (Step 7)
- Executive Continuity Briefings must reference the GAR for decision history

### Related Entries
DEC-015 (AOP-013 authority framework), DEC-016 (AOP-013 adoption), DEC-019 (AOP-014 trust profile)

---

## DEC-019

**Date:** 2026-06-26
**Type:** `GOVERNANCE_POLICY`
**Status:** ACTIVE
**Made By:** Human Sponsor
**Decision Ref:** DEC-AOP014-001
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)

### Title
AOP-014 Development Environment Trust Profile — ADOPT — NADF ONLY. Level A whitelist deployed to `/nadf_erp/.claude/settings.json`.

### Context
AOP-014 (DEC-018) defined a three-level command classification framework. The Human Sponsor reviewed the framework and issued a conditional adoption decision: deploy Level A whitelist to NADF only, pending evidence from production usage before broader rollout.

### Decision
Adopt AOP-014 Level A whitelist for NADF development environment. Deploy to `/nadf_erp/.claude/settings.json`. Deployment record stored at `enhancements/AOP-014/07_DEPLOYMENT_RECORD_NADF.md`.

### Consequences
- NADF gains automatic approval for Level A (read-only, non-destructive) commands
- FamOil and WamaCare adoption deferred until NADF evidence is reviewed
- Trust profile subject to quarterly review

### Related Entries
DEC-018 (AOP-014 design), DEC-015 (AOP-013 framework)

---

## DEC-018

**Date:** 2026-06-25
**Type:** `ARCHITECTURE`
**Status:** DESIGN COMPLETE — AWAITING SPONSOR ADOPTION DECISION
**Made By:** A1 Master Orchestrator
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)

### Title
AOP-014 Development Environment Trust Profile — three-level command classification for Claude Code approval behaviour across all Software Factory pods.

### Context
AOP-013 Execution Authority Framework (DEC-015) introduced structured authority grants for AI agents. A parallel concern is the volume of approval prompts generated by Claude Code for routine shell commands. AOP-014 addresses this by classifying every command type as Level A (auto-approve), Level B (soft-approve with timeout), or Level C (always-confirm).

### Decision
Design and adopt the AOP-014 three-level classification. Deliverables stored under `enhancements/AOP-014/`. Adoption decision deferred to per-pod review (see DEC-019).

### Consequences
- Provides a standard framework for configuring Claude Code trust levels across all pods
- Level A commands approved without prompt; Level C always require human confirmation
- Each pod adopts via its own `.claude/settings.json`

### Related Entries
DEC-015 (AOP-013 framework), DEC-019 (AOP-014 NADF adoption)

---

## DEC-017

**Date:** 2026-06-25
**Type:** `GOVERNANCE_EXCEPTION`
**Status:** ACTIVE
**Made By:** A1 Master Orchestrator (compiled from G1/G2/G3 reviews)
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)

### Title
Phase B Governance Review: CONDITIONAL PASS — pilot suspended pending resolution of G3-CON-001 (Mode field in register template) and G3-CON-002 (A1 protocol acknowledgement).

### Context
Phase B Governance Review was conducted by G1, G2, and G3 as independent instances. G1 and G2 passed with minor conditions. G3 raised two blocking conditions: the Mode field in the register template was ambiguous, and the A1 protocol acknowledgement was missing. The consolidated verdict is CONDITIONAL PASS: pilot may not start until both conditions are resolved.

### Decision
Accept CONDITIONAL PASS. Resolve G3-CON-001 and G3-CON-002 before pilot activation. Remediation report stored at `enhancements/AOP-013/phase-b/PHASE_B_REMEDIATION_REPORT.md`.

### Consequences
- Pilot start date deferred until conditions resolved
- G3 verification required after remediation
- Phase B consolidated decision stored at `enhancements/AOP-013/phase-b/PHASE_B_CONSOLIDATED_DECISION.md`

### Related Entries
DEC-016 (AOP-013 conditional adoption), DEC-015 (AOP-013 architecture)

---

## DEC-016

**Date:** 2026-06-25
**Type:** `GOVERNANCE_EXCEPTION`
**Status:** ACTIVE
**Made By:** Human Sponsor
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)

### Title
AOP-013 approved ADOPT WITH CONDITIONS — advisory-mode pilot on NADF WP-03/WP-04; no core modification; no delivery modification; portfolio rollout suspended until exit criteria met.

### Context
Following review of the AOP-013 Adoption Recommendation (document 12), the Human Sponsor issued a conditional adoption decision. The conditions modify the original Phase C pilot plan (which targeted WP-02) and add a critical safety constraint: all Execution Authority decisions during the pilot are advisory and non-binding. This allows the framework to be validated without risking delivery delays if the framework produces incorrect decisions.

### Decision
Proceed with AOP-013 Phase B (Governance Review) and Phase C (Pilot) under five binding conditions:

1. No Agent OS core modification during pilot
2. No NADF delivery modification
3. Advisory mode only — authority decisions are non-binding until Pilot Graduation
4. Pilot window is WP-03 and WP-04 (not WP-02 as originally planned)
5. No portfolio rollout until exit criteria met and separate Sponsor activation issued

### Consequences
- Phase B Governance Review Package, Pilot Activation Package, Success Metrics Dashboard, Rollback Procedure, and Pilot Exit Criteria produced
- Pilot uses advisory mode — D2 continues v1.0 Human Sponsor approval; A1 issues advisory grants in parallel for validation
- Binding mode requires separate Sponsor decision after pilot GRADUATE outcome
- FamOil and WamaCare adoption remain suspended

### Related Entries
DEC-015 (AOP-013 architecture decision), IMP-010 (Phase A delivery)

---

## DEC-015

**Date:** 2026-06-25
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory Governance Authority / A1 Master Orchestrator
**PR Reference:** feat/agent-framework-migration (retroactively governed; originally committed 2026-11-11)

### Title
AOP-013 Execution Authority Framework approved for design phase — Agent OS v2.0 execution authority model replaces ad-hoc human approval of routine implementation tasks.

### Context
Agent OS v1.0 demonstrated governance-based delivery across NADF WP-01. Every execution action required Human Sponsor confirmation before D2 could proceed. This is correct for an initial pilot but creates a scalability bottleneck that prevents concurrent multi-project portfolio delivery (A1-NADF, A1-FamOil, A1-WamaCare operating simultaneously).

AOP-013 was initiated to formally replace Human Sponsor task-level approval with structured, governance-driven authority grants (EA-1 through EA-6). The Human Sponsor transitions from operational gatekeeper to strategic decision-maker.

### Decision
Proceed with AOP-013 Execution Authority Framework design. All 12 deliverables are complete and stored under `enhancements/AOP-013/`. Phase B (Governance Review) and Phase C (NADF Pilot on WP-02) are approved to proceed.

The framework introduces six authority classes (EA-1 Documentation through EA-6 Production). EA-1 through EA-5 can be granted by A1 after governance review. EA-6 is permanently reserved for the Human Sponsor.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Continue with v1.0 human approval model | Acceptable for one project; not acceptable for portfolio-scale delivery (three concurrent pods); Phase 5 and Phase 6 roadmap targets are unreachable |
| Remove governance reviews entirely; full autonomy | Governance rigour is a non-negotiable principle; removing reviews would bypass risk controls and audit trail requirements |
| Partial adoption (EA-1/EA-2 only) | Insufficient to remove the bottleneck; EA-3/EA-4 module installation and configuration are the most common bottleneck tasks |

### Consequences
- Agent OS v1.0 continues as-is until Phase B governance review completes
- NADF WP-02 is designated as the pilot work package for Phase C
- All twelve deliverables are committed to `enhancements/AOP-013/`
- ACTIVE_AGENT_CONFIGURATION.md will be incremented to v2.0 after Phase B/C complete
- Human Sponsor involvement reduced to: phase gates, scope changes, EA-6, escalation triggers

### Related Entries
DEC-001 (governance as standalone repo), DEC-002 (four-layer model)

---

## DEC-013

**Date:** 2026-11-25
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Human Sponsor (Aliyu Umaru) — A1 Architecture Governor
**PR Reference:** feat/oais-knowledge-base

### Title
Establish the Odoo Architecture Intelligence System (OAIS) as a permanent, shared knowledge capability within the Software Factory governance repository, serving all Software Factory projects.

### Context
The Software Factory Architecture Governor (G1) and all project development agents currently have no structured, version-controlled, evidence-based technical knowledge base for Odoo. Architecture decisions are made from AI training data alone — which may be stale, edition-mixed, or unverified against official sources or actual Odoo behaviour. This creates risk of incorrect guidance, undetected native-capability gaps, unsuitable OCA module adoption, and security oversights. The only Odoo reference currently in the governance repository is `Autonomous-agent-Team/platform-profiles/23_PLATFORM_PROFILE_ODOO17_COMMUNITY.md` (8 lines).

### Decision
Establish `odoo-architecture-intelligence/` as a permanent top-level directory in this governance repository. It is a shared architecture intelligence capability — not a project-specific artefact — and belongs in the governance layer because it serves all Software Factory pods equally. The OAIS distinguishes authoritative sources (official docs, source-code references) from AI-generated intelligence, architecture recommendations, and verified findings. All content carries explicit verification status. The G1 Architecture Governor is the primary consumer; all project agents are secondary consumers. The OAIS does not override the platform profile or any governance standard.

### Alternatives Considered
1. **Separate dedicated repository** — rejected: adds cross-repo dependency, requires separate governance onboarding, and is harder for agents to discover during onboarding.
2. **Per-project knowledge bases** — rejected: duplicates effort, risks divergence, and prevents factory-wide learning.
3. **No structured knowledge base; rely on AI training data** — rejected: training data is stale, edition-mixed, and unverified; this is the current risk being addressed.

### Consequences
- `odoo-architecture-intelligence/` becomes a permanent section of this repository and must be maintained across Odoo versions.
- Future work packages for knowledge acquisition (Odoo 17 official docs, OCA assessments) will reference this DEC-013.
- The `code_paths` in `.governance.json` includes `odoo-architecture-intelligence/` and all other authoritative directories (corrected from `gov onboard` defaults in the fix commit — see DEC-014).
- All future architecture decisions in any pod that cite OAIS sources must reference the OAIS file and its SOURCE_REGISTER entry.
- Content labelled AI-generated intelligence must not be presented as official documentation.

### Related Entries
DEC-001 (governance as a standalone repository), DEC-012 (required approvals = 0, solo mode), DEC-014 (repo onboarding infrastructure scope)

---

## DEC-014

**Date:** 2026-11-25
**Type:** `INFRASTRUCTURE`
**Status:** ACTIVE
**Made By:** Human Sponsor (Aliyu Umaru) — A1 Architecture Governor
**PR Reference:** feat/oais-knowledge-base

### Title
Governance infrastructure onboarding for software-factory-governance: `.governance.json`, `AGENTS.md`, and `governance.yml` CI stub added as part of DEC-013 delivery.

### Context
When executing DEC-013 (OAIS establishment), the `gov onboard --pod SF-GOV` command was run to register the software-factory-governance repository in the `gov` tooling system. This created three infrastructure artefacts not explicitly listed in DEC-013: `.governance.json`, `AGENTS.md`, and `.github/workflows/governance.yml`. G1 raised this as an E1 (Scope Increase) finding. This decision entry documents those artefacts as deliberate and authorised infrastructure gap closures in the same delivery.

### Decision
Accept the three `gov onboard` artefacts as authorised additions to the DEC-013 delivery scope:

1. **`.governance.json`** — registers the governance repo itself with the SF-GOV pod; defines `code_paths`, `briefing_docs`, `required_doc_updates`, and `spec_sources`. The auto-generated `code_paths` (`custom_addons/`, `addons/`, `src/`) were incorrect; the corrected paths cover 10 authoritative paths (governance/, principles/, templates/, onboarding/, operations/, docs/, roadmaps/, Autonomous-agent-Team/, odoo-architecture-intelligence/, .github/workflows/).
2. **`AGENTS.md`** — standard agent instructions required by the `gov` tooling for all tools working in this repository. Equivalent to what every other governed repository has.
3. **`.github/workflows/governance.yml`** — CI stub that reserves the `governance / gate` check name for future activation. Full G1/G2/G3 CI enforcement (`governance-gate.yml` reusable workflow) is deferred to Phase 4 of the roadmap (CI Enforcement and Automated Governance Checks). The stub passes without blocking PRs.

### Alternatives Considered
1. **Revert the three artefacts and address in a separate PR** — rejected: they are tightly coupled to DEC-013; reverting would leave the governance repo unregistered with the `gov` system, making future `gov start` impossible.
2. **Document only in DEC-013** — rejected: G1 correctly identified that these artefacts are outside the original DEC-013 scope statement; a separate entry is cleaner for auditability.

### Consequences
- The software-factory-governance repo is now registered with the `gov` tooling (pod: SF-GOV).
- Future sessions in this repo will have an active work item requirement before code-path writes.
- `governance-gate.yml` is a Phase 4 deliverable; `governance.yml` stub currently fails (the referenced reusable workflow does not yet exist) but does not block PRs because `required_status_checks` is not yet active (see IMP-007). Do not activate `required_status_checks` until `governance-gate.yml` is implemented.
- The `code_paths` correction was applied in the fix commit on the same branch; the corrected paths are canonical.

### Related Entries
DEC-013 (OAIS establishment), DEC-012 (governance repo baseline)

---

## DEC-012

**Date:** 2026-05-29
**Type:** `TRADE_OFF`
**Status:** ACTIVE
**Made By:** Software Factory lead
**PR Reference:** PR #1 (pre-merge configuration change)

### Title
Required approving review count set to 0 — solo development mode, deviation from the recommended baseline of 1.

### Context
`governance/GITHUB_RULESET_BASELINE.md` §4.1 recommends `required_approving_review_count: 1`
as the minimum viable review gate. When ruleset `software-factory-governance-v1` was first
applied the count was set to 1. Before PR #1 could be merged, the count was changed to 0
because the repository has a single developer with no available reviewer, and
`bypass_actors` is empty (`current_user_can_bypass: never`) — meaning there is no
alternative path to merge.

### Decision
Set `required_approving_review_count: 0` for the governance repository.

Rationale: requiring 1 approval on a solo-developer repository with no bypass path
creates a permanent deadlock. The compensating controls that remain active provide
meaningful enforcement without peer review:

- PR is still required before any merge — no direct push to main.
- CI must pass (doc-lint, secret-scan, governance-validate) — though not yet *required* in the ruleset (see IMP-007 open item).
- Stale review dismissal is still active.
- Conversation resolution is still required.
- Squash-only merge and linear history are enforced.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Keep count at 1, add self as bypass actor | Bypass actors can push directly to main without a PR; removes the PR gate entirely for the bypass actor, which is worse than 0-approval PRs |
| Keep count at 1, add a second collaborator | No second collaborator available; deferring all merges until one is added would halt all governance work indefinitely |
| Keep count at 1, use GitHub's "allow force push" as a workaround | Force push is blocked by the `non_fast_forward` rule; this workaround would require weakening a security control to fix a process constraint |

### Consequences
All PRs to this repository can be self-merged by the repository owner without peer review.
The governance process (PR template + GIA + CI checks) remains mandatory and provides
documentation and audit value even without a second reviewer.

When a second developer joins, `required_approving_review_count` must be restored to 1
and this entry's status updated to `SUPERSEDED`.

### Related Entries
DEC-011 (ruleset activation), IMP-007 (CI workflow deployment)

---

## DEC-011

**Date:** 2026-05-29
**Type:** `OPERATIONAL`
**Status:** ACTIVE
**Made By:** Software Factory lead
**PR Reference:** Applied directly to GitHub repository settings (pre-PR-enforcement)

### Title
GitHub Ruleset `software-factory-governance-v1` applied — branch protection and PR enforcement activated on the default branch.

### Context
`governance/GITHUB_RULESET_BASELINE.md` documented the recommended baseline configuration
and identified that the governance repository had no branch protection (Critical gap).
The ruleset was applied to activate enforced governance, transitioning from a state where
standards were documented but unenforceable to one where violations are blocked at the
platform level.

The ruleset was created at 2026-05-29T20:03:45+01:00 and last updated
2026-05-29T20:31:08+01:00. Ruleset ID: 17043434.

### Decision
Apply GitHub Ruleset `software-factory-governance-v1` to the default branch (`~DEFAULT_BRANCH`)
with the following active rules:

**Branch targeting:**
- Condition: `~DEFAULT_BRANCH` — automatically tracks the default branch regardless of name

**Pull request enforcement:**
- PR required before any merge to main — direct push blocked
- `required_approving_review_count`: 0 (see DEC-012 for the deviation rationale)
- `dismiss_stale_reviews_on_push`: true — approval is invalidated if new commits are pushed
- `required_review_thread_resolution`: true — all review comments must be resolved before merge
- `allowed_merge_methods`: `["squash"]` — squash-only enforced at the platform level

**History integrity:**
- `required_linear_history`: true — merge commits are blocked; history is always linear
- `non_fast_forward`: blocks force push — published history cannot be rewritten

**Branch safety:**
- `deletion`: branch deletion blocked — `main` cannot be deleted

**Bypass policy:**
- `bypass_actors`: empty — no actor, including the repository owner, can bypass these rules
- `current_user_can_bypass`: `never`

**Security layer (repository-level, separate from ruleset):**
- `secret_scanning`: enabled — detects committed secrets retroactively
- `secret_scanning_push_protection`: enabled — blocks pushes containing known secret patterns before they enter history
- `dependabot_security_updates`: disabled (documentation-only repository; no dependency manifest)

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Classic branch protection rules | Rulesets are versioned, auditable, and offer `EVALUATE` mode; preferred over legacy branch protection per `governance/GITHUB_RULESET_BASELINE.md` §4.2 |
| Apply protection after Phase 4 CI is set up | Delaying protection leaves the main branch unguarded during active governance work; protection and CI should be active simultaneously |
| Allow admin bypass | Creating a bypass path undermines the integrity of the protection; governance exceptions should go through the PR process with the exception logged, not through bypassing the gate entirely |

### Consequences
All changes to the governance repository must flow through a PR. The first such PR
(PR #1, commit `6eddf5fdaf748514d8380c28bc691237848097d4`) successfully used the full PR
template and passed all CI checks, confirming the mechanism works end-to-end.

CI status checks run on every PR but are not yet *required* to pass before merge — this
is the remaining gap to full Level 3 governance maturity. Adding `required_status_checks`
to the ruleset closes this gap (see IMP-007).

When CI status checks are added as required to the ruleset, a new decision log entry
(`OPERATIONAL` type) must be created to record the updated rule set and the check names.

### Related Entries
DEC-012 (required approvals set to 0), IMP-007 (CI workflow deployment and merge)

---

## DEC-010

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (adoption strategy session)
**PR Reference:** Adoption strategy commit 005579b

### Title
FamOil git repository root is `/Users/mac/odoo17`; only `custom_addons/`, `docs/`, `scripts/`, and governance root files are committed — Odoo core source and venv are excluded.

### Context
FamOil has no git repository (Known Issue #7). When initialising one, the repository
boundary must be decided before the first `git add`. `/Users/mac/odoo17` contains:
- `odoo/odoo/` — the full Odoo 17 Community source (~200k files, ~1.5 GB)
- `odoo/venv/` — the Python virtual environment (~500 MB)
- `custom_addons/` — two custom modules (project code, ~50 files)
- `docs/` — project documentation
- `scripts/` — four operational scripts
- `odoo.conf` — runtime configuration containing database passwords

Getting this wrong on the first commit is not easily reversible — rewriting git history
with `git filter-branch` or `git-filter-repo` is destructive and disruptive.

### Decision
- **Repository root:** `/Users/mac/odoo17`
- **Committed:** `custom_addons/`, `docs/famoil_erp_template/`, `scripts/`, and all
  governance root files (`CLAUDE.md`, `README.md`, `DECISION_LOG.md`, etc.)
- **Excluded via `.gitignore`:**
  - `odoo/odoo/` — Odoo core source (installed dependency, not project code; version
    pinned in deployment notes, not in git)
  - `odoo/venv/` — Python venv (~500 MB; never committed)
  - `odoo.conf` — contains database password; never committed
  - `~/Library/Application Support/Odoo/filestore/Famoil/` — binary attachment store;
    backed up separately, not version-controlled
  - `__pycache__/`, `*.pyc` — compiled Python artefacts

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Use `custom_addons/` as the git root, not `/Users/mac/odoo17` | Would require a second directory for governance root files and docs; splits the project across two dirs or forces a sub-directory structure that complicates AI agent orientation |
| Commit the Odoo core source alongside custom code | Bloats the repo to GB scale; obscures project code in noise; makes `git diff` and `git log` unusable for project-level review; Odoo source is an upstream dependency, not project code |
| Track `odoo.conf` with secrets redacted | Partial redaction is error-prone and frequently incomplete; env var injection is the correct pattern and requires no version-controlled config file |

### Consequences
- Odoo version is not tracked in git; it must be recorded in `IMPLEMENTATION_HISTORY.md`
  and `README.md` as a configuration note (`17.0.1.3 Community`).
- The `.gitignore` for FamOil must explicitly exclude Odoo-specific paths in addition to
  the standard governance `.gitignore` exclusions.
- Any developer or AI agent setting up FamOil must install Odoo 17 separately; the repo
  does not self-contain the runtime.

### Related Entries
DEC-009 (FamOil as pilot), IMP-005 (FamOil readiness assessment)

---

## DEC-009

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (adoption strategy session)
**PR Reference:** Adoption strategy commit 005579b

### Title
FamOil ERP is selected as the Phase 2 governance adoption pilot ahead of WamaCare and NADF ERP.

### Context
Phase 2 requires one project to serve as the pilot for governance adoption — proving the
four-wave process, validating the `.github/PULL_REQUEST_TEMPLATE.md` in real use, and
producing the first `DECISION_LOG.md` migration from a pre-governance format. Three active
projects were eligible: FamOil ERP, WamaCare, and NADF ERP.

### Decision
FamOil ERP is the Phase 2 pilot.

Rationale:
1. **Highest commercial urgency.** Phase 3 commercialisation framework is complete (8.5/10
   readiness). The next step is first client deployment (groundnut oil mill). Governance
   must be in place before client-facing work begins.
2. **Most complex existing custom code.** Two custom modules (`stock_crude_oil_tank_restriction`,
   `mrp_component_availability_check`) and four scripts represent the hardest migration case.
   A pilot that succeeds on the hardest case validates the playbook for simpler projects.
3. **Pre-existing decision log to migrate.** FamOil has DEC-001 to DEC-010 in its own
   non-standard format. Migrating them exercises the most demanding part of Wave 2 and
   surfaces any gaps in the migration procedure.
4. **No git repository.** Initialising git for FamOil exercises Wave 1 (the highest-risk
   wave) end-to-end, producing a reusable `.gitignore` pattern for all subsequent Odoo
   projects.
5. **WamaCare is isolated.** The WamaCare project is explicitly kept isolated from FamOil
   (different port, different DB). Piloting on FamOil does not risk WamaCare contamination.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| WamaCare as pilot | DB restore is pending; unstable baseline makes it a poor pilot; isolation rules make cross-referencing risky |
| NADF ERP as pilot | Not yet started as an Odoo deployment; no existing code or docs to validate migration procedures against |
| Both FamOil and WamaCare simultaneously | Parallel adoption with no proven playbook creates double the risk; serial adoption (FamOil first, WamaCare second) validates the process before the second project is touched |

### Consequences
- WamaCare adoption begins only after FamOil reaches Wave 4 (first governed PR).
- NADF ERP is a greenfield adoption — it will use the validated playbook from FamOil without a migration phase.
- The FamOil `.gitignore` becomes the reference template for all future Odoo project `.gitignore` files.

### Related Entries
DEC-010 (FamOil git boundary), IMP-005 (FamOil readiness assessment)

---

## DEC-008

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a (initial bootstrap), self-compliance fix PR

### Title
Root-level ROADMAP.md required by the governance standard; detailed roadmap may reside in `roadmaps/` subdirectory for governance-layer repositories.

### Context
`GOVERNANCE_STANDARD.md` §3.1 lists `ROADMAP.md` as a mandatory root-level file for all governed repositories. During bootstrap, the governance repo's roadmap was placed at `roadmaps/SOFTWARE_FACTORY_ROADMAP.md` because the `roadmaps/` directory was designed to hold multi-layer roadmaps. This created a self-compliance gap discovered in the Governance Maturity Review (2026-05-29).

### Decision
Add a root `ROADMAP.md` that provides the current phase summary and delegates to `roadmaps/SOFTWARE_FACTORY_ROADMAP.md` for the full multi-phase detail. Amend `GOVERNANCE_STANDARD.md` §3.1 with a note that governance-layer repositories satisfying the root `ROADMAP.md` requirement via a summary-and-delegate pattern are compliant. Project repositories that have only one roadmap must keep it at `ROADMAP.md`.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Move full roadmap to root ROADMAP.md, delete `roadmaps/` | `roadmaps/` is designed to hold multiple roadmap files as the factory matures; eliminating it removes that extensibility |
| Amend the standard to remove the root ROADMAP.md requirement entirely | The standard exists for good reasons across all project repos; creating a blanket exemption weakens it |

### Consequences
Governance repo now has both a root `ROADMAP.md` (summary) and `roadmaps/SOFTWARE_FACTORY_ROADMAP.md` (full detail). All other governed repositories use only root `ROADMAP.md`. The distinction is documented in `GOVERNANCE_STANDARD.md`.

### Related Entries
DEC-001 (governance as standalone repo), IMP-003 (self-compliance fixes)

---

## DEC-007

**Date:** 2026-05-29
**Type:** `GOVERNANCE_EXCEPTION`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Self-compliance fix PR

### Title
Bootstrap commit (58ceb8a) pre-dates the governance standard and is exempt from its own PR and decision log requirements.

### Context
The initial bootstrap commit that created all 33 governance files was a direct commit to `main` with no PR, no GIA, and no prior `DECISION_LOG.md` to log into. This is a structural bootstrapping paradox: governance documents must exist before governance can be enforced, but the governance documents themselves cannot be created under the governance they define.

### Decision
The bootstrap commit (58ceb8a, 2026-05-29) is granted a permanent governance exception for the direct-commit-to-main rule and the absent PR template. All subsequent commits to this repository must follow the full governance standard. The bootstrap decisions are back-logged into this `DECISION_LOG.md` as part of the self-compliance fix.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Retroactively squash and re-create bootstrap as a PR | Git history rewrite provides no value; the bootstrapping paradox is a known category of governance exception |
| Leave undocumented | Violates the principle that governance exceptions must be logged |

### Consequences
The governance repo's git history will always show one direct commit to main (the bootstrap). All subsequent changes go through PRs. This is explicitly logged and does not set a precedent for other repositories.

### Related Entries
DEC-001, IMP-001

---

## DEC-006

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a

### Title
Governance standards and operational procedures are separated into `governance/` and `operations/` directories with a principle-vs-procedure distinction.

### Context
Backup/recovery, change management, release tagging, and restore procedures can be documented either as binding governance requirements (what must happen) or as operational step-by-step procedures (how to make it happen). Mixing both in one file creates documents that are too long for a governance reviewer and too abstract for an operations engineer.

### Decision
Establish two distinct directories: `governance/` for binding standards (the "what and why") and `operations/` for operational procedures (the "how"). Governance standards reference the corresponding operations standard for procedural detail. Operations standards reference the governance standard for the binding requirement.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Single `standards/` directory with all documents | Creates bloated documents that mix audience and purpose; makes it harder to find the document a specific reader needs |
| Embed procedures directly in governance standards | Governance reviewers do not need bash scripts; operations engineers do not need re-reading policy rationale |

### Consequences
Every backed-up domain (backup, change management) has two documents: one in `governance/` and one in `operations/`. Readers must know which one to read first. Cross-references in each file mitigate this. Any new operational domain requires coordinated creation in both directories.

### Related Entries
DEC-001

---

## DEC-005

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a

### Title
"A backup is only trusted after a successful restore" is adopted as a non-negotiable governance principle, not a best-practice recommendation.

### Context
Backup systems are frequently set up, never tested, and discovered to be non-functional only when a restore is attempted in a real incident. Financial and personal data in ERP systems (FamOil, WamaCare) make this failure mode unacceptable. A recommendation-level backup testing requirement is routinely skipped; a governance-level requirement is enforceable.

### Decision
The restore verification requirement is elevated to a binding governance principle stated as the first line of `governance/BACKUP_RECOVERY_STANDARD.md`. Projects that do not have a recorded, successful restore drill do not have a functioning backup system. This is enforced via the Governance Impact Analysis (Dimension 8) and the `IMPLEMENTATION_HISTORY.md` restore event log.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Treat restore testing as a best-practice recommendation | Recommendations are skipped; the entire motivation for governance is that important things need teeth, not suggestions |
| Require restore drills only for production, not staging | Staging drift from production is one of the most common sources of failed production restores; staging drills are required on a longer cadence |

### Consequences
Projects must conduct and record restore drills on a defined schedule. A project that cannot produce a recent drill record fails the governance audit. This creates operational overhead that is deliberate and necessary.

### Related Entries
IMP-001

---

## DEC-004

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a

### Title
Repository memory (committed documents) is designated as the highest-authority source of truth, above code, comments, verbal instructions, and AI context memory.

### Context
Software Factory projects are heavily AI-assisted. AI agents (Claude) begin each session with no memory of prior sessions. Without a clear authority hierarchy, an AI agent may act on stale context, overridden verbal instructions, or misremembered decisions — leading to contradicted decisions, duplicate modules, and governance defects.

### Decision
The authority hierarchy is: (1) committed repository documents, (2) actual code, (3) inline comments, (4) current-session verbal instructions, (5) AI context memory. This hierarchy is codified in `principles/REPOSITORY_MEMORY_PRINCIPLES.md` and enforced via `CLAUDE.md`. AI agents must read repository memory documents before acting, regardless of what they believe they know from prior context.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Treat AI context memory as equivalent to repository documents | AI memory is unreliable across sessions, unverifiable, and unauditable; it cannot serve as ground truth |
| Treat verbal session instructions as highest authority | Verbal instructions are ephemeral and unrecorded; elevating them above committed documents would undermine the entire decision log concept |

### Consequences
AI agents are required to read governance documents at session start before taking any action. This adds latency to AI sessions but prevents contradictions with prior decisions. Users cannot verbally override committed governance decisions without creating a new log entry.

### Related Entries
DEC-001, IMP-001

---

## DEC-003

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a

### Title
A 10-dimension Governance Impact Analysis (GIA) is required for every PR, with no exempt PR types.

### Context
PR reviews in software projects routinely miss non-code impacts: documentation becomes stale, modules go unregistered, architectural decisions go unlogged, and rollback plans are absent. These omissions compound over time into governance debt that makes projects unmaintainable. A structured checklist forces explicit consideration of each impact dimension.

### Decision
Define 10 dimensions that every PR must address: code impact, documentation impact, decision log impact, roadmap impact, registry impact, onboarding impact, security impact, backup/recovery impact, rollback impact, and testing evidence. No PR type is exempt. "Not impacted — [reason]" is a valid answer for any dimension. The full definition is in `docs/GOVERNANCE_IMPACT_ANALYSIS.md`.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Exempt `docs` and `chore` PRs from the full GIA | Any change can have security, rollback, or registry implications; a blanket exemption creates a bypass route that will be misused |
| Fewer dimensions (e.g., 5) | Fewer dimensions lose coverage of the most commonly missed impacts (registry, onboarding, backup); the 10 were chosen to map to specific failure patterns, not for completeness theatre |
| Optional GIA at reviewer discretion | Optional compliance is not compliance |

### Consequences
Every PR requires a completed 10-dimension GIA. For trivial documentation changes, most dimensions will be "not impacted." The overhead is low for simple changes and meaningful for complex ones. Compliance fatigue is a known risk; the governance maturity review (2026-05-29) flagged this and recommended a lightweight fast-path for pure `docs` PRs as a future refinement.

### Related Entries
DEC-001

---

## DEC-002

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a

### Title
A four-layer model (Software Factory / Platform / Industry Template / Client Deployment) is adopted as the canonical architectural separation model for all Software Factory projects.

### Context
Without a defined layering model, shared code accumulates in client projects (because it is convenient), cross-project reuse never happens (because there is no shared layer to put it in), and governance cannot define clear boundaries for what belongs where. As the number of projects grows from 2 to 6+, this becomes unmanageable.

### Decision
Adopt the four-layer model: Layer 1 (governance, this repo), Layer 2 (shared platform, future repo), Layer 3 (industry templates, future repos), Layer 4 (client deployments). Each layer has defined ownership, boundary rules, and cross-layer dependency direction (dependencies flow downward only). The full definition is in `docs/PROJECT_LAYERING_MODEL.md`.

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Two layers only (governance + projects) | Insufficient separation once 3+ projects share common infrastructure; would require duplicating shared modules across projects |
| Three layers (governance + platform + projects) | Drops the industry template layer; vertical-specific patterns (oil & gas, NGO) would have nowhere to live between platform and client, forcing either duplication or over-genericization |
| Five or more layers | Excessive for the current scale; adds governance overhead without proportionate benefit at this stage |

### Consequences
Layers 2 and 3 do not yet have repositories. Until they are created, all projects operate as Layer 4 directly inheriting from Layer 1. This is explicitly documented as the current state in `docs/PROJECT_LAYERING_MODEL.md` §5. Creating Layer 2 and Layer 3 repositories is a Phase 6 roadmap item.

### Related Entries
DEC-001, IMP-001

---

## DEC-001

**Date:** 2026-05-29
**Type:** `ARCHITECTURE`
**Status:** ACTIVE
**Made By:** Software Factory lead / Claude Sonnet 4.6 (bootstrap session)
**PR Reference:** Commit 58ceb8a

### Title
The Software Factory governance is housed in a dedicated standalone repository, not embedded in any project or platform repository.

### Context
Governance standards need to be accessible to all projects without any single project having ownership of them. Embedding governance in the FamOil repo (for example) would make FamOil the de facto owner, create a circular dependency when governing FamOil itself, and require all other projects to reference across repository boundaries to a project repo they do not otherwise depend on.

### Decision
Create `software-factory-governance` as a standalone, project-agnostic repository. It is not a code repository — it contains only governance documents, standards, templates, and operational procedures. All governed projects reference it as the governance source of truth. It has its own versioning (`CHANGELOG.md`) and follows its own governance standards (self-applicable).

### Alternatives Considered

| Alternative | Reason Rejected |
|-------------|----------------|
| Embed governance in a shared monorepo alongside all projects | Creates a single point of failure and entangles governance changes with project changes in the same commit history |
| Embed governance in the platform repository (Layer 2) | Platform repository does not yet exist; governance is needed now; creates a dependency inversion where governance depends on a layer it should sit above |
| Distribute governance standards into each project repo | Each project would maintain its own copy of the standards; they would immediately diverge; there would be no single source of truth |

### Consequences
The governance repository must be explicitly referenced or cloned by anyone working on a governed project. AI agents operating in a project repository must know to read the governance `CLAUDE.md` from this repository before reading the project `CLAUDE.md`. This cross-repo dependency is managed via `CLAUDE.md` links and the AI onboarding standard.

### Related Entries
DEC-002, IMP-001
