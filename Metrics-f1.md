> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.3.0** — read [its documentation](Metrics-0.3.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Classification metrics](Metrics-classification)

# F1

Precision and recall in one number, weighted equally — the default report for a class you care
about.

## Members

| Member | What it does |
| --- | --- |
| [`F1.Score`](Metrics-f1-score) | The harmonic mean of precision and recall, reduced to one number by `average`. |
| [`F1.PerClass`](Metrics-f1-perclass) | F1 for every class, in label order. |
