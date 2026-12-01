# GxP Batch Manufacturing Data Pipeline

<div align="center">

[![CI](https://github.com/alianisreyesr/gxp-batch-data-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/alianisreyesr/gxp-batch-data-pipeline/actions/workflows/ci.yml)
[![CodeQL](https://github.com/alianisreyesr/gxp-batch-data-pipeline/actions/workflows/codeql.yml/badge.svg)](https://github.com/alianisreyesr/gxp-batch-data-pipeline/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/badge/Release-v1.0.0-2E7D32?style=flat)](https://github.com/alianisreyesr/gxp-batch-data-pipeline/releases/tag/v1.0.0)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-059669?style=flat&logo=githubpages&logoColor=white)](https://alianisreyesr.github.io/gxp-batch-data-pipeline/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![DuckDB](https://img.shields.io/badge/DuckDB-analytical%20warehouse-FFF000?style=flat&logo=duckdb&logoColor=black)](https://duckdb.org/)
[![dbt](https://img.shields.io/badge/dbt-data%20transformations-FF694B?style=flat&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)

**GxP · Batch Data Pipeline · DuckDB · dbt · ALCOA+**

*Pharmaceutical batch telemetry pipeline with SQL quality gates, OOS evidence and dbt tests — synthetic data only.*

[**Live Demo**](https://alianisreyesr.github.io/gxp-batch-data-pipeline/) · [Preview](#portfolio-preview) · [Run evidence](#run-evidence) · [Evidence verification](#evidence-verification) · [One-command pipeline](#one-command-pipeline) · [Case study](docs/CASE_STUDY.md) · [Data contract](docs/DATA_CONTRACT.md) · [Security](SECURITY.md)

</div>

---

> **Portfolio safety boundary:** all records, telemetry, identifiers, thresholds, and scenarios in this repository are fictional and synthetically generated. This is educational portfolio software, not validated GxP software, and it must not be used for manufacturing, release, quality, or patient-safety decisions.

## Portfolio preview

![GxP Batch Data Pipeline interactive ALCOA+ quality gates and OOS evidence explorer](docs/assets/pipeline-overview.png)

Explore the [**interactive quality-gate & OOS evidence preview**](https://alianisreyesr.github.io/gxp-batch-data-pipeline/) generated from `artifacts/run_manifest.json` and `artifacts/oos_evidence.json`.

## What this implements

A traceable batch-data pipeline that produces durable run evidence from deterministic synthetic process telemetry:

```mermaid
flowchart TD
    A[Synthetic telemetry] --> B[Python schema and quality gates]
    B -->|Accepted| C[(DuckDB raw batch telemetry)]
    B -->|Rejected| D[Quarantine with explicit reasons]
    C --> E[Explainable OOS evaluation]
    E --> F[OOS evidence JSON]
    F --> J[Batch-quality review summary]
    E --> G[Run manifest with source SHA-256]
    C --> H[dbt staging and quality mart]
    H --> I[dbt data tests]
```

The implementation intentionally favors traceability and executable evidence over platform complexity.

## Verified CI evidence

The CI workflow gates on the following (counts from the latest local run of the same commands):

- **37 Python tests passed**
- **88% Python statement coverage** with an **85% CI gate**
- **96 synthetic telemetry rows generated**
- **96 accepted / 0 rejected** for the deterministic default dataset
- **2 explainable OOS flags**: one `CPP-TEMP-001` and one `CQA-ASSAY-001`
- **2 dbt models + 8 dbt data tests**, all successful
- Machine-readable run manifest with source SHA-256, deterministic run ID, configuration, counts, OOS summary, artifact paths, and safety boundary

For the verified default run, the source CSV SHA-256 was:

```text
b84c6c743b86d018c9ce02d2648049924fee7e607d0f29906c5408d77416cb03
```

and the deterministic run ID was:

```text
run-b84c6c743b86d018
```

## Run evidence preview

This pipeline has no UI — its evidence is a reproducible CLI run rather than a screenshot. A default run against the deterministic seed produces:

```text
$ python -m src.pipeline --seed 42
[generate]  96 synthetic telemetry rows written
[validate]  96 accepted / 0 rejected
[load]      96 rows loaded into warehouse/batch.duckdb
[oos]       2 flags: CPP-TEMP-001, CQA-ASSAY-001
[manifest]  run-b84c6c743b86d018 written to artifacts/run_manifest.json

$ python -m src.verify_evidence
[verify]    manifest present, source SHA-256 matches, OOS count matches
[verify]    run-b84c6c743b86d018 — OK

$ dbt build --project-dir dbt_project --profiles-dir dbt_project
Completed successfully
Done. PASS=10 WARN=0 ERROR=0 SKIP=0 TOTAL=10
```

The `run_manifest.json` and `oos_evidence.json` artifacts referenced above are generated locally and are not committed to the repository (see [Run evidence](#run-evidence)); the values shown here are from a verified CI run.

## One-command pipeline

After installing dependencies, the canonical execution path is:

```bash
python -m src.pipeline --seed 42
```

This command generates the synthetic source data, validates and quarantines records, loads accepted telemetry into DuckDB, evaluates OOS rules, persists OOS evidence, and writes the run manifest.

To run the analytical transformation layer afterward:

```bash
dbt build --project-dir dbt_project --profiles-dir dbt_project
```

## Evidence verification

After the pipeline generates its local runtime artifacts, verify that the manifest, source hash, evidence files, and OOS count agree:

```bash
python -m src.verify_evidence
```

The verifier exits non-zero if an expected evidence artifact is missing, a referenced path leaves the selected run root, the source CSV no longer matches the manifest SHA-256, the deterministic run ID is inconsistent, or the OOS evidence count differs from the manifest. It verifies evidence integrity; it does not represent a regulated review, release decision, or validation record.


## Run evidence

The pipeline writes runtime evidence under ignored local paths:

```mermaid
flowchart TB
  R["Pipeline run"]
  R --> A["data/synthetic/batch_telemetry.csv"]
  A --> AA["SHA-256 recorded in manifest"]
  R --> B["data/rejected/rejected_rows.csv"]
  B --> BB["Quarantined rows and explicit reasons"]
  R --> C["warehouse/batch.duckdb"]
  C --> CC["Accepted telemetry and dbt models"]
  R --> D["artifacts/oos_evidence.json"]
  D --> DD["Structured OOS flags"]
  R --> Q["artifacts/quality_review_summary.json"]
  Q --> QQ["Batch, phase, rule, and review-queue summary"]
  R --> E["artifacts/run_manifest.json"]
  E --> EE["Configuration, source hash, counts, OOS summary, artifact paths, and safety boundary"]
```

The run ID is derived from the source CSV hash. The repository does **not** claim the DuckDB file itself is cryptographically reproducible.

## Implemented controls

- Deterministic synthetic telemetry generation with seed support
- Required-field, type, UTC timestamp, duplicate-key, monotonicity, and plausible-range validation
- Explicit quarantine of rejected records with machine-readable reasons
- DuckDB persistence for accepted telemetry
- Rule-based OOS flags with rule ID, observed value, expected range, batch, phase, and timestamp
- Structured OOS JSON evidence
- Machine-readable quality-review summary grouped by batch, phase, and rule
- Source CSV SHA-256 evidence and deterministic run ID
- Versioned run-manifest schema
- dbt staging and batch-quality mart models
- 37-test Python suite with measured statement coverage
- GitHub Actions gate using least-privilege `contents: read` permissions
- Deterministic manifest assertions followed by `dbt build`

## Quality gate vs. OOS rule

The quality gate decides whether a record is structurally trustworthy enough to enter the analytical pipeline. OOS rules are narrower process-review rules. A record can therefore be **valid telemetry but still OOS**, keeping data-integrity validation separate from quality interpretation.

Examples:

```mermaid
flowchart LR
  A["Invalid timestamp"] --> Q["Quarantine"]
  B["Missing pH"] --> Q
  C["999 °C"] --> Q
  D["39.2 °C"] --> T["Accepted telemetry"]
  D --> O1["CPP-TEMP-001 OOS flag"]
  E["87.5% assay"] --> T
  E --> O2["CQA-ASSAY-001 OOS flag"]
```

## Synthetic schema

| Field | Meaning |
|---|---|
| `batch_id` | Fictional batch identifier |
| `timestamp_utc` | Explicit UTC telemetry timestamp |
| `phase` | Synthetic process phase |
| `bioreactor_id` | Fictional equipment identifier |
| `temperature_c` | Synthetic process temperature |
| `ph` | Synthetic pH value |
| `dissolved_oxygen_pct` | Synthetic dissolved oxygen percentage |
| `agitation_rpm` | Synthetic agitation rate |
| `assay_pct` | Synthetic assay/CQA result |

## Repository structure

```mermaid
flowchart TB
  R["gxp-batch-data-pipeline"]
  R --> S["src — generation, quality gates, ingestion, OOS rules, and orchestration"]
  R --> T["tests — pytest verification"]
  R --> D["data — generated synthetic and rejected records"]
  R --> W["warehouse — local DuckDB runtime database"]
  R --> A["artifacts — generated manifest and OOS evidence"]
  R --> B["dbt_project — sources, staging, mart, and tests"]
  R --> G[".github/workflows/ci.yml — automated quality gate"]
```

## Scope & production path

This portfolio artifact demonstrates one concise engineering story:

**synthetic telemetry → explicit data-quality decisions → traceable source evidence → reproducible analytical run metadata → tested transformations → explainable quality signals**.

A production implementation would additionally require authentication, electronic signatures, governed deployment, validated infrastructure, formal CSV deliverables, and production data connectors — each a well-defined engineering problem, not a gap in this prototype's intent.

---

## Portfolio Ecosystem

| Project | Domain Focus | Status |
|---|---|---|
| **[Quality Deviation Risk Monitor](https://github.com/alianisreyesr/quality-deviation-risk-monitor)** | Deviation prioritization & explainable risk scoring | ✅ Active |
| **[CSV Evidence Tracker](https://github.com/alianisreyesr/csv-evidence-tracker)** | Requirements traceability, IQ/OQ/PQ test execution, audit trail | ✅ Active |
| **[GxP Change Control](https://github.com/alianisreyesr/gxp-change-control)** | Controlled change lifecycle & approvals | ✅ Active |
| **[Data Integrity Case File](https://github.com/alianisreyesr/data-integrity-case-file)** | ALCOA+ investigation, CAPA readiness, local AI triage | ✅ Active |
| **[CSA Assurance Planner](https://github.com/alianisreyesr/csa-assurance-planner)** | Risk-based software assurance planning, FDA CSA alignment | ✅ Active |
| **[AI Security Analyst](https://github.com/alianisreyesr/ai-security-analyst)** | Deterministic log detection, MITRE ATT&CK mapping, bounded AI summaries | ✅ Active |
| **[Service Operations Command Center](https://github.com/alianisreyesr/service-operations-command-center)** | Incident intake, SLA targets, controlled transitions, audit events | ✅ Active |
| **[Retail Operations Data Platform](https://github.com/alianisreyesr/retail-operations-data-platform)** | DuckDB analytics pipeline with tested quality gates | ✅ Active |
| **[AI Document Intelligence Evaluator](https://github.com/alianisreyesr/ai-document-intelligence-evaluator)** | RAG and AI evaluation: citations, recall@k, groundedness | ✅ Active |

---

<div align="center">

**Built by [Alianis Reyes Reyes](https://www.linkedin.com/in/alianis-reyes-reyes/)**

Information Systems @ UPRM

*Traceability is not a feature — it's the foundation.*

</div>
