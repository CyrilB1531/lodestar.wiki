> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# Fligner

The Fligner-Killeen test: do several groups share one variance?

The third equality-of-variance test beside [`Levene`](Stats-levene) and [`Bartlett`](Stats-bartlett),
and the one that ranks: each group's absolute deviations from its centre are ranked together,
turned into normal scores, and compared across groups by a χ² statistic. Ranking is what makes it
hold up where the data are neither normal nor free of outliers.

## Members

| Member | What it does |
| --- | --- |
| [`Fligner.Test`](Stats-fligner-test) | Compares the spread of two or more groups. |
