# Data Operations Center — Reference architecture

**Status:** December 2026 editorial reconstruction from recovered historical research; not a verbatim November 2025 artifact. See [history](HISTORY.md) and [full v3.2 specification](archive/DOC-v3.2-reconstructed.md).

## Purpose

D.O.C. is the operational home for automation-driven organizational work. Rather than treat AI as isolated tooling, model an organization as a network of workflows, actors, knowledge, policies, dependencies and feedback. Humans retain decision and commit authority appropriate to the risk of each operation.

## Original functional convergence

1. Workflow operations: inventory, orchestration, monitoring, handoff, exceptions.
2. Digital twin and simulation: model processes and test candidate changes.
3. Optimization and insight: compare outcomes, bottlenecks and costs.
4. Data integrity and observability: provenance, quality, lineage, events and audit.
5. Interface and governance: role-scoped operations, human control, enforcement and evidence.

## Reference layers

| Layer | Responsibilities |
|---|---|
| Presentation / C2 | Chat, web, operational visualization, approvals, alerts |
| Coordination | Handoff Agent, Intelligent Router, task context, model selection, escalation |
| Intelligence | SLM fleet and specialized adapters for bounded work; LLM Architect for design and exceptions |
| Governance | MCP capability registry and policy gates, SC-MCP, AITX, human review, Observer and Gauntlet |
| Knowledge / data | Scoped knowledge stores, graph/vector/time-series representations, workflow state and evidence |
| Integration | Approved connectors and adapters for enterprise tools, data sources and actions |

The early five- and six-layer diagrams describe different decompositions of related responsibilities. The v3.2 archive preserves its five-layer model.

## Execution and learning

A request is admitted into an explicit organizational scope; the router resolves capabilities and risk, dispatches bounded work to a model or human, escalates exceptions to the Architect, and validates resulting artifacts. Tool calls are mediated by policy; denied requests cannot bypass the gate by model escalation. The Observer records operational evidence and the ledger distinguishes proposed, executed, verified and committed state. Learning is a separate gated process: observations become candidate improvements, simulations/test results inform review, and accepted changes become versioned workflow templates. Learn → Do → Be describes maturation, not automatic authorization.

## Knowledge and federation

Golden KB / inner KB / outer or obtuse KB represent a historically proposed three-tier knowledge architecture. Keep granular sensitive data local, derive policy-labeled intermediates, and export only approved derivatives with lineage and attestation. External recipients must not infer that deidentification alone guarantees anonymity. Internal and external loci constrain retrieval and sharing by actor, organization, task, time and relationship.

## Later architecture

OAIS composes the orientation and runtime shell. WEOF governs workflow admission and execution. Agentic Runtime Accounts bound workers. Blackboard holds live relational state; RelationObjects represent work; AgentNodes perform or verify it. A business operations twin tests candidate effects; AI Gauntlet abstracts and attests eligible artifacts; Gate 8 controls commit; UMSS preserves append-only evidence and supersedable state; Unknown Variable Registry captures uncertainty. See [v0.3](archive/DOC-OAIS-WEOF-v0.3.md).

## MVP boundary

Workers are agents; workflows are inventory. C2 projects state from a work ledger, with first/middle/last mile, workflow tracking numbers, invoice line items, custody, heartbeat, position, artifacts, blockers, verification and WCT. Completion and verification are distinct. Do not infer task success from an agent's explanation or from an unverified artifact.

The September MVP design used FastAPI, SQLite and static web UI; external orchestration, full digital twins, AI Gauntlet, graph/vector stores and Kubernetes were out of scope. See [MVP handoff](mvp/ASTRA_HANDOFF.md).

## Proposed validation

Evaluate routing cost and quality against an information-matched baseline, permission bypass rejection, trace completeness, verification independence, rollback/replay behavior, privacy leakage and operational latency. Record actual measurements separately from targets. Neither the architecture nor a historical test report is evidence of production readiness.
