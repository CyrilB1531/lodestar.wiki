> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# MultipleComparisons.BenjaminiYekutieli

The Benjamini-Yekutieli procedure, valid under any dependence.

<!-- docs-declaration -->

```csharp
public static double[] BenjaminiYekutieli(ReadOnlySpan<double> pValues)
```

**Parameters** — `pValues` is the family, each value in `[0, 1]`, an empty one adjusting to an empty one
as `false_discovery_control([])` does; the span is read, never modified.

**Returns** — `double[]`: the adjusted p-values, in the input's own order.

**Exceptions** — `ArgumentOutOfRangeException` when a value is `NaN` or outside `[0, 1]`.

**Example** — the same five p-values [`Bonferroni`](Stats-multiplecomparisons-bonferroni) adjusts.

```csharp
using Lodestar.Stats;

double[] family = [0.001, 0.008, 0.039, 0.041, 0.042];
double[] adjusted = MultipleComparisons.BenjaminiYekutieli(family);

double smallest = Math.Round(adjusted[0], 6);   // => 0.011417
double largest = Math.Round(adjusted[4], 6);    // => 0.0959
```

**Remarks** — [`BenjaminiHochberg`](Stats-multiplecomparisons-benjaminihochberg) assumes the tests
are independent or positively dependent; this drops that assumption and is valid under any
dependence structure at all, at the price of a harmonic-sum factor, `1 + 1/2 + ... + 1/n`, that
multiplies every adjustment. Its values are never smaller than Benjamini-Hochberg's on the same
family — here, `0.0959` against `0.042` on the largest raw p-value — which is the cost of not
needing to know how the tests relate to each other.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`MultipleComparisons.Bonferroni`](Stats-multiplecomparisons-bonferroni),
[`MultipleComparisons.BenjaminiHochberg`](Stats-multiplecomparisons-benjaminihochberg), the
[Python equivalence table](equivalence).
