# Aetheris Data Operations Center (D.O.C.)

**Current architecture release candidate: v0.4-RC1 — December 12, 2026**  
Independent Aetheris research and engineering specifications; not a production certification, deployment claim, or agency publication.

DOC is a vendor-independent operational control plane for AI-enabled workforces, workflows, operational evidence and human command and control (C2). **Agents are workers; workflows are inventory.** Adopt DOC independently, or integrate companion architectures through explicit interoperability contracts.

> Build independently. Adopt selectively. Integrate progressively.

## Start here — current specifications

| Document | Purpose |
| --- | --- |
| [DOC Core](DOC_Core_v0.4-RC1.md) | Standalone operational control plane; recommended entry point |
| [Integration architecture](INTEGRATION.md) | Modular adoption profiles and capability boundaries |
| [Interoperability contracts](contracts/INTEROPERABILITY.md) | Candidate identity, authority, events, verification, commit and closeout semantics |
| [Integrated master specification](DOC_Integrated_Master_v0.4-RC1.md) | Complete consolidated ecosystem reference and historical source extracts |
| [Changelog and provenance](CHANGELOG.md) | Recovered decisions, proposed changes, open release gates |

### Independently adoptable companion modules

| Module | Responsibility |
| --- | --- |
| [WEOF](modules/01_WEOF.md) | Workflow movement, governance and completion |
| [OAIS / AHA](modules/02_OAIS_AHA.md) | Orientation and bounded runtime harness |
| [Governance](modules/03_GOVERNANCE.md) | SC-MCP, AITX, ECAS and MENTOR |
| [AI Blackboard](modules/04_BLACKBOARD.md) | Relational state and worker/verifier coordination |
| [Simulation Intelligence](modules/05_SIMULATION.md) | Digital twins and S-ELT-VCC |
| [Knowledge and evidence](modules/06_KNOWLEDGE.md) | AI Gauntlet, UMSS, Gate 8 and workflow knowledge |
| [ACIM-E](modules/07_ACIM_E.md) | Enterprise implementation and benchmarks |
| [Organizational intelligence](modules/08_ORGANIZATIONAL_INTELLIGENCE.md) | Company Brain, FOIA/F²OIA, Influence Cartography |
| [Prototype X](modules/09_PROTOTYPE_X.md) | Experimental future architecture |

No companion implementation is mandatory by brand. Equivalent interfaces may be used, but required safety, authority and verification functions cannot be omitted.

### Implementation and validation

- [MVP architecture manifest](implementation/ARCHITECTURE.yaml) · [Workflow manifest](implementation/WORKFLOWS.yaml) · [Engineering handoff](implementation/ASTRA_HANDOFF.md) · [Source lineage](implementation/SOURCE_LINEAGE.md) · [Historical verification](implementation/BUILD_VERIFICATION.md).
- [Aetheris Work Control Plane](https://github.com/aetheris-consulting/aetheris-work-control-plane) is the related implementation repository.

RC1 is published for review, not ratified as a final standard. The source changelog describes its prepublication drafting status. No application or tests were newly run for this documentation update. The historical archive is retained below. No license change is made.

---

## Historical archive and reference material

**Research lineage:** November 2025 onward • **Archive consolidation:** December 10, 2026 • **Status:** documentation and research specifications; not a production certification.

D.O.C. is an AI-native operational control plane that brings data, human decision-making, AI workers, workflows, governance, telemetry, and operational improvement into a common environment. The original concept unifies functions historically distributed across IT, security, logistics and business operations.

### Historical document index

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
