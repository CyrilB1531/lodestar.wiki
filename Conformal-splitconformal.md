> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Conformal is **0.1.0** — read [its documentation](Conformal-0.1.0-conformal).

# SplitConformal

An interval instead of a point, a set instead of a class — and a coverage guarantee attached to
each. Static, stateless, and it never sees your model.

## Members

| Member | What it does |
| --- | --- |
| [`SplitConformal.Quantile`](Conformal-splitconformal-quantile) | The calibrated quantile: the `k`-th smallest calibration score. |
| [`SplitConformal.AbsoluteResiduals`](Conformal-splitconformal-absoluteresiduals) | A regressor's calibration scores, `\|y − ŷ\|`. |
| [`SplitConformal.Interval`](Conformal-splitconformal-interval) | `[ŷ − q, ŷ + q]` around a point prediction. |
| [`SplitConformal.LeastAmbiguousScores`](Conformal-splitconformal-leastambiguousscores) | A classifier's LAC calibration scores, `1 − p̂(true class)`. |
| [`SplitConformal.PredictionSet`](Conformal-splitconformal-predictionset) | Every class whose probability clears `1 − q`. Possibly none. |
