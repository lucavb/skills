---
name: renovate-librarian
description: >-
  Renovate queue — inventory the dashboard, ledger every proposal, one lap per
  update through verify. Use when clearing or maintaining a Renovate dashboard,
  open dependency PRs, or cherry-picking Renovate commits.
---

# Renovate librarian

Clear a repository's Renovate queue, not just inventory it. Deliver the eligible updates as ordered, verified, cherry-pickable commits on a local branch. Obey user exclusions, required checks, and Git instructions for the run.

## Inventory

1. **Environment** — Read branch, working tree, package manager, repo instructions, and repo-documented validation commands from the environment. Use the requested branch or create a local branch from the requested base. Preserve existing work: keep untracked and WIP files; do not discard the user's tree. Fixing tracked files the checks need (including config such as ignore lists) is in scope for **baseline** repair.
2. **Baseline run** — Run those commands **uncached**, with the same argv the repo defines. Record commands and outcome on the **ledger**. Attribute each failure to **baseline** or a **lap**, not both; attribution is **ledger** bookkeeping only and does not waive repair or full commands.
3. **Baseline repair** — On **red**, diagnose. A fixable defect within requested scope: repair, re-run the same full commands, and land a separate commit before lap 1. Run the repo's documented check commands verbatim — same scripts, flags, and scope CI uses; narrowing invocation (script edits, env shortcuts, glob excludes, filters) to force **green** is out of scope. A **red** baseline is not a reason to stop inventory; fix first when you can, then continue dashboard and **ledger** work.
4. **If truly blocked** — Only when the fix is explicitly out of scope or unavailable (name the blocker on the **ledger**): continue independent research and other permissible inventory work; report the inherited **red**; do not waive gates or claim **green**. Pre-existing or unrelated to Renovate is not out of scope by itself.
5. Read the full Renovate dashboard and every open Renovate PR and branch (GitHub MCP, or another authorized read-only GitHub interface). On the **ledger**, record per proposal: package, current and target versions, group, branch/commit, status, local presence. Dashboard state may differ from this branch.
6. Extend the **ledger** with rate limits, checks, edited branches, and majors. Distinguish failed, pending and absent checks; a failure reproduced on the **baseline** is not a pending check — follow **Baseline repair**. Respect genuine pending checks and Renovate policy. Ask before bypassing a gate, changing dashboard controls, or rebasing an edited branch.
7. Order the queue: security first, then small compatible bumps, groups, majors. Respect dependencies between laps so each revision can build and the resulting commit chain can be cherry-picked in order. Reassess when dashboard or tree state shifts.

### Baseline checks

- Run the full surface the repo's documented commands define; claim **green** only when that full run passes.
- Missing tooling: restore or install per repo docs. A smaller or alternate command is a substitute only when it covers the same requirement, policy permits it, and the user authorizes when required; otherwise record **unavailable** and **block**.
- **green** — full required commands passed. **partial** — subset or filtered run; state what was omitted; report **partial**, never **green**. **red**, **blocked**, and **unavailable** per **Verify**.
- **Verify** and **Close out** use the same vocabulary and full commands.

**Done:** every dashboard entry is applied, actionable, excluded, superseded, or blocked — each with reason and source on the **ledger**.

## Progress and completion gate

Maintain a **ledger** for every dashboard proposal and open dependency PR.
For each entry record: status, evidence, next action, and any dependency
on another entry or user decision.

Allowed statuses:

- `todo`: research or implementation has not started.
- `in-progress`: work remains that the agent can perform.
- `applied`: committed and verified on its own revision.
- `superseded` or `excluded`: no action needed, with evidence or user instruction.
- `blocked`: a specific external dependency, required authorization, or
  diagnosed failure prevents further progress.

Before ending the task, inspect every ledger entry:

1. Continue any `todo` or `in-progress` entry that can be worked on safely.
2. Do not classify missing research, unrun tests, a major-version label, or
   "manual review required" alone as a blocker for local work.
3. A `blocked` entry must name the evidence, what was attempted, why no
   further independent work is possible, and who or what can unblock it.
4. A pending user answer blocks only the entries affected by that answer.
   Continue all other eligible work.
5. Incorporate dispatched research results before final reconciliation.
   If results can arrive only after the current turn ends, give a brief
   interim status, then continue when they arrive; do not declare the
   overall task complete.
6. Report an incomplete task only when all remaining work is genuinely
   blocked, or the user stops or changes the task. List every blocker.

## Lap

One **lap** per update or Renovate group, in queue order: research → apply → fix → verify → commit. **Pipeline** the queue: research the next lap during the current verify; apply the next after the current commit. One independently reviewable commit per lap.

### Research

Read release notes or changelog for every version from current through target. Pull migration guides for majors and peer-contract changes. Prefer official sources. Grep this repo and relevant consumers for each breaking, deprecated, or behavior-changing entry.

**Done:** every version in the range has a cited source; every flagged entry has a usage finding; the lap has a **verdict** — *apply*, *apply with fix* (fix named), or *block* (owner decision named). Unreachable source → *block*.

### Apply

Apply the Renovate commit without committing, retaining its source SHA and author for the final commit; this allows fixes and verification before the single lap commit without rewriting history. Cherry-pick with authorship preserved and record the source SHA in the commit message or ledger. Ask before applying a dashboard row with no commit. Align manifests, retain kinds and groups, regenerate the lockfile, review the lockfile diff.

**Done:** tree matches the lap's target versions; lockfile regenerated and reviewed.

### Fix

Land the compatibility change Research named; keep it in the lap's commit. Flag owner decisions (auth, security design, declared incompatibility). Read peer contracts and release implications, not compile alone.

**Done:** named fixes present in the working tree, or none were required by the **verdict**.

### Verify

Run the repo's full quality and test commands **uncached** on this lap's commit state — same full invocation as **Baseline checks** (fix the lap or **block**; narrowing test paths, runner file lists, or check wrappers to skip failures is out of scope). Add focused checks for boundaries Research flagged. Record commands, results, and limits on the **ledger**. Prove each lap at its own revision (isolated checkout when validating an earlier commit).

On **red**, stop the lap: reproduce, compare to **baseline**, separate environment and baseline from regression, apply a narrow fix, rerun the full commands. Investigate missing tooling and attempt to restore it. Changing how the documented command is invoked is not a substitute. A substitute counts only when it covers the same requirement, policy permits it, and the user authorizes when required; otherwise record the check **unavailable** and **block** the gated action. Untested live-service, browser or device behavior is not automatically a blocker if it is not a required check; report it as a limitation. Distinguish failed, unavailable and untested checks, and never call an unrun or **partial** run **green**.

**Done:** this lap's state is **green** on full required commands, or the update is **blocked** with a diagnosed failure on the **ledger** — never **green** from **partial**.

### Commit

Reach [writing-commit-messages](../writing-commit-messages/SKILL.md) before each commit. Body: research findings and usage checked. Keep complete release sources on the ledger; use concise source footers per commit-message and repo conventions. Ask before changing signing or rewriting history.

**Done:** lap commit on the branch with message and sources per repo convention.

## Automation

Script lap mechanics — bump or cherry-pick, lockfile regen, the repo's full documented check commands, commit. One researched update per invocation; halt on first **red** with the tree left in that failing state. Research, **verdict**, and fix design stay with the agent; agent **Verify** still follows **Baseline checks** (no narrowed scripts unless the human configures automation that way explicitly).

## Close out

Run combined validation across the full change range using **Baseline checks** (full commands; report **partial** if anything was omitted). Review final diff and `git status`; preserve pre-existing untracked files. Verify the ordered commits are cherry-pickable, and provide the branch or a verified Git bundle for transfer. Keep the ledger in working notes or the response; do not create a Markdown report unless requested or required. Report applied updates (commits, checks) and every remaining proposal with reason. Note untested consumer, browser, device, live-service, and release behavior. Inspect workflow triggers; a branch push need not start CI. Before claiming remote CI ran or passed, read the actual run and check conclusions for the exact revision. Push, publish, and cross-repo changes only when requested.

**Done:** every **ledger** entry is applied and verified, superseded,
explicitly excluded, or genuinely blocked with evidence. No independently
actionable entry remains. Final validation and delivery are complete.