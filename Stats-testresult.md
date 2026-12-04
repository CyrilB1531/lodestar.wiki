> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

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
[`MannWhitney.Test`](Stats-mannwhitney-test), [`Wilcoxon.Paired`](Stats-wilcoxon-paired) and
[`Wilcoxon.OneSample`](Stats-wilcoxon-onesample), [`ChiSquared.GoodnessOfFit`](Stats-chisquared-goodnessoffit),
[`FisherExact.Test`](Stats-fisherexact-test), [`OneWayAnova.Test`](Stats-onewayanova-test),
[`KruskalWallis.Test`](Stats-kruskalwallis-test) and [`ShapiroWilk.Test`](Stats-shapirowilk-test). The
three that carry more — a *t*-test's degrees of freedom, a contingency table's expected
frequencies, a Kolmogorov-Smirnov result's location and sign — have their own record,
[`TTestResult`](Stats-ttestresult), [`ChiSquaredContingencyResult`](Stats-chisquaredcontingencyresult) and
[`KsResult`](Stats-ksresult), rather than making the other eight pay for fields they would leave
empty.

Being a `record`, two results with the same statistic and p-value are equal.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TTestResult`](Stats-ttestresult), [`ChiSquaredContingencyResult`](Stats-chisquaredcontingencyresult),
[`KsResult`](Stats-ksresult), the [Python equivalence table](equivalence).

## Members

| Member | What it does |
| --- | --- |
| [`TestResult.GetHashCode`](Stats-testresult-gethashcode) | A hash consistent with the equality, every `NaN` alike. |
