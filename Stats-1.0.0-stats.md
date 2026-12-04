> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Overview — `Lodestar.Stats`

The package-level reference for `Lodestar.Stats`: the ten families of hypothesis test live in
[their own section](Stats-1.0.0-tests), and the tail distributions they lean on in
[theirs](Stats-1.0.0-tails). The time-series diagnostics ship in their own package,
[`Lodestar.Stats.TimeSeries`](Stats-TimeSeries-correlation). One type sits above both
sections, because it is shared by entry points across the package rather than belonging to any
single test.

## Types

| Type | What it is |
| --- | --- |
| [`NanPolicy`](Stats-1.0.0-nanpolicy) | What a test does with a `NaN` in its input. |
