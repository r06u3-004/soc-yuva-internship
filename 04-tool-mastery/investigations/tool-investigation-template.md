# Tool Investigation Template

> **Document status:** Template — copy for each investigation.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Identification

| Field | Value |
|---|---|
| Investigation ID | `TOOL-<tool>-<seq>-<description>` |
| Tool | `<Splunk / Sysmon / Suricata / Windows Event Logs>` |
| Tool version | `<record>` |
| Analyst | `<name>` |
| Date (UTC) | `<YYYY-MM-DD>` |
| Related task or test | `<TS-00X / DET-00X / none>` |

## 2. Objective

`<State the question the investigation answers.>`

## 3. Environment

| Item | Value |
|---|---|
| Data source | `<index, channel or interface>` |
| Time range | `<start to end, UTC>` |
| Host or scope | `<hosts, users, network segment>` |
| Configuration | `<relevant configuration or version>` |

## 4. Method

### 4.1 Query or configuration

```text
<paste the exact query, rule or configuration>
```

### 4.2 Steps

1. `<step>`
2. `<step>`
3. `<step>`

## 5. Results

| Observation | Value | Evidence |
|---|---|---|
| `<what was observed>` | `<fact>` | `<EV-...>` |

## 6. Interpretation

`<Explain what the result means and what it does not prove.>`

## 7. Detection assessment

| Field | Value |
|---|---|
| Detection ID | `<DET-00X or none>` |
| Expected behaviour | `<record>` |
| Observed behaviour | `<record>` |
| Match | `<yes/no/partial>` |
| False positive observed | `<yes/no>` |
| Tuning required | `<yes/no>` |

## 8. Limitations

- `<data gap or uncertainty>`
- `<tool limitation>`
- `<scope limitation>`

## 9. Follow-up

| Action | Owner | Priority | Status |
|---|---|---|---|
| `<action>` | `<owner>` | `<high/medium/low>` | Open |

## 10. Evidence

| Evidence ID | File | Description |
|---|---|---|
| `<EV-...>` | `<file>` | `<what it shows>` |

## 11. References

- `<tool documentation>`
- `<MITRE ATT&CK technique>`
- `<test scenario>`
