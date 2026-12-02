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

## Observed in-the-wild tradecraft and artifacts

All items below are **reported** from Mandiant incident-response engagements documented by
GTIG (2026-10-30):

- **Threat-actor adoption:** Observed since late August 2026 across both financially
  motivated extortion groups and suspected PRC-nexus clusters—including `UNC7228`
  (overlapping Microsoft `STORM-0940`, tracked by Wiz across US and European enterprise
  software, industrial automation, semiconductor, and telecom targets), plus U.S.
  government, tech, chemical, manufacturing, and Asian financial-sector targeting.
- **Operational tempo:** Typically moved from first compromised account to deep system
  access in ~4 hours, and in one case in **15 minutes**. Individual execution waves ran in
  compressed **2–25 second bursts** (e.g., 27 AWS permission-probing events in 23 seconds;
  a 330–400 ms Azure test-blob write/delete check; an 8-second ARM `deployments/validate`
  sweep across 11 Azure resource types).
- **Iterative trial-and-error noise:** In one Linux Weaver OA intrusion using supplied
  credentials, ARTEX generated **240 log events** (including sub-agents apparently
  overwriting each other) while abusing an SQL API (`SET GLOBAL general_log_file` /
  `SET GLOBAL general_log = 1`) to poison MySQL logs into web-accessible `.jsp` webshells
  (`cl1217.jsp`, `f1219a.jsp`, `z1219.jsp`), refactoring payloads automatically when
  compiler errors appeared (`variable 't is already defined`).
- **Recurring forensic artifacts (fragile as static IOCs, useful historically):**
  - Dropped files, accounts, passwords, and email subjects carrying `artex-probe-*` /
    `ArtexProbe` naming patterns with five-digit incremental numbers.
  - Native `curl` staging and command exfiltration across **491 rotating `webhook.site`**
    URLs.
  - Cloud and identity abuse: Azure Kudu/SCM command execution, IAM `DryRun` sweeps,
    ephemeral EC2 instances (`t3.micro` jump hosts and keyless boot-script snapshot
    harvesters), Kerberoasting/DCSync, AD CS template enumeration (`SmartcardUser`,
    `ClientAuth`), and abusing an application's built-in notification engine to broadcast
    test emails to 1,300+ internal users.

## Primary advisory context

- **Reported (GTIG / Mandiant, *ARTEX and Friends*, 2026-10-30):** Places current AOF
  abuse at Stage 5 of a 7-stage evolution curve (multi-stage autonomous intrusions in the
  wild that remain messy and noisy yet successful), warning that the next 1–6 months trend
  toward less human intervention, stealthier infrastructure, and self-hosted/obscured LLM
  inference.
- **Reported (CISA, *Defending Against Malicious Use of Agentic Offensive Frameworks*, 2026-11-30):**
  Names ARTEX first among five AOFs observed in U.S. FCEB, SLTT, and critical-infrastructure
  incidents, cross-referencing FBI Flash (`ic3.gov/CSA/2026/261113.pdf`, *Threat Overview
  of ARTEX Autonomous Penetration Testing Framework*), NCSC-UK (*Familiar weaknesses,
  exploited faster*), Google's blog, and Microsoft's report on ARTEX targeting the
  financial sector.

## Defender signal and limits *(inferred)*

- **Takedowns do not close the barn door:** Once an open-source agentic harness proves
  effective in live intrusions, pulling the upstream repo simply shifts distribution to
  private and localized forks.
- **Why verbose errors become an exploit amplifier:** The MySQL-to-JSP webshell loop in
  Mandiant's write-up shows an autonomous agent using live compiler and API error text to
  self-correct in seconds. Stripping stack traces, SQL errors, and compiler output from
  external responses directly slows autonomous iteration.
- **Detection vs. containment:** As GTIG explicitly notes, detecting an intrusion in 20
  minutes does not stop a 15-minute compromise. Pre-compromise structural limits—removing
  public exposure of management planes (Kudu/SCM, admin APIs), replacing long-lived cloud
  and storage keys with short-lived workload-bound credentials, segmenting DMZ workloads
  from AD/internal services, and restricting database-to-OS primitives—carry more weight
  than post-hoc alert tuning.
- **What remains unverified here:** Because no ARTEX source tree was audited directly,
  internal prompt framing, container/host isolation, and licence terms cannot be verified
  from code in this note.

## Primary sources

- GTIG / Mandiant, *ARTEX and Friends: Enter Agentic Offensive Frameworks* (2026-10-30): https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks
- CISA, *Defending Against Malicious Use of Agentic Offensive Frameworks* (2026-11-30): https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
- FBI Flash referenced by CISA: https://www.ic3.gov/CSA/2026/261113.pdf *(not directly fetched in this review)*
