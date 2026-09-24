> **Lodestar.Preprocessing 0.2.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Feature scaling](Preprocessing-0.2.0-scaling)

# MaxAbsScaler.InverseTransform

Undoes [`Transform`](Preprocessing-0.2.0-maxabsscaler-transform), returning values on the original scale.

<!-- docs-declaration -->

```csharp
public double[] InverseTransform(ReadOnlySpan<double> samples)
```

<!-- docs-declaration -->

```csharp
public CsrMatrix InverseTransform(CsrMatrix samples)
```

The second overload takes a [`CsrMatrix`](Abstractions-csrmatrix) and returns a new one storing the same positions, each value multiplied by its column's `Scale`: a zero stays a zero, so nothing absent becomes stored.

**Parameters** — `samples` is the scaled matrix, row-major, with `FeatureCount` values per row.

**Returns** — a new array of the same length, back on the input scale.

**Exceptions** — `ArgumentException` when `samples` holds no row, a partial one, or a non-finite value.

The sparse overload throws `ArgumentNullException` when `samples` is `null`, `ArgumentException` when it holds no row or its column count is not `FeatureCount` or it stores a non-finite value.

**Example** — the inverse leaves the unit interval that clipping bounded.

```csharp
using Lodestar.Preprocessing;

MaxAbsScaler scaler = MaxAbsScaler.Fit([0.0, 10.0], 1, new MaxAbsScalerOptions { Clip = true });

double back = scaler.InverseTransform([5.0])[0];  // => 50
```

**Remarks** — **it never clips, even when the scaler does**, for the reason
[`MinMaxScaler.InverseTransform`](Preprocessing-0.2.0-minmaxscaler-inversetransform) gives: a clipped value has lost
what it was.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`MaxAbsScaler.Transform`](Preprocessing-0.2.0-maxabsscaler-transform), [`MaxAbsScaler`](Preprocessing-0.2.0-maxabsscaler).
