# Suricata Rule Examples

> **Document status:** Example rules prepared — not validated. Lab use only.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Rule anatomy

A Suricata rule has an action, header and options:

```text
action protocol source_ip source_port -> destination_ip destination_port (options)
```

Example:

```text
alert tcp $HOME_NET any -> $EXTERNAL_NET 4444 (msg:"LAB - Outbound TCP 4444";
  flow:established,to_server; sid:9000003; rev:1;)
```

| Part | Meaning |
|---|---|
| `alert` | Generate an alert |
| `tcp` | Protocol |
| `$HOME_NET any` | Source address and port |
| `->` | Direction |
| `$EXTERNAL_NET 4444` | Destination address and port |
| `msg` | Alert message |
| `flow` | Connection state and direction |
| `sid` | Signature identifier |
| `rev` | Revision number |

Local rules should use a documented SID range, for example 9000000–9000999, to avoid
collisions with public rule sets.

## 2. Lab rule examples

### 2.1 ICMP test rule

```text
alert icmp any any -> $HOME_NET any (msg:"LAB - ICMP echo request to home net";
  itype:8; sid:9000001; rev:1;)
```

Purpose: verify that capture, detection and EVE output work. Generate a ping from a lab
VM, confirm the alert, then disable the rule.

### 2.2 Suspicious user agent

```text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LAB - Suspicious user agent SOC-Lab-Test";
  flow:established,to_server; http.user_agent; content:"SOC-Lab-Test"; nocase;
  classtype:attempted-recon; sid:9000002; rev:1;)
```

Purpose: demonstrate HTTP metadata matching. The user agent is a lab marker, not a real
threat indicator.

### 2.3 Outbound TCP 4444

```text
alert tcp $HOME_NET any -> any 4444 (msg:"LAB - Outbound TCP 4444";
  flow:established,to_server; classtype:trojan-activity; sid:9000003; rev:1;)
```

Purpose: demonstrate detection of a connection to a non-standard port used in TS-006.
The rule is intentionally broad. In a real environment, port 4444 may be legitimate;
validate before enabling.

### 2.4 DNS test domain

```text
alert dns any any -> any any (msg:"LAB - DNS query for lab-test.example";
  dns.query; content:"lab-test.example"; nocase; sid:9000004; rev:1;)
```

Purpose: demonstrate DNS query matching. `.example` is a reserved domain suffix and must
not resolve to a real service.

### 2.5 PowerShell download pattern in HTTP

```text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LAB - PowerShell user agent";
  flow:established,to_server; http.user_agent; content:"WindowsPowerShell"; nocase;
  sid:9000005; rev:1;)
```

This is low fidelity: PowerShell is a legitimate client. It illustrates why context and
correlation are required.

## 3. Rule quality

- Use a unique SID and increment `rev` on changes.
- Write a clear `msg` that identifies the behaviour.
- Use `flow` to reduce false positives.
- Anchor content where possible.
- Use `nocase` only when appropriate.
- Add `classtype` and `reference` where available.
- Avoid rules that match on a single common string.
- Test with `suricata -T` before deployment.
- Measure performance impact.

## 4. Validation procedure

1. Add the rule to a local rules file.
2. Validate the configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

3. Reload or restart Suricata.
4. Generate the benign test traffic.
5. Confirm the alert in `eve.json`.
6. Confirm ingestion in Splunk.
7. Disable or remove the test rule.
8. Record the result and evidence.

## 5. False positives

| Rule | False positive risk | Mitigation |
|---|---|---|
| ICMP test | Normal ping | Disable after test |
| User agent match | Legitimate custom client | Scope to lab hosts |
| TCP 4444 | Legitimate service on 4444 | Baseline approved destinations |
| DNS test domain | None if reserved | Keep test-only |
| PowerShell user agent | Normal PowerShell traffic | Correlate with destination and process |

## 6. Performance considerations

- Broad content matches increase load.
- Large rule sets increase memory and CPU use.
- High traffic volume can cause drops.
- Monitor `stats` output and drop counters.
- Test on the lab before enabling on a production sensor.

## 7. Evidence to collect

- Rule text and SID.
- `suricata -T` output.
- Alert in `eve.json`.
- Splunk search result.
- False-positive observation.
- Rule disabled or removed confirmation.

## 8. References

- Suricata rules:
  <https://docs.suricata.io/en/latest/rules/intro.html>
- Suricata rule keywords:
  <https://docs.suricata.io/en/latest/rules/keywords.html>
- Suricata performance:
  <https://docs.suricata.io/en/latest/performance/>
- Emerging Threats open rules:
  <https://rules.emergingthreats.net/>
