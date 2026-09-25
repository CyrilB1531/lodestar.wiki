# Stats-Regression

## Start here

- [Regression inference](Stats-Regression-regression-inference)
- [Lodestar.Stats.Regression](Stats-Regression-Lodestar.Stats.Regression)
- [Performance — Lodestar.Stats.Regression](Stats-Regression-performance)

## Namespaces

- [Ordinary least squares — `Lodestar.Stats.Regression`](Stats-Regression-ols) — Two ways to fit a linear model by ordinary least squares.
- [Weighted least squares — `Lodestar.Stats.Regression`](Stats-Regression-wls) — One entry point, for a linear model whose rows are not equally trusted.
- [Generalized least squares — `Lodestar.Stats.Regression`](Stats-Regression-gls) — One entry point, for a linear model whose errors are correlated.
- [Generalized linear models — `Lodestar.Stats.Regression`](Stats-Regression-glm) — One entry point, [`GeneralizedLinearModel.Fit`](Stats-Regression-generalizedlinearmodel-fit): it fits a response through a link function instead of an identity one, by IRLS, and reports what a `statsmodels` `GLM(...).fit()` summary holds — the same inference table [`OrdinaryLeastSquares.Fit`](Stats-Regression-ordinaryleastsquares-fit) reports, fitted through a link instead of directly.
- [Multinomial logit — `Lodestar.Stats.Regression`](Stats-Regression-mnlogit) — One entry point, [`MultinomialLogit.Fit`](Stats-Regression-multinomiallogit-fit), for a response with more than two unordered categories.
- [Instrumental variables — `Lodestar.Stats.Regression`](Stats-Regression-iv) — One entry point, [`InstrumentalVariables`](Stats-Regression-instrumentalvariables), for a regressor that is correlated with the error — measured with error, chosen by the unit being measured, or determined jointly with the response.
- [Panel regression — `Lodestar.Stats.Regression`](Stats-Regression-panel) — One entry point, [`PanelRegression`](Stats-Regression-panelregression), for data that follows the same entities over several periods: firms by year, patients by visit, regions by month.
- [Shared regression types — `Lodestar.Stats.Regression`](Stats-Regression-common) — The data types more than one estimator family reads or returns: the test every family reports its χ² and F statistics as, and the lag windows the kernel covariances weight with.
- [Instrumental-variables data — `Lodestar.Stats.Regression.Instrumental`](Stats-Regression-instrumental) — The data types [`InstrumentalVariables`](Stats-Regression-instrumentalvariables) takes and returns.
- [Panel data — `Lodestar.Stats.Regression.Panel`](Stats-Regression-paneldata) — The data types [`PanelRegression`](Stats-Regression-panelregression) takes and returns.

