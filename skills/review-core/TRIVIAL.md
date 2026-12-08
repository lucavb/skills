# Simple PR — tribunal path

**Single source of truth** for whether a review runs **light** or **full** tribunal. Used by [review-tribunal](../review-tribunal/SKILL.md) after the pinned diff exists; [BLIND-REVIEW.md](BLIND-REVIEW.md) points here for critic skip rules.

Counts are **calibrators**, not pass/fail thresholds. Line and file stats align judgment with a human sense of **simple**; they do not auto-qualify a PR.

## Simple PR check

Measure additions + deletions and changed-file count from the pinned diff (PR stats or `git diff --stat`). Decide whether the change is **simple**.

**Feels simple** — light tribunal only when the whole picture matches:

- **Small, localized churn** — on the order of tens of lines, not hundreds; ~100 lines add+del is an upper *anchor* for “still simple,” not a rule that one more line fails.
- **Few touched paths** — typically one file or a tight cluster, not a wide sweep.
- **Narrow purpose** — typo, docs-only, comment, single config knob, version bump, pure rename, dependency pin without logic churn.
- **No blast-radius story** — nothing in paths, diff hunks, or PR metadata suggesting public API, schema, events, auth, migrations, or breaking change.

**Hard disqualifiers** — any one → **full tribunal**, regardless of line count:

- Breaking-change signals, wide file fan-out, multi-commit refactor, or behavioral change across modules.
- Security-, compatibility-, or contract-sensitive paths touched.
- Ticket or user framing that implies non-trivial scope.

**Presume not simple** when unsure. Record on the scorecard: line/file stats and one sentence (simple or not, and why).

## Light tribunal

Run when the simple PR check passes. Same [continuity](../review-tribunal/CONTINUITY.md) as full — complete the session; no mid-flight “want the full review?”

| Phase | Light path |
|-------|------------|
| Intake + intel | Same as full: [PR-SOURCE](../review-tribunal/PR-SOURCE.md) pin/source for `github-pr`; Step 2 intel + `Standards sources` (thin when AC is N/A) |
| review-core | **Trivial** skips on scorecard for Operational Reviewer, Documented standards, Alternatives, Hygiene (when manifest allows today); spawn **≥2 parallel blind subagents** with distinct lenses. Tribunal; adversarial validation on every Hold |
| Delivery + release | Same as full tribunal |

Light tribunal still uses parallel blind subagents — not orchestrator-only ad-hoc review.

## Full tribunal

Default. Required when the simple PR check fails or scope is unclear.

Spawn the substantive critic roster per [BLIND-REVIEW.md](BLIND-REVIEW.md): Operational Reviewer and Documented standards for substantive work; **Alternatives** required in `mode: review`; Hygiene when the manifest lists commits; enough lenses that security, bugs, tests, and consistency are not all absent without reason.

Do not offer a lighter path after starting full tribunal.

**Completion criterion:** scorecard records simple check (stats + rationale) and tribunal path (`light` | `full`); critic roster matches the path chosen.