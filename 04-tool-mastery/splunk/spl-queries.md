# SPL Query Examples

> **Document status:** Example queries prepared — not validated against the lab.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. How to use this document

The queries below illustrate common SOC analysis patterns. Field names depend on the
installed Splunk add-ons and the source configuration. Validate each query against a
real event before relying on it.

Replace `<index>`, `<host>`, `<user>` and `<time range>` with actual values.

## 2. Authentication

### 2.1 Failed logons by account and source

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4625 earliest=-24h
| stats count as failures dc(IpAddress) as source_count values(IpAddress) as sources by TargetUserName, ComputerName
| sort - failures
```

### 2.2 Successful logons after failures

```spl
index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4625 OR EventCode=4624) earliest=-24h
| eval outcome=if(EventCode=4624, "success", "failure")
| stats count by TargetUserName, outcome, IpAddress
| sort TargetUserName
```

### 2.3 Logon type distribution

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4624 earliest=-7d
| stats count by LogonType, TargetUserName
| sort - count
```

Logon type reference: 2 interactive, 3 network, 10 remote interactive, 5 service,
4 batch. Confirm against Microsoft documentation.

## 3. Process and endpoint activity

### 3.1 Rare process images

```spl
index=sysmon EventCode=1 earliest=-7d
| stats count by Image
| sort count
| head 50
```

### 3.2 Parent-child process pairs

```spl
index=sysmon EventCode=1 earliest=-24h
| stats count by ParentImage, Image
| sort - count
```

### 3.3 PowerShell command lines

```spl
index=sysmon EventCode=1 Image="*\\powershell.exe" earliest=-24h
| table _time host User ParentImage CommandLine
| sort _time
```

### 3.4 Encoded PowerShell

```spl
index=sysmon EventCode=1 Image="*\\powershell.exe" earliest=-24h
| eval cmd=lower(CommandLine)
| where like(cmd, "%-encodedcommand%") OR like(cmd, "%-enc %")
| table _time host User ParentImage CommandLine
```

### 3.5 Script block content

```spl
index=wineventlog sourcetype="WinEventLog:PowerShell" EventCode=4104 earliest=-24h
| eval script=lower(ScriptBlockText)
| where match(script, "(downloadstring|invoke-expression|frombase64string|net[.]webclient|amsi|bypass)")
| table _time host ScriptBlockText
```

If `ScriptBlockText` is not extracted, inspect the raw `Message` field and adjust the
query.

## 4. Network activity

### 4.1 Top network destinations

```spl
index=sysmon EventCode=3 earliest=-24h
| stats count by Image, DestinationIp, DestinationPort
| sort - count
| head 50
```

### 4.2 Connections to uncommon ports

```spl
index=sysmon EventCode=3 earliest=-24h
| where DestinationPort IN (4444, 4445, 1337, 8080, 8443)
| stats count by host, Image, DestinationIp, DestinationPort
| sort - count
```

### 4.3 DNS queries

```spl
index=sysmon EventCode=22 earliest=-24h
| stats count by QueryName, Image
| sort - count
| head 100
```

### 4.4 Suricata alerts

```spl
index=suricata event_type=alert earliest=-24h
| stats count by alert.signature, alert.severity, src_ip, dest_ip
| sort - count
```

### 4.5 Suricata flows to a destination

```spl
index=suricata event_type=flow dest_ip=<ip> earliest=-24h
| stats sum(flow.bytes_toserver) as bytes_out sum(flow.bytes_toclient) as bytes_in by src_ip, dest_port
```

## 5. File and registry activity

### 5.1 Files created with suspicious extensions

```spl
index=sysmon EventCode=11 earliest=-24h
| eval ext=lower(replace(TargetFilename, "^.*[.]", ""))
| eval ext=lower(ext)
| where ext IN ("locked", "encrypted", "crypt", "enc")
| stats count values(TargetFilename) as files by host, Image
| sort - count
```

### 5.2 Registry persistence locations

```spl
index=sysmon (EventCode=12 OR EventCode=13 OR EventCode=14) earliest=-24h
| where like(lower(TargetObject), "%\\currentversion\\run%") OR like(lower(TargetObject), "%\\currentversion\\runonce%")
| table _time host Image TargetObject Details
```

### 5.3 Service installation

```spl
index=wineventlog sourcetype="WinEventLog:System" EventCode=7045 earliest=-24h
| table _time host ServiceName ImagePath ServiceType StartType
```

## 6. Account and privilege activity

### 6.1 Account creation

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4720 earliest=-24h
| table _time host SubjectUserName TargetUserName
```

### 6.2 Privileged group changes

```spl
index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4728 OR EventCode=4732 OR EventCode=4756) earliest=-24h
| table _time host SubjectUserName MemberName TargetUserName
```

### 6.3 Special privileges assigned

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4672 earliest=-24h
| stats count by SubjectUserName, ComputerName
| sort - count
```

## 7. Correlation patterns

### 7.1 New account followed by privileged group addition

```spl
index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4720 OR EventCode=4732) earliest=-24h
| eval action=if(EventCode=4720, "created", "group_add")
| eval account=coalesce(MemberName, TargetUserName)
| stats values(action) as actions min(_time) as first max(_time) as last by account, ComputerName
| where mvcount(actions) > 1 AND (last - first) <= 600
```

### 7.2 Failed logons followed by success

```spl
index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4625 OR EventCode=4624) earliest=-1h
| eval outcome=if(EventCode=4624, "success", "failure")
| stats count(eval(outcome="failure")) as failures count(eval(outcome="success")) as successes by TargetUserName, IpAddress
| where failures >= 5 AND successes >= 1
```

## 8. Ingestion health

### 8.1 Events by host

```spl
index=* earliest=-24h
| stats count by host
| sort - count
```

### 8.2 Last event by source

```spl
index=* earliest=-24h
| stats max(_time) as last_event by host, source
| eval age_minutes=round((now() - last_event)/60, 1)
| sort - age_minutes
```

### 8.3 Licence usage

```spl
index=_internal source=*license_usage.log* earliest=-7d
| stats sum(b) as bytes by pool
```

Field names for licence usage vary by version. Verify against the Splunk documentation.

## 9. Query quality notes

- Use a bounded time range; avoid unbounded searches.
- Filter early with indexed fields such as `index`, `sourcetype` and `EventCode`.
- Avoid leading wildcards in `search` where possible.
- Use `stats` instead of `transaction` for large datasets when appropriate.
- Validate field extraction before tuning thresholds.
- Document the query version used for each detection.

## 10. References

- Splunk Search Reference:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference>
- Splunk SPL commands:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Commands>
- Splunk Common Information Model:
  <https://docs.splunk.com/Documentation/Splunk/latest/CIM>
