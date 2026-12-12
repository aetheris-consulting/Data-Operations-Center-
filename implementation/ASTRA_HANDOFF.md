# ASTRA HANDOFF — Aetheris DOC MVP v0.1

## Mission
Build/extend a **functional** Aetheris Data Operations Center (DOC) MVP. Do not expand scope before the core loop works.

## Canonical interpretation

- **DOC is the harness runtime/control plane.** It knows the organization, registered workers, their live status, their loci, and the workflows they are working on.
- **WEOF is the workflow tracker/state engine.** Workflows are treated like inventory moving through First / Middle / Last Mile. WEOF owns tracking numbers, workflow invoices, line items, custody, transitions, ledger events, and completion testing.
- **C2 is the human decision-maker surface.** It shows where agents are, what they are doing, why they say they are doing it, what is blocked, dependencies, heartbeat, progress, artifacts, next transition, and basic human controls.
- **Agents are workers; workflows are inventory.** Do not invert this.
- C2 must expose operational observability, **not hidden chain-of-thought**.

## MVP success test

A human should be able to:

1. Register an organizational unit and an agent.
2. Create a workflow and receive a WTN.
3. Add/see line items on the workflow invoice.
4. Assign a line item to an agent.
5. Watch the agent appear in the correct organizational, workflow, and work locus.
6. See heartbeat, progress, current action, operational reason, blocker, dependencies, artifact, and next transition.
7. Move the workflow through First → Middle → Last Mile.
8. Mark work complete separately from verification.
9. Run WCT and refuse closeout when line items are not verified.
10. Close the workflow and inspect the final workflow invoice and hash-chained ledger.
11. Pause/resume/stop an agent from C2.

## Architecture boundary

Keep in v0.1:
- FastAPI
- SQLite
- static HTML/CSS/JS C2
- REST agent adapter contract
- append-only workflow ledger
- workflow invoice
- WEOF finite-state machine
- WCT
- org tree
- agent loci

Do **not** add yet:
- Digital Twin
- AI Gauntlet
- UMSS replacement
- graph DB
- vector DB
- Kubernetes
- external LLM orchestration
- agent framework dependencies
- complex auth
- multi-tenancy

Those are adapter/future layers, not MVP blockers.


## Implementation map

Read in this order:

1. `docs/ARCHITECTURE.yaml` — canonical machine-readable architecture.
2. `docs/WORKFLOWS.yaml` — runtime workflows and transition behavior.
3. `docs/SOURCE_LINEAGE.md` — what came from prior Aetheris work and what current doctrine overrides.
4. `app/weof.py` — WEOF state machine, work balance, WCT.
5. `app/store.py` — DOC state store, workflow invoice, ledger, loci, C2 projection.
6. `app/main.py` — HTTP adapter contract.
7. `static/` — C2 visualization/control panel.
8. `tests/test_mvp.py` + `BUILD_VERIFICATION.md` — behavior that must remain true.

### Do not refactor away these invariants

- `COMPLETED != VERIFIED`.
- Loci are append-only successor snapshots.
- Workflow ledger events are hash-chained.
- C2 shows stated operational reason, not hidden reasoning.
- WCT is the final closeout boundary after `COMMITTED`.
- Agent/runtime integrations are adapters; DOC/WEOF semantics remain provider-neutral.

## Runtime contracts

### Agent → DOC heartbeat
`POST /api/agents/{agent_id}/heartbeat`

### Agent → DOC position report
`POST /api/agents/{agent_id}/report`

Report only operational state:
- workflow_id
- work_item_id
- state
- health
- current_action
- reason
- blocker
- progress
- dependencies
- last_artifact
- next_transition

### Human → Agent control
`POST /api/agents/{agent_id}/control`

Actions: `PAUSE`, `RESUME`, `STOP`.

### Workflow movement
`POST /api/workflows/{workflow_id}/transition`

WEOF validates every transition and appends it to the workflow ledger.

## Important model

Each agent has a current **Locus** containing three coordinate families:

1. `organization_locus` — organizational node/path, role, authority.
2. `workflow_locus` — workflow, WTN, mile, workflow state, line item.
3. `work_locus` — current action, stated reason, blocker, progress, dependencies, artifact, next transition.

A material position change creates a successor `LID`; old loci remain append-only history.

## Workflow state spine

```text
FIRST MILE
RECEIVED -> ORIENTED -> READY

MIDDLE MILE
READY -> ASSIGNED -> IN_PROCESS -> QA_HOLD -> READY_TO_CLOSE
                        |             |
                        v             v
                     BLOCKED        REWORK
                        |             |
                        +-> IN_PROCESS <-+

LAST MILE
READY_TO_CLOSE -> VALIDATING -> ACCEPTED -> COMMITTED -> CLOSED
                         |
                         +-> REJECTED -> REWORK
```

`CANCELLED` and `QUARANTINED` are terminal/hold paths.

## Source architecture distilled into this MVP

The prior Aetheris work established:
- DOC as operational control/dashboard surface.
- Agentic Runtime Account as bounded AI implementation environment.
- RelationObject as live work primitive.
- AgentNode as worker/verifier pair.
- event view as task → gate → observer → telemetry → commit → dashboard.
- Work Ledger as common interface for execution, visualization, testing, audit.
- C2 as a real-time executive/department projection from the ledger.
- First/Middle/Last Mile as the workflow process-map skeleton.

This MVP keeps the operational core and intentionally removes the larger experimental stack until the basic control tower works.
