---
name: review-tribunal
description: >-
  Full tribunal for PRs, related PR sets, or local Git diffs: intake, parallel
  review-core critics, adversarial validation, delivery — with continuity through
  release. Light tribunal only when the simple-PR check passes. Requires review-core.
  Use when reviewing a PR or related PRs, branch vs base, commit range, working tree,
  or spawning a review tribunal.
---

# Review tribunal

A **tribunal** follows: intake → **review-core** (blind → tribunal → adversarial) → delivery. The target selects intake and delivery mechanics.

**Requires [review-core](../review-core/SKILL.md)** installed as a sibling skill.

**Continuity** — [CONTINUITY.md](CONTINUITY.md). Invocation implies a finished tribunal. **Simple PR** path — [TRIVIAL.md](../review-core/TRIVIAL.md) after Step 1.

When implementing from a ticket, use [ticket-to-pr-pipeline](../ticket-to-pr-pipeline/SKILL.md) Phases 3–4 with `mode: implement`.

## Steps

### 1. Select target and resolve diff

Select one target before calling target-specific tools:

- `github-pr` — the user supplied one or more PR URLs/numbers or explicitly requested GitHub review. Several PRs form a review set: [PR-SET.md](PR-SET.md).
- `local-diff` — the user supplied a Git range, named a base and current branch, requested branch/commit/working-tree review, or invoked tribunal without a PR.

If both targets are explicit, ask which one to review.

For `github-pr`, fetch metadata, files, commits, existing reviews, and head SHA via **`gh` or GitHub MCP** per [PR-SOURCE.md](PR-SOURCE.md#pin); complete live API intake then **Locate → Choose source** so repository reads match the pin. A review set runs this per PR.

For `local-diff`, follow [LOCAL-DIFF.md](LOCAL-DIFF.md). Its source manifest is the single source of truth for the reviewed range and working-tree scope.

Run the [simple PR check](../review-core/TRIVIAL.md) on the pinned diff; record line/file stats and rationale for the scorecard (`light` | `full` tribunal path).

**Completion criterion:** exactly one target is selected; each PR (or the local diff) has a non-empty diff and its own source manifest recording the exact diff source, head SHA, changed files, and included working-tree state (`NONE` for a PR); each GitHub source is verified at its pin; simple PR check recorded.

### 2. Gather intel

1. Fetch ticket/AC from Jira when identified, or use pasted AC.
2. Pull linked tickets and epic context when they change blast radius or ownership.
3. Ask for sibling-repo paths when the AC spans FE/libs.
4. Skim entrypoint routing, sibling implementations, and prior art on the base — facts only, not author intent.
5. When the target has commits, include commit SHAs in the source manifest.
6. If PR/ticket metadata references an upstream/downstream PR, shared event/API/schema, or dependency snapshot, read the linked contract and at least one consumer before making a semantic or compatibility finding; do not substitute ticket shorthand or PR rationale for the contract.
7. Discover **documented-standards** sources per [DOCUMENTED-STANDARDS.md](../review-core/DOCUMENTED-STANDARDS.md#discovery); set `Standards sources` on each manifest and list paths in the intel brief.

A review set gathers this once for all items ([PR-SET.md](PR-SET.md#shared-context)).

**Completion criterion:** ticket/AC (or explicitly N/A), sibling paths (or N/A), linked sources inspected (or N/A with reason), `Standards sources` on each manifest, and a factual intel brief are ready for critic prompts.

### 3–5. Review core (`mode: review`)

Start only when Step 2 is done, manifest is verified at the pin, and the tribunal path (`light` | `full`) is set per [TRIVIAL.md](../review-core/TRIVIAL.md).

Run [review-core](../review-core/SKILL.md) Steps 1–3 with **`mode: review`**.

Inputs to pass (per item for a review set — [review-core/REVIEW-SET.md](../review-core/REVIEW-SET.md)):
- Ticket + AC + linked tickets
- Source manifest + diff
- Intel brief from Step 2
- Sibling repo paths (local Read preferred)

**Full tribunal:** **Alternatives** critic required; **Documented standards** and **Operational Reviewer** for substantive changes; **Hygiene** when manifest lists commits — [BLIND-REVIEW.md](../review-core/BLIND-REVIEW.md), [ALTERNATIVES.md](../review-core/ALTERNATIVES.md).

**Light tribunal:** reduced roster per [TRIVIAL.md](../review-core/TRIVIAL.md#light-tribunal); still ≥2 parallel blind subagents.

Publish scorecards to the user after tribunal and adversarial validation. Delivery begins only after the revised scorecard.

**Completion criterion:** revised scorecard with adversarial verdicts on all Holds; roster matches `light` | `full`.

### 6. Deliver findings

For `local-diff`, deliver the revised scorecard using [LOCAL-DIFF.md's local report](LOCAL-DIFF.md#local-report).

For `github-pr`, walk remaining Holds and intentional Defer notes with the user using [GITHUB-REVIEW.md](GITHUB-REVIEW.md). That file is the single source of truth for pending reviews, post/continue, and submission. A review set delivers per PR ([PR-SET.md](PR-SET.md#delivery)).

**Completion criterion:** local target — final evidence-linked report and audit trail delivered; GitHub target — each PR's pending review submitted or explicitly discarded, with posted/skipped summary per PR.

### 7. Release sources

For `github-pr`, release every source this review created per [PR-SOURCE.md](PR-SOURCE.md#release). `local-diff` has nothing to release.

**Completion criterion:** every created worktree and stash is removed, restored, or reported with its path or SHA (`local-diff`: N/A).

## Checklist

```
- [ ] Target selected; live API + local pin/source per PR-SOURCE (github-pr)
- [ ] Simple PR check recorded (stats + rationale; light | full)
- [ ] Ticket/AC + sibling paths + intel brief + Standards sources
- [ ] review-core: parallel blind critics; roster matches light | full
- [ ] review-core: first tribunal scorecard
- [ ] review-core: adversarial validation + revised scorecard
- [ ] Target-specific delivery complete
- [ ] GitHub sources released (or local-diff: N/A)
```