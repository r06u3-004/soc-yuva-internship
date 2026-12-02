# Splunk Enterprise Installation

> **Document status:** Procedure prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Install Splunk Enterprise on the Linux lab server and configure it to receive events
from the Windows endpoint and the Suricata sensor.

## 2. Prerequisites

- Ubuntu Server LTS VM with a static lab address.
- Administrative access (`sudo`).
- Splunk Enterprise installation package from the official Splunk website.
- Free licence acknowledgement, or a lab licence with sufficient ingestion.
- Ports 8000 (web), 8089 (management) and 9997 (receiving) available on the lab network.

## 3. Installation outline

The exact package name and commands depend on the Splunk version and platform. Record
the version used.

```bash
# Example only: replace <package> with the downloaded file name.
sudo dpkg -i <package>.deb
sudo /opt/splunk/bin/splunk start --accept-license
sudo /opt/splunk/bin/splunk enable boot-start
```

For a `.tgz` package, extract it and run `splunk start` from the extracted `bin`
directory. Follow the official Splunk installation documentation for the selected
version.

## 4. Initial configuration

### 4.1 Web access

Open `http://<splunk-ip>:8000` from the lab host and sign in with the administrative
account created during installation.

### 4.2 Receiving port

Enable receiving on TCP 9997:

```text
Settings > Forwarding and receiving > Receive data > Configure receiving > New receiving port
```

Or via CLI:

```bash
sudo /opt/splunk/bin/splunk enable listen 9997
```

### 4.3 Indexes

Create indexes for the lab. Example names:

| Index | Source |
|---|---|
| `wineventlog` | Windows Security, System and PowerShell |
| `sysmon` | Sysmon operational channel |
| `suricata` | Suricata EVE JSON |
| `lab` | Optional test or script output |

Record the actual names in [`../environment.md`](../environment.md). Use the same names
in detection queries.

### 4.4 Time zone

Set the search and display time zone to UTC for consistent analysis. Document the
setting.

## 5. Data inputs

### 5.1 Windows event logs

On the Windows endpoint, install the Universal Forwarder and configure inputs:

```ini
[WinEventLog://Security]
disabled = 0
index = wineventlog

[WinEventLog://System]
disabled = 0
index = wineventlog

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = wineventlog
```

The exact `sourcetype` values depend on the Splunk add-on installed. Verify field
extraction with a sample event.

### 5.2 Suricata EVE JSON

On the Linux server, add a file input for `/var/log/suricata/eve.json` with
` sourcetype=suricata` (or the sourcetype provided by the Splunk add-on). Verify that
JSON fields are extracted.

### 5.3 Local verification event

Generate a benign test event and confirm it is searchable:

```bash
logger "SOC-LAB-SPLUNK-INSTALL-CHECK"
```

Search in Splunk:

```spl
index=* "SOC-LAB-SPLUNK-INSTALL-CHECK"
```

## 6. Verification

| Check | Command or action | Expected result |
|---|---|---|
| Service running | `sudo /opt/splunk/bin/splunk status` | Splunk is running |
| Web interface | Open port 8000 | Login page displayed |
| Receiving port | `ss -lntp \| grep 9997` | Port listening |
| Licence | Settings > Licensing | Within licence |
| Windows data | Search `index=wineventlog` | Events present |
| Sysmon data | Search `index=sysmon` | Sysmon events present |
| Suricata data | Search `index=suricata` | EVE JSON events present |
| Time | Compare event time with source time | Consistent |

## 7. Common issues

| Issue | Likely cause | Resolution |
|---|---|---|
| No Windows events | Forwarder not running or output not configured | Check forwarder service and `outputs.conf` |
| Wrong fields | Missing add-on or incorrect sourcetype | Install the appropriate add-on and verify parsing |
| Licence exceeded | Too many verbose inputs | Reduce inputs or clean lab data |
| Suricata JSON not parsed | Wrong sourcetype or format | Verify JSON parsing and timestamp extraction |
| Events out of order | Clock drift | Configure NTP on all VMs |

## 8. Evidence

- Splunk version and installation source.
- Receiving port configuration screenshot.
- Index list.
- Search showing one event from each source.
- Licence status.
- Any errors and their resolution.

## 9. References

- Splunk Enterprise installation manual:
  <https://docs.splunk.com/Documentation/Splunk/latest/Installation>
- Splunk forwarding and receiving:
  <https://docs.splunk.com/Documentation/Splunk/latest/Data>
- Splunk Universal Forwarder:
  <https://docs.splunk.com/Documentation/Forwarder>
