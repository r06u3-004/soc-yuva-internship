# IOCs and Detections

> **Document status:** Template — no indicators or detection results until an incident is selected.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Document the indicators and observable behaviours reported for the selected incident,
then assess which of them a SOC could detect with the lab telemetry and detection
catalogue.

## 2. Indicator summary

| Type | Value | Context | Source | Confidence | Still relevant? |
|---|---|---|---|---|---|
| `<hash/domain/ip/path/account>` | `<defanged value>` | `<record>` | `<SRC-01>` | `<high/medium/low>` | `<yes/no/unknown>` |

Rules:

- Defang domains, URLs and IP addresses in published documentation.
- Do not publish stolen credentials or personal data.
- Record the source and confidence for each indicator.
- Note the indicator's lifetime; old infrastructure may be reassigned.
- Do not present a shared CDN or cloud IP as unique infrastructure without evidence.

## 3. Behavioural indicators

| Behaviour | Phase | Why it matters | Source | Detection idea |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<source>` | `<record>` |

Behavioural indicators are more durable than atomic IOCs. Prioritize them.

## 4. Detection assessment

| Detection opportunity | Required telemetry | Lab coverage | Would the current rule detect it? | Gap |
|---|---|---|---|---|
| `<record>` | `<Windows/Sysmon/Suricata>` | `<DET-00X or none>` | `<yes/no/partial/unknown>` | `<record>` |

Reference the detection catalogue:
[`../04-tool-mastery/detection-rules/`](../04-tool-mastery/detection-rules/README.md).

## 5. Mapping to the lab scenarios

| Incident behaviour | Closest lab scenario | Relevance | Limitation |
|---|---|---|---|
| `<record>` | `<TS-00X>` | `<high/medium/low>` | `<record>` |

This mapping shows how the lab exercises relate to real incidents. It does not claim
that the lab reproduces the incident.

## 6. Warning signs missed or delayed

| Warning sign | Available to the victim? | Why it may have been missed | Source |
|---|---|---|---|
| `<record>` | `<yes/no/unknown>` | `<record>` | `<source>` |

Possible reasons include missing telemetry, alert fatigue, no correlation, encrypted
traffic, unmonitored cloud activity or unclear escalation.

## 7. Detection engineering recommendations

| Recommendation | Data source | ATT&CK | Priority | Validation idea |
|---|---|---|---|---|
| `<record>` | `<record>` | `<TXXXX>` | `<high/medium/low>` | `<benign test>` |

Recommendations must be specific enough to implement and test.

## 8. IOC quality assessment

| Indicator | Specificity | Durability | False-positive risk | Recommended action |
|---|---|---|---|---|
| `<record>` | `<high/medium/low>` | `<high/medium/low>` | `<high/medium/low>` | `<monitor/block/hunt>` |

## 9. Limitations

- Public reports may omit indicators.
- Indicators may be stale or shared.
- The lab may lack the telemetry needed to reproduce the detection.
- Absence of an indicator does not mean absence of compromise.
- Attribution and campaign context may be uncertain.

## 10. References

- Source list: [`references.md`](references.md).
- MITRE ATT&CK: <https://attack.mitre.org/>.
- Detection catalogue: [`../04-tool-mastery/detection-rules/`](../04-tool-mastery/detection-rules/README.md).
