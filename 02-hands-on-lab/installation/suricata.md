# Suricata Installation and Configuration

> **Document status:** Procedure prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Install Suricata on the Linux lab server as a passive network IDS and send its EVE JSON
output to Splunk.

## 2. Prerequisites

- Ubuntu Server LTS VM with a second network interface connected to the lab segment, or
  a mirror/span source.
- Administrative access.
- Suricata package or official repository.
- Internet access for installation and rule updates, disabled before tests.
- A Splunk input for the EVE JSON file.

## 3. Installation outline

```bash
sudo apt update
sudo apt install -y suricata
suricata --build-info
```

The available version depends on the distribution repository. Record the installed
version and source.

## 4. Configuration

### 4.1 Interface

Edit `/etc/suricata/suricata.yaml`:

```yaml
af-packet:
  - interface: <lab-interface>
    cluster-id: 99
    cluster-type: cluster_flow
    defrag: yes
```

Use the actual interface name from `ip link`. A management interface must not be used
for capture unless it also carries the monitored traffic.

### 4.2 HOME_NET

```yaml
vars:
  address-groups:
    HOME_NET: "[192.168.56.0/24]"
    EXTERNAL_NET: "!$HOME_NET"
```

Adjust to the actual lab subnet.

### 4.3 EVE JSON output

Ensure the `eve-log` output is enabled:

```yaml
outputs:
  - eve-log:
      enabled: yes
      filetype: regular
      filename: eve.json
      types:
        - alert
        - http
        - dns
        - tls
        - flow
        - netflow
```

The exact configuration depends on the Suricata version. Keep the output types needed
for the lab and document any changes.

### 4.4 Rule set

Update rules when internet access is enabled:

```bash
sudo suricata-update
sudo suricata-update list-sources
```

Enable a source only if it is appropriate for the lab. Record the rule set version and
update date. For repeatable tests, consider pinning a rule set version.

## 5. Validation

Check the configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Start or restart the service:

```bash
sudo systemctl restart suricata
sudo systemctl status suricata
```

Verify EVE output:

```bash
sudo tail -f /var/log/suricata/eve.json
```

Generate benign traffic from the Windows VM and confirm flow or DNS records.

## 6. Test rule

Add a local test rule to confirm the pipeline, for example an ICMP alert:

```text
alert icmp any any -> $HOME_NET any (msg:"LAB TEST - ICMP to home net";
  itype:8; sid:9000001; rev:1;)
```

Place local rules in `local.rules` or the configured rule path, then reload Suricata.
Generate a ping from the lab VM and confirm the alert appears in `eve.json`.

Remove or disable the test rule after validation. Record the result.

## 7. Splunk integration

Add a file input for `/var/log/suricata/eve.json`:

```ini
[monitor:///var/log/suricata/eve.json]
disabled = 0
index = suricata
sourcetype = suricata
```

Verify JSON field extraction for `event_type`, `src_ip`, `dest_ip`, `proto`, `alert.signature`,
`alert.signature_id` and `flow`.

## 8. Common issues

| Issue | Likely cause | Resolution |
|---|---|---|
| No packets captured | Wrong interface or no traffic | Verify interface and mirror configuration |
| No alerts | Rule set not loaded | Check rule path and `suricata -T` output |
| EVE file empty | Output disabled or permission issue | Check configuration and service permissions |
| JSON not parsed in Splunk | Wrong sourcetype | Configure JSON parsing |
| High drop rate | Insufficient resources | Reduce traffic or adjust capture settings |

## 9. Evidence

- Suricata version and build information.
- Interface and HOME_NET configuration.
- `suricata -T` output.
- Sample `eve.json` alert and flow.
- Splunk search showing Suricata events.
- Test rule result and removal.

## 10. References

- Suricata documentation:
  <https://docs.suricata.io/>
- Suricata rule format:
  <https://docs.suricata.io/en/latest/rules/intro.html>
- Suricata EVE JSON:
  <https://docs.suricata.io/en/latest/output/eve/eve-json-output.html>
- Suricata update:
  <https://suricata-update.readthedocs.io/>
