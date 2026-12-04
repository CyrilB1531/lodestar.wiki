> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Spearman

Spearman's rho: is there a monotone relationship between two variables?

[`Pearson`](Stats-1.0.0-pearson) on the mid-ranks rather than on the values, which is the whole
definition: it answers whether the two rise and fall together, not whether they do so along a
line, and a single outlier moves a rank by one place instead of moving a mean. The p-value is the
Student approximation on `n - 2` degrees of freedom at every sample size — scipy publishes no
exact branch for `spearmanr`, so neither is offered here.

## Members

| Member | What it does |
| --- | --- |
| [`Spearman.Test`](Stats-1.0.0-spearman-test) | Correlates the ranks of two paired samples. |
| [`Spearman.Matrix`](Stats-1.0.0-spearman-matrix) | Correlates every pair of variables at once. |
