# Evidence

> **Document status:** Structure and register prepared — no evidence supplied.
> **Owner:** r06u3-004
> **Related task:** All tasks
> **Last updated:** 2026-12-02

## 1. Purpose

Store screenshots and supporting artefacts that prove the work described in each task.
Evidence is supplied by the repository owner; it is never generated or simulated by the
repository.

## 2. Directory layout

```text
evidence/
├── README.md
├── register.md
├── task-01/
├── task-02/
├── task-03/
├── task-04/
├── task-05/
└── task-06/
```

## 3. Naming convention

```text
TASK-01-assessment.png
TASK-02-log-collection.png
TASK-02-detection-test-001.png
TASK-03-incident-timeline.png
TASK-04-splunk-search.png
TASK-05-investigation-report.png
TASK-06-capstone-dashboard.png
```

For multiple items:

```text
TASK-02-detection-test-001-alert.png
TASK-02-detection-test-001-events.png
TASK-04-splunk-search-002.png
```

Rules:

- Use uppercase `TASK-` and a two-digit task number.
- Use lowercase words separated by hyphens.
- Use a three-digit sequence for multiple items.
- Keep the original screenshot unedited where possible.
- Redact secrets and personal data before committing.

## 4. Evidence record

Every item must be registered with:

| Field | Description |
|---|---|
| Evidence ID | Unique ID, for example `EV-T02-001` |
| Related task | `01` to `06` |
| File | Relative path and filename |
| Description | What the evidence shows |
| Tool used | Splunk, Sysmon, Suricata, Windows, Word, browser |
| Test or investigation reference | `TS-00X`, `DET-00X`, `INV-...`, `CAP-...` |
| Observation | Fact visible in the evidence |
| Result | Supported conclusion, or "not applicable" |
| Date and time (UTC) | When captured |
| Captured by | Name or initials |
| Sensitivity | Public, internal, confidential, restricted |
| Hash | Optional SHA-256 for exported files |

## 5. Register

The global register is [`register.md`](register.md). Per-task registers are in each task
directory.

## 6. Integrity rules

- Do not fabricate, edit or reuse screenshots from another environment.
- Do not add annotations that change the meaning of the evidence.
- Redact passwords, tokens, personal data and sensitive indicators.
- Keep the original file and a redacted copy if needed.
- Record the hash for exported logs or reports.
- Do not commit malware samples or full packet captures.

## 7. What counts as evidence

| Task | Acceptable evidence |
|---|---|
| 01 | Assessment excerpts, source screenshots, report cover |
| 02 | Lab build, log ingestion, alerts, test execution, results |
| 03 | Source pages, timeline, attack path diagram, report |
| 04 | Tool configuration, SPL results, rule validation, dashboards |
| 05 | Report structure, completed investigation, review |
| 06 | Architecture, monitoring, detection, investigation, response, report |

## 8. Current state

No evidence file has been supplied. All registers are blank.
