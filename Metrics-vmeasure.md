> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Clustering metrics](Metrics-clustering)

# VMeasure

The single number to report when you must report one, and the one to distrust when it disagrees with `AdjustedRand` — that gap is chance correction, and it usually means the clustering has invented clusters.

## Members

| Member | What it does |
| --- | --- |
| [`VMeasure.Score`](Metrics-vmeasure-score) | Homogeneity and completeness as one number, their harmonic mean. |
