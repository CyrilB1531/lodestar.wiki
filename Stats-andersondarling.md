> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# AndersonDarling

The Anderson-Darling test: could this sample be normal?

The other normality test beside [`ShapiroWilk`](Stats-shapirowilk), and the one whose reference holds
at any size: Royston's approximation is fitted over `3 ≤ n ≤ 5000` and only extrapolated past it,
where this statistic has no upper bound at all. It weighs the tails more heavily than the centre,
which is usually where a departure from normality matters, and is the reason the two disagree on
the same sample often enough to be worth running both.

## Members

| Member | What it does |
| --- | --- |
| [`AndersonDarling.Test`](Stats-andersondarling-test) | Tests a sample against the normal distribution, fitting its mean and spread. |
| [`AndersonDarling.KSample`](Stats-andersondarling-ksample) | Tests whether several samples come from one distribution. |
