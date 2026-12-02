# Task 02 — Hands-On Lab Implementation

> **Document status:** Workspace prepared — laboratory not built, no test executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## Objective

Build and document a controlled SOC laboratory that demonstrates the complete
monitoring workflow:

1. Lab architecture and isolation.
2. Environment setup.
3. Log collection and centralization.
4. Security event monitoring.
5. Detection rules.
6. Alert investigation.
7. IOC identification.
8. Severity assessment.
9. Security improvements.

The lab uses benign simulations only. Every test is reproducible, scoped to the isolated
environment and recorded with timestamps and evidence.

## Scope

### In scope

- A small, isolated network with Windows and Linux virtual machines.
- Splunk Enterprise as the SIEM.
- Sysmon and Windows Event Logs on the Windows endpoint.
- Suricata on the Linux sensor.
- Seven documented test scenarios covering authentication, execution, privilege,
  network and file activity.
- Detection logic, investigation records, severity assessment and improvement notes.
- KPI measurement using recorded timestamps.

### Out of scope

- Production systems, third-party systems and public targets.
- Real malware or destructive payloads.
- Actual ransomware encryption.
- Credential theft against real accounts or services.
- Claims of enterprise-scale performance.

## Deliverables

| Deliverable | Location | Status |
|---|---|---|
| Lab architecture | [`architecture.md`](architecture.md) | Prepared |
| Environment specification | [`environment.md`](environment.md) | Prepared |
| Installation procedures | [`installation/`](installation/README.md) | Prepared |
| Log collection plan | [`log-collection/`](log-collection/README.md) | Prepared |
| Test scenarios | [`test-scenarios/`](test-scenarios/README.md) | Prepared, not executed |
| Detection deployment and validation | [`detections/`](detections/README.md) | Prepared |
| Investigation records | [`investigations/`](investigations/README.md) | Template prepared |
| Results and test register | [`results/`](results/README.md) | Blank |
| Evidence | [`../evidence/task-02/`](../evidence/task-02/README.md) | Not supplied |
| Word report | [`../reports/task-02/`](../reports/task-02/README.md) | Not submitted |

## Build sequence

```text
1. Prepare hypervisor and isolated network
2. Build Windows endpoint and Linux server
3. Install and configure Splunk Enterprise
4. Install Sysmon and enable Windows audit policy
5. Install Suricata and verify EVE JSON
6. Configure Splunk inputs and verify ingestion
7. Build dashboards and baseline
8. Deploy detection rules
9. Execute test scenarios one at a time
10. Investigate alerts and record evidence
11. Measure KPI timings
12. Document improvements and lessons learned
```

Steps 1–8 are preparation. Steps 9–11 generate results. Do not record a result before
the corresponding step has been executed.

## Test scenarios

| ID | Scenario | Primary telemetry | Detection reference |
|---|---|---|---|
| TS-001 | Multiple failed logon attempts | Windows Security 4625 | DET-001 |
| TS-002 | Brute-force / password spraying | Windows Security 4625, 4624 | DET-002 |
| TS-003 | Suspicious PowerShell execution | PowerShell 4104, Sysmon 1 | DET-003 |
| TS-004 | Suspicious process creation | Sysmon 1 | DET-004 |
| TS-005 | Privilege escalation indicators | Security 4720, 4732, 4672 | DET-005 |
| TS-006 | Suspicious outbound connection | Sysmon 3, Suricata | DET-006 |
| TS-007 | Ransomware-like file activity | Sysmon 11, Security 4688 | DET-007 |

Each scenario file contains prerequisites, a benign procedure, expected telemetry,
detection reference, evidence checklist, cleanup and a blank result section.

## Safety rules

1. The lab network must be host-only or internal, with no route to production or the
   internet during destructive simulations.
2. Take a VM snapshot before each scenario.
3. Use dedicated lab accounts; never use personal or production credentials.
4. Use only the benign actions documented in the scenario.
5. Do not delete shadow copies, encrypt real data or disable security controls
   permanently.
6. Record the start and end time in UTC.
7. Capture evidence before cleanup.
8. Restore the snapshot or remove test artefacts after the scenario.
9. Stop immediately if activity affects the host or another network.

## Completion criteria

Task 02 is complete only when:

- The lab is built and its configuration documented with versions and addresses.
- Logs from all planned sources are searchable in Splunk.
- All seven scenarios have an execution record with a result.
- Alerts are triaged and investigated, with evidence registered.
- KPI timings are recorded from actual timestamps.
- Security improvements are documented.
- The Word report is placed in `reports/task-02/`.
- The root README status is updated by the repository owner.

## Current state

No virtual machine has been built as part of this repository preparation. The files in
this directory describe the intended lab and provide the procedures needed to build it.
No test result, alert, IOC, KPI or screenshot is presented as real.
