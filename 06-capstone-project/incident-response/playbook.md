# Capstone Incident Response Playbook

> **Document status:** Playbook prepared — not executed. Lab use only.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Trigger

This playbook applies when the Capstone scenario generates an alert or when unexpected
activity is observed in the lab.

## 2. Immediate actions

1. Record the alert time and source.
2. Do not delete or modify evidence.
3. Confirm the lab is isolated.
4. Identify the affected host and account.
5. Open an investigation record.
6. Notify the reviewer if the activity is unexpected.

## 3. Triage checklist

| Step | Action | Evidence |
|---|---|---|
| 1 | Read the alert and raw event | Alert screenshot |
| 2 | Confirm host, user and time | Event details |
| 3 | Check whether the activity is part of the approved scenario | Scenario document |
| 4 | Review related authentication events | Security log |
| 5 | Review process lineage and command lines | Sysmon 1 |
| 6 | Review network connections | Sysmon 3, Suricata |
| 7 | Review file activity | Sysmon 11 |
| 8 | Identify IOCs | IOC register |
| 9 | Assess severity | Severity framework |
| 10 | Decide response | Decision log |

## 4. Containment

### 4.1 Simulated host isolation

Options:

- Disconnect the VM network adapter.
- Apply a host firewall rule.
- Move the VM to an isolated network.

Record the method and time. Do not disrupt the host.

### 4.2 Account containment

- Disable the dedicated lab account.
- Revoke active sessions if applicable.
- Do not disable real or shared accounts.

### 4.3 Network containment

- Stop the lab listener.
- Block the lab port on the lab firewall.
- Confirm no other lab host is communicating with the destination.

## 5. Evidence preservation

| Evidence | Method |
|---|---|
| Security events | Splunk export or screenshot |
| Sysmon events | Splunk export or screenshot |
| PowerShell 4104 | Splunk export |
| Suricata alerts | EVE JSON excerpt |
| Process list | Screenshot or command output |
| Files | Copy with hash, do not alter original |
| Timeline | Analyst notes with UTC timestamps |

## 6. Eradication

- Remove canary files.
- Delete test accounts.
- Remove test services or scheduled tasks.
- Stop listeners.
- Confirm no persistence remains.

## 7. Recovery

- Restore the snapshot or baseline.
- Verify Splunk, Sysmon and Suricata are healthy.
- Generate a benign test event and confirm ingestion.
- Monitor for residual activity.

## 8. Communication template

```text
Incident: <ID>
Time detected (UTC): <record>
Affected: <host, account>
Summary: <facts>
Actions taken: <containment>
Current status: <contained / monitoring / recovered>
Decisions required: <record>
```

## 9. Closure

- Investigation report complete.
- Evidence registered.
- KPI calculated.
- Lessons learned recorded.
- Reviewer sign-off.
- Final report updated.

## 10. Stop conditions

Stop the exercise and escalate if:

- Activity affects the host or another network.
- A real account or credential is involved.
- A destructive action is about to occur.
- Evidence cannot be preserved.
- The lab isolation is uncertain.

## 11. Current state

This playbook has not been executed. It is a plan for a controlled, benign exercise.
