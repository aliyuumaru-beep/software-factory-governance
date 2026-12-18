# SPEC-GOV-ENF-001 — Enforced Governance Gateway

**Status:** ACTIVE (pending sponsor merge). Implemented 2026-11-13 per the sponsor directive of the same day; G1–G3 review rounds 1–2 recorded in IMP-009.
**Owner:** Sponsor (Aliyu Umaru)
**Decision:** DEC-013 (DEC-GOV-ENF-001), see `DECISION_LOG.md`

## 1. Problem

The Software Factory defines governance roles (A1, D1–D4, G1–G3), escalation
categories (E1–E6) and standards, but on 2026-11-12/13 an audit found that
**nothing enforced them**:

- G1/G2/G3 existed only as prompt text; past gate reports were written by the
  same agent that did the build ("Reviewer: A1 Master Orchestrator").
- Project hooks only loaded when Claude Code was started inside the project
  folder; a session started in `~` bypassed all of them.
- `main` branch protection required 0 approvals and no status checks, so a
  human or AI could merge without any review or test.
- A whole feature (NADF Facilities Management, PR #14) was built, pushed and
  applied to the live database without spec, review or governance records.

The sponsor directive: **every session on every Software Factory project — AI
or human, direct or AI-assisted — must be routed through the governance
gateways and must be forced to fire up the governance reviewers.**

## 2. Design principle

Enforcement is layered. Local layers give early, helpful feedback; the
server-side layer is the one that cannot be bypassed.

| Layer | Who it binds | Bypassable? | Mechanism |
|-------|--------------|-------------|-----------|
| L1 Claude Code user-level hooks | Every Claude Code session on this machine, whatever folder it starts in | Only by editing `~/.claude/settings.json` | `gov hook pre-tool / session-start / stop` |
| L2 Project bootstrap hooks | Claude Code on a machine where L1 is not installed | Only by editing the repo (which L4 sees) | `.claude/settings.json` in each repo blocks writes until `install.sh` is run |
| L3 Git hooks | Human developers (any editor, any AI tool) | Yes (`--no-verify`) — advisory | `core.hooksPath` → `gov githook` |
| L4 GitHub ruleset + `governance / gate` check | Everyone, including repo admins | **No** (no bypass actors) | Reusable workflow in this repo runs docs gate + G1/G2/G3 as independent Claude instances. **Current state (DEC-030):** `governance-gate.yml` is a bootstrap stub that always passes. L1–L3 remain the primary enforcement layer. Full CI gate is a Phase 4 roadmap item. Guard: the stub must not be tagged `gate-vN` or made a required check in child repos until replaced. |

## 3. Requirements

R1 **Governed repo detection.** A repo is governed if it contains
`.governance.json`. A git repo whose `origin` belongs to a configured owner
(`aliyuumaru-beep`) but has no `.governance.json` is *un-onboarded*: writes to
it are blocked until `gov onboard` is run.

R2 **Briefing gate.** Before the first write to a governed repo in a session,
the session must have read every file in `briefing_docs` (pod `CLAUDE.md`,
project state, next action, approval register).

R3 **Branch gate.** No commits or file edits on a protected branch (`main`).

R4 **No spec, no code.** Edits or commits touching `code_paths` require a
branch ticket (`gov start <WORK-ITEM>`) whose ID (WP-/DEC-/SPEC-…) exists in
the repo's spec sources.

R5 **Live-data gate.** Commands that can mutate a database listed in
`live_databases` (`odoo-bin -u/-i/shell`, write SQL via `psql`, `pg_restore`,
`dropdb`) require a backup younger than `backup_max_age_hours` and then an
explicit user confirmation (Claude `ask`).

R6 **Independent reviews.** `gov review` runs G1, G2 and G3 as **separate
headless Claude Code processes** with read-only tools. Verdicts are stored
per commit; a new commit invalidates them. The building session cannot write
verdict files (hook-blocked).

R7 **Ship gate.** `git push` and `gh pr create` require: not a protected
branch, branch ticket present, required governance docs updated (when code
changed), and APPROVED / APPROVED WITH CONDITIONS from G1, G2, G3 for HEAD.
`gh pr merge` always asks the user. Force-push is denied.

R8 **Server gate.** Every PR runs `governance / gate`:
docs gate (R4 + required doc updates) then G1/G2/G3 in CI. REJECTED or
ESCALATE fails the gate unless the sponsor adds the `sponsor-override` label
(recorded in the PR). `main` rulesets require this check, block force-push
and deletion, and have **no bypass actors**.

R9 **Audit trail.** Every deny/ask decision is appended to
`~/.claude/governance/logs/decisions.jsonl`; hook errors are logged and
reported at the next session start (hooks fail open, never brick a session).

R10 **New projects.** `gov onboard` writes `.governance.json`, the CI caller
workflow, the Claude bootstrap hooks, `AGENTS.md` (for non-Claude AI tools)
and installs the git hooks. `gov protect` applies the GitHub ruleset.

## 4. Known limits (accepted)

- L1–L3 inspect commands heuristically; an actor determined to evade local
  hooks can. L4 is the guarantee: nothing reaches `main` without the gate.
- A human with direct database access can still change a live database
  outside Git. Mitigation is operational (separate DB roles), tracked as a risk.
- In the governance repo itself the gate runs the PR's own copy of the workflow. Other repos run an
  immutable release tag (`gate-v1`; tag ruleset `software-factory-gate-tags`, no bypass) and receive only
  the two reviewer secrets, never `secrets: inherit` (G3 E3 finding on the first review round).
- `GOV_ALLOW_INSTALL=1` lets the user's own shell (or the test suite) run `install.sh` past R9. A Claude
  session cannot set it for its hook process.
- Command inspection is text-based: a command that merely mentions a protected path while also running
  an interpreter is refused (false positives are accepted; use the dedicated file tools instead).
  Specifically, `\binstall\b` in the R9 write-method regex will deny a command such as
  `pip install pkg && cat ~/.claude/governance/file` even though only the `cat` is the concern;
  the fix is to avoid chaining package-manager installs with governance-path operations.
- **R7 tag-push exception (DEC-029):** `git push origin <tag>` from a governed repo is allowed
  without a feature branch or current reviews, provided ALL of the following hold:
  (1) the target is an exact verified local tag (`git rev-parse --verify refs/tags/<name>`) with
  no same-name branch; (2) no deletion/mirror flags (`--delete`, `-d`, `--mirror`, `--all`);
  (3) no deletion or `src:dst` cross-push refspec; (4) the tagged commit is reachable from
  `origin/main` — checked with an exact line match (`"origin/main" in
  {l.strip() for l in git branch --remote --contains <commit>}`) so that branches like
  `origin/main-hotfix` do not satisfy the condition; and in the git pre-push hook also (5) both
  local and remote ref start with `refs/tags/` (closing `branch:refs/tags/x`), (6) the local
  sha is non-zero (not a deletion), and (7) the remote sha is all-zeros (new tag, not an
  overwrite). **Assumptions and limits:**
  - `origin/main` is hardcoded; repos where the main branch or remote has a different name
    never trigger the bypass — fails closed.
  - The ancestry check uses the local remote-tracking ref; stale until `git fetch` — fails
    closed.
  - The overwrite guard (7) exists only in the git pre-push hook; the pre-tool hook relies on
    git rejecting non-forced tag updates and the force-push check that runs first.
  - The pre-tool hook does not validate the remote name; a tag on a merged commit may bypass
    the gate toward any remote (acceptable: the commit is already on origin/main).
  - Combined short flags like `-fd`/`-df` are caught by the `_destructive` check (any combined
    flag containing `d` or `f` is treated as destructive).
  - `--tags` and `--follow-tags` are treated as non-bypass (they push every local tag, including
    unreviewed ones, so the ship gate must run).
  TC-1 to TC-19 cover all bypass and fall-through paths.
- R5 treats `psql` as mutating unless it is `-l` or a `-c` command with no write SQL and no input
  redirect, so `psql DB < file`, piped SQL, heredocs and `-f` all need a backup and confirmation
  (fail safe; a read-only `-c` that contains `<` asks unnecessarily).
- The gate *workflow file* is pinned at `gate-vN` for child repos, but the *engine* it runs
  (`govcore.py`, reviewer prompts) is checked out from this repo's `main`. A merged engine change
  applies to every child repo at once, without a tag bump; `main` here is itself gated by G1–G3 and
  the sponsor's merge. (DEC-030: `governance-gate.yml` is currently a stub; the checkout
  steps that accomplish this are part of the full Phase 4 implementation.)
- Reviewer prompts include the PR title and the first 4,000 characters of the PR body, so a PR author
  can attempt prompt injection. Mitigations: reviewers run with no write tools, each reviewer reads
  the diff and files itself, only the last strict `VERDICT:` line counts, and a REJECTED/ESCALATE can
  only be overridden by the sponsor's `sponsor-override` label.
- The L2 bootstrap hook (machines without the gateway) is a fence, not a security boundary. Its
  allowlist permits `git show`, `git clone <any URL>` and `bash <path>/software-factory-governance/
  enforcement/install.sh` (any directory). Compound commands, redirects and substitutions are refused,
  so a clone cannot be chained into execution in one command. L4 is the guarantee.
- Local `gov review` uses whatever `claude` CLI is installed and prints a note when it differs from
  the version CI pins (`REVIEW_CLI_VERSION`). CI verdicts are authoritative.

## 5. Acceptance

- `enforcement/tests/test_gov.py` passes (hook decisions for each requirement, the L2 bootstrap and L3 git hooks).
- A session started in `~` is blocked from editing NADF code until briefed and ticketed.
- A PR without G1–G3 approval cannot be merged into `main` by the admin.

Criterion 3 becomes true only after these post-merge sponsor actions, in this order:

1. Add the `governance-change` label to this PR (the docs gate requires it for `.github/`,
   `.governance.json` and `enforcement/` changes), then merge.
2. Tag the merged `main` as `gate-v1` and push the tag. **BLOCKED (DEC-030 guard):** do not
   create or move the `gate-vN` tag while `governance-gate.yml` is a stub (always passes).
   Creating the tag distributes the stub to child repos. This step is deferred to Phase 4.
3. In this repo: `gov protect --gate-tags` (main ruleset plus the immutable `gate-v*` tag ruleset).
   Keep the existing `software-factory-governance-v1` ruleset (DEC-011) active. GitHub applies every
   active ruleset together, so this repo keeps DEC-011's squash-only merges, linear history and four
   checks, and gains the `governance / gate` check. Do not delete it unless a new decision replaces it.
4. In each child repo: set the reviewer secret, merge its onboarding PR, then `gov protect` once its
   `governance / gate` has passed. **BLOCKED (DEC-030 guard):** `gov protect` activates `governance
   / gate` by default. Do not activate it in child repos until the full gate is in place (Phase 4).
5. Record the confirmation in a new IMPLEMENTATION_HISTORY entry and mark IMP-009 COMPLETE.

`gov protect --linear-history` additionally forbids merge commits. It is off by default because the
child repos currently merge PRs with merge commits; turning it on is a sponsor decision.
