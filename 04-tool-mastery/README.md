# Task 04 — Security Tool Mastery Project

> **Document status:** Workspace prepared — tool mastery not completed. Example logic is not validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## Objective

Demonstrate practical understanding of the SOC tools used in the lab and document, for
each tool:

- Purpose.
- Architecture.
- Installation or configuration procedure.
- Data sources.
- Monitoring capabilities.
- Analysis examples.
- Detection use cases.
- Limitations.
- Evidence to collect.

## Tool scope

| Tool | Priority | Documentation | Lab role |
|---|---|---|---|
| Splunk Enterprise | Primary | [`splunk/`](splunk/README.md) | SIEM: collection, search, correlation, alerts |
| Sysmon | Primary | [`sysmon/`](sysmon/README.md) | Endpoint process, network and file telemetry |
| Windows Event Logs | Primary | [`windows-event-logs/`](windows-event-logs/README.md) | Native authentication, process and policy auditing |
| Suricata | Primary | [`suricata/`](suricata/README.md) | Network IDS and protocol metadata |

Additional tools may be documented if a lab scenario requires them. Any addition must
state the use case, data source and evidence.

## Deliverables

| Deliverable | Location | Status |
|---|---|---|
| Tool overview and selection rationale | [`tools-overview.md`](tools-overview.md) | Prepared |
| Splunk documentation and SPL examples | [`splunk/`](splunk/README.md) | Prepared, not validated |
| Sysmon documentation | [`sysmon/`](sysmon/README.md) | Prepared |
| Suricata documentation and rules | [`suricata/`](suricata/README.md) | Prepared, not validated |
| Windows Event Log reference | [`windows-event-logs/`](windows-event-logs/README.md) | Prepared |
| Detection catalogue | [`detection-rules/`](detection-rules/README.md) | Prepared, not validated |
| Tool investigation notes | [`investigations/`](investigations/README.md) | Template prepared |
| Evidence | [`../evidence/task-04/`](../evidence/task-04/README.md) | Not supplied |
| Word report | [`../reports/task-04/`](../reports/task-04/README.md) | Not submitted |

## Detection coverage

The detection catalogue covers the seven required scenarios:

| ID | Detection | File |
|---|---|---|
| DET-001 | Multiple failed logon attempts | [`failed-logons.md`](detection-rules/failed-logons.md) |
| DET-002 | Brute-force / password spraying | [`brute-force.md`](detection-rules/brute-force.md) |
| DET-003 | Suspicious PowerShell execution | [`powershell.md`](detection-rules/powershell.md) |
| DET-004 | Suspicious process creation | [`process-creation.md`](detection-rules/process-creation.md) |
| DET-005 | Privilege escalation indicators | [`privilege-escalation.md`](detection-rules/privilege-escalation.md) |
| DET-006 | Suspicious outbound connections | [`outbound-connections.md`](detection-rules/outbound-connections.md) |
| DET-007 | Ransomware-like file activity | [`ransomware-file-activity.md`](detection-rules/ransomware-file-activity.md) |

Each document provides the detection objective, data source, query or logic, explanation,
expected observable behaviour, ATT&CK mapping, false-positive considerations and
investigation recommendations.

## Validation status

All SPL and Suricata examples are **illustrative**. They have not been executed against
the lab in this repository preparation. Field names, thresholds and syntax must be
validated against the actual Splunk add-on, Sysmon configuration and Suricata version.

A detection may be described as **validated** only when:

- The associated test scenario has been executed.
- The alert fired as expected.
- Evidence and timestamps are recorded.
- A false-positive control activity was checked.
- The result is registered in Task 02 and the KPI records.

## Completion criteria

Task 04 is complete only when:

- Each tool's required sections are documented with actual versions and configuration.
- SPL and rule examples have been tested where claimed.
- At least one analysis example per tool is supported by evidence.
- Detection use cases link to test results.
- Limitations are stated honestly.
- The Word report is in `reports/task-04/`.
- The root README status is updated by the repository owner.

## Current state

Documentation, queries and rules are prepared as examples. No screenshot, search result,
alert or tool configuration is presented as executed or validated.
