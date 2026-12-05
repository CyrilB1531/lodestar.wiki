> **Lodestar.Preprocessing 1.0.0.** This page is frozen at that release. Read [the current documentation](Preprocessing) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Encoding and imputation](Preprocessing-1.0.0-encoding)

# SimpleImputer.Transform

Fills the missing values of a row-major sample matrix.

<!-- docs-declaration -->

```csharp
public double[] Transform(ReadOnlySpan<double> samples)
```

**Parameters** — `samples` is the matrix to fill, row-major, with `FeatureCount` values per row.

**Returns** — a new array of the same length, with every `NaN` replaced.

**Exceptions** — `ArgumentException` when `samples` holds no row, a partial one, or an infinity.

**Example** — the statistic is the fit's, not the transform's.

```csharp
using Lodestar.Preprocessing;

double[] fitted = [1.0, 2.0, 3.0];

SimpleImputer imputer = SimpleImputer.Fit(fitted, featureCount: 1);

// The mean of 1, 2 and 3 — the row being filled has no say in it.
string filled = string.Join(",", imputer.Transform([double.NaN, 99.0]));  // => 2,99
```

**Remarks** — the width never changes, which is the divergence
[`Fit`](Preprocessing-1.0.0-simpleimputer-fit) explains: the reference's default returns one column fewer when a
feature was empty at fit time.

Never writes to the input.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SimpleImputer`](Preprocessing-1.0.0-simpleimputer), [`SimpleImputerOptions`](Preprocessing-1.0.0-simpleimputeroptions).
