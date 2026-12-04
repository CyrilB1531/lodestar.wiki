> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# PointBiserial

The point-biserial correlation: how a continuous variable differs between the two sides of a
binary one.

[`Pearson`](Stats-pearson) with one variable coded 0 and 1, which is all `scipy.stats.pointbiserialr`
is: the coefficient is the standardised gap between the two groups' means.

## Members

| Member | What it does |
| --- | --- |
| [`PointBiserial.Test`](Stats-pointbiserial-test) | Correlates a binary variable with a continuous one. |
