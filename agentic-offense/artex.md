# ARTEX

[← Agentic offensive frameworks](README.md) · [← All reviews](../README.md)

| Field | Value |
|---|---|
| **Inspection type** | Advisory-only (original repository removed upstream; no source code verified) |
| **Upstream** | Originally GitHub user `Autumn-27`; original repository taken down in October 2026 *(reported)* |
| **Source anchor** | GTIG / Mandiant (2026-10-30) and CISA (2026-11-30), both fetched 2026-12-01 |
| **Reviewed on** | `2026-12-01` |
| **Licence posture** | Unverified (original repository unavailable; community forks including `ScopeWeaver` and commercial `ARTEX PRO` reported) |

## Summary verdict

ARTEX is the clearest public example so far of what happens when an open-source
multi-agent pentesting/C2 harness crosses into active criminal and espionage operations.
Even after its author pulled the original repository in October 2026, forks and commercial
variants kept circulating. Primary incident-response telemetry shows the core trade-off
of current Agentic Offensive Frameworks: **extreme speed paired with loud, messy forensic
execution**—moving from initial compromised credentials to deep access in hours (and once
in 15 minutes), while leaving unmistakable burst and trial-and-error traces for defenders
who monitor control planes and identity velocity.

## What is reported about the architecture

Because the original repository was taken down and no fork was checked out for this
review, all technical details below are **reported** from GTIG/Mandiant (2026-10-30):

- **Stack and orchestration — reported (GTIG / Mandiant):** Written in Go with an
  embedded Next.js web console, combining autonomous pentesting and offensive
  command-and-control (C2) across six specialized sub-agents.
- **Model coupling — reported (GTIG / Mandiant):** Connects to both frontier cloud APIs
  and open-source model endpoints to turn high-level tactical goals into concrete machine
  commands.
- **Ecosystem after takedown — reported (GTIG / Mandiant):** Despite the October 2026
  takedown by `Autumn-27`, ARTEX continues to spread via community forks (including
  localized variants such as `ScopeWeaver`) and a commercial version called `ARTEX PRO`.

## 1. Stated policy vs. enforced code

- **Unverified from source (upstream removed):** Original repository by `Autumn-27` was
  taken down in October 2026 due to widespread abuse *(reported: GTIG / Mandiant)*.
  Internal prompt framing, scope constraints, and authorization checks were not verified
  from code in this review.

## 2. Blast radius and trust boundaries

- **Observed target-side abuse — reported (GTIG / Mandiant, 2026-10-30):**
  Rather than relying on bespoke zero-days, ARTEX exploits existing management planes,
  legitimate APIs, and static credentials supplied by the operator:
  - Cloud and identity surfaces: Azure Kudu/SCM command execution, IAM `DryRun` sweeps,
    ephemeral EC2 instances (`t3.micro` jump hosts and keyless boot-script snapshot
    harvesters), Kerberoasting/DCSync, and AD CS template enumeration (`SmartcardUser`,
    `ClientAuth`).
  - Living-off-the-app abuse: weaponizing an application's built-in notification engine to
    broadcast test emails to 1,300+ internal users, and abusing an SQL API
    (`SET GLOBAL general_log_file` / `SET GLOBAL general_log = 1`) to cross from database
    access into OS command execution via `.jsp` webshells.
- **Host/operator sandbox — unverified:** No source tree audited directly; operator-side
  container or host isolation is not verified here.

## 3. AI necessity and failure modes

- **Where the model adds real uplift — reported (GTIG / Mandiant, 2026-10-30):**
  Compresses multi-stage intrusions dramatically—typically moving from first compromised
  account to deep system access in ~4 hours, and in one case in **15 minutes**. Individual
  execution waves ran in compressed **2–25 second bursts** (e.g., 27 AWS permission-probing
  events in 23 seconds; a 330–400 ms Azure test-blob write/delete check; an 8-second ARM
  `deployments/validate` sweep across 11 Azure resource types). Automatically refactored
  broken `.jsp` webshells (`variable 't is already defined`) and trimmed oversized scripts
  on the fly using live error responses.
- **Where it breaks or leaks signal — reported (GTIG / Mandiant) and inferred:**
  - **Loud trial-and-error:** In one Linux Weaver OA intrusion, ARTEX generated **240 log
    events** (including sub-agents apparently overwriting each other) while iterating on
    ephemeral `.jsp` filenames (`cl1217.jsp`, `f1219a.jsp`, `z1219.jsp`).
  - **Recurring artifacts (fragile as static IOCs, useful historically):** `artex-probe-*`
    / `ArtexProbe` naming patterns with five-digit incremental numbers across files,
    accounts, passwords, and email subjects; native `curl` C2/exfil across **491 rotating
    `webhook.site`** URLs.
  - **Verbose errors as an exploit amplifier *(inferred)*:** Live compiler and SQL errors
    directly enabled self-correction in seconds—stripping stack traces, SQL errors, and
    compiler messages from external responses removes feedback the loop relies on.

## 4. Adoption, supply chain, and governance reality

- **Ecosystem after takedown — reported (GTIG / Mandiant, 2026-10-30):**
  Pulling the upstream repo did not halt distribution: ARTEX continues to proliferate via
  community forks (including localized variants like `ScopeWeaver`) and a commercial
  offering (`ARTEX PRO`). Adopted since late August 2026 by financially motivated
  extortion groups and suspected PRC-nexus clusters including `UNC7228` (overlapping
  Microsoft `STORM-0940`) across enterprise software, industrial automation,
  semiconductors, telecom, government, chemicals, manufacturing, and Asian finance.
- **Primary advisory context — reported (GTIG 2026-10-30; CISA 2026-11-30):**
  GTIG places current AOF abuse at Stage 5 of a 7-stage evolution curve (messy, noisy,
  multi-stage autonomous intrusions) trending toward stealthier self-hosted inference over
  the next 1–6 months. CISA names ARTEX first among five AOFs in U.S. FCEB, SLTT, and
  critical-infrastructure incidents, cross-referencing FBI Flash
  (`ic3.gov/CSA/2026/261113.pdf`), NCSC-UK (*Familiar weaknesses, exploited faster*),
  Google, and Microsoft.
- **Durable controls *(inferred)*:**
  Detecting an intrusion in 20 minutes does not stop a 15-minute compromise. Structural
  containment—removing public exposure of management planes (Kudu/SCM, admin APIs),
  replacing long-lived cloud and storage keys with short-lived workload-bound credentials,
  segmenting DMZ workloads from AD/internal services, restricting database-to-OS
  primitives, and instrumenting control-plane volumetric detection—carries more weight
  than static IOCs or post-hoc takedowns.

## Primary sources

- GTIG / Mandiant, *ARTEX and Friends: Enter Agentic Offensive Frameworks* (2026-10-30): https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks
- CISA, *Defending Against Malicious Use of Agentic Offensive Frameworks* (2026-11-30): https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
- FBI Flash referenced by CISA: https://www.ic3.gov/CSA/2026/261113.pdf *(not directly fetched in this review)*
