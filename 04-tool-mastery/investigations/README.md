# Tool Investigations

> **Document status:** Template prepared — no tool investigation performed.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Purpose

Record practical analysis performed with each tool. These records demonstrate tool
mastery and provide evidence for the Task 04 report.

## 2. Investigation types

| Type | Description | Example |
|---|---|---|
| Search demonstration | Show a query and explain the result | Query failed logons by account |
| Detection validation | Confirm a rule fires on a benign scenario | DET-003 with TS-003 |
| Data source validation | Confirm fields and parsing | Sysmon Event ID 1 field check |
| Performance observation | Record query or capture performance | Suricata drop counters |
| Limitation observation | Document a gap or false positive | Encoded PowerShell in a deployment script |

## 3. Required sections

Each investigation record should include:

1. Investigation ID and title.
2. Tool and version.
3. Objective.
4. Data source and time range.
5. Query, rule or configuration.
6. Result.
7. Interpretation.
8. Evidence IDs.
9. Limitations.
10. Follow-up actions.

## 4. Naming convention

```text
TOOL-<tool>-<sequence>-<short-description>.md
```

Examples:

```text
TOOL-splunk-001-failed-logon-summary.md
TOOL-sysmon-001-process-lineage.md
TOOL-suricata-001-port-4444-flow.md
TOOL-winlog-001-account-creation.md
```

## 5. Evidence rules

- Capture the query and result together.
- Record the exact time range.
- Include the tool version.
- Do not alter raw output.
- Register screenshots in `evidence/task-04/`.
- Distinguish observation from interpretation.

## 6. Template

Use [`tool-investigation-template.md`](tool-investigation-template.md).

## 7. Current state

No tool investigation has been performed. This directory contains a template only.
