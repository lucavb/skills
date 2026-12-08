# Simple change check — tribunal path

**Single source of truth** for whether a review runs the **light** or **full** tribunal path. Run it on the pinned diff in the source manifest, before Step 1. The roster each path spawns lives in [SKILL.md Step 1](SKILL.md#step-1--blind-critics).

Counts are **calibrators**, not thresholds. Line and file stats align judgement with a human sense of **simple**; they never qualify a change on their own.

## Check

Measure additions + deletions and changed-file count from the pinned diff (PR stats or `git diff --stat`). The change is **simple** only when the whole picture matches:

- **Small, localized churn** — tens of lines, not hundreds; ~100 lines add+del is an upper *anchor*, not a cut-off.
- **Few touched paths** — one file or a tight cluster.
- **Narrow purpose** — typo, docs-only, comment, single config knob, version bump, pure rename, dependency pin without logic churn.
- **No blast radius** — nothing in paths, hunks, or metadata touching public API, schema, events, auth, migrations, or a breaking change.

**Hard disqualifiers** — any one means **full**, whatever the line count:

- Breaking-change signals, wide file fan-out, multi-commit refactor, or behavioral change across modules.
- Security-, compatibility-, or contract-sensitive paths touched.
- Ticket or user framing that implies non-trivial scope.

When unsure, the change is not simple.

## Paths

- **Full** — the default, and the path whenever the check fails or scope is unclear. Once started, a full tribunal runs to completion.
- **Light** — the reduced roster from SKILL.md, still ≥2 parallel blind subagents, still a tribunal and adversarial validation on every Hold. Intake, intel, delivery, and [continuity](../review-tribunal/CONTINUITY.md) match the full path.

**Completion criterion:** the scorecard records line/file stats, one sentence on why the change is or is not simple, and the path (`light` | `full`).
