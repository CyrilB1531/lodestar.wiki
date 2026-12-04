> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# TTest.OneSample

The one-sample *t*-test against a stated population mean.

<!-- docs-declaration -->

```csharp
public static TTestResult OneSample(ReadOnlySpan<double> sample, double populationMean, Alternative alternative = Alternative.TwoSided, NanPolicy nanPolicy = NanPolicy.Propagate)
```

**Parameters** — `sample` is the data, an empty one answering `NaN` and one value alone NaN
on zero degrees of freedom, as scipy's do; the span is read, never modified.
`populationMean` is the mean the null hypothesis states. `alternative` says which tail the
p-value covers. `nanPolicy` says what to do with a `NaN`; scipy's `nan_policy`, defaulting to
[`NanPolicy.Propagate`](Stats-1.0.0-nanpolicy).

**Returns** — `TTestResult`: the t statistic, the p-value, and the degrees of freedom — one less
than the count of values actually tested. That is `sample.Length - 1` under the default
[`NanPolicy.Propagate`](Stats-1.0.0-nanpolicy), and one less than the filtered length under
[`NanPolicy.Omit`](Stats-1.0.0-nanpolicy).

**Exceptions** — `ArgumentException` when `nanPolicy` is `NanPolicy.Raise` and the sample holds a
`NaN`. `ArgumentOutOfRangeException` when `populationMean` is `NaN` or infinite. An empty sample, given or left by omission, answers `NaN` for the statistic and the p-value
([decision 0007](0007-the-deliberate-divergences)). `ArgumentOutOfRangeException` when an option is outside its enumeration.

**Example** — a sample tested against a stated mean of `10.0`.

```csharp
using Lodestar.Stats;

double[] sample = [12.1, 9.4, 15.0, 11.2, 8.8, 13.9, 10.5];

TTestResult result = TTest.OneSample(sample, populationMean: 10.0);

double t = Math.Round(result.Statistic, 4);   // => 1.8085
double df = result.DegreesOfFreedom;                        // => 6
```

**Remarks** — the confidence interval [`TTestResult.ConfidenceInterval`](Stats-1.0.0-ttestresult-confidenceinterval)
returns brackets the population mean itself, not the statistic's offset from it — scipy does the
same. `populationMean` may be any finite number, including one nowhere near the sample: the test
answers "how surprising is this sample if the true mean were this?", and a wildly wrong guess
just produces a wildly small p-value.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TTest.Independent`](Stats-1.0.0-ttest-independent), [`TTest.Paired`](Stats-1.0.0-ttest-paired),
[`TTestResult.ConfidenceInterval`](Stats-1.0.0-ttestresult-confidenceinterval), the
[Python equivalence table](equivalence).
