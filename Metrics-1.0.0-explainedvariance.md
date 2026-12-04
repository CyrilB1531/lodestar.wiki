> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-1.0.0-regression)

# ExplainedVariance

`R2`'s forgiving cousin: it measures whether the prediction tracks the truth's ups and downs, and
does not charge for being consistently off by a fixed amount.

## Members

| Member | What it does |
| --- | --- |
| [`ExplainedVariance.Score`](Metrics-1.0.0-explainedvariance-score) | One number for the whole prediction: the share of the truth's variance the residuals do not carry. |
| [`ExplainedVariance.PerOutput`](Metrics-1.0.0-explainedvariance-peroutput) | One score per output, unreduced. |
| [`ExplainedVariance.VarianceWeighted`](Metrics-1.0.0-explainedvariance-varianceweighted) | One number, each output counted in proportion to how much its own truth varies. |
