# KPI Framework

Metrics become management tools when definitions, sources, owners and response rules are explicit.

## Metric dictionary

| Field | Definition |
|---|---|
| Objective | Desired change connected to strategy |
| Metric and formula | Exact numerator, denominator, exclusions and period |
| Type | North Star, leading, lagging or guardrail |
| Source | System and data owner |
| Frequency | Measurement and review cadence |
| Baseline / target | Comparable period and target date |
| Owner | Person accountable for interpretation and action |
| Response rule | Action when outside the expected range |

## Fictional metric tree

**Objective: help eligible service users resolve requests efficiently**

- **Outcome:** successful self-service resolutions / eligible self-service sessions.
  - **Adoption:** distinct active eligible users / distinct eligible users in the period.
  - **Engagement:** completed relevant tasks / active users, reported with distribution.
  - **Quality guardrail:** incorrect or reversed resolutions / completed resolutions.
  - **Experience guardrail:** escalation and complaint rates.
  - **Efficiency:** median end-to-end lead time; show p90 when the tail matters.

Use a North Star only when one measure credibly captures recurring user value. Otherwise use a balanced outcome set.

## Capacity released

`FTE equivalent = net hours released / productive hours per FTE in the same period`

State productive-hours assumptions, subtract new operating work, use the same period and avoid counting the same released hours in multiple initiatives. Capacity released is not automatically headcount reduction or monetary savings.

## AI product measures

- Task quality against an approved evaluation set.
- Cost per completed task, including review and retries.
- End-to-end latency, including p90 or p95.
- Human escalation rate and reason.
- Unsafe or policy-violating output rate.
- Accepted suggestion rate and downstream correction rate.

## Response-rule example

If task quality falls below the agreed threshold for two consecutive reviews, pause expansion, inspect failure categories, restore the last validated configuration if needed and record the decision owner. Thresholds must be defined before interpreting results.

[← Toolkit](README.md)

