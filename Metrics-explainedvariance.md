> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Regression metrics](Metrics-regression)

# ExplainedVariance

`R2`'s forgiving cousin: it measures whether the prediction tracks the truth's ups and downs, and
does not charge for being consistently off by a fixed amount.

## Members

| Member | What it does |
| --- | --- |
| [`ExplainedVariance.Score`](Metrics-explainedvariance-score) | One number for the whole prediction: the share of the truth's variance the residuals do not carry. |
| [`ExplainedVariance.PerOutput`](Metrics-explainedvariance-peroutput) | One score per output, unreduced. |
| [`ExplainedVariance.VarianceWeighted`](Metrics-explainedvariance-varianceweighted) | One number, each output counted in proportion to how much its own truth varies. |
