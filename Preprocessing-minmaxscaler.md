> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Preprocessing is **1.0.0** — read [its documentation](Preprocessing-1.0.0-Lodestar.Preprocessing).

[Home](Home) › [Preprocessing](Preprocessing) › [Feature scaling](Preprocessing-scaling)

# MinMaxScaler

Maps each feature onto a fixed range.

<!-- docs-declaration -->

```csharp
public sealed class MinMaxScaler
```

**Properties** — `FeatureCount` and `SampleCount` are the shape it was fitted on. `DataMinimum`,
`DataMaximum` and `DataRange` are what it saw; `Scale` and `Minimum` are what
[`Transform`](Preprocessing-minmaxscaler-transform) multiplies and adds. None is nullable: unlike
[`StandardScaler`](Preprocessing-standardscaler), every statistic here exists whatever the options say.

**Example** — three rows, two features, the second constant.

```csharp
using Lodestar.Preprocessing;

double[] samples = [1.0, 10.0, 3.0, 10.0, 5.0, 10.0];

MinMaxScaler scaler = MinMaxScaler.Fit(samples, featureCount: 2);

double scale = scaler.Scale[0];          // => 0.25
double constantScale = scaler.Scale[1];  // => 1

double[] mapped = scaler.Transform(samples);
double smallest = mapped[0];             // => 0
```

**Remarks** — the first feature spans 1 to 5, so a quarter maps it onto `[0, 1]`. The second never
varies, and its scale is **1 rather than a division by zero**: the rule is `range < 10·eps`, not
`range == 0`, which [`MinMaxScaler.Fit`](Preprocessing-minmaxscaler-fit) states with the measurement behind it.
A feature the floor catches lands on the bottom of the range.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`MinMaxScalerOptions`](Preprocessing-minmaxscaleroptions), the [feature scaling index](Preprocessing-scaling),
the [Python equivalence table](equivalence).

## Members

| Member | What it does |
| --- | --- |
| [`MinMaxScaler.Fit`](Preprocessing-minmaxscaler-fit) | Fits a scaler on a row-major sample matrix. |
| [`MinMaxScaler.InverseTransform`](Preprocessing-minmaxscaler-inversetransform) | Undoes `Transform`, and never clips. |
| [`MinMaxScaler.PartialFit`](Preprocessing-minmaxscaler-partialfit) | Folds another batch into the fitted statistics. |
| [`MinMaxScaler.Transform`](Preprocessing-minmaxscaler-transform) | Maps a matrix onto the fitted range. |
