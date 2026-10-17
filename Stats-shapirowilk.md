> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# ShapiroWilk

The Shapiro-Wilk test for normality, by Royston's AS R94.

Written from Royston's 1995 published description and its published polynomial constants
(Applied Statistics 44:547-551), not from any implementation of it.

It follows the algorithm's faults: fewer than three values and a range below `1e-19` are
refused, and past 5000 values, where the fitted transform is extrapolated, it computes, as AS R94
does with a warning ([decision 0010](0010-each-algorithm-follows-its-defining-document)).

## Members

| Member | What it does |
| --- | --- |
| [`ShapiroWilk.Test`](Stats-shapirowilk-test) | Tests whether a sample could have come from a normal distribution. |
