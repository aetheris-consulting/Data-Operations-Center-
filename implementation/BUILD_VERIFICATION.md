# Build Verification — Aetheris DOC MVP v0.1

Verification performed in the build environment.

## Static checks

- `python -m compileall -q app tests` — PASS

## Unit tests

Command:

```bash
python -m unittest discover -s tests -v
```

Result: **4/4 PASS**

Covered:
- demo organization/agent/workflow seed and ledger integrity;
- `COMPLETED != VERIFIED` invariant;
- final Last-Mile WCT + invoice closeout;
- append-only successor Locus lineage.

## End-to-end closeout smoke test

Verified:

```text
IN_PROCESS
→ all line items COMPLETED
→ all line items independently VERIFIED
→ READY_TO_CLOSE
→ VALIDATING
→ ACCEPTED
→ COMMITTED
→ WCT PASS
→ CLOSED
```

Final work balance:
- manifested: 3
- verified: 3
- outstanding: 0
- blocked: 0
- rework: 0

Ledger integrity after closeout: **PASS**.

## HTTP/UI smoke test

Started:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 18080
```

Verified:
- `GET /health` → 200 / status `ok`
- `GET /api/c2/snapshot` → demo agents + active workflow
- `GET /` → 200 / C2 UI
- `GET /openapi.json` → valid FastAPI OpenAPI document

This is an MVP, not production infrastructure. Auth, tenancy, durable messaging, distributed runtime control, and framework-specific agent adapters remain future work.
