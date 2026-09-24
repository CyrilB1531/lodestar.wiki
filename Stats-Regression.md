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

