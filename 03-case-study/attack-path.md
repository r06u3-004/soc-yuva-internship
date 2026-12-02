# Attack Path

> **Document status:** Template — no attack path until an incident is selected and sourced.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Describe how the attacker moved from initial access to impact, the weaknesses that
enabled each step, and the controls that could have interrupted the path.

## 2. Attack path diagram

```mermaid
flowchart LR
    A["Initial access<br/><vector>"] --> B["Execution<br/><technique>"]
    B --> C["Persistence<br/><technique>"]
    C --> D["Privilege escalation<br/><technique>"]
    D --> E["Credential access<br/><technique>"]
    E --> F["Lateral movement<br/><technique>"]
    F --> G["Collection / C2<br/><technique>"]
    G --> H["Exfiltration / Impact<br/><technique>"]
```

Replace labels with sourced techniques. Remove steps that are not reported.

## 3. Step-by-step analysis

### Step 1 — Initial access

| Field | Value |
|---|---|
| Technique | `<ATT&CK ID and name>` |
| Description | `<what happened>` |
| Evidence | `<source>` |
| Weakness exploited | `<record>` |
| Control that failed or was absent | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<confirmed/reported/inferred>` |

### Step 2 — Execution

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

### Step 3 — Persistence

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

### Step 4 — Privilege escalation

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

### Step 5 — Credential access

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

### Step 6 — Lateral movement

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

### Step 7 — Collection, command and control, exfiltration

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

### Step 8 — Impact

| Field | Value |
|---|---|
| Technique | `<record>` |
| Description | `<record>` |
| Evidence | `<record>` |
| Weakness | `<record>` |
| Control gap | `<record>` |
| Detection opportunity | `<record>` |
| Confidence | `<record>` |

Add or remove steps to match the sourced incident. Do not force the incident into a
predefined chain.

## 4. Attack path summary

| Step | Technique | Weakness | Control gap | Detection opportunity |
|---|---|---|---|---|
| 1 | `<record>` | `<record>` | `<record>` | `<record>` |
| 2 | `<record>` | `<record>` | `<record>` | `<record>` |
| 3 | `<record>` | `<record>` | `<record>` | `<record>` |

## 5. Security weaknesses

| Weakness | Category | Evidence | Impact | Remediation |
|---|---|---|---|---|
| `<record>` | `<identity/network/endpoint/process/cloud>` | `<source>` | `<record>` | `<record>` |

## 6. Interruption points

Identify where a control could have stopped the chain:

| Point | Required control | Was it present? | Why it failed or succeeded |
|---|---|---|---|
| `<record>` | `<record>` | `<yes/no/partial>` | `<record>` |

## 7. ATT&CK mapping

| Tactic | Technique | ID | Evidence | Confidence |
|---|---|---|---|---|
| `<record>` | `<record>` | `<TXXXX>` | `<source>` | `<record>` |

## 8. Quality checklist

- [ ] Every step is supported by a source.
- [ ] The diagram matches the narrative.
- [ ] Techniques are mapped to the current ATT&CK version.
- [ ] Weaknesses are distinguished from control gaps.
- [ ] Inferences are labelled.
- [ ] No step is added for completeness without evidence.

## 9. References

- MITRE ATT&CK: <https://attack.mitre.org/>
- Source list: [`references.md`](references.md).
