> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Clustering metrics](Metrics-0.4.0-clustering)

# AdjustedRand

The one metric here that is corrected for chance, which is what makes it the safe default when you do not know how many clusters to expect. A clustering that carries no information scores `0` however many clusters it invents, and a clustering worse than chance scores below it.

## Members

| Member | What it does |
| --- | --- |
| [`AdjustedRand.Score`](Metrics-0.4.0-adjustedrand-score) | How many pairs of samples the two partitions agree about, minus what chance would give. |
