> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-0.4.0-classification)

# Precision

Of everything the model flagged as a class, how much really belonged there — the metric for the
cost
of a false alarm.

## Members

| Member | What it does |
| --- | --- |
| [`Precision.Score`](Metrics-0.4.0-precision-score) | True positives over everything predicted into the class, reduced to one number by `average`. |
| [`Precision.PerClass`](Metrics-0.4.0-precision-perclass) | Precision for every class, in label order. |
