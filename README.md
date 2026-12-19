# Agent Ecosystem Scan

**A daily, evidence-checked digest of what developers are actually achieving with AI coding agents — real vs hype, with adoption points you can ship.**

Every morning this repo gets one new file: a scan of the last 24–48 hours of
attention in the agent ecosystem (GitHub, releases, discussions), verified by
opening every source, reviewed claim by claim, and distilled into a short list
of adoption points. No launch-post recycling, no star-count worship: a find
needs a hard attention signal, and every verdict says what the hype omits.

## Read the latest

- Latest digest: [`scans/scan-2026-12-19.md`](scans/scan-2026-12-19.md)
- All digests: [`scans/`](scans/) — one file per day, since 2026-11-20
- Adoption backlog: [`ADOPTION-BACKLOG.md`](ADOPTION-BACKLOG.md) — every
  adoption point ever distilled, as a checklist, with shipped items marked
  (project, version, commit)

## What a digest contains

1. **Theme + summary** — the day in three lines.
2. **Top finds (5–8)** — link, attention numbers (stars, forks, trending,
   discussion), what it does, what is real, what is hype or missing, license,
   maintenance state, and a verdict: **ADOPT / WATCH / SKIP**.
3. **Best of the best — adoption points (3–5)** — concrete, numbered, each
   mapped to the exact file/kit/project it improves.
4. **Skipped / hype list** — one line each, so you know what was rejected and why.

## Lanes covered

1. **Token optimization** — context engineering, caching, compression, routing,
   cheaper models for sub-tasks.
2. **Agent orchestration** — multi-agent systems, sub-agents, PM/worker patterns.
3. **Agent harnesses** — loops, scaffolding, verification, evals, guardrails,
   control planes.
4. **Agent factories** — systems that build, spawn, or manage other agents.
5. **Adjacent** — agent memory, skills/plugins, MCP servers, coding-agent
   workflows, when they clearly serve one of the four lanes.

## Rules the scan follows

- **Verify before including.** Every find is opened and read; nothing is listed
  from a search snippet alone.
- **Attention is measured, not claimed.** Stars/forks/trending/discussion with
  numbers, or it doesn't make the digest.
- **Claim by claim.** Author benchmarks are labelled as author benchmarks.
  Percentages without replication are appetite signals, not proof.
- **Reading only.** The scan never installs or runs third-party code, and never
  stars/forks/follows on anyone's account.
- **Adoption points are written in our own words** and land in real projects;
  shipped ones are checked off in the backlog with version and commit.

## Where adoption points land

The scan feeds a small family of open-source projects, and the backlog records
exactly which point shipped where:

- [claude-agent-team](https://github.com/Sangeeth-Talluri/claude-agent-team) —
  a team of AI agents that builds software end-to-end (roles, playbooks,
  guardrails, verification).
- OpenAgentHarness, OpenSoftwareFactory, and a student-product testbed get the
  harness/factory/product-shaped points; see the backlog for the receipts.

## History

Digests from 2026-11-20 to 2026-12-12 were originally published inside
`claude-agent-team/daily-scan/` and moved here on 2026-12-12 so the agent-team
project and the scan each stand on their own. Content is unchanged; the full
commit history of those files remains in the original repository.

## License

MIT — see [LICENSE](LICENSE). Digests quote sources briefly with attribution;
linked projects keep their own licenses.
