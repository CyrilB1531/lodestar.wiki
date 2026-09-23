> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.4.0** — read [its documentation](Stats-0.4.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# Bartlett

Bartlett's test: do several groups share one variance, assuming each is normal?

The same question [`Levene`](Stats-levene) asks, under the stronger assumption — which buys power
when it holds and costs correctness when it does not. Bartlett's statistic is sensitive to
departures from normality in a way that looks like a difference in variance, so on data whose
shape is unknown [`Levene`](Stats-levene) is the safer reading, and that is why both ship.

## Members

| Member | What it does |
| --- | --- |
| [`Bartlett.Test`](Stats-bartlett-test) | Compares the variances of two or more groups. |
