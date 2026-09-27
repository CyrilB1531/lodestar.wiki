> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Distribution tails](Stats-tails)

# Distributions.FisherSf

The former name of [`Distributions.FisherSnedecorSf`](Stats-distributions-fishersnedecorsf), which it calls.

<!-- docs-declaration -->

```csharp
public static double FisherSf(double f, double numeratorDf, double denominatorDf)
```

**Parameters** — `f` is the statistic. `numeratorDf` and `denominatorDf` are the two degrees of
freedom, both of which must be positive and finite.

**Returns** — `scipy.stats.f.sf(f, dfn, dfd)`.

**Exceptions** — `ArgumentOutOfRangeException` when either degrees-of-freedom argument is not
positive, `NaN` included.

**Remarks** — obsolete and hidden from IntelliSense: renamed so that "Fisher" names Fisher's exact
test alone ([#1217](https://github.com/CyrilB1531/lodestar/issues/1217)). It stays for binaries
compiled against 0.5.0, `Lodestar.Stats.Regression` 0.2 among them, until their floors move past
this release.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Distributions`](Stats-distributions).
