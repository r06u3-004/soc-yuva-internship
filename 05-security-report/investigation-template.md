# Investigation Report Template

> **Document status:** Template — copy for each investigation. No report is completed.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## Document control

| Field | Value |
|---|---|
| Report ID | `<RPT-YYYY-XXX>` |
| Case ID | `<CASE-YYYY-XXX>` |
| Title | `<short descriptive title>` |
| Version | `<0.1>` |
| Status | `<draft / reviewed / final>` |
| Classification | `<internal / confidential / restricted>` |
| Author | `<name>` |
| Reviewer | `<name>` |
| Date | `<YYYY-MM-DD>` |

## 1. Executive summary

`<One page maximum. What happened, when, what was affected, impact, actions taken, and
what is required.>`

## 2. Scope and background

| Element | Content |
|---|---|
| Purpose | `<record>` |
| Scope | `<systems, accounts, time period>` |
| Out of scope | `<record>` |
| Background | `<record>` |
| Constraints | `<record>` |
| Assumptions | `<record>` |

## 3. Incident summary

| Field | Value |
|---|---|
| Incident ID | `<record>` |
| Detection source | `<record>` |
| First event (UTC) | `<record>` |
| Detection (UTC) | `<record>` |
| Acknowledgement (UTC) | `<record>` |
| Containment (UTC) | `<record>` |
| Resolution (UTC) | `<record>` |
| Severity | `<record>` |
| Status | `<record>` |

## 4. Methodology

### 4.1 Data sources

| Source | Index or channel | Time range | Notes |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

### 4.2 Tools

| Tool | Version | Purpose |
|---|---|---|
| `<record>` | `<record>` | `<record>` |

### 4.3 Analytical approach

`<Describe the investigation steps, hypotheses and pivots.>`

### 4.4 Limitations

`<Missing data, access restrictions, time constraints, uncertainty.>`

## 5. Alerts and logs

### 5.1 Alerts

| Alert | Time (UTC) | Source | Severity | Disposition |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<record>` |

### 5.2 Key events

| Time (UTC) | Host | User | Event | Interpretation |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<record>` |

### 5.3 Queries

```spl
<Include the exact queries and time ranges used.>
```

## 6. Indicators of compromise

| Type | Value | Confidence | First seen (UTC) | Action | Source |
|---|---|---|---|---|---|
| `<record>` | `<defanged value>` | `<high/medium/low>` | `<record>` | `<record>` | `<record>` |

## 7. Timeline

| # | Time (UTC) | Phase | Event | Source | Confidence |
|---|---|---|---|---|---|
| 1 | `<record>` | `<record>` | `<record>` | `<record>` | `<confirmed/reported/inferred>` |

Detailed timeline: [`incident-timeline-template.md`](incident-timeline-template.md).

## 8. Findings

| # | Finding | Evidence | Confidence | Impact |
|---|---|---|---|---|
| 1 | `<record>` | `<EV-...>` | `<high/medium/low>` | `<record>` |

### 8.1 Observations

`<What the data shows.>`

### 8.2 Inferences

`<What the analyst concludes, with reasoning.>`

### 8.3 Unknowns

`<What could not be determined.>`

## 9. Severity and impact

| Factor | Assessment |
|---|---|
| Affected assets | `<record>` |
| Data sensitivity | `<record>` |
| Scope | `<record>` |
| Privilege level | `<record>` |
| Business impact | `<record>` |
| Regulatory impact | `<record>` |
| Overall severity | `<record>` |
| Rationale | `<record>` |

See [`severity-assessment.md`](severity-assessment.md).

## 10. Containment and remediation

| Action | Phase | Time (UTC) | Owner | Result | Evidence |
|---|---|---|---|---|---|
| `<record>` | `<containment/eradication/recovery>` | `<record>` | `<record>` | `<record>` | `<record>` |

### 10.1 Containment

`<Short-term and long-term actions.>`

### 10.2 Eradication

`<Root cause removal, credential resets, patches, rebuilds.>`

### 10.3 Recovery

`<Restoration, validation, monitoring.>`

### 10.4 Residual risk

`<What remains and who accepts it.>`

## 11. Preventive measures

| Measure | Control category | Threat addressed | Priority | Owner |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<high/medium/low>` | `<record>` |

## 12. Recommendations

| # | Recommendation | Type | Owner | Priority | Success measure |
|---|---|---|---|---|---|
| 1 | `<record>` | `<prevent/detect/respond/govern>` | `<record>` | `<high/medium/low>` | `<record>` |

See [`recommendations.md`](recommendations.md).

## 13. Lessons learned

| Lesson | Category | Improvement | Owner | Status |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | Open |

## 14. Conclusion

`<Summarize the incident, confidence, residual risk and decisions required.>`

## 15. Appendices

### 15.1 Evidence register

| Evidence ID | File | Description | Hash |
|---|---|---|---|
| `<EV-...>` | `<file>` | `<record>` | `<sha256>` |

### 15.2 Glossary

| Term | Definition |
|---|---|
| `<term>` | `<definition>` |

### 15.3 References

| Source | Title | Date | URL |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

## 16. Approval

| Role | Name | Date | Decision |
|---|---|---|---|
| Author | `<name>` | `<date>` | `<record>` |
| Reviewer | `<name>` | `<date>` | `<record>` |
| Approver | `<name>` | `<date>` | `<record>` |
