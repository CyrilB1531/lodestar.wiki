> **Lodestar.Conformal 0.1.0.** This page is frozen at that release. Read [the current documentation](Conformal) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

# SplitConformal

An interval instead of a point, a set instead of a class — and a coverage guarantee attached to
each. Static, stateless, and it never sees your model.

## Members

| Member | What it does |
| --- | --- |
| [`SplitConformal.Quantile`](Conformal-0.1.0-splitconformal-quantile) | The calibrated quantile: the `k`-th smallest calibration score. |
| [`SplitConformal.AbsoluteResiduals`](Conformal-0.1.0-splitconformal-absoluteresiduals) | A regressor's calibration scores, `\|y − ŷ\|`. |
| [`SplitConformal.Interval`](Conformal-0.1.0-splitconformal-interval) | `[ŷ − q, ŷ + q]` around a point prediction. |
| [`SplitConformal.LeastAmbiguousScores`](Conformal-0.1.0-splitconformal-leastambiguousscores) | A classifier's LAC calibration scores, `1 − p̂(true class)`. |
| [`SplitConformal.PredictionSet`](Conformal-0.1.0-splitconformal-predictionset) | Every class whose probability clears `1 − q`. Possibly none. |
