[Home](Home) › [Stats-Regression](Stats-Regression)

# Panel data — `Lodestar.Stats.Regression.Panel`

The data types [`PanelRegression`](Stats-Regression-panelregression) takes and returns. They are compiled
into `Lodestar.Abstractions`, as every public data type that carries no logic is
([decision 0003](0003-the-package-layout-tiers-boundaries-and-edges)), in their
own namespace: the covariances here are `linearmodels`' panel four, clustered by entity or period
and Driscoll-Kraay's, not the instrumental-variables four.

## Types

| Type | What it is |
| --- | --- |
| [`PanelDesign`](Stats-Regression-paneldesign) | The response, the regressors, and each row's entity and period. |
| [`PanelOptions`](Stats-Regression-paneloptions) | The effects, the covariance, its clusters and kernel, and the intercept. |
| [`PanelCovarianceType`](Stats-Regression-panelcovariancetype) | Unadjusted, robust, clustered or Driscoll-Kraay. |
| [`PanelSummary`](Stats-Regression-panelsummary) | The table, the three R², the model tests and the variance components. |

The tests they report are [`WaldTest`](Stats-Regression-waldtest)s and the kernels
[`KernelType`](Stats-Regression-kerneltype)s, both shared with the instrumental-variables estimators in the
[common types](Stats-Regression-common).

## See also

- [Panel regression](Stats-Regression-panel) — the estimators.
- [Python → C# equivalence](equivalence).
