# DET-006 — Suspicious Outbound Connections

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect outbound connections from endpoints to uncommon destination ports or destinations
outside the approved baseline, which may indicate command and control, tool download or
data exfiltration.

## 2. Data source

| Item | Value |
|---|---|
| Index | `sysmon`, `suricata` (confirm) |
| Sourcetype | Sysmon operational; `suricata` |
| Event IDs | Sysmon 3; Suricata `flow` and `alert` |
| Required fields | `Image`, `User`, `DestinationIp`, `DestinationPort`, `Protocol`; Suricata `src_ip`, `dest_ip`, `dest_port` |
| Prerequisites | Sysmon network logging; Suricata capture and EVE JSON |

## 3. Query

### 3.1 Endpoint connections on uncommon ports

```spl
index=sysmon EventCode=3 earliest=-24h
| where DestinationPort IN (4444, 4445, 1337, 8080, 8443, 9001)
| stats count as connections
        values(DestinationIp) as destinations
        values(Image) as images
        by host, User, DestinationPort
| sort - connections
```

### 3.2 Connections outside private address ranges

```spl
index=sysmon EventCode=3 earliest=-24h
| where NOT (
    cidrmatch("10.0.0.0/8", DestinationIp)
    OR cidrmatch("172.16.0.0/12", DestinationIp)
    OR cidrmatch("192.168.0.0/16", DestinationIp)
    OR cidrmatch("127.0.0.0/8", DestinationIp))
| stats count as connections
        values(DestinationPort) as ports
        by host, Image, DestinationIp
| sort - connections
| head 100
```

### 3.3 Suricata flow correlation

```spl
index=suricata event_type=flow earliest=-24h
| where dest_port IN (4444, 4445, 1337, 8080, 8443, 9001)
| stats sum(flow.bytes_toserver) as bytes_out
        sum(flow.bytes_toclient) as bytes_in
        count as flows
        by src_ip, dest_ip, dest_port
| sort - bytes_out
```

### 3.4 Rare destination baseline

```spl
index=sysmon EventCode=3 earliest=-30d
| stats dc(host) as host_count count as connections by DestinationIp, DestinationPort
| where host_count <= 2
| sort host_count connections
```

A destination contacted by one or two hosts is not automatically malicious, but it is a
useful hunting lead.

## 4. Explanation

- Port-based detection is simple but low fidelity; many legitimate applications use
  non-standard ports.
- Private-range exclusion helps focus on external destinations, but the lab scenario uses
  a private destination by design.
- The Suricata flow query provides volume context, which is important for exfiltration.
- The rare-destination query identifies infrastructure that is unusual for the environment.
- A destination lookup table of approved services would improve fidelity.

## 5. Expected observable behaviour

During TS-006:

- Sysmon Event ID 3 from `curl.exe` or `powershell.exe` to `192.168.56.30:4444`.
- Suricata flow record for the same connection.
- Optional Suricata alert if the lab rule for port 4444 is enabled.
- The alert identifies the host, process, destination and port.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Command and Control | Application Layer Protocol | T1071 |
| Command and Control | Non-Application Layer Protocol | T1095 |
| Command and Control | Non-Standard Port | T1571 |
| Exfiltration | Exfiltration Over C2 Channel | T1041 |

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| Development servers | Applications use high ports | Document approved services |
| Backup and monitoring | Agents connect to management ports | Allow-list management infrastructure |
| Video or voice applications | Dynamic ports | Baseline application behaviour |
| Software updates | Vendor uses non-standard ports | Verify destination and signature |
| Security tools | Scanners and agents | Document tool destinations |
| Lab tests | Intentional connection | Mark as benign true positive |

Blocking a port globally is rarely appropriate. Prefer destination and process context.

## 8. Investigation recommendations

1. Identify the process, user and parent process.
2. Determine whether the destination is internal or external and who owns it.
3. Check the destination reputation and DNS resolution.
4. Review the volume and duration of the connection.
5. Look for beaconing or regular intervals.
6. Check for file downloads or uploads around the same time.
7. Review persistence and other hosts contacting the same destination.
8. Determine whether the process is signed and expected.
9. Isolate the host if command and control is suspected.
10. Preserve Sysmon, Suricata and DNS evidence.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-006 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |

## 10. Tuning and limitations

- Port lists become stale and are easy to evade.
- Encrypted traffic hides content; metadata remains useful.
- NAT and proxies can obscure the true destination.
- Private-range exclusion can miss internal lateral movement.
- Suricata may not classify traffic on non-standard ports.
- The lab destination is private, so external-range logic alone would not fire.
- Baselining requires stable, documented infrastructure data.

## 11. Evidence to collect

- Sysmon Event ID 3.
- Suricata flow or alert.
- Process and user context.
- Destination ownership or reputation.
- DNS query if available.
- Volume and duration.
- Alert screenshot and time.
- Triage decision.
- KPI timings.

## 12. References

- MITRE ATT&CK T1071:
  <https://attack.mitre.org/techniques/T1071/>
- MITRE ATT&CK T1571:
  <https://attack.mitre.org/techniques/T1571/>
- Suricata EVE JSON:
  <https://docs.suricata.io/en/latest/output/eve/eve-json-output.html>
- Splunk `cidrmatch`:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Cidrmatch>
