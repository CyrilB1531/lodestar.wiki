> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Distribution tails](Stats-1.0.0-tails)

# Distributions.ChiSquaredIsf

The `x` with `P(X > x) = p`: the inverse of `ChiSquaredSf`.

<!-- docs-declaration -->

```csharp
public static double ChiSquaredIsf(double p, double df)
```

**Parameters** — `p` is a probability in `[0, 1]`; `0` answers `+∞` and `1` answers `0`. `df` is the degrees of freedom, which must be positive and finite.

**Returns** — `scipy.stats.chi2.isf(p, df)`.

**Exceptions** — `ArgumentOutOfRangeException` when `p` is outside `[0, 1]`, `NaN` included, or when `df` is not positive.

**Example** — the 5% critical value of a test on four degrees of freedom.

```csharp
using Lodestar.Stats;

double critical = Distributions.ChiSquaredIsf(0.05, 4.0);   // => 9.487729…
```

**Remarks** — The mirror of [`ChiSquaredQuantile`](Stats-1.0.0-distributions-chisquaredquantile), inverting the upper tail directly so a small `p` keeps its digits.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Distributions.ChiSquaredQuantile`](Stats-1.0.0-distributions-chisquaredquantile), [`Distributions.ChiSquaredSf`](Stats-1.0.0-distributions-chisquaredsf).
