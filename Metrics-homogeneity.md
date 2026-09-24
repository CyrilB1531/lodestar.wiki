> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Clustering metrics](Metrics-clustering)

# Homogeneity

Not corrected for chance, and not symmetric. Giving every sample its own cluster scores `1`, which is why this number alone never justifies a clustering — `AdjustedRand` is what sees through that case.

## Members

| Member | What it does |
| --- | --- |
| [`Homogeneity.Score`](Metrics-homogeneity-score) | Whether each cluster holds samples of a single class. |
