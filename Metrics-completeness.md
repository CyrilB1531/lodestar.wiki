> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Clustering metrics](Metrics-clustering)

# Completeness

The mirror of `Homogeneity`: this is that score with the two labellings exchanged. Merging everything into one cluster scores `1` here and `0` there, so the two are read together or not at all.

## Members

| Member | What it does |
| --- | --- |
| [`Completeness.Score`](Metrics-completeness-score) | Whether every sample of one class landed in the same cluster. |
