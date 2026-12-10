# Aetheris DOC MVP v0.1

A functional reference MVP for the Aetheris **Data Operations Center (DOC)** vision:

- **DOC** = live harness/runtime control plane for organizational AI workers.
- **WEOF** = workflow inventory tracker and First/Middle/Last Mile state engine.
- **C2** = stakeholder visualization of where agents are, what they are doing, why they report doing it, blockers, dependencies, progress, evidence, and controls.
- **Workflows are inventory; agents are workers.**

The MVP intentionally does not orchestrate a specific model provider. Any agent/runtime can integrate over HTTP.

## Run locally

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8080
```

Open <http://127.0.0.1:8080>.

By default the server seeds a demo organization, four agents, and one active workflow. Set `DOC_SEED_DEMO=0` to start empty.

## Docker

```bash
docker compose up --build
```

Then open <http://127.0.0.1:8080>.

## Functional spine

```text
pre-work 0gOg admission
        ↓
DOC opens workflow inventory record + WTN
        ↓
FIRST MILE: RECEIVED → ORIENTED → READY
        ↓
assignment / custody
        ↓
MIDDLE MILE: ASSIGNED → IN_PROCESS → QA / REWORK / BLOCKED → READY_TO_CLOSE
        ↓
LAST MILE: VALIDATING → ACCEPTED → COMMITTED
        ↓
WCT final closeout
        ↓
CLOSED + final Workflow Invoice
```

## Agent adapter contract

An external worker only needs to:

1. register once with `POST /api/agents`;
2. heartbeat with `POST /api/agents/{agent_id}/heartbeat`;
3. report operational position with `POST /api/agents/{agent_id}/report`;
4. read `GET /api/agents/{agent_id}` to observe human control state.

Example:

```bash
python examples/agent_report.py AGENT_ID WORKFLOW_ID WORK_ITEM_ID
```

The reporting contract exposes **operational state**, not hidden chain-of-thought.

## Core APIs

- `GET /api/c2/snapshot`
- `GET|POST /api/agents`
- `GET /api/agents/{agent_id}`
- `POST /api/agents/{agent_id}/heartbeat`
- `POST /api/agents/{agent_id}/report`
- `POST /api/agents/{agent_id}/control`
- `GET|POST /api/workflows`
- `POST /api/workflows/{workflow_id}/transition`
- `GET /api/workflows/{workflow_id}/ledger`
- `GET /api/workflows/{workflow_id}/invoice`
- `GET /api/workflows/{workflow_id}/wct`
- `POST /api/workflows/{workflow_id}/close`
- `POST /api/work-items/{item_id}/assign`
- `POST /api/work-items/{item_id}/complete`
- `POST /api/work-items/{item_id}/verify`

FastAPI exposes interactive API docs at `/docs`.

## Locus model used in this MVP

Each agent has an append-only `LID` snapshot with three operational coordinate families:

- **organization locus** — where the worker sits in the org, role, authority;
- **workflow locus** — workflow/WTN, mile, workflow state, line item;
- **work locus** — current action, stated operational reason, blocker, progress, dependencies, artifact, next transition.

This is the MVP's live-position projection. It does **not** erase the richer Aetheris internal/external loci model; those dimensions can be added later behind this stable C2 contract.

## Verification invariant

`COMPLETED != VERIFIED`.

A worker may report completion with evidence. Independent verification is a separate event. WCT refuses final closeout until every required line item is verified and the workflow ledger hash chain is valid.

## Tests

```bash
python -m unittest discover -s tests -v
```

See `ASTRA_HANDOFF.md`, `docs/ARCHITECTURE.yaml`, and `docs/WORKFLOWS.yaml` before changing scope.
