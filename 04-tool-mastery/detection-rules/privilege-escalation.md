# DET-005 — Privilege Escalation Indicators

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect the creation of a local account followed by its addition to a privileged group,
and highlight special-privilege assignments that may indicate unauthorized escalation or
persistence.

## 2. Data source

| Item | Value |
|---|---|
| Index | `wineventlog` (confirm) |
| Sourcetype | `WinEventLog:Security` |
| Event IDs | 4720, 4726, 4728, 4732, 4733, 4756, 4672 |
| Required fields | `_time`, `host`, `SubjectUserName`, `TargetUserName`, `MemberName`, `PrivilegeList` |
| Prerequisites | Account management and logon auditing enabled |

## 3. Query

### 3.1 Account creation followed by privileged group addition

```spl
index=wineventlog sourcetype="WinEventLog:Security"
    (EventCode=4720 OR EventCode=4732 OR EventCode=4728 OR EventCode=4756) earliest=-24h
| eval action=case(
    EventCode=4720, "account_created",
    EventCode=4732 OR EventCode=4728 OR EventCode=4756, "privileged_group_add",
    true(), "other")
| eval account=coalesce(MemberName, TargetUserName)
| stats values(action) as actions
        values(TargetUserName) as target_names
        values(SubjectUserName) as actors
        min(_time) as first_seen
        max(_time) as last_seen
        by account, ComputerName
| where mvcount(actions) > 1 AND (last_seen - first_seen) <= 600
| sort - last_seen
```

### 3.2 Special privileges assigned

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4672 earliest=-24h
| stats count by SubjectUserName, ComputerName
| sort - count
```

### 3.3 New account summary

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4720 earliest=-7d
| table _time host SubjectUserName TargetUserName
| sort - _time
```

## 4. Explanation

- 4720 records account creation.
- 4732 records addition to a local group; 4728 and 4756 cover global and universal groups.
- `coalesce(MemberName, TargetUserName)` normalizes the account field because the event
  schemas differ.
- The correlation requires both actions within ten minutes, which is unusual for normal
  onboarding but common for attacker persistence.
- 4672 provides context on special privileges but is high volume and not sufficient alone.

The ten-minute window is illustrative. A real environment should baseline helpdesk
provisioning.

## 5. Expected observable behaviour

During TS-005:

- Event 4720 for `soclab-escalation`.
- Event 4732 adding the account to `Administrators`.
- Event 4672 if a new logon session is created for the account.
- The alert identifies the account, actor, host and sequence.
- Cleanup produces 4733 and 4726.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Persistence | Create Account: Local Account | T1136.001 |
| Persistence | Account Manipulation | T1098 |
| Privilege Escalation | Valid Accounts: Local Accounts | T1078.003 |

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| Helpdesk onboarding | Account creation and group addition | Correlate with ticket and approved actor |
| Software installation | Creates service accounts | Baseline installer behaviour |
| IT automation | Bulk account provisioning | Allow-list approved automation accounts |
| Lab testing | Intentional test | Document as benign true positive |
| Group policy preference | Adds users to groups | Review policy and change records |

Actors and change context are more reliable than account names alone.

## 8. Investigation recommendations

1. Identify who created the account and when.
2. Determine whether a change ticket or onboarding request exists.
3. Check the account's logon activity and source.
4. Review group membership and other privilege changes.
5. Check for additional accounts or persistence.
6. Inspect the host for suspicious processes around the same time.
7. Determine whether the account is still active.
8. Escalate if the actor is unauthorized or the account is used interactively.
9. Preserve events 4720, 4732, 4672 and related logons.
10. Record KPI timings.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-005 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |

## 10. Tuning and limitations

- Field names differ across event IDs.
- Legitimate provisioning can match the pattern.
- 4672 is high volume and includes legitimate administrative logons.
- Local account activity may not appear on domain controllers.
- Attackers can add existing accounts to groups without creating new ones.
- The correlation window may miss slow escalation.

## 11. Evidence to collect

- Events 4720, 4732, 4672.
- Actor and account names.
- Change ticket or approval, if any.
- Logon activity for the new account.
- Cleanup events.
- Alert screenshot and time.
- Triage decision and severity.

## 12. References

- MITRE ATT&CK T1136.001:
  <https://attack.mitre.org/techniques/T1136/001/>
- MITRE ATT&CK T1098:
  <https://attack.mitre.org/techniques/T1098/>
- Microsoft Learn, Event 4720:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4720>
- Microsoft Learn, Event 4732:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4732>
- Microsoft Learn, Event 4672:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4672>
