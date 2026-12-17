# ARCHITECTURE DECISION RECORD: TELEMETRY NORMALIZATION & KPI INTEGRITY
## GLOBAL EMPLOYEE WELLBEING & CLINICAL ASSISTANCE PLATFORM
- **Status:** Approved / Production Semantic Architecture
- **Architect:** Angelique Greyling (Principal Solutions Engineer)
- **Scoping Context:** Multi-Country Clinical & Engagement Telemetry (12,480+ Service Sessions Profiled)

---

### SYSTEM CONTEXT & SEMANTIC PIPELINE TOPOLOGY

```text
 [REGIONAL EXTRACTS: EMEA / NA / APAC / LATAM] ──► (Heterogeneous CSV, XLSX & JSON Feeds)
                       │
                       ▼
 [POWER QUERY NORMALIZATION LAYER] ──► • Delimiter, Locale & Date Canonicalization
                                        • Unmerged Headers & Numeric Likert Coercion
                                        • Unified Star Schema (FactSessions + DimRegion)
                       │
                       ▼
 [FORENSIC PRE/POST AUDIT GATE] ──(Missing POST_TS / POST_SCORE: 85.9% Gap)──► [CAPTURE GAP KPI]
                       │ (Validated Paired PRE + POST Cohort: 14.1%)
                       ▼
 [DENOMINATOR-CORRECTED DAX ENGINE] ──► • Paired-Cohort Improvement Ratio (54.8%)
                                         • Chronology Validation (POST >= PRE)
                                         • Hard Ceiling Guardrail: MIN(100%, Ratio)
```

---

### ADR-001: DENOMINATOR-CORRECTED DAX SEMANTICS OVER UNFILTERED SESSION COUNTS

#### 1. Context & Structural Friction
Executive dashboards across a global employee wellbeing platform displayed a headline **98.4% session engagement rate** alongside an alarmingly low **7.7% clinical improvement rate**. Forensic profiling across **12,480 closed sessions** revealed that legacy DAX measures divided clinically improved cases by *all* closed sessions—treating the **85.9% of cases lacking recorded POST-assessment scores** as clinical failures rather than unmeasured completions.

#### 2. Evaluated Alternatives
- *Option A: Impute Missing POST Scores via Regional Averages.* Backfill missing `POST_SCORE` fields using regional mean improvement curves. (Rejected: Violates clinical auditability and fabricates patient outcome records).
- *Option B: Retain Legacy Ratio with Footnote Disclaimers.* Keep the 7.7% headline KPI and add dashboard footnotes explaining missing survey data. (Rejected: Executive stakeholders and enterprise client account teams repeatedly misinterpreted the headline figure as clinical underperformance).

#### 3. Architectural Justification & Trade-Off Mitigation
Unfiltered denominator ratios were decommissioned. The DAX semantic layer was re-engineered to enforce a strict **Paired-Assessment Cohort Filter** (`NOT ISBLANK(PRE_SCORE) && NOT ISBLANK(POST_SCORE)`), isolating true clinical efficacy (**54.8%** across validated paired cohorts) while elevating the upstream capture gap into a dedicated, first-class operational metric: **Post-Assessment Completion Rate (`14.1%`)**.

---

### ADR-002: POWER QUERY REGIONAL EXTRACT NORMALIZATION & STAR-SCHEMA CONSOLIDATION

#### 1. Context & Structural Friction
Regional clinical operations exported engagement telemetry in incompatible schemas: EMEA generated semicolon-delimited CSVs with `DD/MM/YYYY` timestamps, APAC exported multi-row merged XLSX workbooks, North America emitted nested JSON arrays with duplicate session UUIDs, and LATAM encoded clinical scores as text strings (`"4 - Good"`). Direct ingestion caused silent type coercion failures and cross-region double counting.

#### 2. Evaluated Alternatives
- *Option A: Maintain Separate Regional Power BI Datasets.* Build four region-specific semantic models with manual executive roll-up spreadsheets. (Rejected: High maintenance overhead, inconsistent KPI definitions across regions, and manual consolidation latency).

#### 3. Architectural Justification & Trade-Off Mitigation
Implemented a unified **Power Query Normalization & Star-Schema Pipeline** that canonicalizes regional date formats, flattens merged workbook headers, deduplicates composite session keys, coerces text-encoded Likert strings into validated integers, and loads into a clean relational star schema (`FactSessions`, `DimRegion`, `DimAssessmentStatus`) with **100% referential integrity**.

---

### ADR-003: DETERMINISTIC PERCENTAGE CEILING GUARDRAILS (`MIN(100%)`) & CHRONOLOGY GATES

#### 1. Context & Structural Friction
In small regional cohorts or late-synced manual uploads, out-of-order timestamps (`POST_TS < PRE_TS`) and duplicate reassessment rows occasionally pushed raw percentage-change formulas above **100%**, undermining stakeholder trust during executive reviews.

#### 2. Architectural Resolution
Embedded two deterministic boundary checks inside the semantic calculation engine: a **Timestamp Chronology Gate** (`POST_TS >= PRE_TS`) that quarantines out-of-sequence records, and a hard **Ceiling Guardrail** (`MIN(1.0, DIVIDE(...))`) preventing mathematical ratio overflow on edge-case cohorts.

#### 3. Consequence Assessment
Executive clinical KPIs remain bounded, mathematically defensible, and auditable across every regional slice, while quarantined chronology anomalies are surfaced cleanly for regional data stewards to remediate at the source.

---

### INTERACTIVE SANDBOX ARCHITECTURE & VERIFICATION MODULES

| Sandbox Module | Architectural Scope | Engineering Validation |
| :--- | :--- | :--- |
| **01 · Denominator Audit & KPI Comparison** | Legacy Flawed vs. Corrected Semantic Layer | Contrasts the `7.7%` unfiltered rate against the `54.8%` paired-cohort rate across `12,480` sessions and isolates regional POST capture gaps (`EMEA`, `North America`, `APAC`, `LATAM`). |
| **02 · Star-Schema & Extract Normalizer** | Power Query Regional Schema Mapping Matrix | Searchable catalog of regional ingestion rules (`EMEA CSV`, `APAC XLSX`, `North America JSON`, `LATAM Likert`) and deterministic boundary guards. |
| **03 · Live DAX Integrity Simulator** | Interactive Cohort & Guardrail Engine | Tests four operational scenarios (including the `85.9%` global gap and `> 100%` ceiling edge case) against chronology, paired-threshold, and cap guardrails. |
