# oss-reviews

What **grassclaw** inspects in the wild. Each entry is a dated, primary-source security
review of an open-source tool, agent harness, or offensive/defensive framework—read from
the source code and primary advisories rather than the marketing README.

The working rule is the same one behind [grassclaw/readings](https://github.com/grassclaw/readings):
every system enforces some policy. These notes record what policy the code actually
enforces, where its trust and execution boundaries sit, what breaks, and what signal it
leaves for defenders.

## Areas

| Area | Entries | Focus |
|---|---|---|
| [Agentic offensive frameworks](agentic-offense/README.md) | [PentAGI](agentic-offense/pentagi.md), [ARTEX](agentic-offense/artex.md) | LLM-driven multi-agent pentesting and intrusion harnesses, sandbox isolation, authorization boundaries, and behavioral detection |
| AI infrastructure *(planned)* | — | Inference gateways, model proxies, MCP servers, and agent runtimes |
| Defensive tooling *(planned)* | — | Scanners, policy-as-code engines, and detection pipelines |

## Epistemic discipline

Every claim in a review is tagged by how it was obtained:

- **Verified** — observed directly in a checked-out commit (with file path and line range)
  or a command run during inspection.
- **Reported** — stated by a named primary source (vendor advisory, government alert,
  threat-intelligence report, or upstream documentation) fetched on the review date.
- **Inferred** — an architectural or defensive conclusion drawn from the verified and
  reported evidence above.

If an upstream repository has been taken down (as with ARTEX), the review is explicitly
marked **advisory-only** rather than treating secondary descriptions as verified code.

## Review structure

Every entry follows [TEMPLATE.md](TEMPLATE.md):

1. **Target and pin** — repository or advisory anchor, commit SHA, review date, and actual
   licence posture (including internal contradictions).
2. **What it actually is** — architecture, stack, and model/tool wiring verified against
   source rather than promotional copy.
3. **Trust and execution boundaries** — scope enforcement, authentication defaults,
   container/host isolation, and credential handling.
4. **In-the-wild context** — primary-source threat-intelligence and government reporting,
   where applicable.
5. **Defender signal and operational limits** — what breaks, what telemetry it generates,
   and which controls remain durable as models and forks rotate.

## Companions

- [grassclaw/readings](https://github.com/grassclaw/readings) — the books, papers, and
  design principles upstream of these reviews.

## Contributing

Open an issue to suggest a repository to inspect or to correct a factual error—include
the commit SHA and exact file/line reference so every correction stays verifiable.

## Licence

Text in this repository is [CC BY 4.0](LICENSE). Reviewed projects and cited advisories
belong to their respective authors and publishers.
