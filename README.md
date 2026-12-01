# security-by-design

**How to build securely with AI: consults instead of blocks, informed decisions, proportionate guardrails.**

A portable skill file (SKILL.md) for AI assistants. It encodes a working methodology for building, scripting, installing and deploying things *with* an AI, without getting crippled by paranoia and without trusting blindly.

This is the merged successor of *security-methodology* and its extended variant: one pipeline, one file, no choosing between a base and an extended version. The field-tested additions (v2.0.0) come from building the same tools twice, once without and once with the skill, and generalise the pipeline beyond its original shell/server habitat to web apps, browser UIs and unattended builds.

## Why

The skill was born from a real incident: someone asked their AI assistant for a lightweight, secure local AI setup and got a fast, confident answer pulled from the web. Only pushback uncovered open CVEs, a vulnerable loader and missing hardening. The lesson became a methodology, and the methodology became this skill:

> A quick answer pulled from the web is a draft, not an answer. "Open source" means inspectable, not inspected. Security that kills the function is a failure.

## What it does

- **Calibrated depth** — on trigger, the assistant decides: trivial task (stay fast), ordinary task (footprint + warnings), risky task (full pipeline). Scales with the task, not with paranoia. The calibration table is the first thing the skill reads.
- **The pipeline** — recognise → evidence → inform → author decides → document → build. Informed release instead of refusal, with a worked example at ordinary level (backup script and web-app shape).
- **Graduated intervention** — Hint / Warning / Stop. Stop is the only refusal level, and it is rare.
- **The footprint** — a short summary of packages, rights, network, foreign data and failure behaviour *before* code exists.
- **Three trust questions** — where does the trust come from, what is the evidence (CVEs, trackers, incident history), what do the distro maintainers say. For every dependency, tool or service.
- **Baseline for downloaded software** — five logic questions plus the Red Hat / Debian tradition: everything downloaded is untrusted, security is layered, distro repos first.
- **Current-threat check** — supply-chain attacks, fresh 0-days, transport and interpreter issues move faster than patch cycles; one check before building, turned into concrete warnings (xz-backdoor lessons, opensourcemalware.com).
- **Agent-era threat modelling** — agents are opportunistic, not sophisticated; attacks chain layers; rank threats by the convenient path; a design needs both probability reducers (P) and damage limiters (S); assumption half-life with re-check triggers.
- **Isolation boundaries** — the channel inventory: intentional and unintentional channels across every VM, container or sandbox boundary.
- **Direction warnings** — 16 risky directions (root, injection, /tmp, secrets, listeners, destructive automation, client-side persisted user data, …) with the safe alternative and its cost.
- **Checklists, anti-patterns, boundaries** — including the meta-rule: *pushback is the signal that a claim lacked evidence; produce the sources, then the author's decision stands.*

### Field-tested additions (v2.0.0)

- **Protection potential is method, not tool class** — what decides is what an artifact touches (data, surfaces, rights), not how big or serious it looks. A hobby tool handling customer names carries production duties; a hardened tool in one area says nothing about a neighbouring one. Never inherit trust from a neighbouring artifact.
- **Checklists are instances, the pipeline is the invariant** — on a new surface (browser UI, backend/API, file format, model weights) keep the pipeline and translate the checklist questions; examples for browser/HTML and backend/API included.
- **Every measure on every input path** — a validation or clamp guarding only the path it was written for is half a measure; fresh input, persisted state and server-loaded state pass the same limits.
- **Deciding when the author is not watching** — unattended builds pick the option that does not remove function, document every decision at the spot, and present a collected decision list for review at the end.
- **Known limits & accepted risks** — a minimal README template, one row per accepted risk, each with a re-check trigger that keeps the row honest.

## Using it

The file is plain markdown and works with any assistant that supports instruction files or skills:

- **Thaura**: Plugins › Skills › add skill (name + description from below, body = SKILL.md).
- **Claude / Claude Code**: drop it in as a skill or paste it into `CLAUDE.md` / project instructions.
- **ChatGPT / others**: paste the body into custom instructions or a project instruction file, or reference it at the start of a session.

Suggested description (the trigger line):

```
Merged successor of security-methodology and its extended variant: one pipeline (recognise → evidence → inform → author decides → document → build) with calibrated depth, footprint, trust questions, supply-chain baseline, agent-era threat modelling, direction warnings incl. web apps, checklists as surface instances, unattended-build decisions and accepted-risks template. Use whenever building, scripting, installing or deploying anything, adding a dependency or downloading software/model files, or judging whether a tool or source is trustworthy — even when security is never mentioned. Security consults, never blocks.
```

## Status

v2.0.0 — in active use. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).
