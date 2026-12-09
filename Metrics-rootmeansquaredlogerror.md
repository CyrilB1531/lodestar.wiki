> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **1.0.0** — read [its documentation](Metrics-1.0.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Regression metrics](Metrics-regression)

# RootMeanSquaredLogError

`MeanSquaredLogError` with the square root taken, so the number reads as a log ratio rather than a
squared one.

## Members

| Member | What it does |
| --- | --- |
| [`RootMeanSquaredLogError.Score`](Metrics-rootmeansquaredlogerror-score) | The square root of the mean squared log error, taken per output before the outputs are reduced. |
| [`RootMeanSquaredLogError.PerOutput`](Metrics-rootmeansquaredlogerror-peroutput) | One root mean squared log error per output, unreduced. |
