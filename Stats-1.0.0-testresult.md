> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# TestResult

A test statistic and the p-value that goes with it.

<!-- docs-declaration -->

```csharp
public sealed record TestResult(double Statistic, double PValue)
```

**Properties** — `Statistic` is the test statistic, on whichever scale the family defines.
`PValue` is the probability of a statistic at least this extreme under the null.

**Example** — the two numbers a rank-based test hands back.

```csharp
using Lodestar.Stats;

double[] control = [7.0, 3.0, 6.0, 2.0, 8.0, 5.0];
double[] treated = [9.0, 12.0, 8.0, 11.0, 15.0, 10.0];

TestResult result = MannWhitney.Test(control, treated);

double statistic = result.Statistic;                // => 0.5
double p = Math.Round(result.PValue, 6);             // => 0.006392
```

**Remarks** — eight of the ten families return exactly this, because eight of the ten `scipy`
calls return exactly this — measured, not assumed:
[`MannWhitney.Test`](Stats-1.0.0-mannwhitney-test), [`Wilcoxon.Paired`](Stats-1.0.0-wilcoxon-paired) and
[`Wilcoxon.OneSample`](Stats-1.0.0-wilcoxon-onesample), [`ChiSquared.GoodnessOfFit`](Stats-1.0.0-chisquared-goodnessoffit),
[`FisherExact.Test`](Stats-1.0.0-fisherexact-test), [`OneWayAnova.Test`](Stats-1.0.0-onewayanova-test),
[`KruskalWallis.Test`](Stats-1.0.0-kruskalwallis-test) and [`ShapiroWilk.Test`](Stats-1.0.0-shapirowilk-test). The
three that carry more — a *t*-test's degrees of freedom, a contingency table's expected
frequencies, a Kolmogorov-Smirnov result's location and sign — have their own record,
[`TTestResult`](Stats-1.0.0-ttestresult), [`ChiSquaredContingencyResult`](Stats-1.0.0-chisquaredcontingencyresult) and
[`KsResult`](Stats-1.0.0-ksresult), rather than making the other eight pay for fields they would leave
empty.

Being a `record`, two results with the same statistic and p-value are equal.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TTestResult`](Stats-1.0.0-ttestresult), [`ChiSquaredContingencyResult`](Stats-1.0.0-chisquaredcontingencyresult),
[`KsResult`](Stats-1.0.0-ksresult), the [Python equivalence table](equivalence).

## Members

| Member | What it does |
| --- | --- |
| [`TestResult.GetHashCode`](Stats-1.0.0-testresult-gethashcode) | A hash consistent with the equality, every `NaN` alike. |
