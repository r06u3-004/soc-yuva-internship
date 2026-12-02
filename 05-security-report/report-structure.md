# Report Structure Standard

> **Document status:** Standard prepared — to be aligned with the official Yuva form when available.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## 1. Purpose

Provide a consistent structure for security investigation and incident reports. The
structure supports technical and management readers without mixing their needs.

## 2. Front matter

| Section | Content |
|---|---|
| Title | Incident or investigation name and case ID |
| Classification | Public, internal, confidential, restricted |
| Document control | Version, author, reviewer, approval, date |
| Distribution list | Who may receive the report |
| Revision history | Version, date, change, author |
| Executive summary | One page maximum, decision-focused |

### 2.1 Document control table

| Field | Value |
|---|---|
| Report ID | `<RPT-YYYY-XXX>` |
| Version | `<0.1>` |
| Status | `<draft / reviewed / final>` |
| Author | `<name>` |
| Reviewer | `<name>` |
| Approver | `<name>` |
| Date | `<YYYY-MM-DD>` |
| Classification | `<internal / confidential / restricted>` |

## 3. Executive summary

Answer, in plain language:

- What happened?
- When was it detected?
- What was affected?
- What was the impact?
- What was done?
- What is required now?

Keep it to one page. Do not include unexplained technical jargon. Do not introduce facts
that are not in the body of the report.

## 4. Scope and background

| Element | Content |
|---|---|
| Purpose of the report | `<record>` |
| Scope | `<systems, accounts, time period>` |
| Out of scope | `<record>` |
| Background | `<business and technical context>` |
| Constraints | `<time, access, data, legal>` |
| Assumptions | `<record>` |

## 5. Incident summary

| Field | Value |
|---|---|
| Incident ID | `<record>` |
| Detection source | `<record>` |
| First event (UTC) | `<record>` |
| Detection time (UTC) | `<record>` |
| Containment time (UTC) | `<record>` |
| Resolution time (UTC) | `<record>` |
| Severity | `<record>` |
| Current status | `<open / contained / recovered / closed>` |

## 6. Methodology

Describe how the investigation was conducted:

- Data sources reviewed.
- Queries and time ranges.
- Tools and versions.
- Evidence handling.
- Analytical techniques.
- Limitations.

A reader should be able to understand why the conclusions are credible.

## 7. Alerts and logs

### 7.1 Alerts

| Alert | Time (UTC) | Source | Severity | Disposition |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<true/false positive>` |

### 7.2 Log sources

| Source | Index or channel | Time range | Events reviewed | Notes |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<record>` |

### 7.3 Key events

| Time (UTC) | Host | User | Event | Interpretation |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<record>` |

## 8. Indicators of compromise

| Type | Value | Confidence | First seen | Action | Source |
|---|---|---|---|---|---|
| `<record>` | `<defanged value>` | `<high/medium/low>` | `<record>` | `<record>` | `<record>` |

## 9. Timeline

Include a concise timeline in the body and a detailed table in an appendix if needed.
Mark confirmed, reported and inferred events. See
[`incident-timeline-template.md`](incident-timeline-template.md).

## 10. Investigation findings

| # | Finding | Evidence | Confidence | Impact |
|---|---|---|---|---|
| 1 | `<record>` | `<evidence ID>` | `<high/medium/low>` | `<record>` |

Separate:

- **Observations** — what the data shows.
- **Inferences** — what the analyst concludes.
- **Unknowns** — what could not be determined.

## 11. Severity and impact

Use [`severity-assessment.md`](severity-assessment.md).

| Factor | Assessment |
|---|---|
| Scope | `<record>` |
| Data sensitivity | `<record>` |
| Privilege level | `<record>` |
| Business impact | `<record>` |
| Regulatory impact | `<record>` |
| Overall severity | `<record>` |
| Rationale | `<record>` |

## 12. Containment and remediation

| Action | Phase | Time (UTC) | Owner | Result | Evidence |
|---|---|---|---|---|---|
| `<record>` | `<containment/eradication/recovery>` | `<record>` | `<record>` | `<record>` | `<record>` |

Include:

- Short-term containment.
- Long-term containment.
- Eradication of root cause.
- Credential and token revocation.
- Recovery validation.
- Residual risk.

## 13. Preventive measures

| Measure | Control category | Threat addressed | Priority | Owner |
|---|---|---|---|---|
| `<record>` | `<identity/network/endpoint/cloud/process>` | `<record>` | `<high/medium/low>` | `<record>` |

## 14. Recommendations

Use [`recommendations.md`](recommendations.md). Each recommendation should be specific,
assigned, prioritized and measurable.

## 15. Lessons learned

| Lesson | Category | Improvement | Owner | Status |
|---|---|---|---|---|
| `<record>` | `<detection/response/prevention/governance>` | `<record>` | `<record>` | Open |

## 16. Conclusion

Summarize the incident, the confidence in the findings, the residual risk and the
decisions required. Do not introduce new facts.

## 17. Appendices

- Detailed timeline.
- Queries and search strings.
- Raw evidence references.
- IOC list.
- Glossary.
- References.
- Distribution and approval records.

## 18. Formatting standards

- Use consistent heading levels.
- Use tables for structured data.
- Use UTC timestamps in ISO 8601 format.
- Define acronyms at first use.
- Number figures and tables.
- Reference evidence IDs.
- Avoid decorative graphics.
- Keep the executive summary free of raw log excerpts.

## 19. Quality gate

Before release:

- [ ] Every factual claim is supported.
- [ ] Scope and limitations are explicit.
- [ ] Findings, inferences and unknowns are separated.
- [ ] Severity is justified.
- [ ] Actions and owners are recorded.
- [ ] Recommendations are actionable.
- [ ] Sensitive data is handled correctly.
- [ ] The report has been reviewed by a second person.
- [ ] The version and approval are recorded.

## 20. References

- NIST SP 800-61 Rev. 2.
- NIST CSF 2.0.
- MITRE ATT&CK.
- [`quality-checklist.md`](quality-checklist.md).
