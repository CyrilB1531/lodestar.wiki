> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-0.4.0-regression)

# RootMeanSquaredLogError

`MeanSquaredLogError` with the square root taken, so the number reads as a log ratio rather than a
squared one.

## Members

| Member | What it does |
| --- | --- |
| [`RootMeanSquaredLogError.Score`](Metrics-0.4.0-rootmeansquaredlogerror-score) | The square root of the mean squared log error, taken per output before the outputs are reduced. |
| [`RootMeanSquaredLogError.PerOutput`](Metrics-0.4.0-rootmeansquaredlogerror-peroutput) | One root mean squared log error per output, unreduced. |
