# Capstone Detection Plan

> **Document status:** Plan — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Objective

Deploy and validate the detections required by the Capstone scenario, and demonstrate
cross-source correlation.

## 2. Detection deployment checklist

| Step | Activity | Output | Status |
|---|---|---|---|
| 1 | Confirm index and sourcetype | Field validation note | Not started |
| 2 | Run each SPL manually | Query result | Not started |
| 3 | Save searches with names | Saved search list | Not started |
| 4 | Configure schedules and thresholds | Alert configuration | Not started |
| 5 | Configure severity and throttling | Alert settings | Not started |
| 6 | Execute scenario phase | Test record | Not started |
| 7 | Confirm alert and context | Alert evidence | Not started |
| 8 | Test benign control activity | False-positive note | Not started |
| 9 | Tune if required | Tuning log | Not started |
| 10 | Re-test | Validation record | Not started |

## 3. Detection schedule

| Detection | Schedule | Window | Threshold | Severity |
|---|---|---|---|---|
| DET-001 | `<record>` | `<record>` | `<record>` | `<record>` |
| DET-002 | `<record>` | `<record>` | `<record>` | `<record>` |
| DET-003 | `<record>` | `<record>` | `<record>` | `<record>` |
| DET-004 | `<record>` | `<record>` | `<record>` | `<record>` |
| DET-005 | `<record>` | `<record>` | `<record>` | `<record>` |
| DET-006 | `<record>` | `<record>` | `<record>` | `<record>` |
| DET-007 | `<record>` | `<record>` | `<record>` | `<record>` |

These values are to be set during implementation, not assumed now.

## 4. Correlation validation

| Test | Expected | Observed | Evidence |
|---|---|---|---|
| Auth failure + success | Both stages visible for the host | `<record>` | `<record>` |
| Execution + network | Process and connection linked | `<record>` | `<record>` |
| File burst + network | File and connection linked | `<record>` | `<record>` |
| Multi-source timeline | At least three sources | `<record>` | `<record>` |

## 5. False-positive controls

| Detection | Benign control activity | Expected result | Observed |
|---|---|---|---|
| DET-001 | One mistyped password | No alert | `<record>` |
| DET-002 | Single account reset | No spraying alert | `<record>` |
| DET-003 | Signed admin script | No alert or documented exception | `<record>` |
| DET-004 | Approved software deployment | Documented exception | `<record>` |
| DET-005 | Approved account creation | No alert or ticket correlation | `<record>` |
| DET-006 | Approved management connection | Documented exception | `<record>` |
| DET-007 | Installer creating many files | Documented exception | `<record>` |

## 6. Tuning log

| Date | Detection | Change | Reason | Re-tested | Result |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

No tuning performed.

## 7. Evidence

- Saved search configuration.
- Alert result.
- Correlation search result.
- False-positive control result.
- Tuning record.
- KPI timings.

## 8. Current state

No detection has been deployed or validated for the Capstone.
