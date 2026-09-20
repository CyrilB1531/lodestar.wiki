# Generalized least squares — `Lodestar.Stats.Regression`

One entry point. [`GeneralizedLeastSquares.Fit`](Stats-Regression-generalizedleastsquares-fit) fits a linear model
under an error covariance the caller supplies and returns the same [`OlsSummary`](Stats-Regression-olssummary) an
ordinary fit does, at `statsmodels.api.GLS` parity.

**For errors that are correlated**, not only unequal: neighbouring readings in time or space, repeated
measurements of one unit. The rows are whitened by the inverse of the covariance's Cholesky factor and
fitted as [ordinary least squares](Stats-Regression-ols) would. A covariance that is diagonal is
[weighted least squares](Stats-Regression-wls) with weights `1/σ`, which is also how `statsmodels`' vector `sigma` maps here.

## Why this exists

`MathNet.Numerics` 5.0.0 exports no generalized least squares at all, and its weighted regression returns the
coefficients only — the reading
[`decisions/0096`](0096-ordinary-least-squares-earns-its-own-package) recorded.
Decision [0115](0115-the-robust-covariances-come-first-and-the-tail-was-already-published)
put `GLS` after the weighted fit and the GLM families.

## Types

| Type | What it is |
| --- | --- |
| [`GeneralizedLeastSquares`](Stats-Regression-generalizedleastsquares) | Fits the model under a given error covariance and builds the table. |

The summary, the options and the covariance of the estimates are [`OlsSummary`](Stats-Regression-olssummary),
[`OlsOptions`](Stats-Regression-olsoptions) and [`CovarianceType`](Stats-Regression-covariancetype).

## See also

- [Regression inference](Stats-Regression-regression-inference) — reading the table.
- [statsmodels → .NET](statsmodels) — what is delegated and what is not.
- [Python → C# equivalence](equivalence).
