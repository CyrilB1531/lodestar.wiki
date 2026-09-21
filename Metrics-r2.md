> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.3.0** — read [its documentation](Metrics-0.3.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Regression metrics](Metrics-regression)

# R2

The coefficient of determination: how much better the model is than always predicting the mean,
as a unitless score.

## Members

| Member | What it does |
| --- | --- |
| [`R2.Score`](Metrics-r2-score) | One score for the whole prediction: `1` minus the residual variance over the truth's variance. |
| [`R2.PerOutput`](Metrics-r2-peroutput) | One score per output, unreduced. |
| [`R2.VarianceWeighted`](Metrics-r2-varianceweighted) | One score, each output counted in proportion to how much its own truth varies. |
