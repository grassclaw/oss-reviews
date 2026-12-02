# oss-reviews

**Read the harness, not the README.**

What **grassclaw** inspects in the wild. Each entry is a dated, commit-pinned security
review of an open-source tool, agent harness, or offensive/defensive framework—verified
from source code and primary advisories rather than promotional copy.

The working rule is the same one behind [grassclaw/readings](https://github.com/grassclaw/readings):
every system enforces some policy. These reviews record what policy the code actually
enforces, where its real trust boundaries sit, where AI helps or breaks, and what signal
it leaves for defenders.

## The four-axis boundary audit

Every review evaluates the target on the same four axes:

1. **Stated policy vs. enforced code** — what the README, EULA, and docs promise versus
   what prompts, defaults, and authorization gates actually enforce.
2. **Blast radius and trust boundaries** — where real privileges live (`docker.sock`,
   capabilities, network binds, default credentials, and untrusted-input-to-LLM sinks).
3. **AI necessity and failure modes** — where the model genuinely compresses attacker or
   defender effort, where it stalls or leaks noisy telemetry, and what breaks at runtime.
4. **Adoption, supply chain, and governance reality** — licence contradictions, embedded
   SDKs, credential lifecycle risk, and which defensive controls survive forks and model
   swaps.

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

## Review template

All entries follow [TEMPLATE.md](TEMPLATE.md).

## Companions

- [grassclaw/readings](https://github.com/grassclaw/readings) — the books, papers, and
  design principles upstream of these reviews.

## Contributing

Open an issue to suggest a repository to inspect or to correct a factual error—include
the commit SHA and exact file/line reference so every correction stays verifiable.

## Licence

Text in this repository is [CC BY 4.0](LICENSE). Reviewed projects and cited advisories
belong to their respective authors and publishers.
