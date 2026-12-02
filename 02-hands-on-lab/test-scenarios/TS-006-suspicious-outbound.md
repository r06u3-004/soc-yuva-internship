# TS-006 — Suspicious Outbound Connection

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-006 |
| Scenario | Outbound connection from the Windows endpoint to a lab listener on port 4444 |
| ATT&CK | T1071 — Application Layer Protocol; T1095 — Non-Application Layer Protocol |
| Detection | DET-006 |
| Risk | Low |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-006` |

## 2. Objective

Generate a controlled outbound connection to a lab-owned listener on a non-standard
port, then verify that endpoint and network telemetry identify the connection and that
the SIEM produces an actionable alert.

## 3. Preconditions

- Windows endpoint and Linux server can communicate on the isolated lab network.
- Sysmon Event ID 3 is collected.
- Suricata captures traffic on the lab interface and writes `eve.json`.
- Splunk receives Sysmon and Suricata events.
- Port 4444 is unused on the Linux server.
- Snapshot `pre-ts-006` exists.
- No internet access is required or used.

Port 4444 is used only as a lab marker because it is commonly associated with remote
access tooling. The listener is benign and owned by the lab.

## 4. Procedure

### 4.1 Start the listener on the Linux server

```bash
python3 -m http.server 4444 --bind 192.168.56.30
```

Record `t_start` immediately before generating the connection.

### 4.2 Generate the connection from Windows

```powershell
curl.exe -s -o NUL http://192.168.56.30:4444/
```

Alternative:

```powershell
Invoke-WebRequest -Uri "http://192.168.56.30:4444/" -UseBasicParsing | Out-Null
```

Record `t_end` after the request completes.

### 4.3 Stop the listener

Press `Ctrl+C` in the Linux terminal after evidence is captured.

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Sysmon | 3 | `Image=curl.exe` or `powershell.exe`, `DestinationIp=192.168.56.30`, `DestinationPort=4444` |
| Suricata | flow | Source and destination, port 4444, bytes and timestamps |
| Suricata | alert (if test rule enabled) | Custom lab signature for port 4444 |
| Splunk | Correlated events | Endpoint process and network flow |

## 6. Detection under test

DET-006 — suspicious outbound connection. See
[`../../04-tool-mastery/detection-rules/outbound-connections.md`](../../04-tool-mastery/detection-rules/outbound-connections.md).

Expected behaviour: the alert fires on an outbound connection to a non-standard port or
a destination outside the approved lab baseline. Document whether the rule depends on
Sysmon, Suricata or both.

## 7. Evidence checklist

- [ ] Listener command and output.
- [ ] Windows connection command.
- [ ] Sysmon Event ID 3.
- [ ] Suricata flow or alert in `eve.json`.
- [ ] Splunk search and alert.
- [ ] Triage note.
- [ ] KPI timing record.
- [ ] Listener stopped.

## 8. Cleanup

Stop the listener. Confirm no process remains:

```bash
ss -lntp | grep 4444
```

Restore the snapshot if required.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Source host and IP | `<record>` |
| Destination host and IP | `<record>` |
| Destination port | `<record>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Telemetry sources that observed the connection | `<record>` |
| Triage outcome | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

- Did endpoint and network telemetry agree on timing and destination?
- Was the destination resolvable to a hostname, or only an IP address?
- Would the rule fire on legitimate administrative traffic to the same port?
- What baselining is needed before using this logic in production?
