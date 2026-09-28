> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Survival is **0.2.0** — read [its documentation](Survival-0.2.0-survival-analysis).

[Home](Home) › [Survival](Survival) › [Survival estimators](Survival-estimators)

# RestrictedMeanResult

The restricted mean survival time of a curve, with its variance: what
[`KaplanMeier.RestrictedMean`](Survival-kaplanmeier-restrictedmean) returns.

<!-- docs-declaration -->

```csharp
public sealed record RestrictedMeanResult(double Mean, double Variance)
```

**Properties** — `Mean` is the area under the survival curve up to the horizon, lifelines' RMST.
`Variance` is the restricted second moment less the squared mean, as lifelines defines it.

**Example** — one subject, dead at time two: two time units of survival, all of them certain.

```csharp
using Lodestar.Survival;

RestrictedMeanResult result = KaplanMeier.RestrictedMean(KaplanMeier.Estimate([2], [true]));

double mean = result.Mean;          // => 2
double variance = result.Variance;  // => 0
```

**Remarks** — the variance is that of the survival time restricted to the horizon under the fitted
curve, not the sampling variance of the mean; lifelines names it the same way.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`KaplanMeier.RestrictedMean`](Survival-kaplanmeier-restrictedmean).

## Members

| Member | What it does |
| --- | --- |
| [`RestrictedMeanResult.GetHashCode`](Survival-restrictedmeanresult-gethashcode) | A hash consistent with the equality, every `NaN` alike. |
