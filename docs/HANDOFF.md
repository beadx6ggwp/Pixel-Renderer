# Pixel-Renderer Handoff

Last updated: 2026-12-15

Use this only when resuming after a long gap, moving machines or reconciling stale context. It is not a mandatory startup checklist.

## Resume

Check the local branch, working tree and recent commits first:

```bash
git status --short --branch
git log --oneline --decorate -5
```

Fetch/pull only when appropriate for the current worktree and user authorization. On Windows see the [build instructions](../README.md). Authentication and toolchain configuration may differ by machine.

## Last recorded context

The formal source was an early Win32 CPU renderer with DIBSection, Clear/SetPixel, line drawing and basic triangle fill. Verify the current source and build state before relying on this snapshot.

The research direction is selective reimplementation, progressive abstraction and independent experiments. See [project map](PROJECT_MAP.md) and [research notes](../learning/notes/README.md). The suggested next formal renderer slice remains [screen-space raster baseline](roadmap/next_steps.md); other learning is not gated on it.

No new build or runtime verification is claimed by this documentation update.

## Useful entry points

- [README](../README.md): build and current overview.
- [Docs index](README.md): relevant technical contracts and decisions.
- [Development](DEVELOPMENT.md): lightweight workflow.

Only add handoff details that would be difficult to recover from source, commits or existing docs, such as an active blocker or an unfinished investigation. Remove stale session-specific context when it is no longer needed.

[Previous detailed handoff](https://github.com/beadx6ggwp/Pixel-Renderer/blob/0284e07c864eb5651f120bce9e13d079aca2872a/docs/HANDOFF.md) is historical context, not a current checklist.
