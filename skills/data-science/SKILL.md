# Data Science

Use this skill for exploratory analysis, statistical inference, experimentation, and predictive modeling that informs a decision.

## Workflow

1. **Frame the question.** Clarify the decision, population, outcome, time horizon, and what evidence would change the decision.
2. **Inspect the data.** Verify source, permissions, grain, units, time range, missingness, duplicates, and known collection or selection effects.
3. **Plan the analysis.** Choose an appropriate comparison, estimand, metric, and method before interpreting results. State assumptions and likely confounders.
4. **Analyze reproducibly.** Keep transformations and calculations inspectable. Compare findings with a simple baseline and test sensitivity to reasonable alternatives.
5. **Check the evidence.** Validate sample sizes, uncertainty, data leakage, multiple comparisons, and whether the method supports the strength of the conclusion.
6. **Communicate for action.** Explain the result in context, what it does not establish, and what follow-up would reduce uncertainty.

## Design and review checklist

- Separate exploratory observations from confirmatory tests and label them accordingly.
- Report effect sizes and uncertainty, not only p-values or a single headline metric.
- Match the unit of analysis and validation split to the way observations were sampled or will be used.
- Avoid causal claims from observational associations unless the design and assumptions justify them.
- Check sensitivity to missing data, outliers, cohort definitions, and plausible alternative specifications.
- Protect personal and sensitive data; aggregate or minimize it when individual-level detail is unnecessary.
- Preserve enough code, data references, and environment information for another analyst to reproduce the result.

## Deliverable

Present the question, data scope, method, result with uncertainty, key assumptions, limitations, and a clear recommendation or next step.
