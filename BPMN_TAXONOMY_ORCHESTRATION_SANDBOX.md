# System 09: Workflow Orchestration & Deterministic Taxonomy Sandbox

**Live Interactive Prototype:** [Launch BPMN & Taxonomy Orchestration Sandbox]([https://github.io](https://angeliquegreyling-data-architect.github.io/portfolio/bpmn-taxonomy-orchestration-sandbox))

---

## 1. Architectural Purpose & Problem Statement
In high-volume commercial property claims and enterprise operational intake, organizations frequently struggle with two compounding bottlenecks:
1. **Manual Intake & Rekeying Friction:** Unstructured loss notifications (emails, PDFs, broker bordereaux) require manual policy lookups, repetitive validation checks, and subjective free-text peril coding—creating multi-day SLA delays and upstream data omissions (such as missing catastrophe event codes).
2. **Unconstrained AI Hallucination Risk:** Deploying raw Large Language Models (LLMs) directly into core ERP/claims ingestion without deterministic guardrails risks invalid policy routing, invented classification labels, and untraceable decisions.

**System 09** demonstrates a hybrid **Deterministic + Guarded AI Orchestration Architecture** that enforces strict rule gates *before* probabilistic extraction and constrains classification outputs strictly to a **5-tier mutually exclusive controlled vocabulary**.

---

## 2. Core Architectural Pillars

### A. As-Is vs. To-Be BPMN 2.0 Swimlane Orchestration
Models the end-to-end operational transformation across five enterprise swimlanes (`Customer / Broker`, `Intake & Deterministic Gate`, `AI Extraction & Classification Engine`, `Human Exception Queue`, and `Core Policy / ERP System`):
- **As-Is Manual Process (48h+ SLA):** Relies on manual rekeying across disconnected screens, subjective peril dropdowns, and delayed batch ERP posting.
- **To-Be Orchestrated Process (< 10s Straight-Through SLA):** Separates deterministic validation rules from guarded NLP entity extraction, routing clean records straight to core ledger ingestion while isolating ambiguous or out-of-policy records into a specialist exception workbench.
### B. 5-Tier Mutually Exclusive Loss Classification Taxonomy
Replaces overlapping, free-text incident labels with a deterministic 5-tier controlled hierarchy validated across **2,557 historical records** with **0% unallocated leakage**:
- **Tier 1:** Loss Domain (`Property Damage`, `Equipment Damage`, `Business Interruption`, `Third-Party Liability`)
- **Tier 2:** Peril / Event Category (`Water / Escape of Water`, `Weather / Storm Wind`, `Weather / Flood`, `Fire / Electrical Fault`, `Machinery Breakdown`, etc.)
- **Tier 3:** Cause Mechanism (`Pressurized pipe burst`, `Wind uplift or impact`, `Electrical short circuit`, etc.)
- **Tier 4:** Asset / Coverage Impact (`Building fabric`, `Roof and external envelope`, `Plant and machinery`, `Operations`, etc.)
- **Tier 5:** Deterministic Routing Code (`PROP-WAT-PIPE-001`, `PROP-WTH-WIND-010`, `EQP-MECH-BRG-030`, etc.)

### C. Deterministic Pre-Validation Gates & Confidence Routing
Every incoming narrative passes through three hard deterministic rule gates before classification confidence is evaluated:
1. **Policy Format Gate:** Validates canonical policy identifier syntax (`CP-######`).
2. **Mandatory Field Gate:** Verifies presence of an actionable incident indicator and structured context.
3. **Narrative Completeness Gate:** Enforces minimum descriptive threshold (`>= 35` characters) before NLP scoring.

Records passing all deterministic gates are scored and routed across four confidence tiers:
- **HIGH (`>= 85%`) + Single Unambiguous Peril:** Approved for **Straight-Through Core ERP Ingestion** with an immutable audit trail.
- **MEDIUM (`65% - 84%`) or Multi-Peril Signal (e.g., Storm Wind + Flood):** Flagged for **Human Exception Review** to prevent premature peril misallocation.
- **LOW (`< 65%`) or `NONE / GATE FAIL`:** Blocked from automated ERP posting and routed directly to the specialist queue with explicit audit rationale.
---

## 3. Interactive Sandbox Capabilities

| Tab Module | Functional Scope | Architectural Demonstration |
| :--- | :--- | :--- |
| **01 · BPMN Workflow** | Interactive As-Is vs. To-Be Swimlane Explorer | Compare manual bottlenecks against deterministic-gated orchestration and inspect step owners, control types, rules, and failure routing. |
| **02 · Taxonomy Explorer** | Searchable 5-Tier Controlled Vocabulary | Filter across Loss Domains, Coverage Impacts, and deterministic routing codes (`T1`–`T5`) with exact keyword rule triggers. |
| **03 · Live Triage Simulator** | Real-Time Deterministic Gate & NLP Engine | Test four built-in scenarios (or custom incident narratives) to observe pass/fail rule gates, confidence scoring, and straight-through vs. exception routing. |

---

## 4. Technical Implementation & Governance Alignment
- **Zero-Dependency Client Execution:** Engineered as a self-contained, vendor-neutral HTML5/CSS3/JavaScript architectural sandbox (`bpmn-taxonomy-orchestration-sandbox.html`) for instant stakeholder walkthroughs without external API exposure.
- **Auditability & Traceability:** Every simulated routing decision outputs the exact gate pass/fail state, matched rule triggers, assigned 5-tier taxonomy path, confidence score, and human-readable audit rationale.
