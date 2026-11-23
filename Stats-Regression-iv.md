[Home](Home) › [Stats-Regression](Stats-Regression)

# Instrumental variables — `Lodestar.Stats.Regression`

One entry point, [`InstrumentalVariables`](Stats-Regression-instrumentalvariables), for a regressor that is
correlated with the error — measured with error, chosen by the unit being measured, or determined
jointly with the response. Least squares is biased there, and no amount of data removes the bias;
an instrument that moves the regressor and touches the response only through it does. Two-stage
least squares, LIML and two-step GMM are fitted with the whole table `linearmodels` reports: the
estimates and their errors under four covariances, the first-stage diagnostics that say whether the
instruments are strong, and the overidentification test that says whether they agree.

## Why this exists

No .NET library publishes an instrumental-variables estimator with its inference table: Math.NET
Numerics, Accord and ML.NET fit least squares and stop
([decision 0004](0004-what-is-written-here-and-what-is-delegated)), and
[decision 0011](0011-vector-autoregression-instrumental-variables-and-panel-regression-are-written-here)
records these estimators as written here. The
estimators are closed forms, so they are replayed against `linearmodels` at `1e-9` from a frozen
corpus rather than approximated.

## Types

| Type | What it is |
| --- | --- |
| [`InstrumentalVariables`](Stats-Regression-instrumentalvariables) | Fits 2SLS, LIML and two-step GMM and builds the table. |

The data it takes and returns — [`IvDesign`](Stats-Regression-ivdesign),
[`IvOptions`](Stats-Regression-ivoptions), [`IvSummary`](Stats-Regression-ivsummary) and the rest —
live in [`Lodestar.Stats.Regression.Instrumental`](Stats-Regression-instrumental).

## See also

- [Ordinary least squares](Stats-Regression-ols) — the estimator this one corrects.
- [Regression inference](Stats-Regression-regression-inference) — reading the table.
- [Python → C# equivalence](equivalence).
