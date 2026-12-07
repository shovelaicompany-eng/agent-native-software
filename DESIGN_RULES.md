# Agent-native software: 14 design rules (ShovelAI, Dec 6, 2026)

Every tool ShovelAI builds follows these rules. A design that breaks one needs a written reason.

1. **Agents are the user.** The core is driven by an agent through a CLI, API or MCP, with machine-readable input and output. No GUI in the core.
2. **A thin human layer only.** People see results, approve, and give feedback. Nothing a person has to operate step by step.
3. **Cheap hardware.** Ordinary CPUs or a cloud box. No GPU or special hardware unless it is essential and the payoff is proven.
4. **Runs unattended.** Long jobs run overnight or in the background. Measure the human hours saved, not raw speed.
5. **Checks itself.** Every output is scored against explicit checks before a person sees it, and only passing work is escalated.
6. **Learns the owner's judgment.** Every piece of human feedback is stored as labeled data. Track how often the checks agree with the person and tune toward it, so feedback shrinks over time.
7. **Gets better every round.** Every failure becomes a new check or rule, so the same mistake never ships twice.
8. **Quality bar: indistinguishable from expert work.** Judged by its own checks and the owner's eye. Never lower the bar to ship.
9. **One input, many outputs.** A single source (a shoot, a dataset, a run) yields every format needed.
10. **Near-zero cost per use.** After the build, each extra run costs almost nothing.
11. **Data is the moat.** Our own results, feedback and pattern libraries feed it and are kept consistent.
12. **Built properly.** Real code lives in a private repo built by Grok Build cloud agents, with versioned releases, checksums and a release gate.
13. **Safe by default.** Posting, sending, spending and deleting always stop for a human approval. No secrets in output; platform rules and rate limits respected.
14. **Beat the best at every layer.** Each layer (for the editor: keying, plates, scoring, cuts, captions, audio) must beat the best competing product at that layer, paid tools included, in a blind head-to-head on the same inputs. A layer that loses does not ship until it wins.
