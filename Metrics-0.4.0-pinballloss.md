> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-0.4.0-regression)

# PinballLoss

The loss for a model that predicts a quantile rather than a mean: over- and under-shooting are
charged different rates.

## Members

| Member | What it does |
| --- | --- |
| [`PinballLoss.Score`](Metrics-0.4.0-pinballloss-score) | The mean pinball loss at the quantile `alpha`. |
| [`PinballLoss.PerOutput`](Metrics-0.4.0-pinballloss-peroutput) | One pinball loss per output, unreduced. |
