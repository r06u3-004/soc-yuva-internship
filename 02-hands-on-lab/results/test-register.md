# Test Register — Task 02

> **Document status:** Blank register — all scenarios not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Provide a single, auditable view of scenario execution and outcomes. Detailed results
belong in the per-scenario result files; this register is the index.

## 2. Register

| Test ID | Scenario | Execution date (UTC) | Result state | Alert ID | Evidence IDs | KPI record | Analyst | Notes |
|---|---|---|---|---|---|---|---|---|
| TS-001 | Multiple failed logons | — | Not executed | — | — | — | — | — |
| TS-002 | Brute-force / spraying | — | Not executed | — | — | — | — | — |
| TS-003 | Suspicious PowerShell | — | Not executed | — | — | — | — | — |
| TS-004 | Suspicious process creation | — | Not executed | — | — | — | — | — |
| TS-005 | Privilege escalation | — | Not executed | — | — | — | — | — |
| TS-006 | Suspicious outbound | — | Not executed | — | — | — | — | — |
| TS-007 | Ransomware-like activity | — | Not executed | — | — | — | — | — |

## 3. Result state values

| State | Definition |
|---|---|
| Not executed | No execution record. |
| Executed — detected | Expected detection fired and was validated. |
| Executed — not detected | Scenario ran, expected detection did not fire. |
| Executed — inconclusive | Insufficient telemetry or timing to conclude. |
| Blocked | A control prevented the benign action. |

## 4. Update rules

- Add a row only for a scenario defined in `../test-scenarios/`.
- Use UTC timestamps in ISO 8601 format, for example `2026-12-10T14:32:00Z`.
- Do not write an outcome until the result file and evidence exist.
- Keep "—" for fields that are genuinely not applicable; never use a fabricated value.
- Record negative results honestly.
- Link the KPI record to the corresponding sheet in `../../kpi/results/`.
