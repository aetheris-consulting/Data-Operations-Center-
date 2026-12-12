# Aetheris modular integration architecture — v0.4-RC1

**Status:** proposed compositional architecture, December 12, 2026. Individual modules retain their own version families. References to historical specifications do not certify implementation.

## 1. Architecture principle

DOC is an operational control plane, not the parent of every other Aetheris architecture. The ecosystem is a set of interoperable capabilities. A deployment chooses its capabilities by need, authority, risk and measurable outcomes. A component's omission does not excuse the omission of required safety functions. A logical capability may be implemented within the same process as another capability. No mandatory cloud, database, model, microservice or cross-organization mesh follows from this architecture.

```mermaid
flowchart TB
  M[ACIM-E: organizational implementation lifecycle] -. scopes .-> D[DOC: operational control plane and C2]
  D <--> C[Shared operational contracts]
  C <--> W[WEOF / completion]
  C <--> O[OAIS / AHA / bounded runtime]
  C <--> G[SC-MCP / AITX / ECAS / MENTOR]
  C <--> B[Blackboard / CMF]
  C <--> S[Simulation / twins / S-ELT-VCC]
  C <--> K[Gauntlet / Gate 8 / UMSS / knowledge]
  C <--> F[FOIA / Company Brain / IC]
  X[Prototype X: experimental] -. proposed extensions .-> C
```

Arrows represent interfaces, not mandatory dependencies. ACIM-E is an implementation methodology rather than a runtime dependency. FOIA-family defines an organization-scoped intelligence architecture; it may use DOC as a supporting operational control plane. Prototype X does not redefine DOC core without an approved future change.

## 2. Independently deployable use cases

| Use case | Adopt | Host must still supply |
|---|---|---|
| Agent fleet observability | DOC Observe | Authenticated scoped ingestion, privacy, provenance |
| Workflow accounting | WEOF without DOC | Workflow UI or API, persistent ledger, identity, verification |
| AI runtime orientation | OAIS/AHA without DOC | Execution host, tool authorization, relevant review |
| Govern sensitive AI actions | ECAS/AITX/SC-MCP | Identity, policy enforcement, signed evidence and revocation |
| Test candidate workflow changes | S-ELT-VCC / twin | Scoped inputs, model validity, test evidence, no live effects without authority |
| Knowledge sanitization | Gauntlet | Rights review, classification, independent checks, release authority |
| Durable lineage | UMSS / equivalent | Access, integrity, retention, supersession semantics |
| Organizational AI rollout | ACIM-E | Organization sponsor, local evidence, accountable implementation team |
| Distributed Company Brain | FOIA-family | Single organizational governance boundary, node ownership, access, controlled retrieval |
| Decision support | Influence Cartography | Consent, evidence, uncertainty, human decision authority |

Examples: a small team can run DOC with a simple local WEOF-compatible state engine and conventional IAM; a university can simulate workflows independently of DOC; an existing orchestration tool can emit WEOF-compatible events without changing its own executor; an enterprise can combine all validated capabilities through the same interface semantics. Adopt incrementally.

## 3. System-of-record ownership

DOC owns worker registry, operational topology mappings, locus snapshots, control requests and C2 projections. The work engine owns authoritative workflow state transitions and work inventory; the ledger records them. IAM/governance owns identity and authority decisions. The execution plane owns actual effects and their direct receipts. A verifier owns verification evidence, not execution. A state store owns committed version pointers; Gate 8 optionally governs promotion. WFKB owns local workflow definitions, OKC owns organization-specific knowledge, and WFKC holds reusable reference patterns outside the tenant. These distinctions are logical; one backend may implement multiple roles but must preserve the corresponding authorization and integrity boundaries.

When systems disagree, do not silently synchronize to whichever event arrived last. Reconcile external actual state, trusted sources, workflow versions and evidence; mark uncertainty and involve an accountable reviewer. A C2 dashboard cannot override an authoritative ledger by editing a display field. A model answer or consensus is not authority. Avoid circular write ownership: exactly one designated authority per transition/commit scope, with explicit delegated control where appropriate.

## 4. Integrated lifecycle and gate crosswalk

ACIM-E (enterprise deployment lifecycle) spans implementation discovery through controlled deployment and recalibration. WEOF (runtime workflow state and governance) controls individual workflow execution and movement. The v0.3 HLG sequence (high-liability checks) is a risk-specific gate set; MENTOR and Gauntlet have additional module-local gates. Gate numbers are namespaced, not a single universal ordinal sequence.

| Boundary | Canonical interpretation in RC1 |
|---|---|
| ACIM-E Gate 0 | Implementation orientation, jurisdiction, scope, risk, baseline path |
| OAIS / 0gOg | Pre-work orientation and composed runtime context; material changes reorient via successor LID |
| WEOF First Mile | Admit run, manifest work items, bind custody/constraints and readiness |
| WEOF Middle Mile | Assign, execute only with authority, observe, verify, rework, exception handling |
| AITX / ECAS | Per-action authorization, role/consent state where required; no authorization inferred from an orientation or simulation |
| S-ELT-VCC / twin | Candidate-state evaluation, evidence, explicit simulation provenance; never a direct commit |
| WEOF Last Mile | Validate work and authority, accept, commit appropriate state and independently reconcile |
| Gate 8 (v0.3/ACIM-E) | Controlled promotion into authoritative state at the relevant scope; immutable record, supersession and rollback/compensation pointer |
| WCT | Outcome-first independent workflow completion test, final closeout; failed WCT prevents closure even after commit |
| MENTOR / HLG-9 | Separately authorize reusable learning or agency promotion; successful task does not grant future privileges |
| Gauntlet G7 | Attestation of eligible release artifact; external release still requires destination-specific approval and rights |

Namespace gate IDs, e.g. `acime:0`, `weof:HLG-8`, `gauntlet:G7`. Gate 8 commit is not a permission to perform an earlier effect, nor is WCT a substitute for pre-action authority. Exact cross-framework mapping is an RC1 proposal, not a claim of a previously implemented universal gate registry.

## 5. Composable learning and knowledge

An integrated tenant may use Observer reports → sanitized telemetry uplink → candidate patch quarantine → twin/simulation → independent review → Gate 8 commit → authorized local knowledge update. Use separate permissions for candidate generation, validation, approval and promotion. Record unknown dependencies and monitor unintended outcomes. No external downlink may directly alter live workflow state. Local WFKB retains authoritative versions; WFKC holds generalized reference patterns and is not a shared operational runtime. Export disabled by default. IC/NRTP/D2L can generate candidate relations, trust-state transformations and questions; do not promote claims without evidence. FOIA-family stays within one organizational governance boundary; external approved derivatives are a separate export problem.

## 6. Evaluation and maturity

Keep workflow-level WCT separate from enterprise value realization and longitudinal benchmark calibration. ACIM-E benchmark families evaluate application tracks, cross-cutting constraints and relational effects; v0.3 scores are proposed heuristics, not established statistical guarantees. Compare appropriate information-matched baselines, test negative cases, assess human review burden, measure operational effects and report uncertainty. Never conflate an implementation-ready design, historical test report, current reproducible tests and production assurance.

## 7. Public release approach

Keep the historical archive unchanged. Publish DOC Core as the front door, module guides as distinct documents, and the integrated master as a reference composition. Link independently versioned repositories rather than silently copying them as DOC's new release. Extracts from the original v0.3 retain their wording and section identifiers. Resolve collisions and supersessions in the RC1 front matter, not by retroactively rewriting the historical source. No license is chosen in this candidate; owner approval, IP clearance, content review and release status are separate from technical verification. Independent research only; exclude nonpublic organizational/agency material.
