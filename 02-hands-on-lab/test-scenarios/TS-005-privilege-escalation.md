# TS-005 — Privilege Escalation Indicators

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-005 |
| Scenario | Local account creation followed by administrative group membership |
| ATT&CK | T1136.001 — Create Local Account; T1098 — Account Manipulation |
| Detection | DET-005 |
| Risk | Medium |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-005` |

## 2. Objective

Create a dedicated local lab account, add it to the local Administrators group, verify
the resulting security events, and confirm that the SIEM correlates the two actions.

## 3. Preconditions

- Windows lab endpoint with administrative access.
- Security auditing enabled for account management.
- Splunk receives Event IDs 4720, 4732, 4733 and 4672.
- Test account name is not already in use.
- Snapshot `pre-ts-005` exists.
- Lab network is isolated.

This scenario modifies local accounts. It must be executed only on the dedicated lab VM.
The account is deleted during cleanup.

## 4. Procedure

Record `t_start` before the first command. Run in an elevated Command Prompt:

```cmd
net user soclab-escalation LAB_PASSWORD_PLACEHOLDER /add
net localgroup administrators soclab-escalation /add
```

Verify membership:

```cmd
net localgroup administrators
```

To generate a 4672 special-privileges event, open a new session as the new account if
practical, or document that 4672 was not generated. Do not leave the account enabled.

Record `t_end` after the verification.

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Windows Security | 4720 | New account `soclab-escalation` |
| Windows Security | 4732 | Member added to `Administrators` |
| Windows Security | 4672 (conditional) | Special privileges assigned to the new account |
| Windows Security | 4726 (cleanup) | Account deleted |
| Windows Security | 4733 (cleanup) | Member removed from group |

## 6. Detection under test

DET-005 — privilege escalation indicators. See
[`../../04-tool-mastery/detection-rules/privilege-escalation.md`](../../04-tool-mastery/detection-rules/privilege-escalation.md).

Expected behaviour: the alert fires when account creation is followed by privileged
group membership within the configured window. Record the actual sequence and timing.

## 7. Evidence checklist

- [ ] Account creation output.
- [ ] Group membership output.
- [ ] Security events 4720 and 4732.
- [ ] Splunk correlation and alert.
- [ ] Triage note with severity rationale.
- [ ] KPI timing record.
- [ ] Cleanup evidence (4726 and 4733).

## 8. Cleanup

```cmd
net localgroup administrators soclab-escalation /remove
net user soclab-escalation /delete
```

Confirm the account no longer exists:

```cmd
net user soclab-escalation
```

The command should report that the user name could not be found.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Account created | `<record>` |
| 4720 observed | `<yes/no>` |
| 4732 observed | `<yes/no>` |
| 4672 observed | `<yes/no/not attempted>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Triage outcome and severity | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

- Did the SIEM correlate the events, or did it require manual search?
- Was the alert distinguishable from legitimate helpdesk account creation?
- Did cleanup generate the expected events?
- What approval or change-control context would be needed in production?
