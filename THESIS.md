# Thesis: agent-native software

Written Dec 6, 2026 by Sean ODell (owner, ShovelAI LLC), extended with measured evidence on Dec 7.

ShovelAI builds software meant for AI agents and subroutines, not humans: **no GUI, driven by API or CLI, self-scoring, running unattended (for example overnight), with no GPU.** First proof: Editor v2 (keying, cutting, captions and audio on CPU, scored by bots).

**Why it matters.** It saves human hours, runs on cheap hardware, and matches the shift from the OS and GUI to an AI interface. A tool an agent can run, check and repair on its own is a tool one person can multiply.

**The loop.** The products also take in data, adjust and improve themselves: score, find the failing check, hand a spec to a coding agent, re-score. Today the loop is bots plus scores plus Grok Build cloud-agent fixes with the owner as final judge. It is not fully automatic; the goal is to close more of it over time. The moat is accumulated test data and the owner's judgment log.

## What our own measurements say (Dec 7)
- **Where the thesis holds:** defects that can be measured against an outside reference (loudness, sync, frame counts, determinism, caption timing, word errors) can be checked automatically, so pass bars can be frozen first and builders can iterate against them.
- **Where it is still unproven:** taste (pacing, which take to keep) is not machine-scorable. On 10 owner-flagged regions our checks agreed with the owner at review time on 2, and 4 after adding checks post hoc. Per-run agent token cost is unmeasured.
- **A correction to the first version of the thesis:** a no-GUI interface alone is not the edge. Free headless tools (FFmpeg, for example) often beat a custom implementation. The edge is the verifier plus the owner's judgment data in a narrow, repeated job, wrapped around the best free primitives.
