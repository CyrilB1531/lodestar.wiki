> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# OneWayAnova

One-way analysis of variance: do several groups share one mean?

The k-sample generalisation of [`TTest.Independent`](Stats-1.0.0-ttest-independent) with
[`Variance.Equal`](Stats-1.0.0-variance): on two groups the F statistic is the square of Student's t, and
the two p-values agree.

A degenerate input where every group is internally constant **and** the groups share that same
constant computes `0.0 / 0.0` and returns a `NaN` statistic and p-value, propagated rather than
guarded against — this matches scipy's own `f_oneway` on the same input, and a `NaN` here is an
honest answer: an F statistic genuinely has no value when both its numerator and its denominator
vanish. [`KruskalWallis`](Stats-1.0.0-kruskalwallis) answers its analogous degenerate input, every pooled value
tied, with `NaN` too.

## Members

| Member | What it does |
| --- | --- |
| [`OneWayAnova.Test`](Stats-1.0.0-onewayanova-test) | Compares the means of two or more groups. |
