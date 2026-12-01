# Changelog

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.0.0] - 2026-12-01

### Changed
- Merged with the extended variant into one skill: one pipeline, one file. No more choosing between a base and an extended version; the same file now covers shell/server builds and web-app surfaces.
- Renamed to **security-by-design** to reflect the merge.

### Added
- Field-tested additions from building four tools twice (once without, once with the skill); the differences went back into the skill in generalised form:
  - **Protection potential is method, not tool class**: calibrate by data exposure and capability, not by how big or serious an artifact looks. A small tool handling customer data carries production duties; a hardened tool in one area says nothing about a neighbouring one.
  - **Checklists are instances, the pipeline is the invariant**: on a new surface (browser UI, backend/API, file format, model weights) keep the pipeline and translate the checklist questions, with worked translation examples for browser/HTML and backend/API.
  - **Every measure on every input path**: validation and clamps must cover all input paths — fresh input, locally persisted state, state loaded from a server or another process — not only the one they were written for.
  - **Deciding when the author is not watching**: unattended builds pick the option that does not remove function, document every decision at the spot and in the README, and present a collected decision list for review at the end.
  - **Known limits & accepted risks: minimal template**: one README row per accepted risk (what, why accepted, how mitigated, who decided, when), each with a re-check trigger.
- New direction warning: persisting user data client-side (storage, cache, clipboard output) — say what is stored where, minimise, offer deletion, surface storage errors.
- New anti-pattern: inheriting trust from a neighbouring artifact ("the big tool in this project is hardened, so this small one is fine" — and its reverse).
- Web-app shape added to the worked example (footprint, one warning, one decision, one comment).
- Backend/API checklist instance: one validation layer shared by all foreign-data paths; the trust boundary sits between foreign data and persistent state, not in the browser; rate-limit automatic reactions to fetched data; abuse tests from the attacker's side for every measure.

## [1.0.0] - 2026-11-10

### Added
- Calibrated depth on trigger: Trivial / Ordinary / Risky levels, so the skill stays fast on small tasks and thorough on risky ones.
- The pipeline: recognise → evidence → inform → author decides → document → build (informed release).
- Graduated intervention: Hint / Warning / Stop, with Stop as the only refusal level.
- Pre-build footprint (packages, rights, network, foreign data, failure behaviour) with template.
- Three trust questions for every tool, dependency or service.
- Baseline for downloaded software: five logic questions plus Red Hat / Debian rules.
- Sources beyond the distro: Debian Security Tracker, Ubuntu CVE pages, NVD, curated case lists such as opensourcemalware.com.
- Current-threat check before building (0-days, supply-chain attacks, transport/interpreter issues), with concrete warning examples (xz backdoor).
- Direction warnings table: 14 risky directions with safe alternatives and their cost.
- Worked example (Ordinary level): a backup script run end to end.
- Testing guidance, quick checklists (input, bash, files, rights, supply chain, errors & logging, crypto), anti-patterns, boundaries.

### Notes
- Origin: a real incident where a fast web answer missed open CVEs in a local-AI stack; pushback produced the evidence, the evidence produced the methodology.
- Design principle: security consults, never blocks. Slower is safer, but the check happens once where it matters, not at every step.
