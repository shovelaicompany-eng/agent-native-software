# `ed`: the editor's agent-facing CLI

Design: **one CLI, JSON in and JSON out, never prompts, machine-readable errors.** The same functions are available from Python. Edits are typed operations on an OpenTimelineIO timeline; each operation has a reason, an inverse (undo) and frame-exact rational time.

## Implemented in the MVP (Dec 5)
| Command | What it does |
|---|---|
| `ed create <project> <media...>` | create a project, probe and hash media |
| `ed apply <project> <ops.json>` | validate and apply operations; reject invalid ones (for example a cut inside a word) |
| `ed undo <project>` / `ed validate <project>` / `ed log <project>` | undo the last operation; check the timeline; list the operations log |
| `ed plan <project>` | build a render plan with content-hash segment keys |
| `ed render <project>` | deterministic, resumable segment-cached render |
| `ed verify <project> --scratch <dir>` | prove two fresh renders are identical |
| `ed export <project> <dir>` | export for Premiere (xmeml), OTIO, EDL |
| `ed score-render <project> <render> --out <dir>` | write a scorecard (loudness, sync, frame count, cuts, captions, picture) |

## Specified, not yet built
`ed analyze`, `ed propose --policy`, `ed lint`, `ed preview`, `ed look` (frames, edge crops, heatmaps for the agent), `ed diff`, `ed explain`, `ed budget`, and `ed learn` (turns the owner's Premiere edits into regression tests).

Since Dec 6, 2026 the code is in a private repo built by Grok Build cloud agents (the Dec 5 MVP was built on the box by the Editing bot); a sanitized public version is on the [roadmap](ROADMAP.md).
