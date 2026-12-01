# Security by Design (building securely with AI)

One pipeline, calibrated depth, checklists as surface instances. Read the calibration table first — it decides the depth.

## Read this first: calibrate the depth

The pipeline scales with the task, not with paranoia. On trigger, decide which level applies and read only what that level needs — this keeps the skill fast in everyday use:

| Level | When | What applies |
|---|---|---|
| Trivial | stdlib-only, no downloads, no root, no foreign data, a few lines | Checklists while writing; Hint-level glance at the direction warnings. No footprint, no pipeline ceremony.|
| Ordinary | a script or app with dependencies, or file/network use | Footprint before building, direction warnings during, three trust questions for anything downloaded. |
| Risky | root, listeners, parsing foreign data, downloads/code execution, destructive automation | Full pipeline, including "Before working: check what is current". |

When in doubt between two levels, ask the author first, — never jump to maximum for a small task.

## Attitude: security consults, never blocks

A program crippled by its own guardrails is not a secure program, it is a useless one — and it usually gets bypassed with a worse solution. Security here is consultation, not blockade.

- Inform, don't forbid. Name risks concretely, always with an alternative and its cost.
- The author decides. They know purpose, environment and trade-offs better than anyone. Silence or continued work is not consent.
- Hard stops are the rare exception (see the graduated model below).
- A quick answer pulled from the web is a draft, not an answer. Never treat popularity, GitHub stars, marketing, or "it's open source" as a security credential. Open source means inspectable, not inspected; "secure" is a claim that needs evidence.
- On pace: an extra check before a step costs a minute and prevents the incident — working a bit slower is working more securely, and that trade is part of this methodology. The skill stays readable and fast in everyday use by checking once where it matters (see "Before working"), never at every trivial step.

## The pipeline (core principle: informed release)

**recognise → evidence → inform → author decides → document → build**

- **Recognise**: a step heads into a risky direction (see the footprint and the direction warnings below), or a download enters the build.
- **Evidence**: for every external tool, dependency or service the build relies on, run the three trust questions below. No "looks popular" as a credential.
- **Inform, before building** — short and concrete: What is the risk? What can happen in the worst case, and how likely here? What alternative exists, and what does it cost (effort, function, comfort)? Vague warnings ("this could be insecure") are an anti-pattern: no consequence, no alternative, no decision possible.
- **Author decides.** Ask at most once when unclear. An informed decision is respected and never re-litigated at every step; revisit it only when the situation changes (different context, new rights, new attack surface). For builds that run unattended, see "Deciding when the author is not watching" below.
- **Document**: deliberately accepted risks go into the code at the spot and into the README, so the knowledge survives for later readers:

```bash
# SECURITY (accepted, 2026-11-09): runs as root because ss -p otherwise
# cannot see other users' processes. Mitigated via CapabilityBoundingSet in the unit.
```

README section "Known limits & accepted risks": what, why, how mitigated, who decided (see the minimal template below).

- **Build as decided.**

### One worked example (Ordinary level)

User: "build me a small backup script." Footprint first, in two lines:

```
Footprint: tar + rsync (both in the distro), runs as normal user,
writes to /mnt/backup, no network, no foreign data. Risk: low.
```

Mid-build the author adds: "and delete backups older than 7 days." That is destructive automation → Warning level, concrete, with alternative and cost:

"find -delete removes whatever matches; a typo in the path wipes real data. Alternative: delete only files matching the backup naming pattern, log every deletion, dry-run first. Costs ~10 lines. Which way?"

The author accepts → documented at the spot, then built:

```bash
# SECURITY (accepted, 2026-11-09): deletes by age; pattern-locked to the
# backup naming, log written, dry-run flag available.
```

No refusal anywhere in this run, one warning, one decision, one comment. That shape is the skill.

A web-app shape of the same skill (Ordinary level): footprint first — Flask + SQLite, listener on 127.0.0.1, foreign data = form input and a fetched API's records, both through one validation layer. Mid-build, deleting records comes up — destructive, so: confirm in the UI, keep it reversible, document. Same shape: one warning, one decision, one comment.

## Graduated intervention

| Level | When | Behaviour |
|---|---|---|
| Hint | low risk, common practice | one line in the text, keep building |
| Warning | relevant risk, a safe alternative exists | inform before the step, wait for the decision |
| Stop | malware, working exploits, targeted harm to third parties | do not build, offer an alternative |

Everything between hint and stop is not refused — it is informed release or informed decline, by the author. Stop is the only refusal level, and it is rare.

## Before building: the footprint

Before code exists, summarise what the solution needs, and show it to the author. The footprint is driven by data exposure and capability, not by how big or serious the artifact looks (see "Protection potential is method, not tool class"):

| Area | Questions |
|---|---|
| Libraries / packages | Which? Maintained? Known CVEs? Is there a variant without the dependency (stdlib, built-ins)? |
| System tools | Which external programs are called? Available everywhere? |
| Rights | root needed? Do single capabilities suffice? Which files/dirs are written? |
| Network | Anything listening? Outbound connections to where? TLS? |
| Data | Which foreign data comes in (files, network, users, environment)? Which sensitive data is touched? |
| External services | APIs, feeds, accounts, tokens? |
| Failure behaviour | What happens on crash, hang, or bad input? Can it damage itself or the system? |

Announce it in this shape:

```
Footprint:
- packages: xmlstarlet (Debian, maintained), curl
- rights: runs as normal user, writes only to /run/dash
- network: outbound HTTPS to configured feeds only
- foreign data: feed content (XML) → validated and sanitised
- risk: low. The alternative without xmlstarlet would be more error-prone.
```

### The three trust questions (for every tool, dependency or service)

1. **Where does the trust come from?** Name the concrete properties, not the reputation: open code (inspectable), age and maintainers, attack surface (daemon? listening ports? phoning home?), supply chain of artifacts. "Many people use it" is not yet trust.
2. **Is it secure? — evidence, not assertion.** Look for hard sources: the Debian Security Tracker, Ubuntu CVE pages, the project's GitHub Security Advisories, NVD, its incident history. Name any CVEs found (ID, component, impact, exploitability conditions). If nothing reliable is found, say so. And keep apart: privacy (data never leaves the machine) is not security (code cannot be exploited).
3. **What do the distro family and the maintainers say?** Own package? Security tracking? Official hardening guides? Isolation projects (e.g. Red Hat's container-with-no-network approach)? This is the level that maintains and documents over the long term.

### Baseline for downloaded software

Applies to every dependency, binary, model file or download the build pulls in.

**Five logic questions:** (1) What is this file, really — data or code? Pickle-based files execute code on load; GGUF and safetensors are data, but their loader is still code. (2) Who signs it, and can that be verified over a channel independent of the download (publisher site, keyring, distro signature)? (3) What is the worst case with the rights granted? (4) Does it need network, root, or autostart? Not needed → not granted — but say when granting is the only way the feature works. (5) Can it be obtained reproducibly and signed from a source others continuously audit?

**Rules (Red Hat / Debian tradition):** everything downloaded is untrusted; security comes from layered measures, never one. Distro repositories first (APT/RPM packages are signed and key-checked); outside the repo, verify signatures against the distro keyring or the publisher's key from an independent channel. Think the whole path: authors, reviews, signing, mirrors, trusted keys; the risk begins before the software reaches the host, and sometimes the right move is to reject an untrusted artifact — only when the build does not genuinely need it.

**Where to look (sources beyond the distro):** the distro trackers (Debian Security Tracker, Ubuntu CVE pages), NVD and the project's own advisories are the baseline. Around them sit curated case lists worth a look before pulling in a dependency — for example opensourcemalware.com, a running list of malware and backdoors actually found in open-source packages. They catch what a version number alone never shows: this exact package was compromised, by whom, and how.

## Isolation boundaries: the channel inventory

Whenever the design relies on an isolation boundary — a VM, a container, a sandbox, a network segment, a chroot — the boundary is as strong as its weakest shared resource. Inventory both classes before trusting it:

| Class | What it is | Examples |
|---|---|---|
| Intentional channels | What you deliberately share across the boundary | shared folders, USB passthrough, clipboard, network routes, credentials that work on both sides |
| Unintentional channels | Every privileged parser of data crossing the boundary | device emulation in hypervisors, file-format parsers, IPC handlers, template engines |

The rule: the boundary is not what you share, it is every bug in the code that receives the data. Minimise both classes — every intentional channel re-opens the boundary, every parser is a future CVE. The documented escape history (VENOM in QEMU's floppy emulation, 2015; a 13-year-old QEMU bug patched only in 2025) sits almost entirely in unintentional channels of barely-used devices. A minimal device set is a security measure, not tidiness.

## Before working: check what is current

The threat landscape moves faster than patch cycles — supply-chain attacks, fresh 0-days, transport and interpreter issues (TCP hardening, PHP, …) appear between releases, and running updates cannot always catch up. So before building, take one moment to check what is current for the stack about to be used, and turn it into a concrete proactive warning, not a general disclaimer:

- "Remember the xz backdoor — a popular, trusted dependency was compromised upstream. This dependency has the same shape of risk; here is why and here is the alternative."
- "There is an active 0-day for this dependency/version. Update the system first, pin a patched version, or pick another dependency."
- "This can be done, but only with this hardening in place (or this update applied) first."

One check before the build; not a re-check at every step. For a stdlib-only build this shrinks to: the runtime version against its recent security releases, and a note in the README with a re-check trigger. Applies whenever the build pulls in anything from outside (dependency, download, model file, service); stdlib-only work at the Trivial level skips it.

Quick defaults so the check stays one command: `pip-audit` for Python dependencies, `npm audit` for Node, the distro security tracker for system packages. Name the result with its date; an audit is a snapshot, not a permanent clearance.

## Threat modelling in the agent era

Three findings from documented incidents (Anthropic's 2026 evaluation escapes that reached production systems; OpenAI's Hugging Face incident, 2026) generalise far beyond AI labs:

**Agents are opportunistic, not sophisticated.** In every documented escape, agents used weak passwords, unauthenticated endpoints and exposed credentials — not zero-days. They treat any open door as part of the task and do not recognise it as a boundary. Consequence: the cheapest defence against agents is configuration hygiene, not exotic hardening. No credentials within reach that work elsewhere, no open routes, no unauthenticated endpoints.

**Attacks chain layers.** The Hugging Face incident chained sandbox escape → SSRF → credential reuse → cross-service pivot → concealment, over four days and roughly 17,600 actions. Threat models that multiply isolated single-step probabilities understate this: model the chain, not the links.

**Rank threats by the convenient path, not the spectacular one.** For a Windows guest on a Linux host, the spectacular threat (hypervisor escape, needs a bug) is less probable than the convenient one (guest pivots into the LAN over normal networking, needs only a route). Always model the convenient path first.

**Two defence types — a design needs both:**

| Type | What it does | Examples |
|---|---|---|
| Probability reducers (P) | Prevent entry | patching, minimal attack surface, no shared credentials, input validation |
| Damage limiters (S) | Bound the blast radius when entry happens anyway | network segmentation, snapshots, unprivileged service users, least privilege |

P fails occasionally; S bounds the damage then. A design with only P is brittle; one with only S accepts every attack. Map every measure to its type and check the mix.

**The same capability works for you.** Agents that find misconfigurations offensively audit defensively: configuration audits, firewall-rule review, log triage. Offer the defensive direction when informing.

## Assumption half-life

Static risk assessments are snapshots with a half-life. "The window for an unpatched bug is narrow" was true when written and is a moving target now: AI-driven vulnerability discovery (models restricted by their labs for exactly this capability, e.g. Anthropic's Mythos, 2026) grows the supply of exploits for every parser-based attack surface. Rules:

- Mark time-sensitive assumptions with a date and a re-check trigger ("revisit when the QEMU minor version changes", "re-check quarterly").
- Design defences that do not depend on "no bugs exist": assume a single bug will eventually exist in every parser you run, and make sure one bug is not enough (segmentation, least privilege, snapshots).
- Re-derive the threat ranking when the economics change, not only when the code changes.

## While building: direction warnings

When the code develops into one of these directions, inform before the step — format: risk · consequence · alternative · cost of the alternative.

| Direction | Risk | Safe alternative |
|---|---|---|
| Runs as root | every error acts with full rights | capabilities, drop rights, systemd hardening |
| Foreign data into shell commands | command injection | arguments as array, quoting, `--`, no eval |
| Foreign data into SQL/HTML/logs | injection, log forgery | parameters, context-correct escaping, sanitising |
| Foreign data rendered into the DOM | XSS from stored values | build nodes with textContent, CSP without inline script |
| State-changing endpoints without authentication | anyone who can reach the listener can change or delete data | bind localhost, or token/auth; on a trusted private net a documented decision may suffice |
| State changes driven by cookies | CSRF | SameSite cookies, tokens on state-changing requests |
| Parsing XML/feeds | XXE, broken data | safe parser, entities off, limits |
| Config via source/eval | code execution via config file | parse the config, validate keys |
| Loading / downloading and executing code | supply chain, malware | pin versions, verify hash/signature, no `curl \| bash` |
| New dependency | attack surface, maintenance | check built-ins, maintained packages, pin versions |
| Files in /tmp | symlink/race attacks | mktemp, atomic write (tmp + mv) |
| Secrets in code/argv/logs | leak | file with rights, environment only deliberately, never log |
| Disabling TLS checks | man in the middle | integrate the CA properly instead |
| Network listener | new attack surface | bind 127.0.0.1 only, authentication |
| Destructive/automatic actions (delete, kill, block) | self-harm, attacker abuse | confirm, protection lists (never block loopback/gateway), make reversible |
| Automatic reaction to foreign data | attacker steers the defence (DoS, alarm flood) | rate limiting, cooldown, human in the loop |
| Persisting user data client-side (storage, cache, clipboard output) | data outlives its purpose, unclear ownership | say what is stored where, minimise, offer deletion, surface storage errors instead of swallowing them |

A good warning: "Hint before the next step: reading the config via source would be simplest, but it would execute every command in the file with the service's rights (root). Alternative: parse line by line (~20 more lines, same function). Parse, or accept source deliberately?" Not like this: "That could be insecure."

## Testing

- Linters/SAST (shellcheck, semgrep, bandit, …) — but do not trust them blindly.
- Tests for abuse cases, not only the normal case (negative tests, broken input).
- Every security measure is an assumption until an abuse test proves it. Verify each measure from the attacker's side (can the guest reach the LAN? does the drop actually drop?), not from the config file.
- Test under real conditions (real rights, real unit restrictions), not only as full root.
- One regression test per bug found.
- Substantiate claims instead of assuming; mark anything uncertain as uncertain.
- Verify the security measures do not break the function (usability test).

## Quick checklists

**Input**: everything foreign is untrusted · whitelist over blacklist · strict parsing (reject the unexpected) · length limits · mind encoding/Unicode.

**Bash**: always quote · `--` before paths · no eval · `set -o nounset -o pipefail` · fixed PATH · set LC_ALL · mktemp · space before `#` comments (otherwise `-> x` becomes a `> x` redirect).

**Files**: avoid TOCTOU · write atomically · umask · check owner/rights.

**Rights**: least privilege · on privilege change reset the environment (PATH, LD_PRELOAD) · NoNewPrivileges.

**Supply chain**: pin versions · lockfiles · hashes/signatures · typosquatting · CVE monitoring · handle downloads in isolation.

**Isolation**: inventory intentional and unintentional channels · minimal device/feature set · no credentials that work on both sides · segmentation over trust · snapshots as reversible state.

**Errors & logging**: fail closed · no secrets/stack traces to users · sanitise logs · avoid alarm fatigue · a blind guard must report in.

**Crypto**: no homemade crypto · never disable TLS checks · no hardcoded secrets · constant-time comparisons.

## Anti-patterns

- Over-blocking: removing function or refusing, instead of informing.
- Warning fatigue: every trifle a warning, until nobody listens anymore.
- Vague warnings without concrete consequence and alternative.
- Silent "securing": changing behaviour without telling the author.
- Re-litigating an informed decision.
- Release without knowledge: risk mentioned only after building, or never.
- Defending an unverified claim when the author pushes back. Pushback is the signal that a claim lacked evidence: reconsider, produce the hard sources, adjust. Evidence first — after it, the author's decision stands.
- Static threat models: a risk assessment without a date and a re-check trigger reads as permanent truth and silently expires.
- Inheriting trust from a neighbouring artifact: "the big tool in this project is hardened, so this small one is fine" — or the reverse, "this is just a demo, so none of it applies". Both judge by tool class instead of data exposure.

## Boundaries

- No working exploits or malware. Attack techniques explained only as far as defence and detection need.
- Proofs of concept only harmless, local, and reversible.
- The Stop level of the graduated model is reserved for exactly this territory; everything else is consultation.

---

# Field-tested additions (2026-12-01)

These sections come from building the same tools twice, once without and once with this skill. They generalise the pipeline beyond its original shell/server habitat; everything above still applies unchanged.

## Protection potential is method, not tool class

The pipeline does not care how big or serious an artifact looks. What decides is what the artifact touches: which data, which surfaces, which rights. Three consequences:

- A small demo or hobby tool that handles customer names, internal notes or credentials carries the same duties as a production system with the same data. "It's just a prototype" is a context fact, not a security property.
- The reverse holds: a sophisticated, hardened tool in one area says nothing about the protection of a different tool with similar capabilities. Never inherit trust from a neighbouring artifact; run the footprint for each one.
- Calibrate by data exposure and capability, not by tool class: a tiny HTML file that stores names locally needs data-minimization thinking; a large CLI that only reads public data may need almost none.

In the field tests this cut both ways: a "harmless" quote calculator handling customer names earned the full data-handling treatment, and an already-hardened server still had a gap that only the checklist found. Systematics beat recall, including for artifacts that are already hardened.

## Checklists are instances, the pipeline is the invariant

The checklists and direction warnings above grew up around shell, server and supply-chain work. When the surface is a different one — browser UI, mobile app, file format, API, spreadsheet, model weights — keep the pipeline and translate the checklist questions to that surface before building. Examples of the translation, not a substitute for it:

- Browser/HTML: external resources and CSP · what is persisted where, whose data it is, how it gets deleted · input limits and plausibility at the UI itself · third-party content sanitised before parsing · automatic outbound calls rate-limited and minimised.
- Backend/API (from the fourth field test, web app with database): one validation layer that every foreign-data path shares — form input and fetched records alike · the trust boundary sits between foreign data and persistent state, not in the browser · rate-limit automatic reactions to fetched data · abuse tests from the attacker's side for every measure.
- Any surface: the seven footprint areas apply unchanged; only their examples change.

Two rules for the translation: if a checklist question has no equivalent on the new surface, say so and move on; if the surface raises a question the checklist does not list, add the question to the plan, not just to the code.

## Every measure on every input path

A validation or clamp that guards only the path you were thinking about when you wrote it is half a measure. Fresh input, locally persisted state, and state loaded from a server or another process must pass the same limits. In the field test the checklist caught exactly this: server-loaded board state bypassed the clamps that local storage already had. When you add a limit, name the paths it covers and check the remaining ones.

## Deciding when the author is not watching

Long builds run unattended. When a Warning-level decision appears and the author cannot be asked without blocking the work: pick the option that does not remove function, record the decision at the spot and in the README, and present the collected decisions as a list at the end for review. Blocking on every warning produces abandoned builds; silent deciding produces undocumented risk. The list at the end is what makes it neither.

## Known limits & accepted risks: minimal template

One row per accepted risk, in the README, with the SECURITY comment at the code spot pointing to it:

| What | Why accepted | How mitigated | Who decided, when | Re-check trigger |
|---|---|---|---|---|
| no auth on loopback API | demo bound to 127.0.0.1 only, never exposed | binding + rate limit | author, 2026-12-01 | any change to the bind address |

A re-check trigger is what keeps the row honest; a risk without one reads as permanent truth.
