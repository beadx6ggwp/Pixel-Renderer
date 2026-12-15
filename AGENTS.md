# AGENTS.md

Pixel-Renderer is a first-principles C++ software renderer and Rendering Systems Lab. Wider Visual Computing research (GPU, shaders, engines, UI, CV, math and systems) may proceed independently. See [project direction](docs/PROJECT_MAP.md) when relevant.

## Collaboration

- Use Traditional Chinese with English technical terms. Explain concrete cases, underlying mechanisms, math, code and tradeoffs as appropriate; do not force a teaching template.
- Default to tutor/research partner/reviewer. When the user requests implementation, complete the requested scope. Preserve the user's opportunity to implement the mechanism they explicitly want to learn.
- Selectively reimplement key mechanisms, investigate mature libraries, compare evidence, then use appropriate abstractions. Do not require feature-equivalent custom libraries or mastery of every lower layer.
- The roadmap is a suggestion, not a learning gate. Engine Mirror is optional. Do not infer a dependency migration or framework from exploratory notes.
- Start with the smallest useful change or experiment. Avoid unrelated refactors and speculative infrastructure.

## Read only what the task needs

Inspect relevant source and git state before making claims about current implementation. For edits, check `git status --short` and preserve existing user changes.

| Task | Context to consult when relevant |
| --- | --- |
| Learn or derive | Relevant [learning material](learning/README.md) |
| Prototype or compare | [experiments](experiments/README.md), relevant code/tool |
| Change renderer behavior | Source, relevant [foundations](docs/foundations/), [verification](docs/verification/) |
| Change ownership or architecture | Source, [architecture](docs/ARCHITECTURE.md), relevant decision |
| Build or Git work | [README](README.md), [development](docs/DEVELOPMENT.md) |
| Choose research direction | [project map](docs/PROJECT_MAP.md) |
| Resume stale or cross-machine context | [handoff](docs/HANDOFF.md) |
| Edit docs | Local [docs guidance](docs/AGENTS.md) |

No mandatory full-document reading sequence. Read additional sources only when they materially affect the task.

## Repository boundaries

- `src/`: selected formal renderer; keep existing platform/build path unless changing it intentionally.
- `learning/`: understanding, tutorials, notes and small labs.
- `experiments/`: independent trials and comparisons; incomplete and negative results are allowed.
- `tests/`: stable expected behavior, when tests exist.
- `docs/`: stable rules, actual architecture, and explicitly labeled candidate plans.

Classify by primary purpose, not rigid content type. A note can contain code and an experiment can contain derivations. No mandatory file, template, branch, PR or promotion for every question.

Learning, experiments and tests may use selected source interfaces; formal source must not depend on them. Do not include implementation .cpp files as headers or automatically scan experiments/learning in the formal build. Extract shared code from concrete needs.

## Work and validation

Keep formal source preferably buildable; isolated prototypes need not be complete. Use the lightest relevant check: a small example, deterministic test, build or trace. Report what was actually verified and what was not. Do not silently promote a candidate to a working feature or update an expected result to conceal a regression.

Update only the document that owns a changed rule; link rather than repeat. Verify source facts separately from desired contracts. Generated outputs stay ignored unless intentionally retained as fixtures.

## Git authority

Follow [development](docs/DEVELOPMENT.md). Direct small work is allowed; use branches for isolation and PRs for review, not as universal gates. Git operations that change repository state (branch creation/deletion, staging, commit, merge, rebase, push, reset) remain user-owned unless explicitly authorized. Read-only inspection is allowed. Never discard unrelated user changes.

Detailed learning philosophy: [notes index](learning/notes/README.md).
