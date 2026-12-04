> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **1.0.0** — read [its documentation](Metrics-1.0.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Clustering metrics](Metrics-clustering)

# NormalizedMutualInformation

Information-theoretic rather than pair-counting, and equal to `VMeasure` by construction: scikit-learn's default normalizer is the arithmetic mean of the two entropies, which is what the harmonic mean of homogeneity and completeness reduces to. The frozen corpus shows the two agreeing on every case.

## Members

| Member | What it does |
| --- | --- |
| [`NormalizedMutualInformation.Score`](Metrics-normalizedmutualinformation-score) | How much knowing one labelling tells you about the other, scaled into `[0, 1]`. |
