# Operational AI Blackboard and CMF

**Live relational work state and verification** · DOC companion guide v0.4-RC1 · December 12, 2026

**Status:** editorial module guide; independent original framework versions remain unchanged. New crosswalks are proposals, not validated implementations.

## Independent adoption contract

The Operational AI Blackboard handles live relational work cognition; the Digital Twin Composition Blackboard assembles simulation environments and is a distinct module. The RelationObject, AgentNode, CMF object and append-only event are preserved below. A host need not deploy DOC; it can supply authenticated worker identity, scoped state access, evidence and explicit promotion/verification. RelationObject tracks what is being resolved, not necessarily a DOC workflow run. Where integrated, relate its ID to WID and work-item ID without conflating them. Version mutable state and preserve events; references to external knowledge must respect access and provenance.

## RC1 additions

Model/worker output is a candidate. A worker cannot certify its own result solely by reporting confidence. Confidence, priority and BeScore formulas below are research heuristics with original thresholds, not calibrated probabilities or automatic authorization; verify scaling, error rates, distributional assumptions and consequences before enabling promotion. A zero-valued factor or missing data must not quietly erase an urgent risk. Record unknowns and dissent explicitly. Only authorized promotion writes durable knowledge. Optional integration with C2 exposes scoped relational state and evidence; with IC it can receive candidate relations and uncertainty, not established causal facts. See [contracts](../contracts/INTEROPERABILITY.md).

---

# Historical source extract — DOC-OAIS-WEOF v0.3

The following numbered sections retain original wording and numbering. Interpret them in light of the proposed RC1 reconciliation above; references to other historical sections resolve in the full [v0.3 archive](../archive/DOC-OAIS-WEOF-v0.3.md).

## 9. AI Blackboard / CMF / WEOF Integration

### 9.1 Purpose

The Operational AI Blackboard is the live relational state surface inside DOC-OAIS. It handles workflow cognition, relation resolution, verification, and memory promotion.

Core primitive:

```text
RelationObject
```

### 9.2 RelationObject Schema

```yaml
RelationObject:
  id: "relation_uuid"
  objective: "What is being resolved?"

  internal_locus:
    agents: []
    capabilities: []
    memory_refs: []

  external_locus:
    documents: []
    tools: []
    humans: []
    environment_refs: []

  relational_locus:
    dependencies: []
    contradictions: []
    gates: []
    authority_path: []

  state:
    enum:
      - learn
      - do
      - be
      - blocked
      - archived

  priority: 0.0
  risk: 0.0
  confidence: 0.0
  cost_budget: 0.0

  permissions:
    read: []
    write: []
    execute: []
    promote: []

  outputs: []
  memory_action:
    enum:
      - discard
      - trace
      - promote
```

### 9.3 Blackboard Primitives

```yaml
blackboard_primitives:
  BOARD: "shared governed state space"
  PANEL: "category of state"
  REGION: "addressable object on board"
  EDGE: "relationship between regions"
  EVENT: "append-only change"
  GATE: "validation checkpoint"
  AGENT_NODE: "worker/verifier pair"
  RELATION_OBJECT: "primary unit of relational work"
  MEMORY_SHARD: "durable validated knowledge"
```

### 9.4 CMF Object

```yaml
CMFObject:
  information_type:
    - semantic
    - relational
    - temporal
    - procedural
    - normative
    - evaluative
    - provenance

  functional_role:
    - substrate
    - scaffold
    - lattice
    - calibrant
    - compass
    - sediment
    - mirror
    - trace
    - gate

  scores:
    authority: 0.0
    veracity: 0.0
    freshness: 0.0
    relevance: 0.0
    risk: 0.0
    corrective_value: 0.0

  governance_state:
    - accept
    - controlled_use
    - sandbox
    - quarantine
    - reject
```

### 9.5 Learn → Do → Be Math

```text
Learn = observe + classify + relate
Do = act + test + validate
Be = integrate + promote + stabilize
```

```text
BeScore =
(confidence × veracity × corrective_value × reuse_value × authority)
-
(risk × ambiguity × drift_potential)
```

```yaml
promotion_rule:
  threshold: 0.65
  promote_if: "BeScore >= threshold"
```

### 9.6 Priority Math

```text
Priority = Urgency × Impact × Uncertainty × Risk × Dependency_Load
```

Resource routing:

```yaml
priority_resource_allocation:
  low: "1 cheap node"
  medium: "worker + verifier"
  high: "specialist cluster"
  critical: "cluster + human gate"
```

### 9.7 AgentNode Primitive

```yaml
AgentNode:
  id: "node_uuid"
  worker_agent: "generates output"
  verifier_agent: "checks output"
  local_context: "limited board slice"
  confidence_threshold: 0.65
  escalation_rule:
    - "disagreement > 0.25"
    - "risk > 0.5"
    - "confidence < 0.65"
    - "authority_missing == true"
  collapse_rule:
    - decision_made
    - no_new_evidence
    - budget_exceeded
    - stale
```

### 9.8 Operational Blackboard Workflow

```text
Input
 ↓
CMF Ingestion
 ↓
Blackboard Append
 ↓
RelationObject Created
 ↓
Router / Compiler
 ↓
AgentNode
 ├── Worker
 └── Verifier
 ↓
Gate Check
 ↓
Learn → Do → Be
 ↓
Archive or Promote to Knowledge Commons
```

---


### 19.1 Blackboard Tables

```sql
CREATE TABLE blackboard_events (
  id TEXT PRIMARY KEY,
  timestamp TEXT NOT NULL,
  actor_id TEXT NOT NULL,
  event_type TEXT NOT NULL,
  relation_id TEXT,
  panel TEXT,
  payload_json TEXT NOT NULL,
  cmf_scores_json TEXT,
  permissions_json TEXT
);

CREATE TABLE relation_objects (
  id TEXT PRIMARY KEY,
  objective TEXT NOT NULL,
  state TEXT NOT NULL,
  priority REAL NOT NULL,
  risk REAL NOT NULL,
  confidence REAL NOT NULL,
  be_score REAL,
  assigned_node TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE TABLE memory_shards (
  id TEXT PRIMARY KEY,
  source_relation_id TEXT NOT NULL,
  content TEXT NOT NULL,
  authority_score REAL,
  reuse_value REAL,
  created_at TEXT NOT NULL
);
```

