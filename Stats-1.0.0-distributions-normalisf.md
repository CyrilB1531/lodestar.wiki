> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Distribution tails](Stats-1.0.0-tails)

# Distributions.NormalIsf

The `z` with `P(Z > z) = p`: the inverse of `NormalSf`.

<!-- docs-declaration -->

```csharp
public static double NormalIsf(double p)
```

**Parameters** — `p` is a probability in `[0, 1]`. `0` answers `+∞` and `1` answers `−∞`.

**Returns** — `scipy.stats.norm.isf(p)`.

**Exceptions** — `ArgumentOutOfRangeException` when `p` is outside `[0, 1]`, `NaN` included.

**Example** — the point with 2.5% above it.

```csharp
using Lodestar.Stats;

double upper = Distributions.NormalIsf(0.025);   // => 1.959963…
```

**Remarks** — The mirror of [`NormalQuantile`](Stats-1.0.0-distributions-normalquantile): `NormalIsf(p)` is `NormalQuantile(1 − p)`, computed without forming `1 − p`, which keeps a tiny `p`'s digits.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Distributions.NormalQuantile`](Stats-1.0.0-distributions-normalquantile), [`Distributions.NormalSf`](Stats-1.0.0-distributions-normalsf).
