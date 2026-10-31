> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Regression metrics](Metrics-regression)

# RootMeanSquaredError

`MeanSquaredError` with the square root taken, which puts it back into the target's units — the
version to show a human.

## Members

| Member | What it does |
| --- | --- |
| [`RootMeanSquaredError.Score`](Metrics-rootmeansquarederror-score) | The square root of the mean squared error, taken per output before the outputs are reduced. |
| [`RootMeanSquaredError.PerOutput`](Metrics-rootmeansquarederror-peroutput) | One root mean squared error per output, unreduced. |
