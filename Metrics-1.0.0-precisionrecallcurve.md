> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-1.0.0-classification)

# PrecisionRecallCurve

The precision-recall curve as plot data. Where [`RocCurve`](Metrics-1.0.0-roccurve) barely moves when a few
thousand negatives are ranked above a handful of positives, this collapses — which is why it is the
curve to plot when positives are rare.

Each list is a read-only view the curve owns, so no cast writes through it
([#1473](https://github.com/CyrilB1531/lodestar/issues/1473)).

## Its thresholds array is one shorter, deliberately

`Precision` and `Recall` have one more entry than `Thresholds`. The extra point is the endpoint at
recall `0` and precision `1`, which **no threshold produces** — it is where the model predicts
nothing positive at all.

Padding the array to match would invent a threshold for that point, and a caller plotting thresholds
against precision would silently plot one pair too many. The asymmetry is the reference's, and named properties keep it visible where three `out` arrays
would hide it.

## The area under it is not the average precision

[`Auc.Trapezoid`](Metrics-1.0.0-auc-trapezoid) over these points interpolates between two thresholds as though
the curve were straight there, and reads optimistic:
[`AveragePrecision.Score`](Metrics-1.0.0-averageprecision-score) sums the steps instead. Measured on
the worked case, `0.7916…` against `0.8333…`. A test holds the two apart rather than a reader having
to.

`dropIntermediate` is `false` here, as the reference has it, and drops by a different rule from
[`RocCurve`](Metrics-1.0.0-roccurve)'s — see that page's table.

## Members

| Member | What it does |
| --- | --- |
| [`PrecisionRecallCurve.Compute`](Metrics-1.0.0-precisionrecallcurve-compute) | Draws the curve from labels and scores. |
