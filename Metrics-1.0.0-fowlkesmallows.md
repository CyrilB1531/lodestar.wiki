> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Clustering metrics](Metrics-1.0.0-clustering)

# FowlkesMallows

Agreement between two partitions as the geometric mean of pair precision and pair recall.

<!-- docs-declaration -->

```csharp
public static class FowlkesMallows
```

**Example** — the same partition under different names.

```csharp
using Lodestar.Metrics;

double same = FowlkesMallows.Score([0, 0, 1, 1], [2, 2, 0, 0]);  // => 1
```

**Remarks** — counts **pairs of samples**, like [`AdjustedRand`](Metrics-1.0.0-adjustedrand), and unlike it
applies no correction for chance. Two independent partitions therefore score above zero here,
which makes this the wrong measure for comparing clusterings with different numbers of clusters
and a reasonable one for comparing two at the same size.

Reference behaviour is `sklearn.metrics.fowlkes_mallows_score`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`AdjustedRand`](Metrics-1.0.0-adjustedrand),
[`AdjustedMutualInformation`](Metrics-1.0.0-adjustedmutualinformation), [the clustering index](Metrics-1.0.0-clustering).

## Members

| Member | What it does |
| --- | --- |
| [`FowlkesMallows.Score`](Metrics-1.0.0-fowlkesmallows-score) | The geometric mean of pair precision and pair recall. |
