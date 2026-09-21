> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.4.0** — read [its documentation](Stats-0.4.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# KruskalWallis

The Kruskal-Wallis H test: the rank-based k-sample comparison.

What [`OneWayAnova`](Stats-onewayanova) is to [`TTest.Independent`](Stats-ttest-independent), this is
to [`MannWhitney`](Stats-mannwhitney): on two groups it agrees with Mann-Whitney's asymptotic
two-sided p-value.

## Members

| Member | What it does |
| --- | --- |
| [`KruskalWallis.Test`](Stats-kruskalwallis-test) | Compares two or more groups by their ranks in the pooled sample. |
