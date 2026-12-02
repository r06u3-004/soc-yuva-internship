# Capstone Investigations

> **Document status:** Template prepared — no Capstone investigation performed.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Purpose

Document the Capstone investigation using the Task 05 standard, with additional
attention to cross-source correlation and the end-to-end scenario.

## 2. Investigation requirements

The Capstone investigation must include:

- Scenario reference and scope.
- Alert and log evidence.
- Cross-source timeline.
- IOCs and their assessment.
- Severity and impact.
- Response actions.
- Lessons learned.
- KPI timings.
- Evidence register.

## 3. Workflow

```text
Alert -> Validate -> Correlate -> Timeline -> Scope -> IOCs -> Severity
      -> Response -> Recovery -> KPI -> Report -> Lessons
```

## 4. Cross-source correlation

| Source | Contribution | Evidence |
|---|---|---|
| Windows Security | Authentication, account and privilege events | `<record>` |
| Sysmon | Process, file and network events | `<record>` |
| PowerShell | Script block content | `<record>` |
| Suricata | Network alerts and flows | `<record>` |
| Splunk internal | Ingestion and timing | `<record>` |

## 5. Timeline

| Time (UTC) | Source | Event | Phase | Evidence |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<record>` |

## 6. Findings

| # | Finding | Sources | Confidence | Impact |
|---|---|---|---|---|
| 1 | `<record>` | `<record>` | `<record>` | `<record>` |

## 7. Severity and impact

| Factor | Assessment |
|---|---|
| Scope | `<record>` |
| Data | `<record>` |
| Privilege | `<record>` |
| Business impact | `<record>` |
| Overall severity | `<record>` |

## 8. Response

| Action | Time (UTC) | Result | Evidence |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

## 9. KPI

| Metric | Value | Timestamps used |
|---|---|---|
| MTTD | `<record>` | `<record>` |
| MTTA | `<record>` | `<record>` |
| MTTR | `<record>` | `<record>` |

## 10. Lessons learned

| Lesson | Improvement | Owner | Status |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | Open |

## 11. Report

Store the completed investigation in this directory and the final Word report in
[`../../reports/task-06/`](../../reports/task-06/README.md).

## 12. Template

Use [`capstone-investigation-template.md`](capstone-investigation-template.md).

## 13. Current state

No Capstone investigation has been performed.
