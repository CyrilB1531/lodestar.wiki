> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Distribution tails](Stats-tails)

# Distributions.NormalSf

The standard normal's upper tail: `P(Z > z)`.

<!-- docs-declaration -->

```csharp
public static double NormalSf(double z)
```

**Parameters** — `z` is the point. `NaN` answers `NaN`.

**Returns** — `scipy.stats.norm.sf(z)`.

**Exceptions** — None.

**Example** — three standard deviations up.

```csharp
using Lodestar.Stats;

double threeSigma = Distributions.NormalSf(3.0);   // => 0.001349…
```

**Remarks** — The same tail the package's tests read internally, published under #1158.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Distributions.NormalCdf`](Stats-distributions-normalcdf), [`Distributions.NormalIsf`](Stats-distributions-normalisf).
