> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# OneWayAnova

One-way analysis of variance: do several groups share one mean?

The k-sample generalisation of [`TTest.Independent`](Stats-ttest-independent) with
[`Variance.Equal`](Stats-variance): on two groups the F statistic is the square of Student's t, and
the two p-values agree.

A degenerate input where every group is internally constant **and** the groups share that same
constant computes `0.0 / 0.0` and returns a `NaN` statistic and p-value, propagated rather than
guarded against — this matches scipy's own `f_oneway` on the same input, and a `NaN` here is an
honest answer: an F statistic genuinely has no value when both its numerator and its denominator
vanish. [`KruskalWallis`](Stats-kruskalwallis) answers its analogous degenerate input, every pooled value
tied, with `NaN` too.

## Members

| Member | What it does |
| --- | --- |
| [`OneWayAnova.Test`](Stats-onewayanova-test) | Compares the means of two or more groups. |
