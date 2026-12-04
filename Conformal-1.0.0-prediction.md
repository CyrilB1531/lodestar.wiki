> **Lodestar.Conformal 1.0.0.** This page is frozen at that release. Read [the current documentation](Conformal) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Conformal prediction — `Lodestar.Conformal`

A model gives you one number, or one class. This page turns it into an **interval**, or a **set**,
that contains the truth a stated fraction of the time — 90 % of the time, say — and the fraction is
a finite-sample guarantee rather than an asymptotic hope. It costs a held-out calibration set and
nothing else: no retraining, no distributional assumption, and no assumption that the model is any
good. A bad model gets wide intervals, which is the correct answer.

For split conformal there is one type, [`SplitConformal`](Conformal-1.0.0-splitconformal), and it is static, beside the
[`ConformalQuantileRule`](Conformal-1.0.0-conformalquantilerule) its quantile takes. The
calibrated quantile is handed back to you rather than kept inside an object, because it is the
number that carries the guarantee and you should be able to look at it.

The whole procedure is three calls:

1. Score the calibration set —
   [`AbsoluteResiduals`](Conformal-1.0.0-splitconformal-absoluteresiduals) for a regressor,
   [`LeastAmbiguousScores`](Conformal-1.0.0-splitconformal-leastambiguousscores) for a classifier.
2. Turn the scores into one number — [`Quantile`](Conformal-1.0.0-splitconformal-quantile).
3. Apply it to a new prediction — [`Interval`](Conformal-1.0.0-splitconformal-interval) or
   [`PredictionSet`](Conformal-1.0.0-splitconformal-predictionset).

> **The guarantee assumes exchangeability.** It does not hold for time series, for data with drift,
> or for any split that leaks. The intervals still come out; they simply do not cover, and nothing
> in the output says so. The guide's
> [*Exchangeability*](Conformal-1.0.0-conformal#exchangeability) section is the part of this
> documentation worth reading before the API.

| Member | What it does |
| --- | --- |
| [`SplitConformal.Quantile`](Conformal-1.0.0-splitconformal-quantile) | The calibrated quantile: the `k`-th smallest score, with `k = ceil((n + 1)(1 − α))`. |
| [`ConformalQuantileRule`](Conformal-1.0.0-conformalquantilerule) | Which order statistic `Quantile` reads: the ceiling rank, or MAPIE's classification quantile. |
| [`SplitConformal.AbsoluteResiduals`](Conformal-1.0.0-splitconformal-absoluteresiduals) | A regressor's calibration scores, `\|y − ŷ\|`. |
| [`SplitConformal.Interval`](Conformal-1.0.0-splitconformal-interval) | `[ŷ − q, ŷ + q]` around a point prediction. |
| [`SplitConformal.NormalisedResiduals`](Conformal-1.0.0-splitconformal-normalisedresiduals) | A regressor's scores divided by a predicted residual, `\|y − ŷ\| / r̂`. |
| [`SplitConformal.NormalisedInterval`](Conformal-1.0.0-splitconformal-normalisedinterval) | `[ŷ − q·r̂, ŷ + q·r̂]`, whose width varies with the input. |
| [`SplitConformal.GammaScores`](Conformal-1.0.0-splitconformal-gammascores) | A regressor's signed relative errors, `(y − ŷ) / ŷ`, for a positive target. |
| [`SplitConformal.GammaInterval`](Conformal-1.0.0-splitconformal-gammainterval) | `[ŷ(1 + q_low), ŷ(1 + q_up)]`, one quantile a side. |
| [`SplitConformal.LeastAmbiguousScores`](Conformal-1.0.0-splitconformal-leastambiguousscores) | A classifier's LAC calibration scores, `1 − p̂(true class)`. |
| [`SplitConformal.PredictionSet`](Conformal-1.0.0-splitconformal-predictionset) | Every class whose probability clears `1 − q`. Possibly none. |

## Without a calibration set

When the data is too scarce to hold a calibration set out,
[`CrossConformal`](Conformal-1.0.0-crossconformal) scores every training sample with a model fitted
without it — CV+, Jackknife+ and the jackknife-after-bootstrap — at the price of a weaker
guarantee, `1 − 2α`.

| Member | What it does |
| --- | --- |
| [`CrossConformal.OutOfSample`](Conformal-1.0.0-crossconformal-outofsample) | Each training sample's prediction by the models fitted without it. |
| [`CrossConformal.Interval`](Conformal-1.0.0-crossconformal-interval) | The interval at a test point for the absolute-residual score. |
| [`CrossConformal.GammaInterval`](Conformal-1.0.0-crossconformal-gammainterval) | The interval at a test point for the gamma score. |
| [`CrossConformalMethod`](Conformal-1.0.0-crossconformalmethod) | Plus or min-max. |
| [`CrossConformalAggregation`](Conformal-1.0.0-crossconformalaggregation) | Mean or median, over the models that held a sample out. |
