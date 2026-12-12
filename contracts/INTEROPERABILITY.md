# Shared interoperability contracts — v0.4-RC1

**Status:** proposed transport-independent contracts for review; illustrative schemas, not an implemented OpenAPI or certified interface. Historical REST examples and states are sourced from the September MVP manifests and AWCP. Implementers must validate schemas, authorization and concurrency in their environment.

## 1. Envelope and identity

Each message or event carries schema version, tenant, event/request ID, actor identity, source runtime, timestamp (UTC), correlation and causation IDs, and provenance. Applicable WID/WTN/GID/SID/LID/line-item IDs and policy version bind it to its operational scope. Do not rely on display names, caller-supplied claims or free-form reasons as authenticated identity.

```yaml
schema_version: doc.event.v0.4-rc1
message_id: example-event-01
tenant_id: example-tenant
source_runtime_id: example-runtime
actor_ref: example-authenticated-principal
occurred_at: '2026-12-12T00:00:00Z'
received_at: '2026-12-12T00:00:01Z'
correlation_id: example-work-correlation
causation_id: example-prior-event
workflow_id: example-wid
workflow_tracking_number: example-wtn
goal_id: example-gid
locus_id: example-lid
work_item_id: example-item
policy_version_ref: example-policy
expected_state_version: 5
event_type: WORK_ITEM_COMPLETED
payload:
  prior_state: IN_PROCESS
  requested_state: COMPLETED
  operational_reason: 'Required artifact prepared'
  evidence_refs: [example-artifact-ref]
  declared_by_worker: true
provenance:
  origin: authenticated_adapter
  evidence_class: declared
```

`evidence_class` distinguishes declared, directly observed, independently verified, simulated and unknown. A simulated event must never be ingested as a live effect. A validator, not the sender alone, resolves authoritative classifications. Secrets and sensitive content remain in governed stores; references are scoped and resolved at access time.

## 2. Admission manifest

```yaml
schema_version: doc.worker-admission.v0.4-rc1
worker_id: example-worker
tenant_id: example-tenant
organization_node_ref: example-org-node
external_identity_ref: example-principal
entry_mode: adapter_connected
runtime_ref: example-runtime
capabilities: [retrieve, transform]
authority_ref: example-policy-binding
control_capabilities: [pause, resume]
evidence_sources: [example-receipt-source]
heartbeat_policy_ref: example-heartbeat-policy
current_work_refs: []
claimed_integration_level: L4
```

DOC verifies identity, manifests, existing work and control capabilities; does not grant permissions simply because an adapter claims them. An observed legacy worker may have no control capabilities. Effective capability and authority are independently validated. Revoke admission or reduce capabilities if manifest, health or security assumptions change.

## 3. Control command lifecycle

`REQUESTED → DELIVERED → ACKNOWLEDGED → EFFECT_OBSERVED` or `REJECTED / TIMED_OUT / UNVERIFIED`. A command includes command ID, worker, authorizing actor, intended action, policy ref, control epoch, expiry, reason and current work reference. A resumed worker revalidates authority and locus. Never infer STOP from a dashboard update; do not send repeated non-idempotent commands blindly. If effect unknown, query external state and escalate. Commands and evidence have separate records.

## 4. WEOF and work-state contract

State spine sourced from September `WORKFLOWS.yaml`:

```text
RECEIVED -> ORIENTED -> READY -> ASSIGNED -> IN_PROCESS
IN_PROCESS -> BLOCKED -> IN_PROCESS
IN_PROCESS -> QA_HOLD -> READY_TO_CLOSE -> VALIDATING
QA_HOLD -> REWORK -> IN_PROCESS
VALIDATING -> REJECTED -> REWORK
VALIDATING -> ACCEPTED -> COMMITTED -> CLOSED (WCT PASS only)
```

Cancellation and quarantine have separately authorized transition rules; no unspecified transition is allowed. Work item status is independent of workflow status. The ledger records all accepted transitions, custody transfers and significant rejected transition attempts. The workflow engine uses optimistic version checks or equivalent serialized writes; unknown/conflicting transitions are rejected or reconciled. An integration does not need to adopt the historical state enum internally if it maps faithfully without losing semantics.

Closeout requires verified required items, zero unresolved blocked/rework items, committed state, valid ledger, independent terminal state evidence and applicable authority/HITL. RC1 adds a reconciliation failure flag when final WCT fails after commit; it is not a retroactive replacement for the source enum. A recovery workflow is separately authorized and linked to the original WID.

## 5. Authorization, verification and promotion contracts

| Decision | Required inputs | Output / refusal behavior |
|---|---|---|
| Authorize effect | Principal, intended effect, resource, policy/consent, active locus, risk, expected state | Scoped expiring decision bound to exact action, or deny/review |
| Verify effect | Completion contract, evidence, actual state, independent verifier, authorization record | Verified/rejected/unknown and evidence; no self-approval |
| Promote state | Candidate version, validation, owner/approval, policy, change scope, previous version and recovery | Commit record and active version, or quarantine/reject |
| Close workflow | Work balance, actual end state, ledger, authority, open exceptions | WCT result with reasons; close only on pass |
| Export artifact | Source rights, classification, provenance, destination, minimization, approved review | Release receipt or deny; external release disabled by default |

Action gate approval is specific to intended effect and current authority; revocation invalidates unexecuted actions. A durable outbox or equivalent reconciles external effects with the ledger when transactions cannot be atomic across systems. Use idempotency keys, version checks and direct state inspection; do not blindly retry an ambiguous external effect. Partial success, nonreversibility and residual risk are recorded as such.

## 6. Host, agent and human handoffs

A candidate delegation envelope contains initiating actor, performer kind (native worker, external AI, automation/tool or consenting human), source and target scope, objective, bounded capability, permitted actions, required evidence, completion criteria, expiry, delegation chain and control/revocation reference. A human handoff is a request for human judgment or performance, not coercive execution; refusal or modification is valid. AI-to-AI output is untrusted evidence until validated. For delegated work the recipient cannot grant itself greater scope. Treat another model/runtime as an independent execution boundary, not an automatic extension of trust.

## 7. Interfaces

| Capability | Historical example or proposed interface |
|---|---|
| Heartbeat | Historical `POST /api/agents/{agent_id}/heartbeat` |
| Worker position report | Historical `POST /api/agents/{agent_id}/report` |
| Human control | Historical `POST /api/agents/{agent_id}/control` |
| Workflow transition | Historical `POST /api/workflows/{workflow_id}/transition` |
| Admission | Proposed `POST /api/admissions` |
| Control observation | Proposed `POST /api/controls/{command_id}/observations` |
| Authorization | Proposed `AuthorizeAction(request) -> Decision` |
| Independent verification | Proposed `VerifyWorkItem(request) -> EvidenceDecision` |
| Commit | Proposed `PromoteState(candidate, decision) -> CommitRecord` |
| WCT | Proposed `CheckCloseout(workflow_ref) -> CloseoutResult` |
| Simulation | Proposed `EvaluateCandidate(manifest) -> SimulationResult` |
| Knowledge retrieval | Proposed `RetrieveScopedKnowledge(query, scope) -> EvidenceRefs` |

These signatures are logical interfaces; endpoints are not guaranteed to exist in a particular repository. Mutating operations must be authenticated, authorized, scoped, versioned and auditable. Query scope is separate from mutation scope. Adapters may use HTTP, message buses, in-process calls or other approved transport. Define schema compatibility and migration before upgrading; reject incompatible major versions.

## 8. Verification checklist

Test unauthorized actions, expired consent, forged identities, stale locus/epoch, replayed events, duplicate requests, partial effects, untrusted skill injection, independent verification failures, post-commit WCT failure, ledger tampering, sensitive data leak, simulation-to-live promotion bypass, and real adapter pause/resume. Measure outcomes rather than successful HTTP responses alone. Do not claim production readiness from these proposed tests or historical reports.
