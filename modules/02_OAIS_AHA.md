# OAIS and AHA — orientation and harness

**Bounded runtime, shell composition and harness grammar** · DOC companion guide v0.4-RC1 · December 12, 2026

**Status:** editorial module guide; independent original framework versions remain unchanged. New crosswalks are proposals, not validated implementations.

## Independent adoption contract

OAIS (Operational AI Integration Shell) composes context, constraints, roles and implementation shells for a bounded agentic runtime. The June 7 recovered design distinguishes AHA as harness grammar, DOC-OAIS-WEOF as governed runtime harness and DCI-Agent-Lite as research/corpus substrate. AHA is not a mandatory agent framework or inference provider; adapters can integrate local or external executors. AHA-DCI CLI was the proposed thin slice; no new implementation claim is made here. The historical June pipeline uses OAIS → WEOF gate controller → CIF packet → AHA execution/workflow/observer → DCI adapter → ELT/VCC validate/commit. Detailed CIF and DCI interfaces remain to be recovered and verified.

Host supplies identity, tool authority and operational state; DOC may consume worker position/heartbeat but is optional. Preserve separation between execution worker, workflow verifier/controller and observer. Worker/verifier independence is a functional separation; a second model alone does not guarantee independent verification. Observer reports must not expose hidden chain-of-thought. Candidate state remains distinct from committed state.

## Orientation semantics

September source lineage uses 0gOg pre-work admission and successor loci for runtime reorientation; AWCP uses continuous 0gOg. RC1 proposes a common orientation lease: pre-work orientation establishes context, and material invalidation triggers reorientation and a successor LID. Resolve legal/policy conflicts by explicit governing authority; deny or escalate unresolved conflicts. The historical deterministic shell merge/precedence remains the source design, not a legal guarantee. No lower layer may expand authority beyond a valid higher constraint.

## Deployment and interfaces

Input: scoped goal, current locus, authority and policy bindings, implementation context and allowed capabilities. Output: versioned orientation/runtime manifest, allowed actions, review and evidence requirements, and invalidation conditions. Host applies these at actual execution boundaries. Native runtime account, external trusted adapter and observed-legacy modes may coexist. Runtime engine is provider-neutral; simulation, memory and Gauntlet are optional integrations. See [interoperability](../contracts/INTEROPERABILITY.md).

---

# Historical source extract — DOC-OAIS-WEOF v0.3

The following numbered sections retain original wording and numbering. Interpret them in light of the proposed RC1 reconciliation above; references to other historical sections resolve in the full [v0.3 archive](../archive/DOC-OAIS-WEOF-v0.3.md).

## 4. Agentic Runtime Account

### 4.1 Definition

An **Agentic Runtime Account** is a bounded cybernetic execution environment for a specific AI implementation context.

It is the containerized account that provisions:

```yaml
runtime_account_provisions:
  - model runtime
  - shell stack
  - agents
  - communication channels
  - memory buckets
  - WEOF gates
  - compliance context
  - telemetry pathways
  - twin simulation tools
  - human review routes
```

### 4.2 Runtime Account Schema

```yaml
agentic_runtime_account:
  account_id: ""
  tenant_id: ""
  namespace: ""
  version: "0.1"

  active_shell_stack:
    base_shell: "cybernetic_base_v0_1"
    implementation_track_shell: ""
    industry_shell: ""
    regional_compliance_shell: ""
    organization_shell: ""
    business_function_shell: ""
    workflow_component_shell: ""

  agents:
    execution_agent:
      enabled: true
      role: "worker"
    workflow_agent:
      enabled: true
      role: "workflow_controller"
    observer_agent:
      enabled: true
      role: "telemetry_witness"

  model_runtime:
    local_slm:
      enabled: true
      model_id: ""
      adapter_id: ""
    frontier_connector:
      enabled: false
      provider: ""
      allowed_for:
        - exception_reasoning
        - patch_generation
        - semantic_governance_review

  communication_channels:
    execution_to_workflow: "bidirectional"
    execution_to_observer: "event_stream"
    workflow_to_observer: "event_stream"
    observer_to_learning_layer: "reports_only"
    downlink_to_runtime: "quarantine_required"

  memory_buckets:
    observer_reports: true
    telemetry_packets: true
    downlink_patch_candidates: "quarantine_only"
    twin_results: true
    gate8_commits: "immutable_records"
    unknown_variables: true
    rejected_patch_archive: true

  security:
    least_privilege: true
    tenant_isolation: true
    policy_hash_per_action: true
    network_policy_required: true
```

---

## 5. OAIS Shell Composition

### 5.1 Composition Formula

```text
RuntimeShell =
BaseCyberneticShell
⊕ ImplementationTrackShell
⊕ IndustryShell
⊕ RegionalComplianceShell
⊕ OrganizationShell
⊕ BusinessFunctionShell
⊕ WorkflowComponentShell
```

The operator `⊕` means deterministic shell merge under precedence rules.

### 5.2 Shell Precedence

```yaml
shell_precedence:
  1: legal_regulatory_constraints
  2: safety_constraints
  3: human_authority_constraints
  4: industry_shell
  5: regional_compliance_shell
  6: organization_shell
  7: implementation_track_shell
  8: business_function_shell
  9: workflow_component_shell
  10: optimization_objective
  11: model_recommendation
```

Rule:

```text
Optimization is the engine, not the governor.
```

### 5.3 Shell Types

```yaml
shell_types:
  base_cybernetic_shell:
    purpose: "Universal cybernetic loop, telemetry, authority, memory, rollback, human review."

  implementation_track_shell:
    purpose: "Defines AI transformation pattern and dominant optimization primitives."

  industry_shell:
    purpose: "Defines operating world, sector risks, sector metrics, prohibited defaults."

  regional_compliance_shell:
    purpose: "Defines jurisdictional law, data residency, regional compliance and policy constraints."

  organization_shell:
    purpose: "Defines client policies, roles, systems, escalation paths, and local authority."

  business_function_shell:
    purpose: "Defines MBA/function layer: operations, HR, finance, legal, IT, logistics, revenue cycle, etc."

  workflow_component_shell:
    purpose: "Defines exact workflow gates, output contracts, telemetry, and evidence requirements."
```

---

## 8. Three-Agent Runtime Model

### 8.1 Execution Agent

```yaml
execution_agent:
  role: "worker"
  primary_function: "Perform bounded task execution."
  may:
    - read_runtime_context
    - perform_task
    - draft_output
    - call_approved_tools
    - request_missing_context
  may_not:
    - approve_own_output
    - bypass_workflow_gate
    - expand_authority
    - apply_patch
    - write_authoritative_memory
```

### 8.2 Workflow Agent

```yaml
workflow_agent:
  role: "workflow_controller"
  primary_function: "Validate gates, transitions, output contracts, and authority alignment."
  may:
    - approve_output
    - reject_output
    - request_repair
    - route_to_human_review
    - validate_patch_after_simulation
  may_not:
    - override_higher_compliance_shells
    - ignore_active_shell_precedence
    - commit_Gate_8_state_without_required_approval
```

### 8.3 Observer Agent

```yaml
observer_agent:
  role: "telemetry_witness"
  primary_function: "Observe execution, record evidence, detect friction, and classify anomalies."
  may:
    - read_execution_trace
    - generate_observer_report
    - create_telemetry_packet
    - flag_unknown_variable
    - recommend_learning_candidate
  may_not:
    - alter_workflow_directly
    - approve_patch
    - write_authoritative_memory
    - interfere_with_execution_unless_hard_stop_triggered
```

### 8.4 Communication Topology

```yaml
agent_communication_topology:
  execution_agent_to_workflow_agent:
    mode: "active_bidirectional"
    purpose: "task execution and validation dialogue"

  execution_agent_to_observer_agent:
    mode: "event_stream"
    purpose: "execution trace"

  workflow_agent_to_observer_agent:
    mode: "event_stream"
    purpose: "gate decisions and validation trace"

  observer_agent_to_learning_layer:
    mode: "report_only"
    purpose: "friction, anomaly, optimization candidate"

  downlink_to_runtime:
    mode: "quarantine_required"
    purpose: "prevent direct patch application"
```

---

