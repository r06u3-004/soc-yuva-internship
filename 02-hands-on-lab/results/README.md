# Results

> **Document status:** Blank — no result recorded.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Store the results of the seven lab scenarios, the evidence references and the KPI
measurements. This directory must never contain invented or estimated results presented
as observations.

## 2. Files

| File | Purpose | Status |
|---|---|---|
| [`test-register.md`](test-register.md) | One-line status and outcome per scenario | Blank |
| [`result-template.md`](result-template.md) | Detailed result record for one scenario | Template |
| `TS-00X-result.md` | Copy of the template completed after execution | Not created |

## 3. Result recording rules

1. Complete the result only after the scenario has been executed.
2. Record the execution date and time in UTC.
3. Record the evidence IDs that support each observation.
4. Distinguish "not detected" from "not executed".
5. Do not fill gaps with assumptions.
6. Record deviations from the procedure.
7. Link the result to the KPI measurement sheet.
8. Have the record reviewed before marking the task complete.

## 4. Result summary

| Test ID | Scenario | Result state | Alert | Evidence | KPI record |
|---|---|---|---|---|---|
| TS-001 | Multiple failed logons | Not executed | N/A | N/A | N/A |
| TS-002 | Brute-force / spraying | Not executed | N/A | N/A | N/A |
| TS-003 | Suspicious PowerShell | Not executed | N/A | N/A | N/A |
| TS-004 | Suspicious process creation | Not executed | N/A | N/A | N/A |
| TS-005 | Privilege escalation | Not executed | N/A | N/A | N/A |
| TS-006 | Suspicious outbound | Not executed | N/A | N/A | N/A |
| TS-007 | Ransomware-like activity | Not executed | N/A | N/A | N/A |

## 5. What counts as evidence

- SIEM search screenshots with timestamps and query visible.
- Exported CSV or JSON with a hash and collection note.
- Sysmon or Windows event details.
- Suricata alert or flow records.
- Investigation notes and triage decisions.
- KPI timing records.

Screenshots must be named according to the evidence convention and registered in
[`../../evidence/task-02/`](../../evidence/task-02/README.md).

## 6. Quality review

Before marking Task 02 complete, verify:

- [ ] Every scenario has a result record.
- [ ] Every result has at least one evidence ID.
- [ ] Alert times and acknowledgement times are recorded.
- [ ] KPI calculations use the recorded timestamps.
- [ ] Negative results are documented.
- [ ] Cleanup was performed.
- [ ] Deviations are explained.
- [ ] The Word report references the same evidence IDs.
