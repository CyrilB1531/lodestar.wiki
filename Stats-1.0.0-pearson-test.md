> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Pearson.Test

Correlates two paired samples.

<!-- docs-declaration -->

```csharp
public static PearsonResult Test(ReadOnlySpan<double> x, ReadOnlySpan<double> y, Alternative alternative = Alternative.TwoSided, NanPolicy nanPolicy = NanPolicy.Propagate)
```

**Parameters** — `x` and `y` are the two samples, of the same length; fewer than two pairs answer
`NaN` for both ([decision 0007](0007-the-deliberate-divergences));
both spans are read, never modified. `alternative` says which tail the p-value covers.
`nanPolicy` says what to do with a `NaN`, defaulting to [`NanPolicy.Propagate`](Stats-1.0.0-nanpolicy);
[`NanPolicy.Omit`](Stats-1.0.0-nanpolicy) drops the pair, not the value, so the two samples stay
aligned.

**Returns** — `PearsonResult`: the coefficient in `[-1, 1]`, the p-value, and a
[`ConfidenceInterval`](Stats-1.0.0-pearsonresult-confidenceinterval) the result can be asked for
afterwards. A sample that is constant has no correlation defined, and both numbers are `NaN`.
Constant means every value equal to the first, as scipy tests it, and not a zero deviation from the
mean: six copies of `0.1` average to `0.10000000000000002`.

**Exceptions** — `ArgumentException` when the samples differ in length, or when `nanPolicy` is [`NanPolicy.Raise`](Stats-1.0.0-nanpolicy) and either sample
holds a `NaN`. `ArgumentOutOfRangeException` when an option is outside its enumeration.

**Example** — eight tasting panels: how much sugar the recipe carried, against the sweetness
score the panel gave it.

```csharp
using Lodestar.Stats;

double[] sugar = [4.0, 6.5, 5.0, 9.0, 7.5, 3.0, 8.0, 6.0];
double[] sweetness = [3.1, 5.9, 4.0, 7.4, 6.8, 2.2, 6.1, 5.2];

PearsonResult result = Pearson.Test(sugar, sweetness);

double r = Math.Round(result.Statistic, 4);   // => 0.9778
double p = Math.Round(result.PValue, 6);      // => 2.7E-05
```

**Remarks — it measures a line, and a monotone relationship that is not one reads lower.** The
dose below rises with the effect at every step, so both rank tests answer exactly `1`; the last
dose is five times the one before it, and a coefficient that measures distances rather than
order reports two thirds of a relationship that is in fact perfect.

```csharp
using Lodestar.Stats;

double[] dose = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 40.0];
double[] effect = [2.0, 3.5, 4.0, 5.5, 6.0, 7.5, 8.0, 9.0];

double linear = Math.Round(Pearson.Test(dose, effect).Statistic, 4);      // => 0.6749
double monotone = Math.Round(Spearman.Test(dose, effect).Statistic, 4);   // => 1
```

Neither answer is wrong: they are answers to different questions, and the choice between them is
the choice of which question was being asked. The [hypothesis-testing
guide](Stats-1.0.0-hypothesis-testing) has the longer version.

**The p-value comes from a beta distribution, not from a Student *t*.** Under the null, `r` is
distributed as a beta on `[-1, 1]` with equal shape parameters `n/2 - 1`, and that is what is
evaluated. The algebraically equal `t = r · sqrt((n-2)/(1-r²))` form agrees to every digit that
matters in the middle of the range and loses them in the far tail, where `1 - r²` cancels — which
is exactly where the frozen corpus reaches.

**Two pairs answer `1` whatever the data.** With two observations `r` can only be `+1` or `-1`,
so the two-sided p-value is `1`; scipy documents the same limit rather than evaluating a density
that is not defined there.

**Unlike `scipy.stats.pearsonr`, this takes a `nanPolicy`.** Scipy's `pearsonr` is the one
correlation function left without the parameter, and its own pull request says why: the result
object it returns stores `x` and `y`, which complicated the change. `PearsonResult` stores
neither. The default reproduces scipy exactly — a `NaN` in either sample gives `(NaN, NaN)` — and
the other two settings are reachable only by writing something scipy has no syntax for. The
[Python equivalence table](equivalence) carries the row.

```csharp
using Lodestar.Stats;

double[] sugar = [4.0, 6.5, double.NaN, 9.0, 7.5, 3.0, 8.0, 6.0];
double[] sweetness = [3.1, 5.9, 4.0, 7.4, 6.8, 2.2, 6.1, 5.2];

PearsonResult omitted = Pearson.Test(sugar, sweetness, nanPolicy: NanPolicy.Omit);

double r = Math.Round(omitted.Statistic, 4);   // => 0.9767
```

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Spearman.Test`](Stats-1.0.0-spearman-test), [`KendallTau.Test`](Stats-1.0.0-kendalltau-test),
[`PearsonResult`](Stats-1.0.0-pearsonresult), the [Python equivalence table](equivalence).
