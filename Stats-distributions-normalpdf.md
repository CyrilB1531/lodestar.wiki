> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Distribution tails](Stats-tails)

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

**See also** — [`Distributions.NormalCdf`](Stats-distributions-normalcdf), [`Distributions.NormalSf`](Stats-distributions-normalsf).
