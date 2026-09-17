# Weighted least squares — `Lodestar.Stats.Regression`

One entry point. [`WeightedLeastSquares.Fit`](Stats-Regression-weightedleastsquares-fit) fits a linear model
with one weight per row and returns the same [`OlsSummary`](Stats-Regression-olssummary) an ordinary fit does,
at `statsmodels.api.WLS` parity.

**A weight is how much a row is trusted**, proportional to the inverse of its variance: a mean over
forty observations deserves more say than a mean over three. The design, the options and the table
are those of [ordinary least squares](Stats-Regression-ols), so a caller who already reads one reads the other.

## Why this exists

`MathNet.Numerics` 5.0.0 exports `WeightedRegression.Weighted`, and like every regression entry
point in that assembly it returns the coefficients and stops — the reading
[`decisions/0096`](0096-ordinary-least-squares-earns-its-own-package) recorded for
the unweighted fit holds here unchanged. Decision
[0115](0115-the-robust-covariances-come-first-and-the-tail-was-already-published)
put the weighted table first after the robust covariances.

## Types

| Type | What it is |
| --- | --- |
| [`WeightedLeastSquares`](Stats-Regression-weightedleastsquares) | Fits the weighted model and builds the table. |

The summary, the options and the covariance choice are [`OlsSummary`](Stats-Regression-olssummary),
[`OlsOptions`](Stats-Regression-olsoptions) and [`CovarianceType`](Stats-Regression-covariancetype).

## See also

- [Regression inference](Stats-Regression-regression-inference) — reading the table.
- [Generalized least squares](Stats-Regression-gls) — when the errors are correlated, not only unequal.
- [statsmodels → .NET](statsmodels) — what is delegated and what is not.
- [Python → C# equivalence](equivalence).
