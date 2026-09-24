> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Clustering metrics](Metrics-0.4.0-clustering)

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

**Remarks** — [`NormalizedMutualInformation`](Metrics-0.4.0-normalizedmutualinformation) with the chance
correction [`AdjustedRand`](Metrics-0.4.0-adjustedrand) applies to pair counts. That correction is what makes
it safe to compare clusterings with **different numbers of clusters**: splitting a labelling
further raises the raw mutual information, and raises the expected one with it.

Reference behaviour is `sklearn.metrics.adjusted_mutual_info_score`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`NormalizedMutualInformation`](Metrics-0.4.0-normalizedmutualinformation),
[`FowlkesMallows`](Metrics-0.4.0-fowlkesmallows), [the clustering index](Metrics-0.4.0-clustering).

## Members

| Member | What it does |
| --- | --- |
| [`AdjustedMutualInformation.Score`](Metrics-0.4.0-adjustedmutualinformation-score) | Mutual information, corrected for chance. |
