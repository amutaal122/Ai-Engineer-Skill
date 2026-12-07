# Machine Learning Engineering

Use this skill to build or maintain reproducible machine-learning pipelines, models, and production services.

## Workflow

1. **Specify the task.** Define the prediction target, unit of prediction, intended use, success metric, constraints, and the cost of errors.
2. **Understand the data.** Inspect provenance, permissions, schema, time coverage, missingness, label quality, and possible leakage before modeling.
3. **Establish a baseline.** Create a simple, reproducible baseline and a split strategy that reflects how the model will be used.
4. **Train reproducibly.** Track data and code versions, configuration, random seeds where applicable, features, and evaluation results. Keep training and inference transformations consistent.
5. **Evaluate for intended use.** Compare against the baseline using suitable metrics and slices. Check calibration and error patterns where relevant; use a time-based or group-based split when random splitting would leak information.
6. **Deploy and monitor.** Define an inference contract, resource and latency limits, input validation, monitoring signals, retraining criteria, and rollback procedure.

## Design and review checklist

- Prevent train/test contamination, target leakage, and unintended overlap between related examples.
- Use metrics that reflect the actual decision and class balance; do not optimize a proxy without explaining its limits.
- Check performance across meaningful populations and operating conditions, subject to lawful and privacy-respecting data access.
- Validate feature schemas and handle missing, out-of-range, and previously unseen values.
- Make artifacts traceable to training data, code, configuration, and dependency versions.
- Treat drift alerts as investigation signals, not proof that retraining is required.
- Document known limitations and the conditions under which the model should not be used.

## Deliverable

Report the baseline, data and split assumptions, metrics and slices evaluated, reproducibility details, deployment considerations, and unresolved risks.
