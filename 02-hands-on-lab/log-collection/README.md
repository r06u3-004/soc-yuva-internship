# Log Collection

> **Document status:** Collection plan prepared — no source connected yet.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Objective

Collect the telemetry required to detect, investigate and measure the seven lab
scenarios, while keeping ingestion within the Splunk licence and preserving event
context.

## 2. Source inventory

| Source | Channel or path | Sourcetype (to confirm) | Index | Required for |
|---|---|---|---|---|
| Windows Security | `Security` | `WinEventLog:Security` | `wineventlog` | TS-001, TS-002, TS-005 |
| Windows System | `System` | `WinEventLog:System` | `wineventlog` | Service and system events |
| PowerShell Operational | `Microsoft-Windows-PowerShell/Operational` | `WinEventLog:PowerShell` | `wineventlog` | TS-003 |
| Sysmon Operational | `Microsoft-Windows-Sysmon/Operational` | `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` | `sysmon` | TS-003 to TS-007 |
| Suricata EVE | `/var/log/suricata/eve.json` | `suricata` | `suricata` | TS-006 |
| Linux authentication | `/var/log/auth.log` or journald | `linux_secure` | `lab` | Optional context |
| Splunk internal | `_internal` | `splunkd` | `_internal` | Ingestion health |

Sourcetype names depend on the installed Splunk add-ons. Confirm them with a sample
event and record the actual values.

## 3. Collection architecture

```text
Windows endpoint
  Security / System / PowerShell / Sysmon
        |
        | Universal Forwarder (TCP 9997)
        v
Splunk Enterprise on soc-lin01
        ^
        | File monitor
Suricata eve.json
```

If a Universal Forwarder is not used, configure a Splunk light forwarder or another
documented collection method. Do not send unencrypted logs across an untrusted network.
The lab network is isolated, but the design should still be explicit.

## 4. Collection configuration

### 4.1 Windows inputs

```ini
[WinEventLog://Security]
disabled = 0
index = wineventlog

[WinEventLog://System]
disabled = 0
index = wineventlog

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = wineventlog

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon
```

### 4.2 Suricata input

```ini
[monitor:///var/log/suricata/eve.json]
disabled = 0
index = suricata
sourcetype = suricata
```

### 4.3 Time synchronization

All sources must use the same time source. Verify:

```powershell
w32tm /query /status
```

```bash
timedatectl status
```

Record the time zone and any offset.

## 5. Ingestion verification

| Check | Search | Expected |
|---|---|---|
| Security events | `index=wineventlog sourcetype="WinEventLog:Security"` | Events from the Windows host |
| Sysmon events | `index=sysmon` | Process and network events |
| PowerShell events | `index=wineventlog EventCode=4104` | Script block events |
| Suricata events | `index=suricata` | EVE JSON events |
| Host coverage | `index=* \| stats count by host` | All expected hosts present |
| Source freshness | `index=* \| stats max(_time) by source` | Recent timestamps |

## 6. Ingestion health monitoring

Create a simple dashboard or scheduled search for:

- Events per host over time.
- Last event time per source.
- Forwarder status.
- Splunk licence usage.
- Parsing errors.
- Suricata capture drops.

Example SPL for source freshness:

```spl
index=* earliest=-24h
| stats max(_time) as last_event by host, source
| eval age_minutes = round((now() - last_event) / 60, 1)
| sort - age_minutes
```

This is example logic. Validate field availability and thresholds in the lab.

## 7. Data reduction

To stay within the free licence:

- Collect only the channels and event IDs required by the scenarios where possible.
- Avoid debug or verbose application logs.
- Use blacklists for known noisy events after documenting the exclusion.
- Keep retention short for raw lab data and export evidence before deletion.
- Monitor licence usage before each scenario.

Do not reduce data so aggressively that investigations lose necessary context.

## 8. Retention and evidence

| Data | Minimum retention | Evidence action |
|---|---|---|
| Raw events | Duration of the task plus review | Export relevant searches |
| Screenshots | Permanent in repository | Register evidence ID |
| Search results | Until report is submitted | Export CSV or screenshot |
| Suricata alerts | Duration of the task | Export relevant alerts |
| KPI timing records | Permanent | Store in KPI results |

## 9. Collection checklist

- [ ] Windows Security events arrive in Splunk.
- [ ] Windows System events arrive in Splunk.
- [ ] PowerShell 4104 events arrive in Splunk.
- [ ] Sysmon events arrive in Splunk.
- [ ] Suricata EVE JSON arrives in Splunk.
- [ ] Host and source names are consistent.
- [ ] Time synchronization is verified.
- [ ] Licence usage is within limits.
- [ ] Ingestion health search is saved.
- [ ] Sample events are captured as evidence.

## 10. References

- Splunk Documentation, data inputs:
  <https://docs.splunk.com/Documentation/Splunk/latest/Data>
- Splunk Universal Forwarder:
  <https://docs.splunk.com/Documentation/Forwarder>
- Microsoft Learn, Windows event log:
  <https://learn.microsoft.com/windows/win32/eventlog/event-logging>
- Suricata EVE JSON:
  <https://docs.suricata.io/en/latest/output/eve/eve-json-output.html>
