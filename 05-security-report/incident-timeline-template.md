# Incident Timeline Template

> **Document status:** Template — complete only with sourced or observed timestamps.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## 1. Purpose

Provide a standard timeline for investigations and reports. The timeline supports scope
analysis, severity assessment and KPI calculation.

## 2. Conventions

- Use UTC in ISO 8601 format: `YYYY-MM-DDThh:mm:ssZ`.
- Record the source of each timestamp.
- Distinguish event time from detection and indexing time.
- Mark uncertain times as approximate.
- Do not infer precision from vague sources.
- Keep event numbering stable across the report.

## 3. Timeline table

| # | Time (UTC) | Phase | Event | Host or account | Source | Confidence | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | `<record>` | `<initial access>` | `<record>` | `<record>` | `<record>` | `<confirmed/reported/inferred>` | `<EV-...>` |
| 2 | `<record>` | `<execution>` | `<record>` | `<record>` | `<record>` | `<...>` | `<...>` |
| 3 | `<record>` | `<detection>` | `<record>` | `<record>` | `<record>` | `<...>` | `<...>` |
| 4 | `<record>` | `<containment>` | `<record>` | `<record>` | `<record>` | `<...>` | `<...>` |
| 5 | `<record>` | `<recovery>` | `<record>` | `<record>` | `<record>` | `<...>` | `<...>` |

## 4. Milestones

| Milestone | Definition | Time (UTC) | Source |
|---|---|---|---|
| `t_start` | Start of the activity or test | `<record>` | `<record>` |
| `t_first_event` | First relevant event in telemetry | `<record>` | `<record>` |
| `t_alert` | Alert generated | `<record>` | `<record>` |
| `t_ack` | Analyst acknowledgement | `<record>` | `<record>` |
| `t_contain` | Containment started | `<record>` | `<record>` |
| `t_resolve` | Incident closed or resolved | `<record>` | `<record>` |

These milestones feed the KPI methodology in
[`../kpi/metrics-definition.md`](../kpi/metrics-definition.md).

## 5. Dwell time and response time

| Metric | Calculation | Value |
|---|---|---|
| Time to detect | `t_alert - t_first_event` | `<record>` |
| Time to acknowledge | `t_ack - t_alert` | `<record>` |
| Time to contain | `t_contain - t_alert` | `<record>` |
| Time to resolve | `t_resolve - t_alert` | `<record>` |
| Total duration | `t_resolve - t_start` | `<record>` |

If timestamps are missing, mark the metric as not calculable. Do not estimate silently.

## 6. Phase summary

| Phase | Start (UTC) | End (UTC) | Key event | Evidence |
|---|---|---|---|---|
| Initial Access | `<record>` | `<record>` | `<record>` | `<record>` |
| Execution | `<record>` | `<record>` | `<record>` | `<record>` |
| Persistence | `<record>` | `<record>` | `<record>` | `<record>` |
| Privilege Escalation | `<record>` | `<record>` | `<record>` | `<record>` |
| Defense Evasion | `<record>` | `<record>` | `<record>` | `<record>` |
| Credential Access | `<record>` | `<record>` | `<record>` | `<record>` |
| Discovery | `<record>` | `<record>` | `<record>` | `<record>` |
| Lateral Movement | `<record>` | `<record>` | `<record>` | `<record>` |
| Collection | `<record>` | `<record>` | `<record>` | `<record>` |
| Command and Control | `<record>` | `<record>` | `<record>` | `<record>` |
| Exfiltration | `<record>` | `<record>` | `<record>` | `<record>` |
| Impact | `<record>` | `<record>` | `<record>` | `<record>` |
| Detection | `<record>` | `<record>` | `<record>` | `<record>` |
| Containment | `<record>` | `<record>` | `<record>` | `<record>` |
| Recovery | `<record>` | `<record>` | `<record>` | `<record>` |

Remove phases that do not apply or mark them "not observed".

## 7. Visualization

```mermaid
timeline
    title Incident timeline (UTC)
    <date> : First event
           : Execution
           : Detection
           : Acknowledgement
           : Containment
           : Recovery
```

## 8. Negative findings

Record what was checked and not found:

| Check | Time (UTC) | Result | Evidence |
|---|---|---|---|
| `<check>` | `<record>` | `<not observed>` | `<record>` |

Negative findings help bound scope and support conclusions.

## 9. Timeline quality checklist

- [ ] All timestamps use UTC.
- [ ] Each event has a source.
- [ ] Confirmed and inferred events are distinguished.
- [ ] Detection time is separate from event time.
- [ ] Dwell-time calculations use recorded timestamps.
- [ ] The timeline is consistent with the narrative.
- [ ] Negative findings are included.
- [ ] The visualization matches the table.

## 10. References

- NIST SP 800-61 Rev. 2.
- [`../kpi/formulas.md`](../kpi/formulas.md).
- [`../kpi/measurement-methodology.md`](../kpi/measurement-methodology.md).
