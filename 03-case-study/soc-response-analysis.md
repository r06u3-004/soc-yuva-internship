# SOC Response Analysis

> **Document status:** Template — no response analysis until an incident is selected and sourced.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Assess how the victim organization or its responders detected, escalated, contained and
recovered from the incident, and identify what a SOC could do better.

## 2. Detection

| Field | Value |
|---|---|
| Detection source | `<SIEM / EDR / IDS / user report / third party / ransom note>` |
| Time to detection | `<record or unknown>` |
| Initial alert | `<record>` |
| Was the alert accurate? | `<yes/no/partial/unknown>` |
| Was the activity already widespread? | `<yes/no/unknown>` |
| Source | `<record>` |

## 3. Triage and validation

| Question | Assessment | Evidence |
|---|---|---|
| Was the alert validated against raw events? | `<record>` | `<source>` |
| Was scope established? | `<record>` | `<source>` |
| Was the asset criticality considered? | `<record>` | `<source>` |
| Was the activity attributed to an authorized test or change? | `<record>` | `<source>` |
| Was the severity appropriate? | `<record>` | `<source>` |

## 4. Escalation

| Field | Value |
|---|---|
| Escalation path | `<record>` |
| Time to escalation | `<record or unknown>` |
| Decision authority | `<record>` |
| Was executive or legal involvement timely? | `<record>` |
| Gaps | `<record>` |

## 5. Containment

| Action | Time (UTC) | Effectiveness | Evidence |
|---|---|---|---|
| `<isolate host / disable account / block indicator / segment network>` | `<record>` | `<record>` | `<source>` |

Assessment:

- Was containment timely?
- Was evidence preserved?
- Did containment affect business services?
- Did the attacker retain access through another path?
- Were credentials and tokens revoked?

## 6. Eradication

| Action | Completed | Evidence | Residual risk |
|---|---|---|---|
| `<malware removal / rebuild / patch / credential reset>` | `<yes/no/unknown>` | `<source>` | `<record>` |

### 6.1 Root cause

`<State the reported or inferred root cause. Distinguish confirmed from inferred.>`

### 6.2 Persistence and re-entry

`<Did the attacker return? Were all persistence mechanisms removed? Cite sources.>`

## 7. Recovery

| Field | Value |
|---|---|
| Recovery approach | `<restore / rebuild / failover>` |
| Time to restore | `<record or unknown>` |
| Validation performed | `<record>` |
| Monitoring after recovery | `<record>` |
| Residual impact | `<record>` |

## 8. Communication

| Audience | Timing | Channel | Key message | Assessment |
|---|---|---|---|---|
| Internal technical | `<record>` | `<record>` | `<record>` | `<record>` |
| Executive | `<record>` | `<record>` | `<record>` | `<record>` |
| Customers | `<record>` | `<record>` | `<record>` | `<record>` |
| Regulators | `<record>` | `<record>` | `<record>` | `<record>` |
| Media | `<record>` | `<record>` | `<record>` | `<record>` |

## 9. Response timeline

| Time (UTC) | Action or event | Actor | Source | Assessment |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<source>` | `<record>` |

## 10. Effectiveness assessment

| Dimension | Rating | Rationale |
|---|---|---|
| Detection | `<strong/adequate/weak/unknown>` | `<record>` |
| Triage | `<...>` | `<record>` |
| Escalation | `<...>` | `<record>` |
| Containment | `<...>` | `<record>` |
| Eradication | `<...>` | `<record>` |
| Recovery | `<...>` | `<record>` |
| Communication | `<...>` | `<record>` |
| Evidence handling | `<...>` | `<record>` |

Ratings are analytical judgements, not measured scores. State the basis.

## 11. Metrics

Only report metrics that the source supports. If a value is calculated from reported
timestamps, show the calculation.

| Metric | Value | Basis | Limitation |
|---|---|---|---|
| Detection time | `<record>` | `<source or calculation>` | `<record>` |
| Escalation time | `<record>` | `<record>` | `<record>` |
| Containment time | `<record>` | `<record>` | `<record>` |
| Recovery time | `<record>` | `<record>` | `<record>` |

## 12. Gaps and recommendations

| Gap | Impact | Recommendation | Priority |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<high/medium/low>` |

## 13. Quality checklist

- [ ] Detection, escalation and response are distinguished.
- [ ] Actions are attributed to a source or marked unknown.
- [ ] Metrics are calculated from reported timestamps, not invented.
- [ ] Limitations are stated.
- [ ] Recommendations are specific and actionable.
- [ ] No blame is assigned without evidence.

## 14. References

- NIST SP 800-61 Rev. 2.
- Source list: [`references.md`](references.md).
