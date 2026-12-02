# Attack Timeline

> **Document status:** Template — no timeline data until an incident is selected and sourced.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Reconstruct the incident chronology from cited sources. The timeline supports the attack
path analysis, detection assessment and lessons learned.

## 2. Time conventions

- Use UTC for all entries.
- If a source reports local time, record the conversion and the source time zone.
- If only a date is known, record the date and mark the time as unknown.
- Do not invent precision.
- Record the source for every entry.
- Mark each entry as confirmed, reported, inferred or unknown.

## 3. Timeline table

| # | Date and time (UTC) | Phase | Event | Actor or system | Source | Confidence | Notes |
|---|---|---|---|---|---|---|---|
| 1 | `<record>` | `<initial access / execution / ...>` | `<record>` | `<record>` | `<SRC-01>` | `<confirmed/reported/inferred>` | `<record>` |
| 2 | `<record>` | `<...>` | `<record>` | `<record>` | `<...>` | `<...>` | `<record>` |
| 3 | `<record>` | `<...>` | `<record>` | `<record>` | `<...>` | `<...>` | `<record>` |

Add rows as needed. Keep the numbering stable when referencing the timeline elsewhere.

## 4. Phase summary

| Phase | First seen (UTC) | Last seen (UTC) | Key event | Detection opportunity |
|---|---|---|---|---|
| Initial Access | `<record>` | `<record>` | `<record>` | `<record>` |
| Execution | `<record>` | `<record>` | `<record>` | `<record>` |
| Persistence | `<record>` | `<record>` | `<record>` | `<record>` |
| Privilege Escalation | `<record>` | `<record>` | `<record>` | `<record>` |
| Defense Evasion | `<record>` | `<record>` | `<record>` | `<record>` |
| Credential Access | `<record>` | `<record>` | `<record>` | `<record>` |
| Discovery | `<record>` | `<record>` | `<record>` | `<record>` |
| Lateral Movement | `<record>` | `<record>` | `<record>` | `<record>` |
| Collection | `<record>` | `<record>` | `<record>` | `<record>` |
| Command and Control | `<record>` | `<record>` | `<record>` | `<record>` |
| Exfiltration | `<record>` | `<record>` | `<record>` | `<record>` |
| Impact | `<record>` | `<record>` | `<record>` | `<record>` |

Not every phase applies. Mark "not reported" rather than inventing activity.

## 5. Dwell time

| Metric | Value | Basis |
|---|---|---|
| Initial access to detection | `<record>` | `<source or calculation>` |
| Detection to containment | `<record>` | `<source or calculation>` |
| Containment to recovery | `<record>` | `<source or calculation>` |
| Total incident duration | `<record>` | `<source or calculation>` |

If the source does not provide exact timestamps, state that the value is approximate or
cannot be calculated. Do not create a precise figure from vague dates.

## 6. Timeline visualization

```mermaid
timeline
    title Incident timeline (UTC)
    <date> : Initial access
           : Execution
           : Detection
           : Containment
           : Recovery
```

Replace with actual dates and events only after they are sourced.

## 7. Detection opportunities

For each phase, identify what telemetry could have revealed the activity:

| Phase | Telemetry | Detection idea | Would it have fired? | Why |
|---|---|---|---|---|
| `<phase>` | `<source>` | `<logic>` | `<yes/no/unknown>` | `<record>` |

This table links the case study to the detection catalogue.

## 8. Timeline quality checklist

- [ ] All entries have a source.
- [ ] Time zones are documented.
- [ ] Unknown times are marked as unknown.
- [ ] Confirmed and inferred events are distinguished.
- [ ] The phase summary is consistent with the detailed table.
- [ ] Dwell-time calculations use recorded timestamps.
- [ ] No event was added to make the story complete.

## 9. References

- Source list: [`references.md`](references.md).
- ATT&CK tactics: <https://attack.mitre.org/tactics/enterprise/>.
