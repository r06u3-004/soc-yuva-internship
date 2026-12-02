# Lessons Learned

> **Document status:** Template — no findings until an incident is selected and analysed.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Derive practical SOC and security lessons from the case study, prioritized by risk
reduction and feasibility.

## 2. Key findings

| # | Finding | Category | Evidence | Severity |
|---|---|---|---|---|
| 1 | `<record>` | `<detection/prevention/response/governance>` | `<source>` | `<high/medium/low>` |

Findings must be supported by the analysis. Do not list generic best practices without
linking them to the incident.

## 3. Root causes

| Root cause | Contributing factors | Evidence | Addressed by |
|---|---|---|---|
| `<record>` | `<record>` | `<source>` | `<recommendation>` |

Distinguish root cause from contributing factors. An unpatched system is a root cause;
missing segmentation may be a contributing factor.

## 4. Detection lessons

| Lesson | Current lab coverage | Improvement | Priority |
|---|---|---|---|
| `<record>` | `<DET-00X / none>` | `<record>` | `<high/medium/low>` |

Examples of the type of lesson to look for (complete only if the incident supports it):

- Telemetry was not collected.
- Alerts existed but were not tuned.
- Correlation across identity and endpoint was missing.
- The detection threshold allowed slow activity.
- Cloud or SaaS activity was not monitored.
- The SOC lacked a playbook for the scenario.

## 5. Response lessons

| Lesson | Response phase | Improvement | Priority |
|---|---|---|---|
| `<record>` | `<preparation/detection/containment/eradication/recovery>` | `<record>` | `<high/medium/low>` |

## 6. Prevention lessons

| Lesson | Control category | Improvement | Priority |
|---|---|---|---|
| `<record>` | `<identity/network/endpoint/cloud/process>` | `<record>` | `<high/medium/low>` |

## 7. Recommendations

| # | Recommendation | Type | Owner | Priority | Success measure |
|---|---|---|---|---|---|
| 1 | `<record>` | `<prevent/detect/respond/govern>` | `<role>` | `<high/medium/low>` | `<record>` |

Recommendations should be:

- Specific.
- Feasible.
- Linked to a finding.
- Assigned to a role.
- Measurable.
- Prioritized.

## 8. Mapping to frameworks

| Recommendation | NIST CSF 2.0 function | ATT&CK technique addressed | CIS Control (optional) |
|---|---|---|---|
| `<record>` | `<Govern/Identify/Protect/Detect/Respond/Recover>` | `<TXXXX>` | `<record>` |

## 9. What the lab should adopt

| Lab improvement | Type | Effort | Priority | Status |
|---|---|---|---|---|
| `<record>` | `<detection/telemetry/playbook/tooling>` | `<low/medium/high>` | `<high/medium/low>` | Planned |

This table connects the case study to Task 02, Task 04 and the Capstone. It is a plan,
not evidence of implementation.

## 10. Open questions

| Question | Why it matters | How to resolve |
|---|---|---|
| `<record>` | `<record>` | `<record>` |

## 11. Quality checklist

- [ ] Findings are linked to evidence.
- [ ] Root causes are distinguished from symptoms.
- [ ] Recommendations are specific and assigned.
- [ ] Priorities are justified.
- [ ] No generic recommendation is presented as an incident finding.
- [ ] Lab improvements are marked as planned, not completed.

## 12. References

- NIST CSF 2.0: <https://www.nist.gov/cyberframework>
- MITRE ATT&CK: <https://attack.mitre.org/>
- Source list: [`references.md`](references.md).
