# `Lodestar.Stats`

The package-level reference for `Lodestar.Stats`: the ten families of hypothesis test live in
[their own section](Stats-tests), the tail distributions they lean on in
[theirs](Stats-tails), and the time-series diagnostics in [theirs](Stats-timeseries). One
type sits above all three, because it is shared by entry points across the package rather than
belonging to any single test.

## Types

| Type | What it is |
| --- | --- |
| [`NanPolicy`](Stats-nanpolicy) | What a test does with a `NaN` in its input. |
