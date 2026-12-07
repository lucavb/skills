# Documented standards — discovery, smell baseline, critic brief

**Single source of truth** for the **documented-standards** axis: which repo files govern style, the Fowler **smell baseline** when docs are thin, and how the dedicated critic reports. Prompt shape: [DOCUMENTED-STANDARDS-CRITIC.md](DOCUMENTED-STANDARDS-CRITIC.md).

## Discovery

Search the reviewed repository (`Repo` in the source manifest) for files that document how code should be written.

1. When present, **must** list: `CODING_STANDARDS.md`, `CONTRIBUTING.md`.
2. When present, also list: root `AGENTS.md`, `CLAUDE.md`.
3. Glob `docs/**` for style, architecture, testing, or contribution guides whose titles or paths indicate coding norms (e.g. `STYLE.md`, `ARCHITECTURE.md`, `TESTING.md` under `docs/`).

Record the paths on the manifest as `Standards sources` (`NONE` when the search finds nothing). Note obvious enforced tooling from repo config (e.g. ESLint, Prettier, `commitlint`, `tsc` in CI) in the intel brief so critics skip duplicate rules.

**Completion criterion:** every path on `Standards sources` exists in `Repo`; `CODING_STANDARDS.md` and `CONTRIBUTING.md` are not missing when they exist on disk.

## Smell baseline

On top of discovered docs, every **documented-standards** review carries this fixed baseline (_Refactoring_, ch.3). It applies even when the repo documents nothing.

### Binding rules

- **Repo overrides** — a documented repo standard wins; when it endorses what the baseline would flag, suppress the smell.
- **Judgement calls** — each smell is a labelled heuristic (`possible Feature Envy`), never a hard violation.
- **Tooling** — skip standards already enforced by CI or linters the intel brief names.

Each entry: *what it is* → *how to fix*; match against the reviewed diff only.

- **Mysterious Name**: a function, variable, or type whose name does not reveal what it does or holds. → rename; if no honest name comes, the design is murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together. → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string stands in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch` / `if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the ticket does not have. → delete; inline until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller should not depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly delegates onward. → cut it; call the real target direct.
- **Refused Bequest**: a subclass or implementer ignores or overrides most of what it inherits. → drop inheritance; use composition.

## Critic brief

The orchestrator pastes this block into the documented-standards subagent prompt together with `Standards sources`, the full **smell baseline** section above, diff source, and changed files.

Report, per file or hunk where relevant:

1. Every place the diff breaches a **documented** standard — cite the standard (file + rule).
2. Every **smell baseline** hit — name the smell and quote the hunk; prefix with `possible` where appropriate.

Tag every finding `Axis: documented-standards`. Distinguish hard violations from judgement calls: documented breaches may be hard; baseline smells are always judgement calls; **repo overrides** suppress conflicting smells. Skip tooling-enforced rules. Severity-tag each finding (`blocker` / `major` / `minor` / `nit`). Cite paths and line regions.