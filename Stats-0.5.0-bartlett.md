> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-0.5.0-tests)

# Bartlett

Bartlett's test: do several groups share one variance, assuming each is normal?

The same question [`Levene`](Stats-0.5.0-levene) asks, under the stronger assumption — which buys power
when it holds and costs correctness when it does not. Bartlett's statistic is sensitive to
departures from normality in a way that looks like a difference in variance, so on data whose
shape is unknown [`Levene`](Stats-0.5.0-levene) is the safer reading, and that is why both ship.

## Members

| Member | What it does |
| --- | --- |
| [`Bartlett.Test`](Stats-0.5.0-bartlett-test) | Compares the variances of two or more groups. |
