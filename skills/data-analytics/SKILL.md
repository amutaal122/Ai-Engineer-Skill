# Data Analytics

Use this skill to answer business or product questions with SQL, metrics, dashboards, and clear analysis.

## Workflow

1. **Clarify the decision.** Identify the audience, decision, population, time period, and the exact question the analysis must answer.
2. **Define the metric.** Specify its numerator, denominator, unit, filters, time zone, attribution window, and treatment of late or duplicate events.
3. **Inspect the source.** Confirm table grain, keys, joins, freshness, null behavior, access controls, and whether the data supports the requested breakdown.
4. **Query carefully.** Build a readable query, validate join cardinality, and compare totals against trusted checks or known benchmarks.
5. **Interpret the result.** Check trends, segments, cohort composition, seasonality, and data-quality changes before attributing causes.
6. **Communicate and maintain.** Show the relevant metric and context, state caveats, and document definitions so future analyses remain consistent.

## Design and review checklist

- Avoid double-counting from one-to-many joins; validate row counts and aggregation grain at each step.
- Use explicit date boundaries and time zones. Distinguish event time from processing or reporting time.
- Make metric definitions consistent across queries and dashboards; explain any intentional difference.
- Apply access controls and minimize personal data in queries, exports, and visualizations.
- Label estimates, incomplete periods, and small or unstable segments clearly.
- Prefer a focused visualization that answers the question over a dashboard with unexplained metrics.
- Do not infer causation from a trend or segment difference without an appropriate design.

## Deliverable

State the question and metric definition, data sources and period, validated result, interpretation, caveats, and any recommended follow-up.
