> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Clustering metrics](Metrics-0.4.0-clustering)

# Completeness

The mirror of `Homogeneity`: this is that score with the two labellings exchanged. Merging everything into one cluster scores `1` here and `0` there, so the two are read together or not at all.

## Members

| Member | What it does |
| --- | --- |
| [`Completeness.Score`](Metrics-0.4.0-completeness-score) | Whether every sample of one class landed in the same cluster. |
