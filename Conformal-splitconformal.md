> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Conformal is **0.2.0** — read [its documentation](Conformal-0.2.0-conformal).

[Home](Home) › [Conformal](Conformal) › [Conformal prediction](Conformal-prediction)

# SplitConformal

An interval instead of a point, a set instead of a class — and a coverage guarantee attached to
each. Static, stateless, and it never sees your model.

## Members

| Member | What it does |
| --- | --- |
| [`SplitConformal.Quantile`](Conformal-splitconformal-quantile) | The calibrated quantile: the `k`-th smallest calibration score. |
| [`ConformalQuantileRule`](Conformal-conformalquantilerule) | Which order statistic `Quantile` reads: the ceiling rank, or MAPIE's classification quantile. |
| [`SplitConformal.AbsoluteResiduals`](Conformal-splitconformal-absoluteresiduals) | A regressor's calibration scores, `\|y − ŷ\|`. |
| [`SplitConformal.Interval`](Conformal-splitconformal-interval) | `[ŷ − q, ŷ + q]` around a point prediction. |
| [`SplitConformal.NormalisedResiduals`](Conformal-splitconformal-normalisedresiduals) | A regressor's scores divided by a predicted residual, `\|y − ŷ\| / r̂`. |
| [`SplitConformal.NormalisedInterval`](Conformal-splitconformal-normalisedinterval) | `[ŷ − q·r̂, ŷ + q·r̂]`, whose width varies with the input. |
| [`SplitConformal.GammaScores`](Conformal-splitconformal-gammascores) | A regressor's signed relative errors, `(y − ŷ) / ŷ`, for a positive target. |
| [`SplitConformal.GammaInterval`](Conformal-splitconformal-gammainterval) | `[ŷ(1 + q_low), ŷ(1 + q_up)]`, one quantile a side. |
| [`SplitConformal.LeastAmbiguousScores`](Conformal-splitconformal-leastambiguousscores) | A classifier's LAC calibration scores, `1 − p̂(true class)`. |
| [`SplitConformal.PredictionSet`](Conformal-splitconformal-predictionset) | Every class whose probability clears `1 − q`. Possibly none. |
