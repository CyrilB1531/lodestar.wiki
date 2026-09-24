> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-0.5.0-tests)

# AndersonDarling

The Anderson-Darling test: could this sample be normal?

The other normality test beside [`ShapiroWilk`](Stats-0.5.0-shapirowilk), and the one that keeps working
where Shapiro-Wilk's own reference stops: Royston's approximation is fitted over `3 ≤ n ≤ 5000`,
where this statistic has no upper bound at all. It weighs the tails more heavily than the centre,
which is usually where a departure from normality matters, and is the reason the two disagree on
the same sample often enough to be worth running both.

## Members

| Member | What it does |
| --- | --- |
| [`AndersonDarling.Test`](Stats-0.5.0-andersondarling-test) | Tests a sample against the normal distribution, fitting its mean and spread. |
