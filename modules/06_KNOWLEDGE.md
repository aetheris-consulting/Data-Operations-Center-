# Knowledge, telemetry and controlled promotion

**AI Gauntlet, Gate 8, UMSS and workflow knowledge** · DOC companion guide v0.4-RC1 · December 12, 2026

**Status:** editorial module guide; independent original framework versions remain unchanged. New crosswalks are proposals, not validated implementations.

## Independent adoption contract

Gauntlet handles transformation and controlled release; UMSS retains immutable records and supersedable state; Gate 8 authorizes relevant state promotion. The Telemetry Handshake carries evidence and quarantined candidate updates. These functions can be adopted separately using host policy, identities, review, storage and provenance. Historical hashes and scores do not alone establish immutability, legal clearance, anonymity or compliance. Protect trusted anchors and access; review rights and residual reidentification risk. External release remains a distinct decision and is disabled by default.

## December knowledge separation

The Dec 4–6 FOIA/Integrated Intelligence drafts distinguish Organization Knowledge Core (OKC, with historical Organizational Knowledge Commons alias), tenant-local WFKB, evidence-linked Golden WFKB as-is baseline, and WFKC as generalized reference patterns outside a tenant. Do not confuse reference commons with interorganizational operational federation. A vector index is not an authoritative workflow store. Local workflow knowledge can use a governed vault/repository; store secrets separately from workflow objects and scope access by purpose, actionability and classification. Keep sensitive local details local; external contributions optional, separately approved, disabled by default.

## Reconciliation and lifecycle

Observer/telemetry → quarantined candidate → validate/simulate when required → human/governance review → Gate 8 protected commit → local state update. AITX action authorization is pre-effect; WCT final reconciliation is independent of promotion. If closeout fails post-commit, preserve original record, mark unresolved failure and authorize recovery separately. Unknown state is not success. Gate 8's immutable record can point to a superseding version without erasing evidence. Historical Gauntlet G7 attestation is not itself permission to export. Review applicable retention/deletion obligations and rights; immutable-record design must not imply unlimited retention of sensitive data. See [contracts](../contracts/INTEROPERABILITY.md).

---

# Historical source extract — DOC-OAIS-WEOF v0.3

The following numbered sections retain original wording and numbering. Interpret them in light of the proposed RC1 reconciliation above; references to other historical sections resolve in the full [v0.3 archive](../archive/DOC-OAIS-WEOF-v0.3.md).

## 12. AI Gauntlet / Golden Workflow Scrub Pathway

### 12.1 Purpose

The AI Gauntlet is a WEOF submodule for transforming internal golden workflows into scrubbed, attested, reusable workflow intelligence.

It controls the path from:

```text
Golden Workflow / Dark State
→ Scrubbed Workflow / Grey State
→ Attested Reusable Workflow / Light State
→ External or Industry Knowledge Commons Candidate
```

Important legal language:

```text
The AI Gauntlet provides defensibility, sanitization, audit, and transformation evidence. It does not guarantee legal status or fair use.
```

### 12.2 Gauntlet State Model

```yaml
gauntlet_state_model:
  dark_state:
    definition: "Internal golden workflow or raw source artifact containing proprietary, regulated, copyrighted, or sensitive material."
    allowed_location: "tenant_local_only"
    export_allowed: false

  grey_state:
    definition: "Intermediate scrubbed, redacted, abstracted, or sandboxed artifact."
    allowed_location: "tenant_controlled_or_sandbox"
    export_allowed: false_unless_reviewed

  light_state:
    definition: "Attested, sanitized, identity-free, scope-labeled workflow pattern or synthetic artifact."
    allowed_location: "approved_knowledge_commons_or_external_KB"
    export_allowed: true_if_AITX_release_approved
```

### 12.3 Gate Chain

```yaml
ai_gauntlet_gate_chain:
  G0_classification:
    purpose: "classify artifact type, sensitivity, ownership, destination, and route"
  G1_ingestion_containment:
    purpose: "contain source artifact and bind hash/policy context"
  G2_scrub_redaction:
    purpose: "remove sensitive identifiers, regulated data, and proprietary bindings"
  G3_abstraction:
    purpose: "separate reusable workflow logic from local implementation details"
  G4_synthesis_reconstruction:
    purpose: "create sanitized workflow artifact from abstracted structure only"
  G5_verification_discerners:
    purpose: "validate compliance, semantics, lineage, quality, and misuse risks"
  G6_human_compliance_review:
    purpose: "route high-risk, unclear, or external-release candidates to responsible human authority"
  G7_publish_umss_attestation:
    purpose: "commit approved sanitized artifact into allowed memory layer"
```

### 12.4 Similarity Ensemble

```text
S_ensemble(x, y) =
w1*cosine(x,y)
+ w2*BLEU(x,y)
+ w3*ROUGE_L(x,y)
+ w4*Levenshtein_norm(x,y)
+ w5*ngram_overlap_3(x,y)
```

```yaml
similarity_weights:
  cosine: 0.40
  BLEU: 0.20
  ROUGE_L: 0.15
  Levenshtein_norm: 0.15
  ngram_overlap_3: 0.10

similarity_rule:
  ensemble_must_pass: true
  individual_metrics_must_pass: true
  single_cosine_alone_allowed: false
```

### 12.5 Defensibility Score

```text
DefensibilityScore =
0.30*transformation
+ 0.20*abstraction
+ 0.20*non_substitution
+ 0.15*source_distance
+ 0.15*audit_completeness
```

```yaml
defensibility_score:
  min_external_release: 75
  note: "supports review and auditability; does not establish legal status by itself"
```

### 12.6 AI Gauntlet Ledger Entry

```yaml
ai_gauntlet_ledger_entry:
  dataset_or_artifact_id: ""
  workflow_id: ""
  runtime_account_id: ""
  source_ref_hashes: []
  source_classification: ""
  policy_hash: ""
  shell_stack_hash: ""
  stage_results:
    G0_classification: {}
    G1_ingestion_containment: {}
    G2_scrub_redaction: {}
    G3_abstraction: {}
    G4_synthesis_reconstruction: {}
    G5_verification_discerners: {}
    G6_human_review: {}
    G7_publish_attestation: {}
  similarity_vectors:
    T2: {}
    T3: {}
    T4: {}
    final: {}
  defensibility_score: 0.0
  llm_trace:
    prompt_hashes: []
    model_versions: []
    seeds: []
    persona_ids: []
  audit_hash: "SHA3_512(canonical_json(entry))"
  signature: ""
  ledger_anchor: ""
  retention_class: ""
```

---

## 13. Telemetry Handshake

### 13.1 Uplink Packet

```yaml
telemetry_uplink_packet:
  packet_type: "telemetry_uplink"
  packet_id: ""
  runtime_account_id: ""
  timestamp: ""
  shell_context:
    track: ""
    industry: ""
    region: ""
    organization: ""
    business_function: ""
    workflow_component: ""
  observer_report:
    gate_id: ""
    task_id: ""
    iteration_count: 0
    friction_detected: true
    friction_class: ""
    failed_fields: []
    accepted_output: ""
    rejected_outputs: []
  data_sensitivity:
    contains_pii: false
    contains_phi: false
    sanitized: true
    allowed_destinations: []
  update_request:
    requested_patch_type:
      - prompt_patch
      - workflow_patch
      - gate_patch
      - telemetry_patch
      - kb_patch
      - eval_case
    desired_outcome: ""
  governance:
    human_review_required: true
    raw_data_included: false
    gate8_commit_required: true
```

### 13.2 Downlink Patch Candidate

```yaml
downlink_patch_candidate:
  packet_type: "downlink_patch_candidate"
  patch_id: ""
  source: ""
  target_runtime_account_id: ""
  patch:
    patch_type:
      - prompt_patch
      - workflow_patch
      - gate_patch
      - telemetry_patch
      - kb_patch
    target_shell: ""
    target_gate: ""
    current_value: ""
    proposed_value: ""
    rationale: ""
  claimed_benefit:
    metric: ""
    expected_delta: ""
  risks:
    authority_impact: ""
    data_sensitivity_impact: ""
    downstream_impact: ""
    reversibility_status: ""
  required_validation:
    - security_screening
    - business_operations_twin
    - recursive_stability_simulation
    - human_review
    - gate8_commit
  rollback_plan:
    rollback_available: true
    previous_version: ""
    rollback_method: ""
```

---

## 14. Gate 8 / UMSS State Integration

### 14.1 Gate 8 Definition

Gate 8 is the point where a validated artifact becomes authoritative operational state.

It creates:

```text
immutable record
+ supersedable state
+ rollback pointer
+ inheritance context
```

### 14.2 Gate 8 Commit Record

```yaml
gate8_commit_record:
  record_type: "Gate_8_Global_State_Integration"
  commit_id: ""
  runtime_account_id: ""
  timestamp: ""
  approved_artifact:
    artifact_type:
      - prompt
      - workflow
      - gate_rule
      - telemetry_schema
      - kb_entry
      - eval_case
      - twin_template
      - gauntlet_artifact
    artifact_id: ""
    version: ""
  approval_chain:
    workflow_agent_approved: true
    human_review_approved: true
    governance_review_required: false
    governance_review_approved: false
  validation_evidence:
    twin_result_id: ""
    recursive_stability_result_id: ""
    gauntlet_ledger_id: ""
    baseline_metrics: {}
    patched_metrics: {}
    hard_rejects_detected: []
  immutability_policy:
    immutable_record: true
    supersedable_by_later_version: true
    silent_rewrite_allowed: false
  rollback:
    rollback_available: true
    previous_version: ""
    rollback_method: ""
  inheritance_context:
    what_changed: ""
    why_changed: ""
    what_was_unknown: []
    dissent_record: ""
    review_horizon: ""
```

---


### 19.3 AI Gauntlet Tables

```sql
CREATE TABLE ai_gauntlet_runs (
  id TEXT PRIMARY KEY,
  runtime_account_id TEXT NOT NULL,
  workflow_id TEXT NOT NULL,
  source_classification TEXT NOT NULL,
  target_destination TEXT NOT NULL,
  current_stage TEXT NOT NULL,
  status TEXT NOT NULL,
  defensibility_score REAL,
  policy_hash TEXT,
  shell_stack_hash TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE TABLE ai_gauntlet_stage_records (
  id TEXT PRIMARY KEY,
  run_id TEXT NOT NULL,
  stage TEXT NOT NULL,
  decision TEXT NOT NULL,
  metrics_json TEXT,
  evidence_refs_json TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE ai_gauntlet_ledger_entries (
  id TEXT PRIMARY KEY,
  run_id TEXT NOT NULL,
  audit_hash TEXT NOT NULL,
  signature TEXT,
  ledger_anchor TEXT,
  ledger_json TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

---

