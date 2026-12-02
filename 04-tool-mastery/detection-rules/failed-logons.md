# DET-001 — Multiple Failed Logon Attempts

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect a burst of failed authentication attempts against a single account within a short
window, which may indicate brute force, a misconfigured service or credential guessing.

This detection is deliberately simple. It provides a starting point for triage, not a
conclusion.

## 2. Data source

| Item | Value |
|---|---|
| Index | `wineventlog` (confirm) |
| Sourcetype | `WinEventLog:Security` |
| Event ID | 4625 |
| Required fields | `_time`, `host`, `TargetUserName`, `IpAddress`, `LogonType`, `Status`, `SubStatus` |
| Prerequisites | Logon failure auditing enabled |

## 3. Query

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4625 earliest=-15m
| bin _time span=5m
| stats count as failures dc(IpAddress) as source_count values(IpAddress) as sources
        values(LogonType) as logon_types
        by _time, TargetUserName, ComputerName
| where failures >= 5
| sort - failures
```

Optional correlation with a subsequent success:

```spl
index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4625 OR EventCode=4624) earliest=-1h
| eval outcome=if(EventCode=4624, "success", "failure")
| stats count(eval(outcome="failure")) as failures
        count(eval(outcome="success")) as successes
        by TargetUserName, IpAddress, ComputerName
| where failures >= 5 AND successes >= 1
```

## 4. Explanation

- `bin _time span=5m` groups events into five-minute buckets.
- `stats ... by TargetUserName, ComputerName` counts failures per account and host.
- `where failures >= 5` applies the illustrative threshold.
- `dc(IpAddress)` and `values(LogonType)` provide context for triage.
- The optional query highlights a success following failures, which is more significant
  than failures alone.

The threshold and window must be tuned to the environment. Five failures in five minutes
may be normal for one organization and abnormal for another.

## 5. Expected observable behaviour

During TS-001:

- Five 4625 events for `soclab-target` on the Windows endpoint.
- `LogonType` likely 3 for local SMB authentication.
- `IpAddress` may be `127.0.0.1` or the local host.
- The alert fires once the threshold is met.
- The alert includes the account, host, count and source.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Credential Access | Brute Force | T1110 |

Sub-techniques such as password guessing, password spraying and credential stuffing may
apply. The detection alone does not distinguish intent.

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| User mistyping a password | A few failures, then success | Raise threshold or require a success correlation |
| Stale cached credentials | Service or scheduled task retries | Identify service accounts and exclude with documentation |
| Mapped drive with old password | Repeated network logons | Check `LogonType` and source |
| Vulnerability scanner | Authentication checks | Allow-list scanner accounts or sources |
| Application misconfiguration | Repeated failures from one host | Correlate with change records |
| Account lockout testing | Helpdesk activity | Coordinate with IT |

Do not suppress by username alone without understanding the cause.

## 8. Investigation recommendations

1. Confirm the 4625 events and inspect `Status` and `SubStatus`.
2. Identify the source IP and whether it is internal or external.
3. Check `LogonType`: interactive, network, batch or service.
4. Search for a successful 4624 for the same account and source.
5. Check for account lockout (4740) and other affected accounts.
6. Review the host for suspicious processes or scheduled tasks.
7. Determine whether the account is privileged or service-related.
8. Escalate if there is a success, many accounts targeted, or a privileged account.
9. Preserve the query and raw events as evidence.
10. Record timestamps for MTTD, MTTA and MTTR.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-001 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |

## 10. Tuning and limitations

- Local authentication may not reveal an external source IP.
- Thresholds can be evaded by slow, low-volume attempts.
- Distributed attempts across many sources may not be counted together.
- The rule does not distinguish brute force from a broken application.
- A successful logon after failures is more significant but requires correlation.
- Windows event volume and retention affect the search window.

## 11. Evidence to collect

- The SPL query and time range.
- Raw 4625 events.
- Alert screenshot with timestamp.
- Any related 4624 or 4740 events.
- Triage note and classification.
- KPI timing record.

## 12. References

- Microsoft Learn, Event 4625:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4625>
- MITRE ATT&CK T1110:
  <https://attack.mitre.org/techniques/T1110/>
- Splunk `stats` command:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Stats>
- Splunk `bin` command:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Bin>
