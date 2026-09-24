> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-0.4.0-classification)

# RocAuc

The metric for a model that outputs a score rather than a decision: how often it ranks a positive
above a negative.

## Members

| Member | What it does |
| --- | --- |
| [`RocAuc.Score`](Metrics-0.4.0-rocauc-score) | Area under the ROC curve for two classes. |
| [`RocAuc.MultiClass`](Metrics-0.4.0-rocauc-multiclass) | Area under the ROC curve for more than two classes, by reducing to binary problems. |
