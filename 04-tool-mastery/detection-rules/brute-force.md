# DET-002 — Brute-Force and Password Spraying

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect password spraying, where an actor attempts a small number of common passwords
against many accounts to avoid lockout thresholds. Distinguish this pattern from a
single-account brute-force burst.

## 2. Data source

| Item | Value |
|---|---|
| Index | `wineventlog` (confirm) |
| Sourcetype | `WinEventLog:Security` |
| Event IDs | 4625 (failure), 4624 (success) |
| Required fields | `_time`, `host`, `TargetUserName`, `IpAddress`, `LogonType`, `Status` |
| Prerequisites | Logon failure auditing enabled |

## 3. Query

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4625 earliest=-30m
| bin _time span=10m
| stats count as failures
        dc(TargetUserName) as account_count
        values(TargetUserName) as targeted_accounts
        values(IpAddress) as sources
        by _time, ComputerName, IpAddress
| where account_count >= 5 AND failures >= 5
| sort - account_count
```

Optional success correlation:

```spl
index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4625 OR EventCode=4624) earliest=-1h
| eval outcome=if(EventCode=4624, "success", "failure")
| stats count(eval(outcome="failure")) as failures
        count(eval(outcome="success")) as successes
        dc(eval(if(outcome="failure", TargetUserName, null()))) as failed_accounts
        by IpAddress, ComputerName
| where failed_accounts >= 5
| sort - failures
```

## 4. Explanation

- The primary query groups failures by source and ten-minute window.
- `dc(TargetUserName)` counts distinct accounts, which is the key spraying signal.
- A single account with many failures is better handled by DET-001.
- A high account count with a low failure count per account is characteristic of spraying.
- The success correlation identifies whether any attempt succeeded.

The thresholds are illustrative. A real environment needs a baseline of helpdesk,
service account and user behavior.

## 5. Expected observable behaviour

During TS-002:

- Five 4625 events for five distinct `soclab-spray*` accounts.
- The same source and host for all attempts.
- `account_count >= 5` and `failures >= 5`.
- The alert identifies the targeted accounts and source.
- DET-001 may or may not fire depending on its grouping and threshold.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Credential Access | Brute Force: Password Spraying | T1110.003 |

Related: T1110.001 Password Guessing, T1110.004 Credential Stuffing.

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| Misconfigured application | Tries many accounts with an old password | Identify the source host and application owner |
| Helpdesk bulk provisioning | Multiple accounts failing during setup | Correlate with change tickets |
| Directory synchronization | Repeated failures across accounts | Document and exclude the service |
| Vulnerability scanner | Credential checks | Allow-list scanner source |
| Shared workstation with stale profiles | Several users fail after a password change | Check timing and source |

Excluding a whole source IP can hide a real attack. Prefer scoped, documented exceptions.

## 8. Investigation recommendations

1. List the targeted accounts and their privilege level.
2. Identify the source host and IP; determine whether it is internal.
3. Check whether any attempt succeeded (4624) for the targeted accounts.
4. Look for account lockouts (4740) and helpdesk activity.
5. Review the source host for malware or unauthorized tooling.
6. Check other hosts for the same source or account pattern.
7. Determine whether the account list suggests insider knowledge or enumeration.
8. Escalate immediately if a privileged account succeeds.
9. Preserve the account list and raw events.
10. Record timestamps for KPI measurement.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-002 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |

## 10. Tuning and limitations

- Spraying can stay below lockout thresholds and below detection thresholds.
- Distributed sources may evade per-source grouping.
- The rule does not detect password reuse against external services.
- Account naming conventions can affect distinct-account counts.
- Local logon events may not expose the true external source.
- The rule may overlap with DET-001; document the intended separation.

## 11. Evidence to collect

- Query and time range.
- Account list with counts.
- Raw 4625 events.
- Any 4624 success.
- Source host and IP context.
- Triage note and severity.
- KPI timings.

## 12. References

- MITRE ATT&CK T1110.003:
  <https://attack.mitre.org/techniques/T1110/003/>
- Microsoft Learn, Event 4625:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4625>
- CISA, account security guidance:
  <https://www.cisa.gov/secure-our-world/use-strong-passwords>
- Splunk `dc` function:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Stats>
