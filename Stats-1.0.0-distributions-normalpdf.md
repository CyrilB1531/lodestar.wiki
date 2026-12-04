> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Distribution tails](Stats-1.0.0-tails)

# Distributions.NormalPdf

The standard normal density.

<!-- docs-declaration -->

```csharp
public static double NormalPdf(double z)
```

**Parameters** — `z` is the point. `NaN` answers `NaN`.

**Returns** — `scipy.stats.norm.pdf(z)`.

**Exceptions** — None.

**Example** — the density at one standard deviation.

```csharp
using Lodestar.Stats;

double atOne = Distributions.NormalPdf(1.0);   // => 0.241970…
```

**Remarks** — `exp(−z²/2) / √(2π)`, which underflows to zero past `|z| ≈ 38.6`, where scipy's does too.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Distributions.NormalCdf`](Stats-1.0.0-distributions-normalcdf), [`Distributions.NormalSf`](Stats-1.0.0-distributions-normalsf).
