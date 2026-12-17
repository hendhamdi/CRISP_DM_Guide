# Phase 5: Evaluation

**Goal:** Determine whether the results are technically valid and meet the original project objectives.

## In simple words

A result can look good technically but still fail to solve the intended problem. Review both the quality of the analysis and its practical usefulness.

## What to do

- Evaluate results using criteria defined during Business Understanding.
- Use metrics and validation methods appropriate to the task.
- Compare results with a baseline or existing process when relevant.
- Inspect errors, edge cases, limitations, and possible bias.
- Review whether the full process meets stakeholder needs.
- Decide whether to deliver, improve, revisit an earlier phase, or stop.

## Examples of evaluation methods

- **Classification:** precision, recall, F1-score, confusion matrix, and other suitable metrics.
- **Regression:** MAE, RMSE, or other suitable error measures.
- **Clustering:** internal metrics plus domain-informed interpretation.
- **Forecasting:** time-aware validation and forecast error measures.
- **Descriptive analysis:** consistency checks, statistical validation, and stakeholder review.

No single metric is suitable for every project.

## Common mistakes

- Looking only at accuracy.
- Evaluating on data that was used for fitting or tuning.
- Ignoring the cost or impact of different errors.
- Forgetting the original practical objectives.

## Deliverable

An evaluation report describing methods, actual results, interpretation, limitations, and a justified next-step decision.

## Your turn

Copy and complete the [Evaluation template](template.md). Then try the [example notebook](example.ipynb).

---

[Previous: Modeling](../04_modeling/README.md) · [Home](../README.md) · [Next: Deployment](../06_deployment/README.md)
