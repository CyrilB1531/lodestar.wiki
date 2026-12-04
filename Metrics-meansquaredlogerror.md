> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **1.0.0** — read [its documentation](Metrics-1.0.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Regression metrics](Metrics-regression)

# MeanSquaredLogError

Squared error on `log(1 + y)`: the metric for counts and quantities where being out by a factor
matters more than being out by an amount.

## Members

| Member | What it does |
| --- | --- |
| [`MeanSquaredLogError.Score`](Metrics-meansquaredlogerror-score) | The mean of the squared differences of `log(1 + y)`. |
| [`MeanSquaredLogError.PerOutput`](Metrics-meansquaredlogerror-peroutput) | One mean squared log error per output, unreduced. |
