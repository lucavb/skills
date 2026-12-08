---
name: renovate-librarian
description: >-
  Renovate queue — inventory the dashboard, ledger every proposal, one lap per
  update through verify. Use when clearing or maintaining a Renovate dashboard,
  open dependency PRs, or cherry-picking Renovate commits.
---

# Renovate librarian

Clear a repository's Renovate queue, not just inventory it. Deliver the eligible updates as ordered, verified, cherry-pickable commits on a local branch. Obey user exclusions, required checks, and Git instructions for the run.

## Check runs

**Baseline**, **Verify**, and **Close out** all run the repo's documented quality and test commands **verbatim** and **uncached**: same scripts, flags, and scope CI uses. When a run goes **red**, fix the code or **block**; the invocation stays as documented (no script edits, env shortcuts, glob excludes, narrowed file lists, or filters), unless the human explicitly configures automation that way.

| Result | Meaning |
|--------|---------|
| **green** | The full required commands passed. |
| **partial** | A subset or filtered run; state what was omitted. Never reported as **green**. |
| **red** | A required command failed. |
| **unavailable** | Tooling missing after an attempt to restore or install it per repo docs. A smaller or alternate command is a substitute only when it covers the same requirement, policy permits it, and the user authorizes when required. |
| **untested** | Live-service, browser, device, or release behavior outside the required checks; reported as a limitation, not a blocker. |

Record commands, results, and limits on the **ledger** for every run. Attribute each failure to the **baseline** or one **lap**, never both; attribution is bookkeeping and waives nothing.

## Ledger

The **ledger** has one entry per dashboard proposal and open dependency PR: package, current and target versions, group, branch/commit, dashboard status, local presence, plus **status**, evidence, next action, and dependencies on other entries or user decisions.

| Status | Meaning |
|--------|---------|
| `todo` | Research or implementation not started. |
| `in-progress` | Work remains that the agent can perform. |
| `applied` | Committed and **green** at its own revision. |
| `superseded` / `excluded` | No action needed, with evidence or user instruction. |
| `blocked` | A specific external dependency, required authorization, or diagnosed failure prevents further progress. The entry names the evidence, what was attempted, why no independent work remains, and who or what can unblock it. |

A missing changelog read, an unrun test, a major-version label, or "manual review required" is local work still to do (`todo` / `in-progress`). A pending user answer blocks only the entries that answer affects; all other eligible work continues.

## Inventory

1. **Environment** — read branch, working tree, package manager, repo instructions, and documented check commands. Use the requested branch or create a local branch from the requested base. Keep untracked and WIP files exactly as found.
2. **Baseline** — run the checks per **Check runs** before any lap.
3. **Baseline repair** — on **red**, diagnose. A defect fixable within the requested scope (including tracked config the checks need, such as ignore lists) is repaired, the full commands re-run, and the repair lands as its own commit before lap 1. A pre-existing or Renovate-unrelated failure is still in scope. Only an explicitly out-of-scope or unavailable fix is `blocked`: name it on the **ledger**, report the inherited **red**, keep every gate in force, and continue all other inventory work.
4. **Dashboard** — read the full Renovate dashboard and every open Renovate PR and branch (GitHub MCP, or another authorized read-only GitHub interface) into the **ledger**. Dashboard state may differ from this branch.
5. **Gates** — add rate limits, checks, edited branches, and majors. Distinguish failed, pending, and absent remote checks; a failure the baseline reproduces goes to **Baseline repair**, not "pending". Respect genuine pending checks and Renovate policy. Ask before bypassing a gate, changing dashboard controls, or rebasing an edited branch.
6. **Order** — security first, then small compatible bumps, groups, majors. Order so each revision builds and the commit chain cherry-picks in sequence. Reorder when dashboard or tree state shifts.

**Done:** every **ledger** entry has a status with reason and source.

## Lap

One **lap** per update or Renovate group, in queue order: research → apply → fix → verify → commit. **Pipeline** the queue: research the next lap during the current verify; apply the next after the current commit. One independently reviewable commit per lap.

### Research

Read release notes or changelog for every version from current through target. Pull migration guides for majors and peer-contract changes. Prefer official sources. Grep this repo and relevant consumers for each breaking, deprecated, or behavior-changing entry.

**Done:** every version in the range has a cited source; every flagged entry has a usage finding; the lap has a **verdict** — *apply*, *apply with fix* (fix named), or *block* (owner decision named). Unreachable source → *block*.

### Apply

Apply the Renovate commit without committing, so fixes and verification fit into the single lap commit; keep its source SHA and author for that commit. Preserve authorship and record the source SHA in the commit message or **ledger**. Ask before applying a dashboard row with no commit. Align manifests, retain kinds and groups, regenerate the lockfile, review the lockfile diff.

**Done:** tree matches the lap's target versions; lockfile regenerated and reviewed.

### Fix

Land the compatibility change Research named, in the lap's commit. Read peer contracts and release implications, beyond what compiles. Flag owner decisions (auth, security design, declared incompatibility).

**Done:** named fixes present in the working tree, or none were required by the **verdict**.

### Verify

Run **Check runs** on this lap's state, plus focused checks for boundaries Research flagged. Prove each lap at its own revision (an isolated checkout when validating an earlier commit).

On **red**, stop the lap: reproduce, compare to the **baseline**, separate environment and baseline from regression, apply a narrow fix, rerun the full commands.

**Done:** this lap is **green**, or the entry is `blocked` with a diagnosed failure.

### Commit

Reach [writing-commit-messages](../writing-commit-messages/SKILL.md) before each commit. Body: research findings and usage checked. Keep complete release sources on the **ledger**; use concise source footers per commit-message and repo conventions. Ask before changing signing or rewriting history.

**Done:** lap commit on the branch with message and sources per repo convention.

## Automation

Script lap mechanics — bump or cherry-pick, lockfile regen, **Check runs**, commit. One researched update per invocation; halt on first **red** with the tree left in that failing state. Research, **verdict**, and fix design stay with the agent.

## Close out

1. Run **Check runs** across the full change range.
2. Review the final diff and `git status`; pre-existing untracked files are still present.
3. Verify the ordered commits cherry-pick in sequence; provide the branch or a verified Git bundle.
4. Walk every **ledger** entry: continue any `todo` or `in-progress` entry that can be worked safely, and fold in dispatched research results. If results arrive only after the turn ends, give an interim status and resume when they arrive.
5. Report applied updates (commits, checks), every other entry with its status and reason, and **untested** behavior. Keep the ledger in working notes or the response; write a Markdown report only when requested.
6. Remote CI: inspect workflow triggers (a branch push need not start CI); claim a run passed only after reading its conclusions for the exact revision. Push, publish, and cross-repo changes only when requested.

**Done:** every **ledger** entry is `applied`, `superseded`, `excluded`, or `blocked` with evidence; no independently actionable entry remains; final validation and delivery are complete. Report the task incomplete only when every remaining entry is `blocked` or the user stops or changes the task, listing every blocker.
