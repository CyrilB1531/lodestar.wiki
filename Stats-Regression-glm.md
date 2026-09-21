[Home](Home) › [Stats-Regression](Stats-Regression)

# Generalized linear models — `Lodestar.Stats.Regression`

One entry point, [`GeneralizedLinearModel.Fit`](Stats-Regression-generalizedlinearmodel-fit): it fits a
response through a link function instead of an identity one, by IRLS, and reports what a
`statsmodels` `GLM(...).fit()` summary holds — the same inference table
[`OrdinaryLeastSquares.Fit`](Stats-Regression-ordinaryleastsquares-fit) reports, fitted through a link
instead of directly.

**Four families, all closed.** [`GlmFamily`](Stats-Regression-glmfamily) is `Binomial` (a `{0, 1}` response,
through the logit link), `Poisson` (a non-negative count, through the log link), `NegativeBinomial` (an
over-dispersed count, with a given `α`) or `Gamma` (a positive, skewed response, with an estimated scale)
— no interface, no caller-supplied family. [`GlmLink`](Stats-Regression-glmlink) chooses Gamma's link. IRLS cannot check that a caller-supplied family is internally
consistent, and an incoherent one produces a plausible inference table rather than an error, so a
family is chosen from a fixed set instead. Adding a member later is not a breaking change, which
is how the negative binomial (#769) and Gamma (#770) joined.

## Why this is not a second package

[Decision 0003](0003-the-package-layout-tiers-boundaries-and-edges)
measured this against the same three criteria
[decision 0003](0003-the-package-layout-tiers-boundaries-and-edges) gave
`Lodestar.Stats.Regression` its own package on — dependency profile, audience, release cadence —
and found none of them distinct from the OLS half already here. The IRLS loop reuses the
least-squares core `OrdinaryLeastSquares.Fit` does, through `Internal/LeastSquares.cs`, so the two
share code neither one exposes publicly: the Householder reflections on every iteration, where the
OLS tries the normal equations first.

## Types

| Type | What it is |
| --- | --- |
| [`GeneralizedLinearModel`](Stats-Regression-generalizedlinearmodel) | Fits the model by IRLS and builds the table. |
| [`GlmSummary`](Stats-Regression-glmsummary) | The fitted model, its errors, its p-values and its diagnostics. |
| [`GlmOptions`](Stats-Regression-glmoptions) | The intercept, the confidence level, the IRLS budget, the link and the negative binomial's `α`. |
| [`GlmFamily`](Stats-Regression-glmfamily) | The response distribution: `Binomial`, `Poisson`, `NegativeBinomial` or `Gamma`. |
| [`GlmLink`](Stats-Regression-glmlink) | The link: each family's default, `Log` or `Inverse`. |

## See also

- [Regression inference](Stats-Regression-regression-inference) — reading the table (written for
  OLS; the same reading applies once a link function stands in for the identity one).
- [statsmodels → .NET](statsmodels) — what is delegated and what is not.
- [Python → C# equivalence](equivalence).
