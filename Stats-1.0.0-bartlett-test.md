> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Bartlett.Test

Compares the variances of two or more groups.

<!-- docs-declaration -->

```csharp
public static TestResult Test(double[][] groups)
```

<!-- docs-declaration -->

```csharp
public static TestResult Test(NanPolicy nanPolicy, double[][] groups)
```

The policy comes first because the groups are a `params` array and C# allows no parameter after
one.

**Parameters** — `groups` are the samples to compare, at least two, one array per group as `scipy.stats.bartlett` takes them. `nanPolicy` says what to do with
a `NaN`; scipy's `nan_policy`, defaulting to [`NanPolicy.Propagate`](Stats-1.0.0-nanpolicy).

**Returns** — `TestResult`: the T statistic, and the upper-tail p-value.

**Exceptions** — `ArgumentException` when there are fewer than two groups, or `nanPolicy` is
[`NanPolicy.Raise`](Stats-1.0.0-nanpolicy) and a group holds a `NaN`. A null or empty group, or one of a
single value, given or left by omission, has no variance for the statistic's logarithm to read,
which Bartlett (1937) leaves undefined, and answers `NaN` for both ([decision 0007](0007-the-deliberate-divergences)). `ArgumentOutOfRangeException` when an option is outside its enumeration.

**Example** — the same three machines [`Levene.Test`](Stats-1.0.0-levene-test) measures.

```csharp
using Lodestar.Stats;

double[] first = [20.1, 19.8, 20.3, 20.0, 19.9, 20.2, 20.1, 19.7];
double[] second = [20.4, 18.9, 21.2, 19.1, 21.0, 18.7, 20.8, 19.4];
double[] third = [20.0, 20.1, 19.9, 20.2, 19.8, 20.1, 20.0, 19.9];

TestResult result = Bartlett.Test(first, second, third);

double t = Math.Round(result.Statistic, 4);   // => 27.6477
double p = Math.Round(result.PValue, 10);     // => 9.917E-07
```

**Remarks — which of the two variance tests to reach for is a question about the data, not about
precision.** Bartlett assumes each group is normal and is the more powerful test when that holds.
It is also sensitive to departures from normality in a way that is indistinguishable from a
difference in variance, so on a skewed or heavy-tailed sample it reports a difference that is not
there. [`Levene.Test`](Stats-1.0.0-levene-test) around the median assumes nothing about the shape and is
the safer default; this one is the sharper instrument once normality has itself been checked, with
[`AndersonDarling.Test`](Stats-1.0.0-andersondarling-test) or [`ShapiroWilk.Test`](Stats-1.0.0-shapirowilk-test).

**The statistic is floored at zero after its p-value is taken, not before.** Variances that agree
to the last bits can drive the numerator a shade negative; scipy reports the floor together with
the tail the unfloored value produced, and so does this.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Levene.Test`](Stats-1.0.0-levene-test), [`OneWayAnova.Test`](Stats-1.0.0-onewayanova-test),
[`AndersonDarling.Test`](Stats-1.0.0-andersondarling-test), the
[Python equivalence table](equivalence).
