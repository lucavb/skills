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

1. Read branch, working tree, package manager, repo instructions, and validation commands from the environment. Preserve existing work; use the requested branch or create a local branch from the requested base. Run required checks as **baseline**; attribute failures to baseline or the lap, not both. Diagnose and repair a baseline defect within the requested scope, verify the fix, and land the baseline fix as a separate commit before dependent laps. A red baseline is not a reason to stop at inventory. If the fix is out of scope or unavailable, continue independent research and other permissible work; report the inherited failure without waiving required gates or claiming green.
2. Read the full Renovate dashboard and every open Renovate PR and branch (GitHub MCP, or another authorized read-only GitHub interface). On the **ledger**, record per proposal: package, current and target versions, group, branch/commit, status, local presence. Dashboard state may differ from this branch.
3. Extend the **ledger** with rate limits, checks, edited branches, and majors. Distinguish failed, pending and absent checks; a failure reproduced on the baseline is not a pending check. Diagnose it and verify the repaired local revision. Respect genuine pending checks and Renovate policy. Ask before bypassing a gate, changing dashboard controls, or rebasing an edited branch.
4. Order the queue: security first, then small compatible bumps, groups, majors. Respect dependencies between laps so each revision can build and the resulting commit chain can be cherry-picked in order. Reassess when dashboard or tree state shifts.

**Done:** every dashboard entry is applied, actionable, excluded, superseded, or blocked — each with reason and source on the **ledger**.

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

Run the repo's full quality and test commands **uncached** on this lap's commit state. Add focused checks for boundaries Research flagged. Record commands, results, and limits on the **ledger**. Prove each lap at its own revision (isolated checkout when validating an earlier commit).

On **red**, stop the lap: reproduce, compare to **baseline**, separate environment and baseline from regression, apply a narrow fix, rerun. Investigate missing tooling and attempt to restore it. Treat a substitute for a required check as valid only if it covers the same requirement and policy permits it; obtain user authorization if the policy requires it. Otherwise record the check unavailable and block the gated action. Untested live-service, browser or device behavior is not automatically a blocker if it is not a required check; report it as a limitation. Distinguish failed, unavailable and untested checks, and never call an unrun check green.

**Done:** this lap's state is green on required checks, or the update is **blocked** with a diagnosed failure on the **ledger**.

### Commit

Reach [writing-commit-messages](../writing-commit-messages/SKILL.md) before each commit. Body: research findings and usage checked. Keep complete release sources on the ledger; use concise source footers per commit-message and repo conventions. Ask before changing signing or rewriting history.

**Done:** lap commit on the branch with message and sources per repo convention.

## Automation

Script lap mechanics — bump or cherry-pick, lockfile regen, check suite, commit. One researched update per invocation; halt on first **red** with the tree left in that failing state. Research, **verdict**, and fix design stay with the agent.

## Close out

Run combined validation across the full change range. Review final diff and `git status`; preserve pre-existing untracked files. Verify the ordered commits are cherry-pickable, and provide the branch or a verified Git bundle for transfer. Keep the ledger in working notes or the response; do not create a Markdown report unless requested or required. Report applied updates (commits, checks) and every remaining proposal with reason. Note untested consumer, browser, device, live-service, and release behavior. Inspect workflow triggers; a branch push need not start CI. Before claiming remote CI ran or passed, read the actual run and check conclusions for the exact revision. Push, publish, and cross-repo changes only when requested.

**Done:** report delivered; **ledger** reconciled with the dashboard.