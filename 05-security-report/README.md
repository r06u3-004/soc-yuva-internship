# Task 05 — Security Report and Documentation

> **Document status:** Standards and templates prepared — no investigation report completed.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## Objective

Define a professional, reusable standard for documenting security investigations and
incidents. The standard must allow an analyst to present:

- Scope and background.
- Security alerts and logs.
- IOCs.
- Incident timeline.
- Investigation methodology.
- Severity and impact.
- Containment and remediation.
- Preventive measures.
- Findings and recommendations.
- Lessons learned.

## Deliverables

| Deliverable | Location | Status |
|---|---|---|
| Report structure standard | [`report-structure.md`](report-structure.md) | Prepared |
| Investigation template | [`investigation-template.md`](investigation-template.md) | Template |
| Incident timeline template | [`incident-timeline-template.md`](incident-timeline-template.md) | Template |
| Severity assessment framework | [`severity-assessment.md`](severity-assessment.md) | Prepared |
| Recommendations framework | [`recommendations.md`](recommendations.md) | Prepared |
| Report quality checklist | [`quality-checklist.md`](quality-checklist.md) | Prepared |
| Completed investigation reports | [`reports/`](reports/README.md) | Empty |
| Evidence | [`../evidence/task-05/`](../evidence/task-05/README.md) | Not supplied |
| Word report | [`../reports/task-05/`](../reports/task-05/README.md) | Not submitted |

## Reporting principles

1. **Accuracy** — every factual claim is traceable to evidence or a source.
2. **Clarity** — a reader who was not present can understand the incident.
3. **Completeness** — scope, method, findings, impact and actions are covered.
4. **Objectivity** — separate observation, inference and opinion.
5. **Proportionality** — detail matches severity and audience.
6. **Confidentiality** — protect personal data, credentials and sensitive indicators.
7. **Reproducibility** — queries, time ranges and evidence references are included.
8. **Actionability** — recommendations have owners, priorities and success measures.

## Report types

| Type | Audience | Typical length | Use |
|---|---|---|---|
| Alert triage note | SOC | 1 page | Record a single alert decision |
| Investigation report | SOC and IT | 3–10 pages | Document a confirmed or suspected incident |
| Incident report | Management and technical | 5–15 pages | Summarize a significant incident |
| Executive brief | Leadership | 1–2 pages | Decision-focused summary |
| Case study | Academic or program | 8–20 pages | Task 03 analysis |
| Capstone report | Yuva and reviewers | 15–30 pages | Task 06 final deliverable |

Lengths are indicative, not requirements. The official Yuva form takes precedence.

## Template usage

1. Copy the template to a new file with a case ID.
2. Complete the metadata and scope first.
3. Write findings as evidence is analysed.
4. Keep a decision log.
5. Review against the quality checklist.
6. Export to Word only when the content is stable.
7. Place the Word file in `reports/task-05/`.
8. Register evidence in `evidence/task-05/`.

## Official submission form

If Yuva provides a specific Word template or section list, use it. The structure in this
repository is aligned with the task objectives and is **provisional** until the official
form is available. Do not claim that this structure is the official Yuva form.

## Completion criteria

Task 05 is complete only when:

- The reporting standard and templates are finalized.
- At least one investigation report demonstrates the standard, if required by the task.
- The Word report is in `reports/task-05/`.
- Evidence is registered.
- The root README status is updated by the repository owner.

## Current state

Templates and standards are prepared. No investigation report has been written, and no
Word report has been submitted.
