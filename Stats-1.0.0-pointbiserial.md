> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# PointBiserial

The point-biserial correlation: how a continuous variable differs between the two sides of a
binary one.

[`Pearson`](Stats-1.0.0-pearson) with one variable coded 0 and 1, which is all `scipy.stats.pointbiserialr`
is: the coefficient is the standardised gap between the two groups' means.

## Members

| Member | What it does |
| --- | --- |
| [`PointBiserial.Test`](Stats-1.0.0-pointbiserial-test) | Correlates a binary variable with a continuous one. |
