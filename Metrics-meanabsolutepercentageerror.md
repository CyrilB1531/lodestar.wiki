> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **1.0.0** — read [its documentation](Metrics-1.0.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Regression metrics](Metrics-regression)

# MeanAbsolutePercentageError

The miss as a fraction of the truth, for targets whose scale changes from sample to sample.

## Members

| Member | What it does |
| --- | --- |
| [`MeanAbsolutePercentageError.Score`](Metrics-meanabsolutepercentageerror-score) | The mean of `\|yTrue - yPred\| / \|yTrue\|`, with the denominator clamped away from zero. |
| [`MeanAbsolutePercentageError.PerOutput`](Metrics-meanabsolutepercentageerror-peroutput) | One mean absolute percentage error per output, unreduced. |
