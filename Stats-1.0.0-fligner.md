> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Fligner

The Fligner-Killeen test: do several groups share one variance?

The third equality-of-variance test beside [`Levene`](Stats-1.0.0-levene) and [`Bartlett`](Stats-1.0.0-bartlett),
and the one that ranks: each group's absolute deviations from its centre are ranked together,
turned into normal scores, and compared across groups by a χ² statistic. Ranking is what makes it
hold up where the data are neither normal nor free of outliers.

## Members

| Member | What it does |
| --- | --- |
| [`Fligner.Test`](Stats-1.0.0-fligner-test) | Compares the spread of two or more groups. |
