# KPI Results

> **Document status:** No results recorded.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 04, Task 06
> **Last updated:** 2026-12-02

## 1. Purpose

Store validated KPI measurements. A value may be added only when the raw timestamps,
evidence and calculation are available.

## 2. Files

| File | Purpose | Status |
|---|---|---|
| [`results-register.md`](results-register.md) | Summary of measured values | Blank |
| [`kpi-summary.md`](../templates/kpi-summary.md) | Consolidated summary for reporting | Template |
| `TS-00X-kpi.md` | Per-scenario calculation | Not created |

## 3. Entry requirements

Before recording a value:

- [ ] The scenario was executed.
- [ ] Timestamps were recorded in UTC.
- [ ] Raw events and alert timestamps are linked.
- [ ] The formula and convention are stated.
- [ ] The sample size is stated.
- [ ] Missing data is reported.
- [ ] Evidence IDs are recorded.
- [ ] A reviewer checked the calculation.

## 4. Result table

| Metric | Value | Unit | N | Scope | Evidence | Status |
|---|---|---|---|---|---|---|
| MTTD | `<record>` | minutes | `<record>` | `<record>` | `<record>` | Not measured |
| MTTA | `<record>` | minutes | `<record>` | `<record>` | `<record>` | Not measured |
| MTTR | `<record>` | minutes | `<record>` | `<record>` | `<record>` | Not measured |
| Detection Rate | `<record>` | percent | `<record>` | TS-001 to TS-007 | `<record>` | Not measured |
| False Positive Rate | `<record>` | percent | `<record>` | `<record>` | `<record>` | Not measured |
| Incident Escalation Rate | `<record>` | percent | `<record>` | `<record>` | `<record>` | Not measured |
| Detection Coverage | `<record>` | percent | `<record>` | 7 techniques | `<record>` | Not measured |

## 5. Current state

No measurement has been recorded. The table contains placeholders only.

## 6. Related

- Definitions: [`../metrics-definition.md`](../metrics-definition.md).
- Formulas: [`../formulas.md`](../formulas.md).
- Methodology: [`../measurement-methodology.md`](../measurement-methodology.md).
- Templates: [`../templates/`](../templates/README.md).
