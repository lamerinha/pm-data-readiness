# Scoring rubric

## Levels

| Level | Name | What it looks like |
|---|---|---|
| 1 | Ad hoc | Tribal knowledge. Nothing written down. |
| 2 | Defined | Written down, not enforced. |
| 3 | Managed | Monitored. SLAs exist. Issues tracked. |
| 4 | Governed | Enforced by tooling. Access controlled. Auditable. |
| 5 | Optimized | Self-serve. Proactive. Reviewed on a cadence. |

## Decision rules

Use these when you hesitate between two levels.

- Written but not enforced is a 2, never a 3.
- Documented in a wiki nobody opens is a 2.
- Documented in a catalog with an owner is a 3.
- A monitor that alerts without an owner is a 2.
- A definition nobody disputes because nobody uses it is not a 5.
- "We would know if it broke" is not monitoring.
- A tested deletion path is a 4; a described deletion path is a 2.

## Dimension scores

Dimension score = mean of its four criteria.
Overall score = weighted mean using the weights in docs/00-framework.md.

## What to do with the result

| Band | Action |
|---|---|
| 4.0 - 5.0 | Maintain. Move effort to the weakest dimension. |
| 3.0 - 3.9 | Fix the weakest dimension before scaling usage. |
| 2.0 - 2.9 | Do not use for commitments. Fix definitions first. |
| 1.0 - 1.9 | Escalate. This is a governance gap, not a PM task. |

## The rule that matters

Score what you can show. Not what you remember.
