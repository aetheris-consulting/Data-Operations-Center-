# AETHERIS — Data Operations Center (DOC)

## Standalone operational control plane · v0.4-RC1

**Date:** December 12, 2026  
**Owner attribution:** Thomas / Aetheris Consulting  
**Status:** consolidated research and engineering release candidate; not production-tested.  
**Scope:** DOC core, operational interfaces and minimal control loop; companion architectures are independently adoptable.

## 1. Executive definition

DOC is a vendor-independent operational control plane for human and AI-enabled work. It maintains an observable, accountable operational picture of a bounded organization: who is working, what work is in progress, which resources and authorities are involved, what is blocked, which outcomes have been verified, and what a responsible human can control. It is not itself a foundation model, monolithic Company Brain, workflow knowledge commons, digital twin, or substitute for an enterprise identity provider.

The controlling doctrine from the September MVP is **agents are workers; workflows are inventory**. DOC manages operational state and human control; WEOF or an equivalent workflow engine governs work movement; C2 presents the operational picture. An existing agent should not have to be rebuilt to join DOC. Operations are measured against verified results and authorized effects, not persuasive model transcripts.

This specification retains the original v3.2 enterprise/department/personal deployment vision, v0.3 runtime architecture, and September worker/work separation. The new modular boundary and interoperability rules are proposed RC1 decisions. See [integration architecture](INTEGRATION.md) and [provenance](CHANGELOG.md).

## 2. Problem and adoption profiles

Organizations already use agents, scripts, assistants, automation platforms and human workflows. Each may have its own execution runtime, credentials and state. A common operational layer is needed to make these heterogeneous workers observable and governable without demanding a single model, cloud, framework or knowledge architecture.

| Profile | Scope | Minimum capabilities |
|---|---|---|
| DOC Observe | Read-only operational visibility | Worker identity, event ingestion, heartbeat, work references, C2, scoped access |
| DOC Coordinate | Work assignment and accountable handoffs | Observe + custody, state transitions, line items, evidence, verification and escalation |
| DOC Govern | Controlled execution and outcome assurance | Coordinate + enforceable authorization, action gates, runtime acknowledgement, WCT and recovery |
| DOC Integrated | Broader Aetheris ecosystem | Govern + selected orientation, simulation, memory, learning and organizational intelligence modules |

Observe must never claim to control a worker it cannot control. Coordinate must not implicitly authorize external state changes. Govern must not be advertised unless the adapter and enforcement boundary demonstrably support the claimed actions. Profiles may be scoped per worker, workflow and risk, rather than requiring an entire organization to upgrade at once.

## 3. System boundaries

| Responsibility | Owner / contract |
|---|---|
| Live worker registry, org/work position, event ingestion, control request routing | DOC |
| Human operational picture, approvals, exception queue and controls | C2, the presentation surface of DOC |
| Workflow admission, state movement, inventory, custody, line items, reconciliation | WEOF or equivalent workflow adapter |
| Actual inference, tool invocation, human task or external job | Execution plane: native or attached runtime |
| Effective authority, policy evaluation, role changes, consent | Governance service / identity provider; ECAS-AITX optional implementation |
| Durable workflow state and protected evidence | Workflow engine, ledger and state store; DOC projects authoritative records |
| Candidate modeling, validation and improvement | Optional S-ELT-VCC / twin / MENTOR services |
| Local organizational knowledge, reference patterns and discovery | Optional OKC, WFKB/WFKC, FOIA-family, IC and other companions |

Management plane provisions tenants, adapters, secrets, policy bundles and operational settings; control plane observes, coordinates and routes authorized operations; execution plane performs work. These are logical trust boundaries, not mandated separate deployments. A control request is not proof of execution-plane compliance. DOC never owns hidden chain-of-thought; it accepts declared operational reasons and independently checkable evidence.

```mermaid
flowchart TD
  H[Human decision-maker] --> C[C2 interface]
  C --> D[DOC operational control plane]
  D <--> I[Identity and authorization]
  D <--> W[WEOF or workflow adapter]
  D <--> R[Runtime adapters / worker registry]
  R <--> E[AI, automation and human execution]
  W --> L[Work ledger and verification]
  E --> L
  L --> D
  D -. optional scoped interfaces .-> S[Simulation, knowledge and intelligence modules]
```

## 4. Core objects and identity

The September MVP reduces the system to seven deployable primitives: Organization Node; Agent Worker; Locus Snapshot; Workflow Inventory Record / WTN; Work Item / invoice line item; WEOF state machine and ledger; C2 projection and human controls. DOC can represent these via local records or references to external systems of record.

| Object | Minimum semantic contract |
|---|---|
| OrganizationNode | tenant, immutable node ID, parent/relationship references, node type, owner and authority references |
| Worker | worker ID, type (AI/automation/human where appropriate), role, organization node, runtime reference, capabilities, authority scope, health, last heartbeat, control capability |
| Locus | LID, predecessor LID, worker, org/workflow/work coordinates, timestamp, material-change reason, evidence references |
| Workflow | WID, WTN, GID, objective, desired end state, version, custody, current mile/state, risk, completion contract |
| WorkItem | item ID, workflow ID, required output, assignee, dependencies, state, evidence, independent verifier |
| LedgerEvent | immutable ID, tenant/workflow, actor, event type, state transition, timestamp, provenance, prior hash, authorization/evidence refs |
| C2 projection | last applied event/version, time of freshness, work balance, worker health, custody, exceptions, available authorized controls |

WTN is the human-facing Workflow Tracking Number, WID the workflow execution ID, GID the goal ID, SID the optional segment identifier, LID the versioned locus identifier. Do not conflate reusable workflow template IDs, run IDs, line-item IDs and these identifiers. Scope every identifier by tenant or a collision-resistant namespace. External systems' identifiers are aliases, not automatic authority. See [shared contracts](contracts/INTEROPERABILITY.md).

## 5. Five distinct topologies

The September architecture distinguishes identity and organizational maps from infrastructure. RC1 proposes five independently maintained, cross-referenced maps:

1. **Identity:** people, agents, roles, principals, entitlements, consent and scope; identity federation and SSO do not determine execution location.
2. **Organization/work:** departments, teams, responsibilities, workflows, custody and dependencies; permit matrix and many-to-many relationships.
3. **Network:** connectivity, trust boundaries, endpoints and network policy.
4. **Compute:** local/cloud/frontier/hybrid runtimes, models, accelerators, capacity, health and cost.
5. **Data:** data assets, locations, classifications, lineage, retention and authorized movement.

The maps are joined by explicit typed relationships and evidence. A network segment is not an organizational department; a cloud account is not a human role; data access is not authorization to act. Use multiple views and allow unresolved mappings. Never collapse uncertainty into a guessed join. Version the relationships and record provenance and effective time.

## 6. Worker position, loci and orientation

A live worker has three operational locus coordinate families: organizational locus (node/role/authority), workflow locus (WID/WTN/mile/state/item), and work locus (action, declared reason, progress, blocker, dependencies, artifact and next transition). A material change creates a successor LID and retains the prior snapshot. A routine heartbeat does not require a new LID if no material relationship changes.

The early v3.2 eight-loci model and v0.3 relation/mesh coordinates remain valid as historical analytical perspectives, not interchangeable with runtime position. DOC's runtime LID tracks operational changes; OAIS/0gOg may supply orientation. September's source lineage places 0gOg at pre-work admission and uses successor loci for runtime reorientation. AWCP describes continuous 0gOg orientation; both can interoperate if ongoing material changes invalidate the active orientation lease and create successor LIDs. This is a proposed semantic bridge, not an assertion that the prior wording was identical.

A locus may become stale when goals, external state, authority, dependencies, risk or human judgment requirements change. Staleness must be visible in C2; a stale orientation cannot silently expand authority. Worker status and locus are operational reports, not access to internal cognition.

## 7. Bring your own agent (brownfield admission)

September research proposes native, adapter-connected and observed-legacy entry modes. Use an admission protocol instead of requiring every worker to adopt a specific harness:

```text
DISCOVER → IDENTIFY → CAPABILITY/AUTHORITY/RUNTIME MANIFESTS
→ CURRENT-STATE SNAPSHOT → EXTERNAL-WORK RECONCILIATION
→ LOCUS ASSIGNMENT → CONTROL NEGOTIATION → ADMISSION
```

Admission binds an authenticated worker to its tenant, organizational scope, external identity, capability manifest, policy version, declared controls, dependencies and evidence sources. An already-running job is reconciled with existing work before creating a duplicate assignment; do not re-execute merely because a workflow was imported. Untrusted descriptions or imported skill text do not grant execution permission.

RC1 operationalizes the earlier L0–L6 integration concept as a candidate capability ladder. Exact labels between discovery and governance are editorial proposals, not recovered verbatim historical labels.

| Level | Capability demonstrated |
|---|---|
| L0 Discover | Identify an external worker; no trusted state or authority inferred |
| L1 Identify | Authenticate and bind registry identity |
| L2 Observe | Health, heartbeat and bounded position reports |
| L3 Reconcile | Correlate external work, evidence and local WID without duplication |
| L4 Coordinate | Assign/transfer work and receive acknowledged progress |
| L5 Control | Demonstrate authorized pause/resume/stop at runtime |
| L6 Govern | Enforce scoped action policy, evidence and independent verification |

Levels describe demonstrable capabilities, not a claim that every agent supports them. Each operation requires its specific capability and authorization; a nominal level cannot bypass a gate. Hermes is the proposed first brownfield acceptance test, not a completed integration claim.

## 8. Human and AI supervision

Support read-only observer, right-seat assistance, left-seat supervised execution, and bounded routine autonomy as proposed September modes. For high-consequence work, a human may retain execution authority or supervise agent execution at explicit checkpoints. Role names alone do not confer authority; each mode must specify permitted actions, review requirements, scope and revocation. In an AI-assisted human workflow, the human may accept, modify or reject guidance; do not model the human as an involuntarily executable tool.

Effective authority is the intersection of valid user/delegator authority, worker authority, workflow policy, current context and risk envelope. Missing, expired, conflicting or unverifiable authority denies the affected action or escalates for resolution. Visibility, recommendation, approval, execution, verification and promotion are distinct permissions.

C2 exposes PAUSE, RESUME and STOP only when supported and authorized. Record request, delivery, acknowledgement and independently observed outcome. Pausing the DOC record alone is not pausing a worker. For legacy workers without enforcement, present the control as unavailable or an advisory request. Do not imply a stop rolls back already-executed effects. A control epoch or lease invalidates stale instructions; remote execution that cannot be safely interrupted must be reconciled, not hidden.

## 9. Workflow inventory and movement

DOC projects the movement of accountable work rather than treating chat messages as completed tasks. The September WEOF path is retained:

```text
FIRST MILE:  RECEIVED → ORIENTED → READY
MIDDLE MILE: ASSIGNED → IN_PROCESS → QA_HOLD → READY_TO_CLOSE
LAST MILE:   VALIDATING → ACCEPTED → COMMITTED → CLOSED
```

Exceptions include BLOCKED, REWORK, REJECTED, CANCELLED and QUARANTINED; the explicit state transition contract governs return paths. Workflows receive WTN/WID at admission, manifest required items, establish custody, produce artifacts and record state transitions. WorkItem states: OPEN, IN_PROCESS, COMPLETED, VERIFIED, REWORK, BLOCKED. Completion is a worker claim; verification is a distinct evidence-backed judgment. The workflow invoice displays required items, work balance, current custody, event timeline, verification evidence and closeout. Use an external workflow system when it can supply equivalent semantics; WEOF remains a standalone module.

## 10. Evidence, authorization, commit and closeout

The central invariant is **candidate state ≠ executed state ≠ verified state ≠ authoritative state ≠ closed workflow**. Separate three boundaries:

- **Action authorization:** before a side effect, confirm identity, current authority, consent/HITL where required, policy, scope, intended effect, expected verification and recovery. This is not Gate 8 approval of reusable state.
- **Authoritative state commit:** after appropriate verification, evaluate whether the artifact/state/version may become authoritative. Where integrated, Gate 8 creates the immutable record, supersedable state and rollback pointer. In a DOC-only profile an equivalent protected commit record may be supplied by the host; a simulated candidate never becomes live by default.
- **Workflow closeout:** WCT or equivalent independently checks terminal outcome, verified required line items, ledger integrity, valid authority, applicable human approvals, unresolved exceptions and false-success indicators. Preserve the September COMMITTED → WCT → CLOSED sequence, but do not confuse it with authorization to execute a prior side effect.

If post-commit WCT fails, do not close, rewrite history or pretend the effect did not happen. Record a reconciliation failure with actual external state and evidence, freeze further affected effects as appropriate, escalate, and create a separately authorized compensating or superseding operation. If irreversible, record residual harm and remediation; never promise rollback where unavailable. RC1 proposes a `CLOSEOUT_FAILED` reconciliation substate/flag rather than silently changing the September historical enum. Keep original commit and prior evidence. Recover by verifying the corrected state and repeating WCT under valid authority.

Evidence may include artifact digests, source-state queries, tool receipts, independent human attestations or external verification. A hash chain detects some tampering; it is not inherently tamper-proof. Protect event writes, use canonical serialization and trusted anchors/checkpoints, access controls, backups and monitored verification. Preserve candidate and rejected records according to authorized retention. Do not log credentials, private chain-of-thought, or unrestricted sensitive workflow content.

## 11. C2: operational visibility and human control

The C2 presentation layer answers who is working, where they sit, what work they own, why they report that action, what they await, what is blocked, which artifacts exist, how recent the heartbeat is, whether progress is being made, and what the human may do. Clearly separate declared state from verified state, unknown from healthy, and stale from live. Every projection includes freshness/version and references to underlying evidence.

Minimum views: organizational workforce map, workflow inventory, work balance/invoice, selected worker detail, exception queue, audit/evidence view and control acknowledgement history. Optional views include executive value realization, agent health/drift, blackboard relations, simulation results, Gauntlet release, Gate 8/UMSS and unknown variables (original v0.3 §18). No sensitive cross-tenant aggregation without lawful scope. Progress percentages are estimates unless backed by verified work items. Avoid employee surveillance or unnecessary personal monitoring; role-scoped operational visibility is the purpose.

## 12. Integration and vendor neutrality

Provide transport-independent semantics and a simple HTTP reference adapter. September historical endpoints include `POST /api/agents/{agent_id}/heartbeat`, `/report`, `/control`, and `POST /api/workflows/{workflow_id}/transition`. An implementation must authenticate and authorize calls; request and event IDs permit deduplication, version checks and reconciliation. See [interoperability contracts](contracts/INTEROPERABILITY.md) for proposed additions.

Native workers may execute in a bounded Agentic Runtime Account. External agents (Hermes, Codex, local or other runtimes) may connect through approved adapters; legacy systems may report evidence without granting control. Provider selection is a routing problem constrained by capability, cost, latency, health, locality, data policy and authority. Provider outages may route to approved alternatives but not expand scope. A user-facing human handoff and AI-to-AI delegated work are distinct from direct tool execution: record the initiator, performer, authority, intended effect and returned evidence; downstream agents cannot inherit more authority than the delegator may convey. These delegation categories are candidate extensions rather than a validated new protocol.

Optional companion modules expose explicit service contracts. Do not couple DOC deployment to vector databases, Kubernetes, digital twins, a particular LLM, or federated knowledge exchange. Workflow knowledge can be stored in a governed vault or existing secure repository, with references rather than sensitive contents in the ledger. Use storage, network and secret services appropriate to the deployment; the vault is a logical governed repository, not a mandate to place all workflow artifacts into a secret manager.

## 13. Security and deployment controls

DOC Observe needs authenticated ingestion, scoped read access, reliable provenance and privacy boundaries. Coordinate adds controlled assignment and durable work-state transitions. Govern adds effective authorization at the actual tool/execution boundary, scoped credentials, policy version binding, action/approval records, independent verification, revocation, idempotent effects where possible, and recovery. Integrated deployments inherit those requirements; additional high-liability simulation, specialist review and evidence requirements depend on risk and applicable policy. Policy conflicts are denied or resolved by accountable authority rather than assuming the numerically strictest rule is always legally correct.

Never accept arbitrary source text as an executable instruction or authority. Adapter onboarding requires origin validation, capability declaration, least privilege, credentials management and tests. Validate incoming event schemas and tenant ownership, protect secrets, establish lifecycle/retention rules, and minimize data transmitted to models, auditors or commons. For privileged or production systems, threat-model prompt injection, forged worker identity, replay, confused deputies, cross-tenant access, stale control and evidence tampering. The prototype does not establish production security.

## 14. Delivery roadmap and validation

Retain the September thin slice: FastAPI, SQLite, static C2, simple REST adapter, work ledger, WEOF state engine and WCT. These are reference implementation choices, not DOC's platform requirements. Exclude full twin, Gauntlet, UMSS replacement, complex model orchestration, multi-tenancy and enterprise SSO from the local nonproduction MVP; do not deploy the MVP as a production substitute for those controls. Adopt AWCP v0.2.0 as a candidate workflow-runner companion; its repository reports 21 tests, not independently rerun here. The September report describes four passing tests and smoke tests; original source and test files were not recovered in this work.

| Acceptance test | Required observable result |
|---|---|
| Registration and assignment | Authenticated worker, correct org node, WTN/WID, custody and LID |
| Material movement | Successor LID, previous LID preserved; no new LID for unchanged heartbeat |
| External integration | Existing job reconciled; duplicate ingestion does not duplicate effects |
| Verification separation | Completed but unverified item cannot close |
| Human control | Real runtime PAUSE, RESUME and STOP behavior independently observed, not only UI state |
| Authority | Expired/revoked or out-of-scope action denied; no model/provider escalation bypass |
| Ledger | Replay/tamper and invalid transitions detected; evidence chain remains verifiable |
| Closeout | Required items verified, no unresolved blocked/rework, outcome confirmed, WCT PASS |
| Post-commit failure | Closeout fails visibly, original commit remains, compensation separately authorized |
| Security | Tenant isolation, untrusted adapter/skill handling, scoped data and no secret exposure tested |

Measure event freshness, missed/duplicate events, time to detect blockers, verification completeness, control acknowledgement latency, verified throughput, rework and human review burden. Track baseline versus candidate and independently measured results; numeric thresholds from historical research are hypotheses until calibrated. Add real adapter integration and fault injection before any production claim.

## 15. What DOC is not

DOC is not a mandatory universal AI operating system; not a requirement to centralize enterprise knowledge; not a promise of omniscience or perfect prediction; not a replacement for legal compliance, security enforcement or qualified human judgment; not a guarantee that every attached agent is controllable; not proof of completed or correct work merely because its dashboard is green. Preserve other Aetheris frameworks as independent products/research modules and integrate only where operationally justified.

## 16. Source lineage and status

- v3.2 retrospective: original DOC purpose, layers, deployment tiers, observability and governance. [Public archive](https://github.com/aetheris-consulting/Data-Operations-Center-/blob/main/archive/DOC-v3.2-reconstructed.md).
- May 30 DOC-OAIS-WEOF v0.3 §§0–24, 25 MENTOR, 26 S-ELT-VCC; exact original retained in archive.
- September 7 MVP architecture, workflows, handoff, lineage and build report retained in `implementation/`. September 7–8 brownfield, locus/topology and supervision conversation summaries are secondary evidence.
- [AWCP v0.2.0](https://github.com/aetheris-consulting/aetheris-work-control-plane), [ECAS-AITX](https://github.com/aetheris-consulting/ECAS-AITX-Governance-Protocol), [ACIM-E](https://github.com/aetheris-consulting/ai-core-implementation-model); linked independently versioned research and implementation companions.
- December 4–9 integrated intelligence/FOIA and Influence Cartography draft lineage informs optional knowledge and uncertainty interfaces. Later delegation/handoff taxonomy and modular profiles, precise integration-level labels and failure contracts are editorial RC1 proposals.

The recovered sources are not exhaustive. No new runtime tests, source-code audit, legal/license review, or live publication was conducted for RC1. The baseline is not overwritten. See [release notes](CHANGELOG.md) for source coverage and remaining decisions.
