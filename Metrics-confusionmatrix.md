> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.3.0** — read [its documentation](Metrics-0.3.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Classification metrics](Metrics-classification)

# ConfusionMatrix

Predictions counted against truth, one cell per (true, predicted) pair — the object every other
metric on this page is a division of.

## Members

| Member | What it does |
| --- | --- |
| [`ConfusionMatrix.Compute`](Metrics-confusionmatrix-compute) | Counts the samples into a table whose rows are true labels and whose columns are predicted ones. |
| [`ConfusionMatrix.ToArray`](Metrics-confusionmatrix-toarray) | Copies the cells into a rectangular array, raw or scaled. |
