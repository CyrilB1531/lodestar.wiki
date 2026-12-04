> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-1.0.0-regression)

# MeanSquaredLogError

Squared error on `log(1 + y)`: the metric for counts and quantities where being out by a factor
matters more than being out by an amount.

## Members

| Member | What it does |
| --- | --- |
| [`MeanSquaredLogError.Score`](Metrics-1.0.0-meansquaredlogerror-score) | The mean of the squared differences of `log(1 + y)`. |
| [`MeanSquaredLogError.PerOutput`](Metrics-1.0.0-meansquaredlogerror-peroutput) | One mean squared log error per output, unreduced. |
