> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-0.5.0-tests)

# KendallTau

Kendall's tau: do two rankings agree, pair by pair?

Where [`Spearman`](Stats-0.5.0-spearman) correlates the ranks themselves, this counts the pairs the two
samples order the same way against the pairs they order oppositely, so it reads as a probability
rather than as a correlation and is the steadier of the two on a short sample. Both
normalisations scipy publishes are offered — see [`KendallVariant`](Stats-0.5.0-kendallvariant) — and they
share a p-value, because the count they normalise is the same count.

## Members

| Member | What it does |
| --- | --- |
| [`KendallTau.Test`](Stats-0.5.0-kendalltau-test) | Correlates two paired samples by counting concordant and discordant pairs. |
