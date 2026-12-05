# ENTERPRISE FLEET & INDUSTRIAL ASSET WARRANTY TRIAGE ENGINE
## DECISION INTELLIGENCE ARCHITECTURE & HUMAN-IN-THE-LOOP GOVERNANCE
- **Status:** Operational / Backend-Independent Reference Architecture
- **Architect:** Angelique Greyling (Principal Systems Solutions Architect)
- **Environment:** 3NF Relational Store, Typed Service Adapters & Provenance-Governed UI

---

### PIPELINE ENGINE EXECUTION FLOW

```text
[STAGE 1: INTAKE] ──► Normalized 3NF Relational Entities & Typed Service Contracts
         │
[STAGE 2: PROVENANCE] ──► Runtime Data Classification (CAT A / CAT B / CAT C / Data Gap)
         │
[STAGE 3: COHORT MATCH] ──► Hard Structured Pre-Filters + Historical Similarity Scoring
         │
[STAGE 4: ACTION GATE] ──► Mandatory Human Sign-Off Lock & Immutable UTC Audit Trail
```

---

### ARCHITECTURAL GOVERNANCE & BUSINESS CONTROLS

* **Decoupled Service-Adapter Boundary:** Isolates front-end analytics behind strongly typed TypeScript interfaces so cloud backends (GCP, PostgreSQL, BigQuery) can be swapped in without rewriting UI components.
* **Constrained AI Copilot Guardrail:** Restricts LLM functionality strictly to plain-English executive summarization grounded in verified figures—never generating financial reserves or autonomous approvals.
* **Human-in-the-Loop Action Locks:** Enforces explicit reviewer assignment and blocks unvalidated (`NOT VALIDATED - DATA GAP`) claims from automated financial posting, recording every sign-off in an immutable UTC audit log.
* **Expected Operational Outcome:** Eliminates manual spreadsheet triage bottlenecks across high-value warranty claims while guaranteeing audit-ready governance and deterministic financial exposure modeling.

---

### INTERACTIVE SANDBOX & SOURCE IMPLEMENTATION

* **Interactive Sandbox Prototype:** [Launch Live Fleet Warranty Triage Sandbox](https://angeliquegreyling-data-architect.github.io/portfolio/fleet-warranty-triage-sandbox.html)
* **Source Code Implementation:** [Review Pure HTML5/JavaScript Technical Script Logic](fleet-warranty-triage-sandbox.html)
  
***

