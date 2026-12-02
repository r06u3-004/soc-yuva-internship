# Report Quality Checklist

> **Document status:** Checklist prepared — apply to each completed report.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## 1. Structure

- [ ] Title, report ID and version are present.
- [ ] Document control and classification are complete.
- [ ] Executive summary is one page or less.
- [ ] Scope and out-of-scope are explicit.
- [ ] Methodology is described.
- [ ] Findings, impact and recommendations are separated.
- [ ] Appendices contain detailed evidence.
- [ ] Approval and distribution are recorded.

## 2. Accuracy

- [ ] Every factual claim is supported by evidence or a cited source.
- [ ] Observations, inferences and unknowns are distinguished.
- [ ] Figures and tables are consistent with the text.
- [ ] Timestamps are in UTC and consistent.
- [ ] IOC values are defanged where appropriate.
- [ ] No fabricated data, screenshot or result is present.
- [ ] No attribution is stated beyond the evidence.
- [ ] Limitations are explicit.

## 3. Technical quality

- [ ] Queries include index, fields and time range.
- [ ] Tool versions are recorded.
- [ ] Evidence IDs are referenced.
- [ ] Detection logic is linked to the test or investigation.
- [ ] Severity is justified with the framework.
- [ ] KPI calculations use recorded timestamps.
- [ ] Negative findings are documented.

## 4. Response quality

- [ ] Containment actions and timestamps are recorded.
- [ ] Root cause is addressed, not only symptoms.
- [ ] Credential and token revocation is considered.
- [ ] Recovery is validated.
- [ ] Residual risk is stated.
- [ ] Recommendations have owners, priorities and success measures.
- [ ] Lessons learned are recorded.

## 5. Communication

- [ ] Executive summary avoids unexplained jargon.
- [ ] Technical detail is sufficient for a peer to reproduce the analysis.
- [ ] Acronyms are defined at first use.
- [ ] The report states what decisions are required.
- [ ] Sensitive information is handled according to classification.

## 6. Compliance and ethics

- [ ] Personal data is minimized.
- [ ] Credentials and secrets are not included.
- [ ] Evidence handling follows policy.
- [ ] Legal and regulatory obligations are considered.
- [ ] Public sources are cited with access dates.
- [ ] Third-party content is used lawfully.

## 7. Review

- [ ] A second person has reviewed the report.
- [ ] Review comments are resolved or recorded.
- [ ] The final version is approved.
- [ ] The Word export matches the reviewed Markdown.
- [ ] The report is placed in the correct `reports/task-0X/` directory.
- [ ] Evidence is registered in the corresponding `evidence/task-0X/` directory.

## 8. Sign-off

| Role | Name | Date | Result |
|---|---|---|---|
| Author | `<name>` | `<date>` | `<record>` |
| Technical reviewer | `<name>` | `<date>` | `<record>` |
| Approver | `<name>` | `<date>` | `<record>` |
