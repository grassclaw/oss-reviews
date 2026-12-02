# Agentic offensive frameworks

[← Back](../README.md)

Agentic Offensive Frameworks (AOFs) pair LLMs with tool-execution loops to automate
reconnaissance, vulnerability testing, exploitation, and post-exploitation. In late 2026,
Anthropic, Google Threat Intelligence Group (GTIG) / Mandiant, and CISA each documented a
shift from manual chatbot prompting to open-source and customized multi-agent harnesses in
live intrusions.

The recurring pattern across primary reporting is consistent: these frameworks do not
invent new vulnerability classes or TTPs. They compress attacker labor and operational
tempo, turning unpatched surfaces, static programmatic credentials, and verbose error
responses into minutes-long exploitation chains.

## Reviewed frameworks

| Framework | Inspection | Stack | Upstream status (2026-12-01) | Core finding |
|---|---|---|---|---|
| [PentAGI](pentagi.md) | Code-verified (`cffed948`) + advisories | Go, TypeScript, Docker/Kali, `pgvector`, Neo4j/Graphiti | Public (`vxcontrol/pentagi`) | Prompt-level pre-authorization with no technical scope gate; strong worker capability drops undermined by `docker.sock` mounted as `root:root` on the control plane; MIT vs AGPL-3.0 licence contradiction in repo files |
| [ARTEX](artex.md) | Advisory-only (upstream removed) | Go, embedded Next.js, 6 sub-agents *(reported)* | Original repo removed Oct 2026; forks (`ScopeWeaver`) and `ARTEX PRO` active *(reported)* | Fastest observed in-the-wild tempo (~4h median, down to 15m) paired with loud forensic bursts (2–25s API waves, MySQL log-poisoning loops, rotating `webhook.site` C2) |

## Queued from CISA's 2026-11-30 cohort

CISA's [2026-11-30 alert](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)
named five frameworks observed across U.S. government and critical-infrastructure
incidents: ARTEX, PentAGI, **Cairn**, **HexStrike**, and **Cyber Strike AI**. Cairn,
HexStrike, and Cyber Strike AI are queued for code inspection next.

## Cross-cutting defensive takeaways *(inferred)*

1. **Model-level refusals are friction, not a containment boundary.** Pluggable provider
   configs (13+ cloud backends, local Ollama/vLLM, custom gateways) and stolen enterprise
   API keys mean a harness survives refusal tightening at any single frontier lab.
2. **Speed currently trades away stealth.** Primary IR telemetry shows compressed 2–25
   second bursts, repeated trial-and-error tool errors, and high-volume probing. Static
   tool signatures rot on the first fork; behavioral and volumetric identity/control-plane
   detection is the durable signal while this window lasts.
3. **Old principles carry higher stakes.** Saltzer and Schroeder's *fail-safe defaults*
   and *least privilege* (see [security principles](https://github.com/grassclaw/readings/blob/main/security-principles.md))
   now determine whether a single leaked token turns into a 15-minute compromise.
