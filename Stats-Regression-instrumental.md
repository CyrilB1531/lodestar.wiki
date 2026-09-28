[Home](Home) › [Stats-Regression](Stats-Regression)

# Instrumental-variables data — `Lodestar.Stats.Regression.Instrumental`

The data types [`InstrumentalVariables`](Stats-Regression-instrumentalvariables) takes and returns. They are
compiled into `Lodestar.Abstractions`, as every public data type that carries no logic is
([decision 0003](0003-the-package-layout-tiers-boundaries-and-edges)), in their
own namespace so that none of them borrows a name from ordinary least squares: the covariances here
are `linearmodels`' four, not `statsmodels`' seven.

## Types

| Type | What it is |
| --- | --- |
| [`IvDesign`](Stats-Regression-ivdesign) | The response and the three blocks: exogenous, endogenous, instruments. |
| [`IvOptions`](Stats-Regression-ivoptions) | The covariance, its kernel and scaling, Fuller's `α`, GMM's weight and the intercept. |
| [`IvCovarianceType`](Stats-Regression-ivcovariancetype) | Unadjusted, robust, kernel or clustered. |
| [`IvSummary`](Stats-Regression-ivsummary) | The table, R², the model test, the first stage and the overidentification test. |
| [`IvFirstStage`](Stats-Regression-ivfirststage) | One endogenous regressor's first-stage diagnostics. |

The tests they report are [`WaldTest`](Stats-Regression-waldtest)s and the kernels [`KernelType`](Stats-Regression-kerneltype)s,
both shared with the panel estimators in the [common types](Stats-Regression-common).

## See also

- [Instrumental variables](Stats-Regression-iv) — the estimators.
- [Python → C# equivalence](equivalence).
