> **Lodestar.Conformal 1.0.0.** This page is frozen at that release. Read [the current documentation](Conformal) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Conformal prediction](Conformal-1.0.0-prediction)

# SplitConformal

An interval instead of a point, a set instead of a class — and a coverage guarantee attached to
each. Static, stateless, and it never sees your model.

## Members

| Member | What it does |
| --- | --- |
| [`SplitConformal.Quantile`](Conformal-1.0.0-splitconformal-quantile) | The calibrated quantile: the `k`-th smallest calibration score. |
| [`ConformalQuantileRule`](Conformal-1.0.0-conformalquantilerule) | Which order statistic `Quantile` reads: the ceiling rank, or MAPIE's classification quantile. |
| [`SplitConformal.AbsoluteResiduals`](Conformal-1.0.0-splitconformal-absoluteresiduals) | A regressor's calibration scores, `\|y − ŷ\|`. |
| [`SplitConformal.Interval`](Conformal-1.0.0-splitconformal-interval) | `[ŷ − q, ŷ + q]` around a point prediction. |
| [`SplitConformal.NormalisedResiduals`](Conformal-1.0.0-splitconformal-normalisedresiduals) | A regressor's scores divided by a predicted residual, `\|y − ŷ\| / r̂`. |
| [`SplitConformal.NormalisedInterval`](Conformal-1.0.0-splitconformal-normalisedinterval) | `[ŷ − q·r̂, ŷ + q·r̂]`, whose width varies with the input. |
| [`SplitConformal.GammaScores`](Conformal-1.0.0-splitconformal-gammascores) | A regressor's signed relative errors, `(y − ŷ) / ŷ`, for a positive target. |
| [`SplitConformal.GammaInterval`](Conformal-1.0.0-splitconformal-gammainterval) | `[ŷ(1 + q_low), ŷ(1 + q_up)]`, one quantile a side. |
| [`SplitConformal.LeastAmbiguousScores`](Conformal-1.0.0-splitconformal-leastambiguousscores) | A classifier's LAC calibration scores, `1 − p̂(true class)`. |
| [`SplitConformal.PredictionSet`](Conformal-1.0.0-splitconformal-predictionset) | Every class whose probability clears `1 − q`. Possibly none. |
