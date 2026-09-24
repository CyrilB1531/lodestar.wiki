> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-0.4.0-regression)

# MeanAbsolutePercentageError

The miss as a fraction of the truth, for targets whose scale changes from sample to sample.

## Members

| Member | What it does |
| --- | --- |
| [`MeanAbsolutePercentageError.Score`](Metrics-0.4.0-meanabsolutepercentageerror-score) | The mean of `\|yTrue - yPred\| / \|yTrue\|`, with the denominator clamped away from zero. |
| [`MeanAbsolutePercentageError.PerOutput`](Metrics-0.4.0-meanabsolutepercentageerror-peroutput) | One mean absolute percentage error per output, unreduced. |
