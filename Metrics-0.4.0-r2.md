> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-0.4.0-regression)

# R2

The coefficient of determination: how much better the model is than always predicting the mean,
as a unitless score.

## Members

| Member | What it does |
| --- | --- |
| [`R2.Score`](Metrics-0.4.0-r2-score) | One score for the whole prediction: `1` minus the residual variance over the truth's variance. |
| [`R2.PerOutput`](Metrics-0.4.0-r2-peroutput) | One score per output, unreduced. |
| [`R2.VarianceWeighted`](Metrics-0.4.0-r2-varianceweighted) | One score, each output counted in proportion to how much its own truth varies. |
