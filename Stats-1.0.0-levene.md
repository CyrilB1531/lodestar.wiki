> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Levene

Levene's test: do several groups share one variance?

The assumption [`OneWayAnova`](Stats-1.0.0-onewayanova) makes, and the one
[`TTest.Independent`](Stats-1.0.0-ttest-independent) makes unless [`Variance.Welch`](Stats-1.0.0-variance) is asked
for — so this is how a caller checks the ground those two stand on. It compares each group's
absolute deviations from its own centre, which turns a question about spread into a one-way ANOVA
on those deviations. [`Bartlett`](Stats-1.0.0-bartlett) asks the same question assuming normal data and is
sharper when that holds; this one survives when it does not.

## Members

| Member | What it does |
| --- | --- |
| [`Levene.Test`](Stats-1.0.0-levene-test) | Compares the spread of two or more groups. |
