> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Pearson

The Pearson correlation: is there a linear relationship between two variables?

The parametric member of the three correlation tests, and the only one that measures a *linear*
relationship rather than a monotone one — [`Spearman`](Stats-1.0.0-spearman) and
[`KendallTau`](Stats-1.0.0-kendalltau) rank first and so answer a weaker question about stronger data.
The null it tests is that the two samples are uncorrelated and normally distributed, which is
where the normality assumption enters; on a heavy-tailed sample the rank tests are the safer
reading.

## Members

| Member | What it does |
| --- | --- |
| [`Pearson.Test`](Stats-1.0.0-pearson-test) | Correlates two paired samples. |
