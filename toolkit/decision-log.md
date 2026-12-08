# Decision Log

Use the log for choices whose context may otherwise disappear: investment, scope, metric definitions, architecture constraints, rollout or stopping decisions.

## Template

```markdown
## DEC-YYYY-NNN — Decision title

- Date:
- Owner:
- Status: Proposed | Accepted | Superseded | Reversed
- Review condition:

### Context
What changed, which evidence is available and which constraints matter?

### Options considered
1. Option — benefits, costs and risks.
2. Option — benefits, costs and risks.

### Decision and rationale
What was chosen, why now, and which principle or evidence mattered most?

### Consequences
What becomes easier, harder, delayed or newly risky?

### Follow-up
Owner, action, date and measure.
```

## Fictional example

### DEC-2027-004 — Delay broad rollout until event quality is restored

- **Date:** 2027-01-18
- **Owner:** Product lead
- **Status:** Accepted
- **Review condition:** two complete weeks of validated setup events

**Context:** completion appeared flat, but tracking coverage dropped after an integration change. Expanding now would convert unreliable evidence into an irreversible operating commitment.

**Options:** expand as scheduled; pause all work; continue with the current cohort while repairing instrumentation.

**Decision:** keep the current cohort, repair event collection and re-baseline. This preserves learning while limiting exposure.

**Consequences:** expansion moves later; analytics work moves into Now; stakeholder communication is required.

**Follow-up:** analytics lead validates coverage; Product reviews the decision when the trigger is met.

[← Toolkit](README.md)
