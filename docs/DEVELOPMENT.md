# Development Workflow

Last updated: 2026-12-15

The goal is low-friction research with a preferably buildable formal renderer, not a miniature enterprise process. Begin work directly; add process when it reduces actual risk or repeated effort.

## Everyday work

For concrete examples of learning, experiments, source work, Git and AI collaboration, see [everyday workspace usage](../learning/notes/2026-12-16-everyday_workspace_usage.md). This is an optional reading aid, not an additional workflow requirement.

| Work | Default |
| --- | --- |
| Note, tutorial, standalone experiment | Work directly; save when useful |
| Small low-risk source or docs change | Edit, relevant check, readable commit |
| Incompatible alternative, risky refactor, conflicting work | Temporary branch or worktree |
| Large agent change, important decision, independent review | Branch and optional PR |

`main` may contain incomplete learning notes and independent experiments, including failed approaches. They must not break the formal application build or be represented as verified features. Keep temporary/generated output out of Git. If formal source temporarily cannot build, make the limitation clear and avoid leaving it broken indefinitely.

## Git

A directory classifies content; a branch isolates repository state. No branch, issue, PR, specification or done checklist is required for every task.

Use readable branch names when needed: `render/raster-baseline`, `arch/render-target`, `build/targets`, `exp/triangle-coverage`, `docs/project-policy`. Local branches are sufficient unless backup, cross-machine work, collaboration, CI or PR needs a remote branch. Remove merged temporary branches when safe; do not delete unmerged work.

Prefer small meaningful commits. Simplified Conventional Commits are a useful default, not a gate: `docs(notes): record matrix observations`, `fix(render): handle degenerate triangles`, `exp(raster): compare coverage rules`. WIP commits on exploratory branches are fine.

When integrating a branch, check the diff and relevant build/tests, preserve unrelated changes, and update only affected docs. Fast-forward is preferred when convenient; squash or merge commits are fine when useful for review/history. Rebase only when appropriate and safe for the branch; never rewrite shared history casually.

Git operations that change repository state remain user-owned unless explicitly authorized, as described in [AGENTS](../AGENTS.md).

## Build and experiment isolation

Use the current [build instructions](../README.md). Independent experiments can have a single source file, a compile command, or a local build file. The root build must not automatically compile learning or experiment code. Formal source must not depend on those areas. See [experiments](../experiments/README.md).

Keep generated executables, objects, logs, failed diffs and temporary traces in ignored output locations such as `build/`. Preserve intentional stable fixtures only when useful.

## Validation and documentation

For exploration, observe and record only what is useful. For a comparison, preserve the inputs, method and result needed to repeat it. For a maintained source change, use relevant build/test/demo checks; add a regression when an important behavior needs protection. Report limitations honestly. No fixed test count or CI gate for every prototype.

Keep stable decisions in their owning docs, full reasoning in learning notes, and evidence in experiments. Update docs only when behavior, instructions or decisions actually change. Do not create an ADR for every choice.

Introduce build targets, dependency managers, CI, image regression, benchmarks or delivery automation when they remove repeated work or protect a stable capability. [Engineering workflow research note](../learning/notes/2026-12-15-graphics_research_and_engineering_workflow.md) records candidate approaches; it is not a mandatory implementation plan.

For the next suggested formal renderer task, see [next steps](roadmap/next_steps.md). It does not restrict independent research.

## Optional Git reference

For an isolated local branch, a simple linear workflow is:

```bash
git switch -c render/example
# edit, check, commit selected changes
git switch main
git pull --ff-only
git merge --ff-only render/example
```

If fast-forward is not possible, review the divergence and choose an appropriate merge or rebase. Delete the temporary branch only after confirming its work is preserved.

The [previous detailed workflow](https://github.com/beadx6ggwp/Pixel-Renderer/blob/0284e07c864eb5651f120bce9e13d079aca2872a/docs/DEVELOPMENT.md) remains available for historical rationale and examples; this file is the current lightweight policy.
