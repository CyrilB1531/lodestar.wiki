> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Regression metrics](Metrics-0.4.0-regression)

# RootMeanSquaredError

`MeanSquaredError` with the square root taken, which puts it back into the target's units — the
version to show a human.

## Members

| Member | What it does |
| --- | --- |
| [`RootMeanSquaredError.Score`](Metrics-0.4.0-rootmeansquarederror-score) | The square root of the mean squared error, taken per output before the outputs are reduced. |
| [`RootMeanSquaredError.PerOutput`](Metrics-0.4.0-rootmeansquarederror-peroutput) | One root mean squared error per output, unreduced. |
