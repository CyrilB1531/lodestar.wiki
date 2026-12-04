> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Clustering metrics](Metrics-1.0.0-clustering)

# NormalizedMutualInformation

Information-theoretic rather than pair-counting, and equal to `VMeasure` by construction: scikit-learn's default normalizer is the arithmetic mean of the two entropies, which is what the harmonic mean of homogeneity and completeness reduces to. The frozen corpus shows the two agreeing on every case.

## Members

| Member | What it does |
| --- | --- |
| [`NormalizedMutualInformation.Score`](Metrics-1.0.0-normalizedmutualinformation-score) | How much knowing one labelling tells you about the other, scaled into `[0, 1]`. |
