> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-1.0.0-classification)

# F1

Precision and recall in one number, weighted equally — the default report for a class you care
about.

## Members

| Member | What it does |
| --- | --- |
| [`F1.Score`](Metrics-1.0.0-f1-score) | The harmonic mean of precision and recall, reduced to one number by `average`. |
| [`F1.PerClass`](Metrics-1.0.0-f1-perclass) | F1 for every class, in label order. |
