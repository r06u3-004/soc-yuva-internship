# SOC Analyst Internship — Yuva Internship

Technical and documentary repository for the **Security Operations Center Analyst
Internship** delivered by **Yuva Internship**.

| Item | Value |
|---|---|
| Program | Security Operations Center Analyst Internship |
| Provider | Yuva Internship |
| Duration | 8 weeks |
| Period | 24 November 2026 – 19 January 2027 |
| Learning path | Tasks (six independent, progressive exercises) |
| Repository owner | [r06u3-004](https://github.com/r06u3-004) |
| Repository | `soc-yuva-internship` |

> **Status notice**
>
> This repository is built incrementally alongside the internship. The documentation,
> templates, detection logic and KPI methodology are **prepared material**, not evidence
> of completed work. No task is marked as completed, no test is reported as executed and
> no KPI value is published until the corresponding evidence and Word report are added
> by the repository owner.
>
> Every document uses an explicit status label. Statements about future work describe
> intent, not results.

---

## 1. Internship overview

The Yuva SOC Analyst Internship is an eight-week program focused on the day-to-day
work of a Security Operations Center analyst: understanding threats, monitoring
security telemetry, detecting and investigating suspicious activity, assessing
severity, responding to incidents and producing professional security documentation.

The program offers two learning paths:

- **Tasks** — six independent exercises, completed in the official order.
- **Project** — one end-to-end practical project.

This repository follows the **Tasks** path. The six tasks are documented in their
official order and are not merged into a single project.

## 2. Program objectives

The internship aims to develop and demonstrate the ability to:

1. Explain the responsibilities, processes and constraints of a SOC analyst.
2. Identify common threats, attack techniques and indicators of compromise (IOCs).
3. Collect, centralize and analyse security logs to detect suspicious behaviour.
4. Operate core SOC technologies: SIEM, IDS/IPS, EDR and Windows telemetry.
5. Apply the incident response lifecycle from preparation through lessons learned.
6. Document investigations, assess severity and impact, and issue recommendations.
7. Measure detection and response performance with traceable KPI data.
8. Communicate technical findings in clear, professional reports.

## 3. Selected learning path: Tasks

The six official tasks are listed below in the order defined by the program. Each
task has its own workspace, evidence folder and Word report slot.

| # | Official task | Workspace | Primary deliverable | Status |
|---|---|---|---|---|
| 01 | Security Fundamentals Assessment | [`01-security-fundamentals/`](01-security-fundamentals/README.md) | Theoretical assessment report | In Progress |
| 02 | Hands-On Lab Implementation | [`02-hands-on-lab/`](02-hands-on-lab/README.md) | Documented controlled SOC lab and test results | Not Started |
| 03 | Real-World Case Study Analysis | [`03-case-study/`](03-case-study/README.md) | Analysis of a sourced real-world incident | Not Started |
| 04 | Security Tool Mastery Project | [`04-tool-mastery/`](04-tool-mastery/README.md) | Tool documentation, queries and detection rules | Not Started |
| 05 | Security Report & Documentation | [`05-security-report/`](05-security-report/README.md) | Investigation and reporting templates, final report | Not Started |
| 06 | Final Capstone Project | [`06-capstone-project/`](06-capstone-project/README.md) | End-to-end SOC capstone and final report | Not Started |

### Task status definitions

| Status | Meaning |
|---|---|
| **Not Started** | Workspace prepared; no task work, evidence or report submitted. |
| **In Progress** | Work has actively started; some artefacts may exist but the task is not complete. |
| **Completed** | All required work, evidence and documentation are present and internally reviewed. |
| **Submitted** | Completed work has been submitted to Yuva Internship. |

Statuses are updated only on confirmation from the repository owner. The initial
state of all six tasks is **Not Started**.

## 4. Repository architecture

```text
soc-yuva-internship/
│
├── README.md                     Repository overview and task tracker
├── SECURITY.md                   Lab safety and responsible disclosure
├── LICENSE
├── .gitignore
├── .gitattributes
│
├── 01-security-fundamentals/     Task 01 — theoretical assessment
├── 02-hands-on-lab/              Task 02 — controlled SOC laboratory
├── 03-case-study/                Task 03 — real-world incident analysis
├── 04-tool-mastery/              Task 04 — SOC tool documentation
├── 05-security-report/           Task 05 — investigation and reporting standards
├── 06-capstone-project/          Task 06 — integrating capstone
│
├── evidence/                     Screenshots and evidence registers, by task
├── kpi/                          KPI definitions, methodology and blank registers
└── reports/                      Yuva Word submission slots, by task
```

Each task directory contains a `README.md` that states the objective, scope,
deliverables, evidence requirements and completion criteria. Subdirectories contain
either written documentation, templates, or clearly labelled placeholders.

## 5. Technical environment

The target laboratory is a **planned, isolated environment**. It is documented here
as a baseline to be confirmed during Task 02. Nothing in this table is presented as
already deployed.

| Component | Planned baseline | Role |
|---|---|---|
| Hypervisor | VirtualBox or VMware Workstation (host-only / internal network) | Isolation of lab workloads |
| SIEM | Splunk Enterprise (free licence, limited daily ingestion) | Log centralization, search, alerting |
| Windows endpoint | Windows 10/11 virtual machine | Event log and Sysmon telemetry source |
| Linux server | Ubuntu Server virtual machine | Splunk host, Suricata sensor, log forwarder |
| Network IDS | Suricata (IDS mode, EVE JSON output) | Network visibility and signature alerts |
| Endpoint telemetry | Microsoft Sysmon with a documented configuration | Process, network and file telemetry |
| Windows logs | Security, System, PowerShell and Sysmon channels | Authentication, privilege and script events |
| Attack simulation | Kali Linux or equivalent, isolated segment | Benign, authorized test traffic |
| Documentation | Git, Markdown, Word | Version control and submission artefacts |

All testing is restricted to systems owned by the repository owner or explicitly
authorized for the exercise. No production system, third-party system or public
target is used.

## 6. Tools used

| Tool | Primary use | Documentation |
|---|---|---|
| Splunk Enterprise | SIEM search, correlation, dashboards, alerts | [`04-tool-mastery/splunk/`](04-tool-mastery/splunk/README.md) |
| Sysmon | Endpoint process, network and file telemetry | [`04-tool-mastery/sysmon/`](04-tool-mastery/sysmon/README.md) |
| Suricata | Network intrusion detection and alerting | [`04-tool-mastery/suricata/`](04-tool-mastery/suricata/README.md) |
| Windows Event Logs | Native security auditing and investigation | [`04-tool-mastery/windows-event-logs/`](04-tool-mastery/windows-event-logs/README.md) |
| MITRE ATT&CK | Technique mapping and detection coverage | [attack.mitre.org](https://attack.mitre.org/) |
| NIST SP 800-61 | Incident response lifecycle | [csrc.nist.gov](https://csrc.nist.gov/pubs/sp/800/61/r2/final) |

Additional tools may be introduced in Task 04 if justified by a documented use case.

## 7. Practical evidence

All screenshots and artefacts are supplied by the repository owner. The repository
does not contain generated screenshots or simulated evidence.

Evidence is stored under [`evidence/`](evidence/README.md) using the convention:

```text
TASK-01-assessment.png
TASK-02-log-collection.png
TASK-02-detection-test-001.png
TASK-03-incident-timeline.png
TASK-04-splunk-search.png
TASK-05-investigation-report.png
TASK-06-capstone-dashboard.png
```

Each evidence item must be registered with an evidence ID, related task, description,
tool, test or investigation reference, observation and result. The register template
is in [`evidence/README.md`](evidence/README.md).

## 8. KPI methodology

The KPI framework covers:

- Mean Time to Detect (MTTD)
- Mean Time to Acknowledge (MTTA)
- Mean Time to Respond / Resolve (MTTR)
- Detection Rate
- False Positive Rate
- Incident Escalation Rate
- Detection Coverage

Definitions, formulas, required timestamps, units, interpretation and limitations are
in [`kpi/metrics-definition.md`](kpi/metrics-definition.md). Formulas and calculation
rules are in [`kpi/formulas.md`](kpi/formulas.md). Blank measurement sheets are in
[`kpi/templates/`](kpi/templates/README.md), and only validated measurements are
recorded in [`kpi/results/`](kpi/results/README.md).

KPI values are produced from identified test scenarios and Capstone exercises. No KPI
is applied to the Task 01 theoretical assessment, which does not generate operational
telemetry. No value is published without a traceable evidence and timing source.

## 9. Reports and documentation

Each task has a dedicated Word submission slot under [`reports/`](reports/README.md).
The corresponding README states what the report must contain and how it maps to the
task objectives. Official Yuva submission forms take precedence over the repository
guidance; where a form is not yet available, the repository uses a structure aligned
with the task objectives and marks it as provisional.

The reporting standards in [`05-security-report/`](05-security-report/README.md)
provide reusable Markdown templates for investigations, timelines and severity
assessment. Final Word reports are never fabricated: a report is present only when
the repository owner adds it.

## 10. What is prepared versus what is completed

| Category | Current state |
|---|---|
| Repository structure | Prepared |
| Task documentation and templates | Prepared; content to be completed during each task |
| Example SPL queries and detection logic | Prepared as examples; not validated in this repository until tested |
| Test scenarios | Prepared as procedures; execution status is tracked in the test register |
| Evidence | Not supplied yet |
| KPI measurements | No measurements recorded |
| Task 01 deliverable | Assessment DOCX and PDF added 2026-12-07; not submitted to Yuva |
| Word reports | No reports submitted |
| Task completion | Task 01: In Progress. Tasks 02–06: Not Started |

This distinction is deliberate. A prepared template is not a completed deliverable.

## 11. Repository conventions

- Documentation is written in professional technical English.
- Each document begins with a metadata block: status, owner, related task, last update.
- Placeholders use angle brackets, for example `<measured value>`.
- Unverified statements are labelled **Provisional** or **To be validated**.
- Detection logic is labelled as an example until a test record confirms it.
- No credentials, tokens, personal data or sensitive production data are committed.
- Commit messages are short and scoped, for example `docs(task-02): add lab architecture`.

## 12. References

- NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide:
  <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- NIST Cybersecurity Framework 2.0:
  <https://www.nist.gov/cyberframework>
- MITRE ATT&CK:
  <https://attack.mitre.org/>
- MITRE D3FEND:
  <https://d3fend.mitre.org/>
- Splunk Documentation:
  <https://docs.splunk.com/Documentation>
- Microsoft Learn — Windows security auditing:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/>
- Sysmon documentation:
  <https://learn.microsoft.com/sysinternals/downloads/sysmon>
- Suricata documentation:
  <https://docs.suricata.io/>
- CISA — Known Exploited Vulnerabilities catalog:
  <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>
- CISA — Cybersecurity advisories:
  <https://www.cisa.gov/news-events/cybersecurity-advisories>

## 13. License

Released under the MIT License. See [`LICENSE`](LICENSE).
