> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **1.0.0** — read [its documentation](Metrics-1.0.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Classification metrics](Metrics-classification)

# Precision

Of everything the model flagged as a class, how much really belonged there — the metric for the
cost
of a false alarm.

## Members

| Member | What it does |
| --- | --- |
| [`Precision.Score`](Metrics-precision-score) | True positives over everything predicted into the class, reduced to one number by `average`. |
| [`Precision.PerClass`](Metrics-precision-perclass) | Precision for every class, in label order. |
