# Source Lineage — DOC MVP v0.1

This file tells an AI implementer which prior Aetheris concepts were distilled into the MVP and which current user decisions override older drafts.

## Current doctrine has precedence

1. **DOC = live harness/runtime control plane.** It tracks organizational topology, agents, agent state, loci, workflows, events, and human control state.
2. **WEOF = workflow tracker/state engine.** Workflows are accountable inventory moving through First / Middle / Last Mile.
3. **C2 = decision-maker visibility/control surface.** It explains operational state: where workers are, what they are doing, their stated operational reason, blockers, dependencies, progress, evidence, heartbeat, and available controls.
4. **Agents are workers; workflows are inventory.**
5. **0gOg is pre-work admission/orientation.** Runtime reorientation is represented by successor Loci.
6. **Operational reason is not hidden chain-of-thought.** Never design C2 around private reasoning traces.

If older documents conflict with these rules, these rules win.

## Prior Aetheris sources distilled

### AETHERIS_DOC_OAIS_WEOF_Master_Spec_v0_3
Used for:
- DOC as operational command/control layer.
- Agentic runtime concept.
- organizational/operational blackboard primitives.
- `AGENT_NODE`, `RELATION_OBJECT`, append-only `EVENT`, `GATE` concepts.
- worker/verifier separation.
- live workflow state + auditability.

Not implemented in v0.1:
- full OAIS shell composition.
- SC-MCP policy stack.
- AITX.
- Digital Twin Composition Blackboard.
- AI Gauntlet.
- UMSS.

### AWCP / Aetheris Work Control Plane README
Used for:
- Work Ledger.
- hash-chained workflow events.
- line items and work balance.
- C2 projection.
- WCT outcome-first closeout.
- GID/WID/SID/LID lineage concepts.
- world-state/verification over agent self-report.

Correction applied:
- older AWCP wording described 0gOg as continuous orientation; current doctrine uses 0gOg pre-work and Loci for runtime reorientation.

### First / Middle / Last Mile WEOF material
Used for:
- First Mile = receive/orient/object formation.
- Middle Mile = assignment/routing/execution/exception/rework.
- Last Mile = validation/acceptance/commit/reconciliation/closeout.
- logistics/inventory metaphor applied to workflow movement.

### Prototype X Integrated
Used for:
- bounded runtime-cell direction.
- self-similar organization/workflow/department framing.
- execution worker + process/workflow tracking + observer separation.
- requirement that architecture concepts map to deployable primitives.

Not implemented:
- mesh federation.
- future substrate layers.
- recursive simulation architecture.

### Archived DOC MVP code conversations
Salvaged pattern:
- FastAPI service boundary.
- API-first integration.
- deterministic routing/state services.
- local runnable reference implementation.

The old policy/router/executor scaffold was intentionally not copied wholesale because the current MVP has a narrower mission: **make the live DOC/WEOF/C2 control loop work first**.

## MVP design reduction

The larger architecture is reduced to seven deployable primitives:

1. Organization Node
2. Agent Worker
3. Locus Snapshot
4. Workflow Inventory Record / WTN
5. Work Item / Invoice Line Item
6. WEOF State Machine + Work Ledger
7. C2 Projection + Human Controls

Everything else is an adapter or later layer until these primitives are reliable.
