> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-0.4.0-classification)

# ConfusionMatrix

Predictions counted against truth, one cell per (true, predicted) pair — the object every other
metric on this page is a division of.

## Members

| Member | What it does |
| --- | --- |
| [`ConfusionMatrix.Compute`](Metrics-0.4.0-confusionmatrix-compute) | Counts the samples into a table whose rows are true labels and whose columns are predicted ones. |
| [`ConfusionMatrix.ToArray`](Metrics-0.4.0-confusionmatrix-toarray) | Copies the cells into a rectangular array, raw or scaled. |
