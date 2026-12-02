# Splunk Data Sources

> **Document status:** Prepared reference — source inventory to be confirmed in the lab.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Data source inventory

| Source | Channel or path | Sourcetype | Index | Owner | Retention |
|---|---|---|---|---|---|
| Windows Security | `Security` | `WinEventLog:Security` | `wineventlog` | Lab owner | `<record>` |
| Windows System | `System` | `WinEventLog:System` | `wineventlog` | Lab owner | `<record>` |
| PowerShell Operational | `Microsoft-Windows-PowerShell/Operational` | `WinEventLog:PowerShell` | `wineventlog` | Lab owner | `<record>` |
| Sysmon Operational | `Microsoft-Windows-Sysmon/Operational` | `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` | `sysmon` | Lab owner | `<record>` |
| Suricata EVE | `/var/log/suricata/eve.json` | `suricata` | `suricata` | Lab owner | `<record>` |
| Linux authentication | `/var/log/auth.log` or journald | `linux_secure` | `lab` | Lab owner | `<record>` |
| Splunk internal | `_internal` | `splunkd` | `_internal` | Lab owner | `<record>` |

## 2. Onboarding checklist

For each source:

- [ ] Source is enabled and collecting.
- [ ] Events arrive within the expected delay.
- [ ] Timestamp is parsed correctly.
- [ ] Host and source fields are populated.
- [ ] Required security fields are extracted.
- [ ] Time zone is consistent.
- [ ] Retention is configured.
- [ ] Access is restricted to authorized users.
- [ ] A sample event is captured as evidence.
- [ ] Ingestion health is monitored.

## 3. Field validation

| Source | Fields to verify |
|---|---|
| Windows Security | `EventCode`, `TargetUserName`, `SubjectUserName`, `IpAddress`, `LogonType`, `ComputerName`, `CommandLine` |
| PowerShell | `EventCode`, `ScriptBlockText`, `Message`, `ComputerName` |
| Sysmon | `EventCode`, `Image`, `ParentImage`, `CommandLine`, `User`, `DestinationIp`, `DestinationPort`, `TargetFilename` |
| Suricata | `event_type`, `src_ip`, `dest_ip`, `dest_port`, `proto`, `alert.signature`, `alert.signature_id`, `flow.bytes_toserver` |

Field names may differ depending on the add-on and version. Confirm with:

```spl
index=<index> sourcetype=<sourcetype> | head 1
```

Then inspect the event fields in the Splunk interface.

## 4. Time synchronization

All sources must use the same time reference. Check:

```spl
index=* earliest=-15m
| eval lag_seconds = now() - _indextime
| stats max(lag_seconds) as max_lag by host, source
| sort - max_lag
```

This is an example. Interpret lag carefully: `_indextime` reflects indexing time, not
the event time, and a large lag may indicate a forwarding or parsing delay.

## 5. Data quality issues

| Issue | Symptom | Action |
|---|---|---|
| Wrong timestamp | Events appear at the wrong time | Fix `TIME_FORMAT` and time zone |
| Missing fields | Searches return null | Install or configure the correct add-on |
| Duplicate events | Counts are inflated | Check multiple inputs or forwarders |
| Truncated events | Command lines or messages cut off | Adjust `TRUNCATE` or event line breaking |
| Silent source | No recent events | Check forwarder, network and service |
| Licence overuse | Ingestion warnings | Reduce inputs or clean lab data |

## 6. Evidence

- Input configuration.
- Sample event from each source.
- Field list for a representative event.
- Ingestion health search result.
- Any parsing issue and resolution.

## 7. References

- Splunk data inputs:
  <https://docs.splunk.com/Documentation/Splunk/latest/Data>
- Splunk sourcetypes:
  <https://docs.splunk.com/Documentation/Splunk/latest/Data/ConfigureSourcetypes>
- Splunk Add-on for Microsoft Windows:
  <https://splunkbase.splunk.com/app/742>
