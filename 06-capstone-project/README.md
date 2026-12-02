# Task 06 — Final Capstone Project

> **Document status:** Workspace prepared — Capstone not started. No implementation, result or report exists.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## Objective

Deliver an end-to-end SOC exercise that integrates the skills developed in Tasks 01–05:

- Controlled monitoring environment.
- Log collection.
- Detection and alerting.
- IOC identification.
- Event correlation.
- Incident investigation.
- Severity and impact assessment.
- Incident response.
- Security documentation.
- Lessons learned.
- Final recommendations.

The Capstone is a **planned integrating project**. It will be implemented and documented
progressively. Nothing in this directory is presented as completed.

## Scope

### In scope

- A controlled, isolated lab environment built in Task 02.
- Telemetry from Windows, Sysmon, Windows Event Logs and Suricata.
- Splunk searches, correlations and alerts based on Task 04.
- A benign, multi-stage scenario that requires correlation across sources.
- Investigation using the Task 05 reporting standard.
- Severity, impact and response documentation.
- KPI measurement with recorded timestamps.
- Lessons learned and recommendations.

### Out of scope

- Real malware or destructive activity.
- Production systems or third-party targets.
- Actual ransomware encryption.
- Enterprise-scale performance claims.
- Fabricated incidents, results or metrics.

## Capstone scenario

The scenario is not yet selected. It should:

- Combine at least three telemetry sources.
- Require more than one detection to correlate.
- Include a plausible attack path from initial access to impact.
- Remain benign and reversible.
- Be executable in the isolated lab.
- Produce measurable timestamps and evidence.

A scenario selection and approval record will be added before implementation.

## Deliverables

| Deliverable | Location | Status |
|---|---|---|
| Objectives and success criteria | [`objectives.md`](objectives.md) | Prepared |
| Architecture | [`architecture.md`](architecture.md) | Planned |
| Implementation plan | [`implementation/`](implementation/README.md) | Planned |
| Monitoring plan | [`monitoring/`](monitoring/README.md) | Planned |
| Detection plan | [`detection/`](detection/README.md) | Planned |
| Investigation records | [`investigations/`](investigations/README.md) | Template prepared |
| Incident response plan and playbook | [`incident-response/`](incident-response/README.md) | Planned |
| Findings | [`findings.md`](findings.md) | Pending |
| Final report | [`final-report/`](final-report/README.md) | Not started |
| Evidence | [`../evidence/task-06/`](../evidence/task-06/README.md) | Not supplied |
| Word report | [`../reports/task-06/`](../reports/task-06/README.md) | Not submitted |

## Phases

| Phase | Activities | Output | Status |
|---|---|---|---|
| 1. Define | Scope, scenario, success criteria, ethics | Approved plan | Not started |
| 2. Build | Lab, telemetry, SIEM, detection deployment | Working environment | Not started |
| 3. Baseline | Normal activity, false-positive baseline | Baseline record | Not started |
| 4. Simulate | Benign multi-stage scenario | Timestamped event log | Not started |
| 5. Detect | Alerts, triage, correlation | Alert and triage records | Not started |
| 6. Investigate | Timeline, scope, IOCs, severity | Investigation report | Not started |
| 7. Respond | Containment, eradication, recovery | Response record | Not started |
| 8. Measure | KPI calculation | KPI results | Not started |
| 9. Document | Final report, lessons, recommendations | Capstone report | Not started |

## Success criteria

The Capstone is successful when:

- The environment is documented and reproducible.
- The scenario is benign, authorized and isolated.
- Telemetry from at least three sources is correlated.
- At least one detection fires and is investigated.
- The investigation follows the Task 05 standard.
- Severity and impact are justified.
- Response actions are documented.
- KPI values are calculated from actual timestamps.
- Limitations and negative results are reported.
- The final report is complete and submitted.

## Current state

No phase has started. The files in this directory define the plan, structure and
templates. No scenario has been executed, no alert has been generated and no KPI has
been measured.

## Completion criteria

Task 06 is complete only when all phases are documented, evidence is registered, the
final report is in `reports/task-06/`, and the repository owner confirms completion and
submission.

## References

- NIST SP 800-61 Rev. 2.
- NIST CSF 2.0.
- MITRE ATT&CK.
- [`../05-security-report/`](../05-security-report/README.md).
- [`../kpi/`](../kpi/README.md).
