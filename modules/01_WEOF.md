# WEOF — Workflow Execution Orientation Framework

**Workflow movement, governed transitions and outcome reconciliation** · DOC companion guide v0.4-RC1 · December 12, 2026

**Status:** editorial module guide; independent original framework versions remain unchanged. New crosswalks are proposals, not validated implementations.

## Independent adoption contract

WEOF governs work as accountable inventory. A host may use WEOF with its own operational dashboard, agent registry, workflow store and identity service. DOC is optional. Required functions are authenticated identity, authorized transitions, explicit custody, durable ledger, evidence, exception handling and independent outcome verification. WEOF's earlier expansion variants are historical; RC1 uses Workflow Execution Orientation Framework consistent with the September manifest. See [shared interoperability contracts](../contracts/INTEROPERABILITY.md) for the state and control contracts.

## September runtime extension

The September MVP adds WTN/WID, first/middle/last mile, invoice line items, work balance, custody, state transitions and WCT. GID identifies the goal; SID identifies optional segments; LID tracks material operational position. First Mile admits and manifests work; Middle Mile assigns, executes, observes, verifies and handles rework; Last Mile validates, accepts, commits and closes after WCT. A work item marked COMPLETED is not VERIFIED. An outcome must be independently checkable; the world state outranks agent self-report. See the original [workflow manifest](../implementation/WORKFLOWS.yaml) and [handoff](../implementation/ASTRA_HANDOFF.md).

The v0.3 workflow, transition and continuous invariant-monitor scales remain useful. The HLG sequence is a risk-specific gate namespace, not the same numbering as the enterprise implementation lifecycle, Gauntlet or WCT. Gate 8 state promotion and WCT final workflow closeout are separate boundaries. If WCT fails after commit, retain the commit, flag reconciliation failure, verify actual effects and create a separately authorized recovery/compensating workflow. Close only when the corrected state passes. This failure contract is an RC1 proposal.

## Implementation companion

[AWCP v0.2.0](https://github.com/aetheris-consulting/aetheris-work-control-plane) offers a workflow runner, capability-first composition, trusted adapters, structured external handoffs, secure skill ingestion, work receipts and deterministic plus optional peer audits. The runner may reach COMPLETE without a verified outcome; WCT remains independent. Imported skills are data, not authority. AWCP is independently versioned and reports 21 tests; these were not rerun here. The host may provide equivalent functionality instead.

---

# Historical source extract — DOC-OAIS-WEOF v0.3

The following numbered sections retain original wording and numbering. Interpret them in light of the proposed RC1 reconciliation above; references to other historical sections resolve in the full [v0.3 archive](../archive/DOC-OAIS-WEOF-v0.3.md).

## 7. WEOF Runtime

### 7.1 WEOF Loop

```text
Goal / Trigger
→ State Retrieval
→ OAIS Orientation
→ Diagnosis
→ Governance Decision
→ Execution
→ Telemetry / Evidence
→ Reconciliation
→ Gate 8 State Update
```

### 7.2 Gate Outputs

```yaml
weof_gate_outputs:
  - pass
  - review
  - escalate
  - block
  - defer
  - request_more_context
  - quarantine
```

### 7.3 Gate Scales

```yaml
weof_gate_scales:
  workflow_gate:
    scale: "per_run"
    question: "Is this run viable?"
  transition_gate:
    scale: "per_step"
    question: "Is the trajectory valid?"
  invariant_monitor:
    scale: "continuous"
    question: "Is the agent inside the rails?"
```

### 7.4 High-Liability Gates

```yaml
high_liability_gate_sequence:
  HLG_0_liability_classification:
    question: "What level of consequence does this action carry?"
  HLG_1_authority_accountability:
    question: "Who or what has authority?"
  HLG_2_data_sensitivity_consent:
    question: "What data constraints apply?"
  HLG_3_model_agent_scope:
    question: "What may the model or agent do?"
  HLG_4_patch_impact:
    question: "What could this update affect?"
  HLG_4B_security_injection_screening:
    question: "Is the patch or input contaminated?"
  HLG_5_business_operations_twin:
    question: "What happens in simulation?"
  HLG_6_evaluation_evidence:
    question: "What evidence supports the change?"
  HLG_7_value_realization:
    question: "Did it create measurable value without hidden harm?"
  HLG_8_global_state_integration:
    question: "Should this become authoritative state?"
  HLG_9_learning_promotion:
    question: "Should this lesson become reusable memory?"
```

---

