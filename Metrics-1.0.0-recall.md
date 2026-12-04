> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-1.0.0-classification)

# Recall

Of everything that belonged to a class, how much the model found — the metric for the cost of a
miss.

## Members

| Member | What it does |
| --- | --- |
| [`Recall.Score`](Metrics-1.0.0-recall-score) | True positives over the true size of the class, reduced to one number by `average`. |
| [`Recall.PerClass`](Metrics-1.0.0-recall-perclass) | Recall for every class, in label order. |
