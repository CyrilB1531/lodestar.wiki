> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

# AalenSummary.PredictMedian

Each subject's median survival time: lifelines' `predict_median`.

<!-- docs-declaration -->

```csharp
public double[] PredictMedian(ReadOnlySpan<double> design)
```

**Parameters** — `design` holds the subjects' covariates row-major, `FeatureCount` per row; empty
for the one subject of a fit with no covariate.

**Returns** — one time per subject, among [`EventTimes`](Survival-1.0.0-aalensummary); infinity where the last
survival is still above one half.

**Exceptions** — `ArgumentException` when `design` is not whole rows of finite covariates.
`ArgumentException` naming `design` also when it, with any intercept column, or its rows times the
event times, is more cells than one array holds
([#1614](https://github.com/CyrilB1531/lodestar/issues/1614),
[#1616](https://github.com/CyrilB1531/lodestar/issues/1616)).

**Example** — an untreated patient, and a treated one whose survival never falls to one half.

```csharp
using Lodestar.Survival;

double[] treated = [0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1];
double[] months = [3, 10, 5, 4, 8, 18, 12, 6, 9, 20, 7, 15];
bool[] died = [true, true, true, false, true, true, true, true, true, false, true, true];

AalenSummary fit = AalenAdditive.Fit(treated, months, died, featureCount: 1);

double[] medians = fit.PredictMedian([0.0, 1.0]);
double untreated = medians[0];     // => 8
bool neverOnTreatment = double.IsPositiveInfinity(medians[1]);   // => True
```

**Remarks** — [`PredictPercentile`](Survival-1.0.0-aalensummary-predictpercentile) at one half, with the same
reading of a curve that does not fall monotonically.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`AalenSummary`](Survival-1.0.0-aalensummary),
[`AalenSummary.PredictExpectation`](Survival-1.0.0-aalensummary-predictexpectation).
