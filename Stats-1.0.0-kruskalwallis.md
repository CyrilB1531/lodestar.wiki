> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# KruskalWallis

The Kruskal-Wallis H test: the rank-based k-sample comparison.

What [`OneWayAnova`](Stats-1.0.0-onewayanova) is to [`TTest.Independent`](Stats-1.0.0-ttest-independent), this is
to [`MannWhitney`](Stats-1.0.0-mannwhitney): on two groups it agrees with Mann-Whitney's asymptotic
two-sided p-value.

## Members

| Member | What it does |
| --- | --- |
| [`KruskalWallis.Test`](Stats-1.0.0-kruskalwallis-test) | Compares two or more groups by their ranks in the pooled sample. |
