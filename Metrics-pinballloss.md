> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.2.0** — read [its documentation](Metrics-0.2.0-accuracy).

# PinballLoss

The loss for a model that predicts a quantile rather than a mean: over- and under-shooting are
charged different rates.

## Members

| Member | What it does |
| --- | --- |
| [`PinballLoss.Score`](Metrics-pinballloss-score) | The mean pinball loss at the quantile `alpha`. |
| [`PinballLoss.PerOutput`](Metrics-pinballloss-peroutput) | One pinball loss per output, unreduced. |
