> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.3.0** — read [its documentation](Metrics-0.3.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Clustering metrics](Metrics-clustering)

# AdjustedMutualInformation

Shared information between two labellings, corrected for what chance alone would produce.

<!-- docs-declaration -->

```csharp
public static class AdjustedMutualInformation
```

**Example** — the same partition under different names.

```csharp
using Lodestar.Metrics;

double same = AdjustedMutualInformation.Score([0, 0, 1, 1], [2, 2, 0, 0]);  // => 1
```

**Remarks** — [`NormalizedMutualInformation`](Metrics-normalizedmutualinformation) with the chance
correction [`AdjustedRand`](Metrics-adjustedrand) applies to pair counts. That correction is what makes
it safe to compare clusterings with **different numbers of clusters**: splitting a labelling
further raises the raw mutual information, and raises the expected one with it.

Reference behaviour is `sklearn.metrics.adjusted_mutual_info_score`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`NormalizedMutualInformation`](Metrics-normalizedmutualinformation),
[`FowlkesMallows`](Metrics-fowlkesmallows), [the clustering index](Metrics-clustering).

## Members

| Member | What it does |
| --- | --- |
| [`AdjustedMutualInformation.Score`](Metrics-adjustedmutualinformation-score) | Mutual information, corrected for chance. |
