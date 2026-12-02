# TS-002 — Brute-Force and Password Spraying

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-002 |
| Scenario | Password spraying across multiple lab accounts |
| ATT&CK | T1110.003 — Password Spraying |
| Detection | DET-002 |
| Risk | Low |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-002` |

## 2. Objective

Generate failed authentication attempts against several distinct lab accounts using a
single common password, then verify that the SIEM distinguishes spraying behaviour from
repeated failures against one account.

## 3. Preconditions

- TS-001 completed or at least reviewed.
- Local accounts `soclab-spray1` to `soclab-spray5` exist.
- Accounts are not used by services and have no real data.
- Account lockout policy is documented and will not lock all accounts mid-test.
- Splunk receives Event ID 4625 with `TargetUserName` and source information.
- Snapshot `pre-ts-002` exists.

Create the accounts only in the isolated lab:

```cmd
net user soclab-spray1 LAB_PASSWORD_PLACEHOLDER /add
net user soclab-spray2 LAB_PASSWORD_PLACEHOLDER /add
net user soclab-spray3 LAB_PASSWORD_PLACEHOLDER /add
net user soclab-spray4 LAB_PASSWORD_PLACEHOLDER /add
net user soclab-spray5 LAB_PASSWORD_PLACEHOLDER /add
```

Record the actual usernames and do not commit the passwords.

## 4. Procedure

Run the following from an elevated Command Prompt. Replace `<hostname>`.

```cmd
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-spray1 WRONG_SPRAY_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-spray2 WRONG_SPRAY_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-spray3 WRONG_SPRAY_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-spray4 WRONG_SPRAY_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-spray5 WRONG_SPRAY_PLACEHOLDER 2>&1
```

Record `t_start` before the first attempt and `t_end` after the last.

This is a low-volume, benign simulation. It does not attempt to guess real passwords
and does not target any system outside the lab.

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Windows Security | 4625 | Five distinct `TargetUserName` values |
| Windows Security | 4624 (if any success) | Unexpected success is a finding |
| Splunk | Aggregated 4625 | `dc(TargetUserName)`, `count`, source |

## 6. Detection under test

DET-002 — password spraying. See
[`../../04-tool-mastery/detection-rules/failed-logons.md`](../../04-tool-mastery/detection-rules/failed-logons.md).

Expected behaviour: the alert fires when failures against multiple accounts exceed the
configured distinct-account threshold within the window. A single-account burst should
trigger DET-001, not DET-002, if the logic is correctly separated.

## 7. Evidence checklist

- [ ] Account creation output (sanitized).
- [ ] Command window showing the attempts.
- [ ] Splunk search showing distinct accounts and counts.
- [ ] Alert screenshot.
- [ ] Triage note explaining why spraying differs from a single-account brute force.
- [ ] KPI timing record.
- [ ] Cleanup confirmation.

## 8. Cleanup

```cmd
net use * /delete /y
net user soclab-spray1 /delete
net user soclab-spray2 /delete
net user soclab-spray3 /delete
net user soclab-spray4 /delete
net user soclab-spray5 /delete
```

Restore the snapshot if required.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Accounts targeted | `<record>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Distinct accounts observed | `<record>` |
| Triage outcome | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

- Did DET-001 also fire? If so, document the overlap.
- Did the rule distinguish spraying from a single-account burst?
- Was the source IP useful, or did local authentication hide it?
- What threshold would be appropriate in a real environment, and why?
