> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# Spearman

Spearman's rho: is there a monotone relationship between two variables?

[`Pearson`](Stats-pearson) on the mid-ranks rather than on the values, which is the whole
definition: it answers whether the two rise and fall together, not whether they do so along a
line, and a single outlier moves a rank by one place instead of moving a mean. The p-value is the
Student approximation on `n - 2` degrees of freedom at every sample size — scipy publishes no
exact branch for `spearmanr`, so neither is offered here.

## Members

| Member | What it does |
| --- | --- |
| [`Spearman.Test`](Stats-spearman-test) | Correlates the ranks of two paired samples. |
| [`Spearman.Matrix`](Stats-spearman-matrix) | Correlates every pair of variables at once. |
