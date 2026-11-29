[Home](Home) › [Stats-TimeSeries](Stats-TimeSeries)

# Vector autoregression — `Lodestar.Stats.TimeSeries`

One entry point, [`VectorAutoregression.Fit`](Stats-TimeSeries-vectorautoregression-fit), which estimates a VAR(p): several series
that move together, each explained by every series' own past, with the table `statsmodels`' `VAR(y).fit(p)` prints —
the coefficients per equation with their standard errors, t statistics and p-values, the residual covariances, the
log-likelihood, and the four information criteria.

**Why this model and not the others.**
[Decision 0004](0004-what-is-written-here-and-what-is-delegated) records
the reading of ARIMA, SARIMAX, VAR and state space. The likelihood-fitted three do not reproduce their own answer at the tolerance
every corpus here is held to; the VAR is least squares on the stacked lags, which `numpy.linalg.lstsq` matches at a
relative gap of `0.0`, so it could be written, and is
([decision 0011](0011-vector-autoregression-instrumental-variables-and-panel-regression-are-written-here)
amends `0004`'s row to say so). Forecasting stays delegated to `Microsoft.ML.TimeSeries` ([decision 0004](0004-what-is-written-here-and-what-is-delegated)).

## Types

| Type | What it is |
| --- | --- |
| [`VectorAutoregression`](Stats-TimeSeries-vectorautoregression) | Fits the model and builds the table. |
| [`VarSummary`](Stats-TimeSeries-varsummary) | The coefficients per equation, their inference, and the whole-model numbers. |
| [`VarOptions`](Stats-TimeSeries-varoptions) | The deterministic terms each equation carries. |

## See also

- [Stationarity tests](Stats-TimeSeries-stationarity-tests) — what to run before fitting one.
- [Serial correlation](Stats-TimeSeries-correlation) — the diagnostics that lead to a lag order.
- [statsmodels → .NET](statsmodels), [Python → C# equivalence](equivalence).
