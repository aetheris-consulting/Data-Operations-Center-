# Governance and supervised agency

**SC-MCP, AITX, ECAS and MENTOR** · DOC companion guide v0.4-RC1 · December 12, 2026

**Status:** editorial module guide; independent original framework versions remain unchanged. New crosswalks are proposals, not validated implementations.

## Independent adoption contract

Governance is required for controlled execution, but DOC and this specific implementation are optional. SC-MCP composes policy context; AITX gates actions; MENTOR manages supervised agency and trust progression. [ECAS–AITX v1.0 draft](https://github.com/aetheris-consulting/ECAS-AITX-Governance-Protocol) adds Explicit Contextual Authority Switching: role silos, blocking disclosure/acknowledgement, signed Consent State Object (CSO), behavioral enforcement layer (BEL), expiry/reversion and auditable transitions. Consent is not sufficient on its own to authorize illegal or unsafe effects. Verify actor authority, permitted role, policy, risk, actual effect and evidence at the execution boundary.

## RC1 reconciliation

Policy precedence must be jurisdiction- and scope-aware. Historical 'strictest wins' is a conservative design intent, not a universal legal ordering; an unresolved conflict blocks or escalates. Distinguish data access from action authority. Effective scope is the intersection of authorized delegator, worker, policy, current role/context and risk. A review approval must be bound to an action or version, expiry and scope; revoked consent must invalidate outstanding permissions, not just UI labels. Do not promote skills or autonomy solely from a successful run or threshold score. Trust/agency promotion requires independently evaluated evidence, bounded blast radius, reversibility where possible, and explicit authority.

Proposed operational supervision modes: observer, right-seat assist, left-seat supervised execution, bounded autonomy. The human controls remain meaningful only where the execution adapter honors them. External human or AI handoffs require scoped delegation and independent evidence. See [interfaces](../contracts/INTEROPERABILITY.md). External auditors may add evidence but may not override deterministic failures. ECAS/AITX and MENTOR maintain separate versioning; the following historical MENTOR specification is retained unmodified.

---

# Historical source extract — DOC-OAIS-WEOF v0.3

The following numbered sections retain original wording and numbering. Interpret them in light of the proposed RC1 reconciliation above; references to other historical sections resolve in the full [v0.3 archive](../archive/DOC-OAIS-WEOF-v0.3.md).

## 6. Nested Compliance / SC-MCP

### 6.1 Merge Order

```yaml
nested_compliance_stack:
  merge_order:
    - global_or_international_law
    - regional_or_jurisdictional_law
    - industry_regulation
    - organization_policy
    - department_policy
    - workflow_SOP
    - user_or_role_policy
  merge_rule: "strictest_wins"
```

### 6.2 Composite Compliance Context

```yaml
composite_compliance_context:
  context_id: ""
  generated_at: ""
  runtime_account_id: ""

  source_layers:
    global_law: []
    regional_law: []
    industry_regulation: []
    organization_policy: []
    department_policy: []
    workflow_SOP: []
    user_role_policy: []

  outputs:
    signed_policy_bundle: ""
    policy_hash: ""
    enforcement_requirements: []
    prohibited_actions: []
    required_reviews: []
    data_handling_rules: []
    retention_rules: []
    attestation_requirements: []
```

### 6.3 Enforcement Engines

```yaml
sc_mcp_enforcement_engines:
  storage: "where data may rest"
  transit: "where data may move"
  IAM: "who or what may access data or tools"
  lifecycle: "retention, deletion, archival, supersession"
  audit: "evidence, attestation, traceability, chain-of-custody"
```

---

## 25. MENTOR — Supervised Agency Layer for DOC-OAIS

### 25.1 Technical MVP Definition

**Working Codename:** MENTOR  
**Layer Type:** Supervised agency and controlled-delegation layer  
**Parent Systems:** DOC-OAIS, Projects, EDSS, GenAI/AI Gauntlet, SC-MCP/CCC, SLM Orchestrator, Attestation Chain, CEUD lifecycle, DOC dashboard/firewall UI  
**Purpose:** Let an AI system observe a user workflow through a controlled screen lens, learn the workflow as a replayable Skill, and earn progressively wider delegated authority to run it under statistically gated trust, compliance constraints, attestations, consent boundaries, and human control.

One-line definition:

```text
MENTOR is a controlled-delegation layer that observes workflow activity, induces replayable Skills, and grants progressively wider bounded agency only when trust, compliance, consent, and audit gates pass.
```

MENTOR is not a new platform. It extends existing DOC-OAIS components:

```text
Projects = isolation boundary
EDSS = observation-as-dataset substrate
AI Gauntlet = edge scrub and sanitization pathway
SC-MCP / CCC = compliance and policy authorizer
SLM Orchestrator = low-cost execution after skill induction
Attestation Chain = evidence and audit trail
DOC Dashboard = human control plane
```

### 25.2 Existing Component Mapping

| Existing Component | MENTOR Uses It As | Net-New MVP Addition |
|---|---|---|
| Projects | Isolation boundary per DelegationContract | Agency tab inside project |
| EDSS / Everything as a Dataset | Observations are permissioned datasets | Observation dataset type |
| AI Gauntlet | Every captured frame is scrubbed before persistence | Lens feeds Gauntlet Stage 1 |
| SC-MCP / CCC Compiler | CCC constrains every ActionGrant | ActionGrant as CCC-bounded capability token |
| SLM Orchestrator + LoRA Graduation | Expensive LLM induces Skill; SLM executes it | Skill Synthesizer |
| Attestation Chain | One signed attestation per observation, decision, and action | New event types |
| CEUD Lifecycle | Skill lifecycle verbs | Mapped to TrustStates |
| DOC Dashboard + Firewall UI | Human control plane | Agency panel, approval queue, kill switch |

### 25.3 MENTOR Primitives

```yaml
MENTOR_primitives:
  Observation:
    definition: "A scrubbed snapshot of user activity."
    schema:
      frame_ref: ""
      ui_tree: {}
      event: ""
      ts: ""
      scope: ""
    rules:
      - raw_frames_never_leave_device
      - gauntlet_stage_1_runs_on_edge
      - only_post_scrub_observation_persists
      - modeled_as_EDSS_dataset_type_observation

  Skill:
    definition: "A learned replayable procedure bound to a scope."
    schema:
      steps: []
      preconditions: []
      tool_targets: []
      scope: ""
      ccc_ref: ""
      trust_state: "OBSERVE"
    lifecycle:
      - Create
      - Evaluate
      - Update
      - Delete
      - Verify

  ActionGrant:
    definition: "A scoped revocable capability token."
    schema:
      skill_ref: ""
      tool_scope: []
      action_classes: []
      rate_limit_r: 0
      ttl_T: ""
      gate_policy: ""
      epoch: 0
    rule: "ActionGrants can only narrow the compiled CCC, never expand it."

  TrustState:
    definition: "Skill maturity ladder."
    states:
      - OBSERVE
      - ASSIST
      - SUPERVISED
      - AUTONOMOUS
      - SUSPENDED
      - RETIRED
    rule: "Transitions are statistically gated, never vibes-based."

  Gate:
    definition: "Human-in-the-loop checkpoint."
    types:
      PRE: "Ask before acting."
      POST: "Act, then surface for review."

  ConsentScope:
    definition: "User data-sharing decision for this contract."
    schema:
      collect: false
      share_anonymized: false
      commercial_match: "off"
      revenue_share: null
    default: "collect_off"

  DelegationContract:
    definition: "Single auditable unit for supervised agency."
    schema:
      skill: ""
      action_grant: ""
      trust_state: "OBSERVE"
      gates: []
      ccc_ref: ""
      consent_scope: {}
      ledger_anchor: ""
```

### 25.4 MENTOR Architecture

```text
DOC Console / Agency Panel
  ├── Toggles
  ├── Live Activity Feed
  ├── Approval Queue
  ├── Audit Log
  ├── Consent / Revenue Controls
  └── Kill Switch

MENTOR Service Layer
  ├── Lens Capture Service
  ├── Skill Synthesizer
  ├── Trust Engine
  ├── Delegation Controller
  └── Policy Plane / SC-MCP CCC Authorizer

Evidence Layer
  ├── Edge Gauntlet Stage 1
  ├── EDSS Observation Store
  ├── ActionGrant Store
  ├── Attestation Ledger
  └── DOC Dashboard Events
```

### 25.5 Service Responsibilities

```yaml
MENTOR_services:
  lens_capture:
    location: "edge_resident"
    captures:
      - screen_frames
      - UI_accessibility_tree
      - input_events
    rules:
      - raw_frames_never_persist
      - stage_1_gauntlet_runs_locally
      - pause_stop_is_local_flag_not_server_round_trip

  skill_synthesizer:
    purpose: "Induce candidate Skills from windows of scrubbed Observations."
    pattern:
      - expensive_LLM_for_design_pass
      - graduate_mature_skill_to_SLM_or_LoRA_adapter
    output: "Skill in OBSERVE state"

  trust_engine:
    purpose: "Compute promotion and demotion evidence."
    consumes:
      - execution_metrics
      - clean_outcomes
      - corrections
      - gate_timeouts
      - CCC_denies
      - anomaly_flags
    rules:
      - proposes_transitions_to_human
      - never_self_promotes_past_SUPERVISED_without_human_signoff

  delegation_controller:
    purpose: "Runtime agency loop."
    each_step:
      - check_ActionGrant_epoch
      - evaluate_CCC
      - select_gate
      - execute_via_MCP_tools
      - emit_attestation

  policy_plane:
    purpose: "Compile and authorize against CCC."
    pattern:
      - Legal_to_Industry_to_Org_to_Dept_to_User
      - OPA_style_authorization
```

### 25.6 Gate Selection Matrix

```yaml
gate_selection:
  read_no_side_effect:
    OBSERVE: "none"
    ASSIST: "auto"
    SUPERVISED: "auto"
    AUTONOMOUS: "auto"

  reversible_write:
    OBSERVE: "propose"
    ASSIST: "PRE"
    SUPERVISED: "POST"
    AUTONOMOUS: "POST"

  externally_visible:
    OBSERVE: "none"
    ASSIST: "propose"
    SUPERVISED: "PRE"
    AUTONOMOUS: "PRE_by_default"

  irreversible_high_value_at_risk:
    OBSERVE: "none"
    ASSIST: "none"
    SUPERVISED: "PRE"
    AUTONOMOUS: "PRE_always"
```

Policy floor:

```text
Externally visible actions remain PRE-gated even when autonomous unless the user explicitly opts a specific reversible sub-class into POST review.
Irreversible or high-VaR actions are always PRE-gated.
```

### 25.7 Promotion Soundness

A Skill must not promote on luck.

Let:

```yaml
promotion_variables:
  n: "number of gated executions"
  s: "number of clean outcomes"
  p_hat: "s / n"
  p: "true success rate"
  delta: "allowed failure probability"
  tau: "CCC-defined promotion threshold"
```

Hoeffding lower bound:

```text
LB = p_hat - sqrt( ln(1/delta) / (2n) )
```

Promotion rule:

```text
Promote iff LB(n, p_hat, delta) >= tau
```

Production note:

```text
Use Wilson lower bound in production for better sample efficiency near p_hat ≈ 1. Keep Hoeffding as the hard safety floor.
```

Example minimum `n` at perfect observed success:

| Required τ | δ | Minimum n at p̂=1.0 |
|---|---:|---:|
| 0.90 | 0.01 | ~230 |
| 0.95 | 0.01 | ~921 |
| 0.95 | 0.05 | ~600 |

Auto-demotion rule:

```text
Recompute LB on a sliding window. If LB < tau, demote one TrustState and increase gate strictness.
```

### 25.8 Bounded Blast Radius

Worst-case exposure between reviews is bounded.

Let:

```yaml
blast_radius_variables:
  r: "ActionGrant rate limit, actions per interval"
  T: "max interval between human reviews"
  v: "max value-at-risk of any autonomous action"
```

Bound:

```text
B <= r * T * v
```

Doctrine:

```text
Blast radius is a configured parameter, not an emergent property.
Irreversible actions are excluded from ungated autonomous action sets.
```

### 25.9 Observation Privacy

Skills induced from privacy-preserving Observations inherit the privacy posture of those Observations under post-processing logic.

```text
If persisted Observations have already passed the Gauntlet and privacy controls, Skill synthesis does not expand raw data exposure.
```

Implementation rule:

```yaml
privacy_rule:
  raw_frames: "edge_only"
  persisted_data: "post_scrub_observations_only"
  skill_training_data: "EDSS_observation_dataset_with_consent_scope"
  marginal_privacy_budget: "spent_at_original_scrub_time_not_skill_replay_time"
```

### 25.10 Revocation Correctness

The kill switch is implemented as an epoch increment.

```yaml
revocation_model:
  grant_epoch: "monotonic_integer"
  revoke_action: "atomic_increment"
  commit_check: "action.epoch == grant.current_epoch"
```

Rule:

```text
Every action revalidates epoch at commit time, not only at start time.
```

Correctness claim:

```text
After revocation time t, no action authorized under the old ActionGrant epoch may commit. In-flight actions fail commit-time epoch check and roll back if reversible.
```

### 25.11 Skill Lifecycle

```text
OBSERVE
  ↓ human enables lens and reviews synthesized Skill
ASSIST
  ↓ LB >= tau_assist and human OK
SUPERVISED
  ↓ LB >= tau_auto and explicit human signoff
AUTONOMOUS

Any state → SUSPENDED by kill switch, anomaly, or demotion.
Any state → RETIRED by CEUD Delete.
```

State semantics:

```yaml
trust_state_semantics:
  OBSERVE:
    action: "watch and learn only"
  ASSIST:
    action: "propose and run PRE-gated reversible steps"
  SUPERVISED:
    action: "perform some reversible actions with POST review"
  AUTONOMOUS:
    action: "bounded reversible actions under grant limits; external and irreversible actions stay gated"
  SUSPENDED:
    action: "pause authority instantly"
  RETIRED:
    action: "skill no longer active"
```

### 25.12 Runtime Loop

```text
for each step in skill:
    1. epoch_check
    2. CCC_authorize
    3. gate_select_by_reversibility_and_trust
    4. if PRE: enqueue_approval_and_wait
    5. execute_via_MCP_within_tool_scope
    6. scrub_outputs_if_persisted
    7. attest_action
    8. record_metric
    9. if POST: surface_for_review
   10. if corrected_or_failed: update_TrustEngine_and_possible_demotion
```

### 25.13 Telemetry Required by Trust Engine

```yaml
trust_engine_telemetry:
  per_skill_per_cycle:
    - n_executions
    - s_clean_outcomes
    - correction_events_with_diff
    - gate_timeout_rate
    - CCC_deny_rate
    - anomaly_flags
    - action_VaR_distribution
    - user_override_rate
    - revocation_events
    - post_review_correction_rate
```

No promotion logic runs without these fields.

### 25.14 SDLC / Program Plan

```yaml
MENTOR_sdlc_plan:
  phase_0_spike:
    duration: "2_to_3_weeks"
    scope:
      - lens_capture_on_one_app
      - edge_gauntlet_stage_1
      - persist_scrubbed_observations_as_EDSS
    done_when:
      - raw_frames_never_hit_disk
      - scrubbed_observations_are_queryable
      - observations_are_attested

  phase_1_synthesis_console:
    duration: "3_to_4_weeks"
    scope:
      - skill_synthesizer
      - LLM_induction_to_SLM_or_LoRA_graduation
      - DOC_agency_panel
      - approval_queue
      - kill_switch
    done_when:
      - human_can_review_synthesized_skill
      - skill_runs_in_ASSIST_behind_PRE_gates

  phase_2_trust_delegation:
    duration: "4_to_6_weeks"
    scope:
      - trust_engine
      - Wilson_Hoeffding_promotion
      - sliding_window_demotion
      - delegation_controller
      - epoch_checked_ActionGrants
      - gate_matrix
    done_when:
      - skill_promotes_on_evidence
      - skill_demotes_on_correction
      - kill_switch_passes_revocation_test

  phase_3_hardening:
    duration: "4_weeks"
    scope:
      - red_team_gate_matrix
      - epoch_logic_tests
      - blast_radius_load_test
      - consent_revenue_controls
      - failure_mode_playbooks
    done_when:
      - failure_suite_green
      - lifecycle_reconstructable_from_audit_log
```

### 25.15 Recommended Thin Vertical Slice

```yaml
thin_vertical_slice:
  skill: "inbox_triage"
  project_scope: "one_Project_one_user_one_tool"
  allowed_actions:
    - label_email
    - archive_newsletter
    - draft_reply
  high_risk_actions:
    - send_email
    - delete_email
    - forward_external
  goal:
    - observe_to_autonomous_lifecycle
    - real_attestations
    - working_kill_switch
    - bounded_reversible_action_set
```

### 25.16 Stack Alignment

```yaml
MENTOR_stack:
  controller_trust_engine_grants: "Go"
  lens_scrub_synthesizer_slm: "Python"
  policy_authorize: "OPA/Rego"
  attestation: "JWS/COSE + Rekor-compatible transparency log"
  datastore: "edge_KV_for_observations + append_only_ledger"
  console: "DOC_dashboard_agency_panel"
```

### 25.17 Risk Register

| Risk | Mitigation |
|---|---|
| Skill silently drifts after promotion | Sliding-window lower bound + auto-demotion |
| Over-redaction breaks Skill utility | Tune Stage 1 confidence per Skill; surface PII false-positive rate |
| User over-delegates irreversible actions | Irreversible actions always PRE-gated |
| Consent revoked mid-action leaves partial state | Epoch commit-check + reversible-only autonomous set |
| Lens perceived as surveillance | Edge-only raw frames, collect-off default, audit log for every captured byte |

### 25.18 Definition of Done

```yaml
MENTOR_MVP_definition_of_done:
  - user_toggles_observe_ON
  - raw_frames_never_persist
  - observations_are_scrubbed_and_attested
  - skill_is_synthesized_and_reviewed
  - skill_runs_in_ASSIST_behind_PRE_gates
  - skill_promotes_only_when_LB_ge_tau
  - skill_demotes_on_correction
  - every_action_emits_verifiable_attestation
  - full_lifecycle_reconstructable_from_ledger
  - kill_switch_halts_authority_in_O_1
  - ConsentScope_defaults_off
  - sharing_is_labeled_scoped_and_revocable
```

### 25.19 Open Questions Before Phase 2

```yaml
MENTOR_open_questions:
  tau_per_criticality_tier:
    question: "What success thresholds does each Skill class inherit from CCC?"

  review_cadence_T:
    question: "Is review cadence fixed or adaptive to action volume?"

  correction_semantics:
    question: "Does a human edit count as partial success or full failure?"

  skill_portability:
    question: "Can a graduated SLM/LoRA Skill move between Projects, or is it DelegationContract-bound?"
```

### 25.20 Integration With DOC-OAIS

```yaml
MENTOR_integration:
  DOC:
    role: "human control plane and dashboard surface"
  OAIS:
    role: "runtime shell constraints for each DelegationContract"
  WEOF:
    role: "workflow gate runtime for delegated steps"
  SC_MCP:
    role: "CCC compiler and policy authorizer"
  AI_Gauntlet:
    role: "edge scrubber and persistence filter for Observations"
  AITX:
    role: "action-level decision record for externally committed actions"
  UMSS:
    role: "Skill lifecycle records, attestation summaries, reusable Skill shards"
  Unknown_Variable_Registry:
    role: "records unexplained user-workflow dependencies or hidden constraints"
  Operational_Blackboard:
    role: "optional live relation-state surface for complex delegated workflows"
```

### 25.21 One-Sentence Thesis

```text
MENTOR gives DOC-OAIS a supervised agency layer: the system may observe, learn, assist, and eventually act only through scoped Skills, revocable ActionGrants, statistical trust promotion, CCC authorization, edge scrubbing, attestations, and human-controlled gates.
```

---


