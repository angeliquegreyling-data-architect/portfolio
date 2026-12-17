# ARCHITECTURE DECISION RECORD: WORKFLOW ORCHESTRATION & DETERMINISTIC TAXONOMY
## COMMERCIAL PROPERTY & ENTERPRISE INCIDENT CLAIMS TRIAGE PLATFORM
- **Status:** Approved / Production Reference Blueprint
- **Architect:** Angelique Greyling (Principal Solutions Engineer)
- **Scoping Context:** End-to-End FNOL Orchestration & 5-Tier Loss Classification (2,557 Historical Claims Validated)
- **Live Interactive Prototype:** [Launch BPMN & Taxonomy Orchestration Sandbox](https://angeliquegreyling-data-architect.github.io/portfolio/bpmn-taxonomy-orchestration-sandbox)

---

### SYSTEM CONTEXT & ORCHESTRATION TOPOLOGY

```text
 [CUSTOMER / BROKER INTAKE] ──► (Unstructured FNOL + Policy Metadata)
             │
             ▼
 [DETERMINISTIC RULE GATES] ──(Format / Field / Threshold Fail)──► [HUMAN EXCEPTION QUEUE]
             │ (Pass)                                                      ▲
             ▼                                                             │
 [GUARDED NLP CLASSIFIER]   ──► [5-TIER CONTROLLED TAXONOMY]               │
             │                                                             │
             ▼                                                             │
 [CONFIDENCE POLICY ROUTER] ──(Ambiguous / Multi-Peril / < 85%) ───────────┘
             │ (HIGH >= 85% & Single Unambiguous Peril)
             ▼
 [CORE POLICY / ERP LEDGER] ──► (Idempotent Commit + Immutable Audit Trail)
```

---

### ADR-001: SEPARATING DETERMINISTIC PRE-VALIDATION GATES FROM PROBABILISTIC AI

#### 1. Context & Structural Friction
Legacy commercial property claims intake required handlers to manually rekey unstructured loss notifications across disconnected screens, verify policy identifiers manually, and assign peril codes via subjective free-text dropdowns. This created 48-hour+ intake bottlenecks and allowed a 79.5% upstream catastrophe-code omission rate to enter downstream reporting.

#### 2. Evaluated Alternatives
- *Option A: End-to-End LLM Agent Ingestion.* Pass raw incoming claim narratives and policy lookups directly to an unconstrained Large Language Model to extract entities and trigger core ERP claim creation. (Rejected due to hallucination risk on policy validity, non-deterministic threshold enforcement, and lack of regulatory auditability).
- *Option B: Pure Rules-Based Regex Ingestion.* Rely solely on rigid keyword matching without natural language entity normalization. (Rejected due to high false-negative rates across varied broker and insured phrasing).

#### 3. Architectural Justification & Trade-Off Mitigation
Probabilistic AI was explicitly banned from making policy-validity or financial-authority decisions. The pipeline was decoupled into two sequential layers: a zero-LLM **Deterministic Pre-Validation Gate** (enforcing `CP-######` policy format, mandatory incident indicators, and minimum narrative completeness) followed by a **Guarded NLP Classifier** constrained strictly to pre-approved vocabulary paths. Any gate failure hard-stops automated ERP ingestion and routes to the Human Exception Queue with an explicit audit reason.

---

### ADR-002: ENFORCING A 5-TIER MUTUALLY EXCLUSIVE LOSS CLASSIFICATION TAXONOMY

#### 1. Context & Structural Friction
Historical claims records suffered from overlapping, inconsistent peril labels where identical physical events (e.g., pressurized pipe bursts vs. surface water flood ingress) were tagged inconsistently across regional handlers, distorting loss-ratio analytics and reinsurance bordereaux reporting.

#### 2. Evaluated Alternatives
- *Option A: Flat Two-Level Peril Dropdown.* Retain a simplified Domain + Peril lookup table with free-text notes for root cause. (Rejected: Preserves root-cause ambiguity and prevents automated downstream routing by asset or coverage impact).
- *Option B: Unsupervised Topic Clustering.* Allow ML clustering to dynamically group historical losses into emergent categories. (Rejected: Violates actuarial stability and breaks year-over-year portfolio comparability).

#### 3. Architectural Justification & Trade-Off Mitigation
Engineered a deterministic **5-Tier Controlled Vocabulary** (`Tier 1: Loss Domain` → `Tier 2: Peril / Event Category` → `Tier 3: Cause Mechanism` → `Tier 4: Asset / Coverage Impact` → `Tier 5: Deterministic Routing Code`). Validated across **2,557 historical claims** with **0% unallocated records**, guaranteeing 100% deterministic auditability and eliminating downstream reserve restatements caused by ambiguous peril coding.

---

### ADR-003: FOUR-TIER CONFIDENCE ROUTING & HUMAN-IN-THE-LOOP EXCEPTION ISOLATION

#### 1. Context & Structural Friction
Complex commercial property incidents frequently involve compounding perils (e.g., storm wind roof uplift combined with surface water flood ingress). Automatically committing multi-peril or low-confidence extractions into the core ERP ledger introduces silent coverage allocation errors that require costly manual reopening.

#### 2. Architectural Resolution
Implemented a deterministic **Confidence Policy Router** (`HIGH`, `MEDIUM`, `LOW`, `NONE / GATE FAIL`) paired with multi-peril conflict detection. Straight-through core ERP ingestion is permitted *only* when all deterministic gates pass, a single unambiguous taxonomy path matches, and confidence reaches **`>= 85%` (`HIGH`)**.

#### 3. Consequence Assessment
Ambiguous multi-peril narratives (such as simultaneous storm wind and flood signals) and low-confidence records (`< 85%`) are automatically intercepted and routed to the **Human Exception Review Queue** with full trigger provenance and audit rationale attached—eliminating silent classification drift while automating straight-through processing for clean, unambiguous claims.

---

### INTERACTIVE SANDBOX ARCHITECTURE & VERIFICATION MODULES

| Sandbox Module | Architectural Scope | Engineering Validation |
| :--- | :--- | :--- |
| **01 · BPMN Workflow** | As-Is Manual vs. To-Be Orchestrated Swimlanes | Models 5 enterprise swimlanes (`Customer / Broker`, `Intake & Deterministic Gate`, `AI Extraction & Classification Engine`, `Human Exception Queue`, `Core Policy / ERP System`) with live step-level rule and exception inspection. |
| **02 · Taxonomy Explorer** | 5-Tier Controlled Vocabulary Explorer | Filters across `2,557` validated record structures, loss domains, coverage impacts, and `T1`–`T5` deterministic routing codes with exact keyword rule triggers. |
| **03 · Live Triage Simulator** | Deterministic Gate + Guarded Classification Engine | Evaluates custom or sample narratives across 3 deterministic pre-validation gates, detects multi-peril ambiguity, computes confidence tiers, and logs routing audit rationales. |

