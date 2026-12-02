# KPI Methodology

> **Document status:** Methodology prepared — no measurement recorded.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 04, Task 06 (not Task 01)
> **Last updated:** 2026-12-02

## 1. Purpose

Define how SOC performance is measured in the lab and Capstone, with traceable
timestamps, explicit formulas and honest limitations.

## 2. Scope

KPI measurement applies to:

- Task 02 lab scenarios (TS-001 to TS-007).
- Task 04 detection validation, where a timing is meaningful.
- Task 06 Capstone scenario.

It does **not** apply to the Task 01 theoretical assessment, which produces no operational
telemetry.

## 3. Principles

1. Use recorded timestamps, not estimates.
2. Define the start and end of each measurement.
3. Report the sample size.
4. Separate detection, acknowledgement, containment and resolution.
5. Publish limitations with every result.
6. Never present a target or example as a measured value.
7. Keep raw timing records for audit.

## 4. Metrics

| Metric | Definition | Unit |
|---|---|---|
| MTTD | Mean time from first observable event to alert | Minutes |
| MTTA | Mean time from alert to analyst acknowledgement | Minutes |
| MTTR | Mean time from alert to resolution | Minutes |
| Detection Rate | Detected scenarios divided by executed scenarios | Percent |
| False Positive Rate | False-positive alerts divided by total alerts | Percent |
| Incident Escalation Rate | Escalated incidents divided by detected incidents | Percent |
| Detection Coverage | Validated techniques divided by techniques in scope | Percent |

Detailed definitions: [`metrics-definition.md`](metrics-definition.md).
Formulas: [`formulas.md`](formulas.md).
Measurement procedure: [`measurement-methodology.md`](measurement-methodology.md).

## 5. Data sources

| Data | Source | Requirement |
|---|---|---|
| Event start | Test execution log | UTC timestamp |
| First event | SIEM raw event `_time` | UTC timestamp |
| Alert time | SIEM alert metadata | UTC timestamp |
| Acknowledgement | Analyst note or ticket | UTC timestamp |
| Containment | Response log | UTC timestamp |
| Resolution | Analyst note or ticket | UTC timestamp |
| False positives | Triage records | Count and classification |
| Escalations | Incident records | Count |
| Coverage | Detection validation records | Technique list |

## 6. Baseline

A baseline records normal activity before tests. It supports threshold tuning and
interpretation. See [`baseline/`](baseline/README.md).

## 7. Results

Only validated measurements belong in [`results/`](results/README.md). Each result must
reference:

- The test or investigation ID.
- The evidence IDs.
- The raw timing sheet.
- The calculation.
- The sample size.
- The limitations.

## 8. Interpretation

- A single test is not a stable average.
- Lab results do not generalize to production.
- Fast response to a known benign test is not equivalent to real incident performance.
- Detection Rate depends on the scenario set.
- False Positive Rate depends on the alert population and observation period.
- Coverage depends on the defined technique scope.

## 9. Current state

No measurement has been performed. All templates and registers are blank.
