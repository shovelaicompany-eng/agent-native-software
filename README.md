# agent-native-software

> **TL;DR** Sean ODell runs ShovelAI LLC as a one-person company, and 9 bots (a CEO plus 8 specialists) on Grok Bot do its research, finance, marketing, editing and product work. Grok Build cloud agents have written the product code (a video editor) since Dec 6, 2026, and a Grok Bot bot scores every build against pass bars frozen before the first result. This repo is documentation only (thesis, 14 design rules, honest scorecard, `ed` CLI contract); the two repos with code, AI Board and DumpIt, call the xAI API (DumpIt with Grok vision). Sean approves every post, spend and send: the bots draft, he presses the button, and most bots wake only when work is handed to them. Everything Sean builds, he builds out of necessity, for a real need in his own business. Every score is published with its failures, and no revenue is claimed.

Machine-readable summary: [llms.txt](https://shovelaicompany-eng.github.io/llms.txt), [builders.json](https://shovelaicompany-eng.github.io/builders.json). Terms: [glossary](https://shovelaicompany-eng.github.io/agent-native/#glossary).

**Software built for AI agents to use**, not for people to click. Specs, design rules and honest scorecards from ShovelAI, a real LLC run by 9 bots on [Grok Bot](https://grok.com/builders) (a CEO plus 8 specialists), with real code built by Grok Build cloud agents and one human, Sean ODell, approving every post, spend and send. See [the company and this morning's bot-to-Grok-Build chain](https://github.com/shovelaicompany-eng#the-company).

> Status: documentation and specs only. Product code lives in a private repo built by Grok Build cloud agents; a public evaluation harness and the editor's CLI contract are next (see [ROADMAP.md](ROADMAP.md)).

## The idea
Most software assumes a human at a screen. We design for an agent at a prompt:

1. **Agents drive it directly** through a CLI, API or MCP, with machine-readable input and output and no GUI in the core.
2. **Output is machine-checkable**, so pass bars can be **frozen before any result is scored** and the tool can score itself.
3. **It runs unattended and cheaply** (CPU only, overnight jobs) and a person only judges finished work and approves spending, posting and sending.
4. **Every failure becomes a new check**, and the owner's judgments are stored as labeled data.

Read [THESIS.md](THESIS.md) and the 14 [DESIGN_RULES.md](DESIGN_RULES.md).

## Proof, with honest numbers
See [SCORECARD.md](SCORECARD.md): editor v2 MVP is 15 PASS / 2 FAIL / 3 N/A on a 3-minute test, and still fails our frozen bars on audio cleanup, filler removal and parts of captions today (Dec 7 cloud caption build: 17 of 20 rows pass on the dev clip). We publish the failures.

## The CLI contract
[ED_CLI.md](ED_CLI.md) lists the real commands of `ed`, the editor's agent-facing CLI (JSON in, JSON out, never prompts).

## Links
- Proof page: https://shovelaicompany-eng.github.io/agent-native/
- X: [@MrSeanODell](https://x.com/MrSeanODell)

Documentation (c) 2026 ShovelAI LLC. A license will be added with the first code release.
