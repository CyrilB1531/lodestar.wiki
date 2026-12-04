> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# Levene

Levene's test: do several groups share one variance?

The assumption [`OneWayAnova`](Stats-onewayanova) makes, and the one
[`TTest.Independent`](Stats-ttest-independent) makes unless [`Variance.Welch`](Stats-variance) is asked
for — so this is how a caller checks the ground those two stand on. It compares each group's
absolute deviations from its own centre, which turns a question about spread into a one-way ANOVA
on those deviations. [`Bartlett`](Stats-bartlett) asks the same question assuming normal data and is
sharper when that holds; this one survives when it does not.

## Members

| Member | What it does |
| --- | --- |
| [`Levene.Test`](Stats-levene-test) | Compares the spread of two or more groups. |
