> **Lodestar.Preprocessing 1.0.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Feature scaling](Preprocessing-1.0.0-scaling)

# MinMaxScalerOptions

The range [`MinMaxScaler`](Preprocessing-1.0.0-minmaxscaler) maps each feature onto, and whether it clips to it.

<!-- docs-declaration -->

```csharp
public sealed record MinMaxScalerOptions
```

**Properties** — `Low` and `High` are the bounds each feature's minimum and maximum map to,
defaulting to 0 and 1 as `sklearn.preprocessing.MinMaxScaler`'s `feature_range` does. `Clip`
bounds [`Transform`](Preprocessing-1.0.0-minmaxscaler-transform)'s output to them, off by default.

**Example** — a range that is not the unit interval.

```csharp
using Lodestar.Preprocessing;

double[] samples = [0.0, 2.0, 4.0];

MinMaxScaler scaler = MinMaxScaler.Fit(
    samples, featureCount: 1, new MinMaxScalerOptions { Low = -5.0, High = 3.0 });

double bottom = scaler.Transform(samples)[0];  // => -5
double top = scaler.Transform(samples)[2];     // => 3
```

**Remarks** — the two bounds are separate properties rather than a tuple, because a record with
named members is what a caller reads back; `feature_range` is scikit-learn's spelling of the same
pair. A low bound at or above the high one is refused, as is a non-finite one.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`MinMaxScaler`](Preprocessing-1.0.0-minmaxscaler), [`MinMaxScaler.Fit`](Preprocessing-1.0.0-minmaxscaler-fit).

## Members

| Member | What it does |
| --- | --- |
| [`MinMaxScalerOptions.GetHashCode`](Preprocessing-1.0.0-minmaxscaleroptions-gethashcode) | A hash consistent with the equality, every `NaN` alike. |
