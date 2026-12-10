# Aetheris Data Operations Center (D.O.C.)

**Research lineage:** November 2025 onward • **Archive consolidation:** December 10, 2026 • **Status:** documentation and research specifications; not a production certification.

D.O.C. is an AI-native operational control plane that brings data, human decision-making, AI workers, workflows, governance, telemetry, and operational improvement into a common environment. The original concept unifies functions historically distributed across IT, security, logistics and business operations.

## Start here

| Document | Purpose |
| --- | --- |
| [Original public overview](archive/original-public-overview.md) | Historical published project description |
| [Research history and provenance](HISTORY.md) | Recovered development timeline, evidence and gaps |
| [Reference architecture](SPEC.md) | Consolidated interpretation of the original D.O.C. design |
| [Reconstructed D.O.C. v3.2](archive/DOC-v3.2-reconstructed.md) | Full recovered retrospective specification |
| [DOC–OAIS–WEOF v0.1](archive/DOC-OAIS-WEOF-v0.1.md) | May 2026 consolidated working specification |
| [DOC–OAIS–WEOF v0.2](archive/DOC-OAIS-WEOF-v0.2.md) | Subsequent working revision |
| [DOC–OAIS–WEOF v0.3](archive/DOC-OAIS-WEOF-v0.3.md) | Simulation Intelligence / S-ELT-VCC expansion |
| [Prototype X Integrated](archive/Prototype_X_Integrated_v0_1.md) | Conceptual future-system expansion |
| [MVP README](mvp/README.md) | Historical setup and operational contract |
| [MVP source lineage](mvp/SOURCE_LINEAGE.md) | Design decisions and architectural inheritance |
| [Historical build verification](mvp/BUILD_VERIFICATION.md) | Prior test report, not rerun in this archive |
| [MVP handoff](mvp/ASTRA_HANDOFF.md) | Narrow operational implementation boundary |
| [MVP architecture manifest](mvp/ARCHITECTURE.yaml) | Recovered technical design |
| [Governance and compliance](AITX_COMPLIANCE.md) | Reconstructed governance guidance |

## Architecture at a glance

```mermaid
flowchart TD
 H[Human operators / C2] --> D[DOC control plane]
 D --> O[OAIS orientation and runtime shell]
 O --> W[WEOF workflow state and gates]
 W --> R[Router and bounded agents / SLM fleet]
 R --> L[LLM architect for exceptions]
 R --> M[SC-MCP / AITX policy and tool enforcement]
 L --> M
 M --> K[Governed knowledge and data]
 M --> E[Evidence / work ledger]
 E --> D
 K --> G[AI Gauntlet / approved derivatives]
 G --> F[Federated knowledge]
 W -. proposed simulation .-> T[Digital twin]
 T -. evaluation .-> W
```

The original two-tier intelligence model pairs smaller specialized models with an LLM Architect for complex tasks and exceptions. The later DOC–OAIS–WEOF design adds bounded runtimes, relational work state, simulation, and explicit commit authority. The MVP deliberately narrows this scope to workflow tracking, evidence, worker position, verification, and human C2.

## Related public research

- [Original public D.O.C. overview](https://github.com/aetheris-consulting/aetheris-consulting.github.io/blob/main/README.md)
- [ECAS–AITX Governance Protocol](https://github.com/aetheris-consulting/ECAS-AITX-Governance-Protocol)
- [AI Core Implementation Model / ACIM-E](https://github.com/aetheris-consulting/ai-core-implementation-model)
- [Aetheris Work Control Plane](https://github.com/aetheris-consulting/aetheris-work-control-plane)
- [AI Council Blackboard](https://github.com/aetheris-consulting/AI-council-blackboard)
- [Nexus Relational Topology](https://github.com/aetheris-consulting/Nexus-Relational--Topology)

## Scope and status

**MVP recovery status:** The accessible source folder did not contain the application or test files needed to run the historical MVP. The preserved README and verification report describe the original build, not a runnable package or new test results. See the separate [Work Control Plane repository](https://github.com/aetheris-consulting/aetheris-work-control-plane) for related implementation work.

Historical source text and later reconstructed specifications are kept distinct. Version numbers are local to their document families. Proposed capabilities, numeric targets, and compliance assertions are research hypotheses or design requirements unless separately validated. The archive does not assert that D.O.C. is deployed, certified, or endorsed by any government or other organization. No license is selected by this consolidation; consult the owner before reuse beyond applicable rights.

This is independent Aetheris research, not an agency implementation or publication.
