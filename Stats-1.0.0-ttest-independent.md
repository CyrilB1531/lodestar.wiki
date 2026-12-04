> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# TTest.Independent

Compares the means of two independent samples.

<!-- docs-declaration -->

```csharp
public static TTestResult Independent(ReadOnlySpan<double> a, ReadOnlySpan<double> b, Alternative alternative = Alternative.TwoSided, Variance variance = Variance.Welch, NanPolicy nanPolicy = NanPolicy.Propagate)
```

**Parameters** — `a` and `b` are the two samples, an empty one answering `NaN`; both spans are read,
never modified. A one-value sample answers as scipy's does: pooled, the other sample's variance
carries the test; under Welch the statistic is NaN on one degree of freedom. `alternative` says which tail the p-value covers. `variance` says whether to pool
the two sample variances. `nanPolicy` says what to do with a `NaN`; scipy's `nan_policy`,
defaulting to [`NanPolicy.Propagate`](Stats-1.0.0-nanpolicy).

**Returns** — `TTestResult`: the t statistic, the p-value, and the degrees of freedom, which are
fractional under `Variance.Welch`.

**Exceptions** — `ArgumentException` when `nanPolicy` is `NanPolicy.Raise` and either sample holds
a `NaN`. An empty sample, given or left by omission, answers `NaN` for the statistic and the p-value
([decision 0007](0007-the-deliberate-divergences)). `ArgumentOutOfRangeException` when an option is outside its enumeration.

**Example** — two samples with clearly different means.

```csharp
using Lodestar.Stats;

double[] before = [102.0, 98.0, 110.0, 105.0, 99.0];
double[] after = [95.0, 92.0, 99.0, 91.0, 97.0];

TTestResult result = TTest.Independent(before, after);

bool significant = result.PValue < 0.05;   // => True
```

**Remarks — the default is not scipy's.** This defaults to `Variance.Welch`;
`scipy.stats.ttest_ind` defaults to `equal_var=True`, which is Student's test.
Pooling is only correct when the two populations really share a variance, and a
default that is wrong in the common case costs more than a word at the call
site. Pass `Variance.Equal` for scipy's default. Both are covered by
`tests/oracles/stats_ttest.json`, and the divergence has a row in the
[equivalence table](equivalence).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TTest.Paired`](Stats-1.0.0-ttest-paired),
[`TTest.OneSample`](Stats-1.0.0-ttest-onesample),
[`MannWhitney.Test`](Stats-1.0.0-mannwhitney-test) for the rank-based counterpart, the
[Python equivalence table](equivalence).
