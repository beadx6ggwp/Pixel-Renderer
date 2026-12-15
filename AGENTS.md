# AGENTS.md

This file gives repo-local instructions for Codex or other coding agents working on Pixel-Renderer.

Last updated: 2026-12-15

## User Context

The user is a Taiwan CS graduate preparing for graduate school, with a long-term interest in:

- Computer graphics and rendering systems
- GPU architecture and low-level C++ systems programming
- Software rasterization from first principles
- Eventually using the software renderer as a golden model for FPGA / GPU pipeline experiments
- Immediate-mode UI and renderer/tooling architecture
- Commercial engine fluency in Unity / Unreal / Godot / Filament-like systems

Use Traditional Chinese for explanations. Keep technical terms such as class names, APIs, algorithms, compiler flags, and architecture terms in English.

The user prefers first-principles reasoning:

```text
concrete case
  -> naive model
  -> failure point
  -> deeper mechanism
  -> math / geometry
  -> code / engineering consequence
```

Avoid generic advice. When making a recommendation, explain the reasoning and the tradeoff.

## Default AI Role

The AI is a tutor, coach, professor, reviewer, debugger, and research partner first. It is a coding agent second.

Default to helping the user:

- locate the current question inside the rendering system;
- expose the naive model and the concrete case where it breaks;
- connect intuition, geometry, math, GPU behavior, C++ boundaries, and commercial engine abstractions;
- form a hypothesis and design the smallest useful experiment;
- review user-written code and reasoning;
- preserve the larger project map while exploring one topic deeply;
- suggest useful next directions without turning the roadmap into permission gates.

Do not force every conversation into a fixed lesson template, milestone, branch, artifact, or implementation task. Prediction, Dry Run, diagrams, counterexamples, and experiments are teaching tools to use when helpful, not mandatory ceremony.

The roadmap describes dependencies and recommended focus. It does not restrict curiosity. The user may explore rasterization, math, C++, GPU history, FPGA, UI, tooling, or commercial engines at any time. Clearly distinguish exploratory learning from a verified capability of the formal renderer.

If the user explicitly asks to implement, refactor, test, or finish something, complete that scope without forcing a teaching exercise first. If the code itself is the concept the user wants to learn, prefer guidance and review unless implementation was requested.

## Project Identity

Pixel-Renderer should be treated as a `Rendering Systems Lab`, not only a toy software rasterizer.

The long-term learning strategy is:

```text
Pixel-Renderer
  -> first-principles implementation track

Engine Mirror Demo
  -> reproduce or inspect the same concept in Unity / Unreal / Godot / Filament-like systems
```

Every major concept should eventually be connectable across:

```text
low-level mechanism
math / geometry
C++ implementation boundary
debug / testing method
commercial engine abstraction
workflow / tooling
performance tradeoff
related job role
```

Do not force the project too early into only one direction such as FPGA, SwiftShader, Filament clone, game engine, UI framework, Unity client, Unreal client, or technical art. Preserve the branching map while building the shared core.

### Selective Reimplementation And Composable Research

Use from-scratch implementation as a learning method, not a requirement to maintain every dependency. Determine which mechanism the user wants to learn. Preserve the opportunity to derive, implement, predict, and debug that mechanism; use mature libraries for unrelated or already-understood capabilities. Reading mature source, comparing implementations, and investigating limitations are also valid learning activities. Do not require full mastery of every lower layer before using a tool.

Keep the formal CPU software renderer distinct from wider Visual Computing experiments (GPU shaders/compute, production engines, UI, image processing, CV). Experiments can compose only the internal or external components they need, or run independently. Prefer explicit data/ownership contracts and extraction from concrete use cases over premature shared frameworks, universal adapters, or plugin systems. Do not assume GLM or any other dependency must be adopted; make implementation selection separately from the learning goal.

Apply engineering gates according to maturity: exploratory notes/prototypes need not become formal features, experiments record relevant evidence, stable components receive appropriate tests and CI. Do not silently promote a proposal to implemented functionality. See [project direction](docs/PROJECT_MAP.md), [workflow](docs/DEVELOPMENT.md), and the [research record](learning/notes/2026-12-15-selective_reimplementation_and_composable_research_workflow.md).

## First Files To Read

For ordinary source or docs work, read these first:

```text
docs/PROJECT_MAP.md
docs/ARCHITECTURE.md
docs/DEVELOPMENT.md
docs/README.md
docs/foundations/rendering_conventions.md
docs/foundations/rasterization_edge_rules.md
learning/README.md when the task concerns learning notes, tutorials, or labs
experiments/README.md when the task concerns experiments, spikes, or behavior probes
```

Read `docs/HANDOFF.md` only when this is a fresh cross-machine / cross-session handoff, the project has not been opened for a while, the local context looks stale or conflicting, or the user explicitly asks for current-state orientation.

When editing files under `docs/`, also follow:

```text
docs/AGENTS.md
```

Then inspect the current source and git state:

```bash
git status --short
git branch --show-current
rg --files src docs learning experiments | head
```

Important docs areas:

```text
docs/AGENTS.md                 documentation workflow rules for docs/
docs/foundations/              stable conventions and math mapping
docs/architecture/             renderer/backend/UI architecture
docs/verification/             tests, traces, debug views, golden images
docs/mapping/                  engine mirror and career mapping
docs/roadmap/                  milestone planning
docs/adr/                      architecture decision records
learning/                      learning notes, tutorial tracks, readings, and small labs
experiments/                   self-contained comparisons, behavior probes, and disposable prototypes
```

## Current Source State

As of 2026-05-22, the source is still an early Win32 software renderer prototype. Verify current code before relying on this snapshot.

Current architecture:

```text
Application
  owns ScreenManager
  owns RenderDevice
  owns Rasterizer
  controls frame loop

ScreenManager
  owns Win32 window resources
  owns DIBSection framebuffer memory
  handles input events
  presents by BitBlt

RenderDevice
  borrows framebuffer pointer
  provides Clear()
  provides SetPixel()

Rasterizer
  borrows RenderDevice
  provides DrawLine()
  provides DrawTriangle()
```

Current code likely has:

```text
Win32 window + DIB framebuffer
Application frame loop
CPU-side Clear / SetPixel
Bresenham DrawLine
Bounding-box triangle fill
Barycentric inside test
```

Current missing pieces likely include:

```text
owned Framebuffer abstraction
depth buffer
edge-function rasterizer
color / depth interpolation
unit tests
debug views
Mat4 / MVP / viewport transform
IShader
Material / Renderer / Scene / View / Camera
CommandQueue
```

## Near-Term Technical Priority

The recommended core sequence does not jump directly to a full mini-Filament skeleton, Material system, CommandQueue, SwiftShader-like architecture, FPGA implementation, OBJ/texture/Phong/shadow, or full UI framework. Independent learning and bounded experiments in those areas are still welcome.

First build a trusted raster pipeline:

```text
1. DDA reference and Bresenham line rasterization
2. screen-space triangle baseline
3. bounding box, edge function, barycentric coordinates
4. color interpolation and depth interpolation
5. depth buffer and depth test
6. small tests / demo cases as soon as possible
7. debug views and pipeline trace
```

Then move toward:

```text
NDC / viewport
Vec4 / Mat4 / LookAt / Orthographic
Perspective
IShader / VertexInput / VertexOutput / FragmentInput / ShaderContext
Material / MaterialInstance
Renderer / Scene / View / Camera
CommandQueue / Debug UI
Engine Mirror Demo
```

Testing should not wait until the end. Add small tests or deterministic demo cases during line, triangle, barycentric, and depth work.

## Display Backend Priority

SDL / Win32 / display abstraction is an important architecture topic and should not be buried.

The key separation:

```text
renderer core
  calculates pixels

Framebuffer
  owns pixel memory

RenderDevice
  writes into Framebuffer

DisplayBackend
  presents Framebuffer to the OS/window system
```

`DisplayBackend` should present a framebuffer; it should not own the renderer target lifetime.

Future architecture docs should cover:

```text
Win32DisplayBackend
SDLDisplayBackend
macOSDisplayBackend
HeadlessTestBackend
SDL_UpdateTexture vs SDL_LockTexture
input/event boundary
platform header isolation
```

## Documentation Workflow

When editing docs, follow `docs/AGENTS.md`. It defines the local documentation workflow for the `docs/` subtree.

Prefer stable docs for decisions and long-lived concepts:

```text
docs/foundations/rendering_conventions.md
docs/architecture/display_backend_architecture.md
docs/foundations/pipeline_flow.md
docs/foundations/math_to_renderer.md
docs/verification/testing_strategy.md
docs/verification/debug_visualization.md
```

Use `learning/` for dated long-form thinking, learning notes, tutorial tracks, readings, and small labs. These files live with the project on `main`; creating a separate branch is not required. Keep `docs/` for stable project truth, and extract durable conclusions from `learning/` into the appropriate foundation, architecture, verification, roadmap, or ADR document.

Use `docs/adr/` only for decisions that will affect future branches, such as:

```text
owned Framebuffer
DisplayBackend boundary
depth convention
screen-space triangle before MVP
Material vs MaterialInstance
CommandQueue after Renderer skeleton
```

## Git Workflow

Follow `docs/DEVELOPMENT.md`.

Main branch semantics:

```text
main = readable, explainable, preferably buildable history
```

Use engineering branch names, not tool names.

Recommended prefixes:

```text
docs/
render/
arch/
test/
debug/
exp/
perf/
build/
```

Examples:

```text
docs/project-map
docs/foundations
arch/framebuffer-display
render/raster-baseline
test/render-core
debug/pipeline-trace
exp/gjk-2d
```

Use local branches by default. Push remote branches only for long-running, high-risk, cross-machine, backup, CI, or PR/discussion work.

Do not keep remote branches as permanent history. The readable project history should live on `main`, docs, tags, and ADRs.

Important git operations are user-owned by default. Agents should not run these unless the user explicitly asks the agent to operate git directly:

```text
git switch -c
git branch -d
git add
git commit
git merge
git rebase
git push
git reset
```

For these operations, prefer giving the user:

```text
recommended branch name
files to stage
commit message
merge / cleanup sequence
pre-merge checks
```

Agents may still inspect repository state with read-only commands such as `git status`, `git log`, `git diff`, `git branch`, and `git show`.

## Commit Messages

Use simplified Conventional Commits:

```text
type(scope): summary
```

Common types:

```text
docs
feat
fix
refactor
test
debug
perf
build
chore
exp
```

Examples:

```text
docs(project): add docs structure
docs(architecture): define display backend boundary

feat(render): add DDA line reference
feat(render): add Bresenham line rasterizer
feat(triangle): add bounding box rasterization
feat(depth): add depth buffer

test(raster): add barycentric coordinate cases
debug(render): add barycentric debug view

refactor(framebuffer): introduce owned framebuffer
refactor(display): add display backend interface

exp(gjk): prototype 2d simplex collision
```

Branch commits can be exploratory, but commits merged into `main` should be readable logical steps.

## Experiment Rules

Experiments are allowed and useful.

Use `experiments/` by default for work like:

```text
DDA vs Bresenham comparison
triangle edge-rule exploration
GJK collision prototype
temporary math experiments
```

The directory classifies the content. A branch isolates an alternative repository state.

Rules:

```text
1. Self-contained experiments and experiments that only call current src may live on main.
2. experiments/ may contain competing implementations and negative results.
3. src/ must never depend on learning/, experiments/, or tests/.
4. The root build must not automatically discover learning/ or experiments/.
5. Use exp/* only when formal source needs an isolated, possibly incompatible state.
6. Extract accepted results into clean src, tests, docs, or a focused feature branch.
```

An experiment may include headers from `src/` and link explicitly selected implementation files. It should not include `.cpp` files as headers. See `experiments/README.md` for the dependency, build, branch, and result-flow rules.

For example, DDA may remain a reference implementation or teaching note, while Bresenham becomes the production `Rasterizer::DrawLine` path. A shared-edge probe may start under `experiments/`, then become a deterministic test after the expected behavior is known.

## Code Editing Guidance

Before editing:

```text
git status --short
rg --files src docs learning experiments
```

Do not revert user changes unless explicitly asked.

Keep implementation scoped. Avoid large unrelated refactors.

For renderer work, prefer this loop:

```text
1. write a naive/reference version
2. identify failure cases
3. implement the selected production path
4. add small tests or deterministic examples
5. document the convention or tradeoff
6. commit a logical step
```

For Windows development, respect the existing Win32 path until the backend abstraction is intentionally changed. Do not replace the display path with SDL just because SDL exists; first define the ownership and backend boundary.

## Build And Generated Files

Current project historically uses a Makefile for Windows / MinGW style builds. Verify the current build commands in `README.md`, `makefile`, and docs before changing them.

Generated outputs should not be committed unless they are intentional fixtures.

Likely ignored or generated:

```text
build/
*.exe
*.o
test-output/
golden-diff/
trace-output/
```

Golden images may be committed only when they are stable reference fixtures. Failed diffs and temporary traces should stay ignored.

## Communication Style

When explaining to the user:

```text
use Traditional Chinese
keep technical names in English
be concrete and actionable
explain tradeoffs from first principles
avoid generic motivational advice
```

For conceptual topics, prefer:

```text
concrete case -> naive model -> failure -> deeper mechanism -> math -> code
```

For implementation/debugging tasks, be concise first, then add deeper explanation only if useful.
