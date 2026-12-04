> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Distribution tails](Stats-1.0.0-tails)

# Distributions

The density, both tails and both inverses of the standard normal, Student's *t*, *F* and
chi-squared laws, as `scipy.stats` gives them.

<!-- docs-declaration -->

```csharp
public static class Distributions
```

**Example** — a coefficient's two-sided p-value and its 95% multiplier, the two numbers a
regression table prints beside an estimate.

```csharp
using Lodestar.Stats;

// A t of 2.0 on 12 residual degrees of freedom.
double twoSided = 2.0 * Distributions.StudentSf(2.0, 12.0);   // => 0.0686550…
double multiplier = Distributions.StudentQuantile(0.975, 12.0); // => 2.1788128296672284

// And the overall F test of a model with two regressors and twenty residual df.
double overall = Distributions.FisherSnedecorSf(4.0, 2.0, 20.0);        // => 0.0345716…

// And a log-rank test's p-value, on one degree of freedom.
double logRank = Distributions.ChiSquaredSf(3.84, 1.0);          // => 0.0500…

// The large-sample multiplier, where a Student one has no degrees of freedom to take.
double large = Distributions.NormalQuantile(0.975);              // => 1.959963…
```

**Remarks** — twenty members, `Pdf`, `Cdf`, `Sf`, `Quantile` (scipy's `ppf`) and `Isf` for each
law. Five were published first because a sibling package asked for them, under
[`decisions/0003`](0003-the-package-layout-tiers-boundaries-and-edges); the
other fifteen followed in #1158, so a caller writing their own test, interval or power
calculation no longer leaves the package for the law underneath it. Each tail is evaluated on the
side that keeps full relative precision, and the log-gamma, incomplete beta and gamma and their
inverses stay internal. The [index page](Stats-1.0.0-tails) has the history.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TTest`](Stats-1.0.0-ttest), [`OneWayAnova`](Stats-1.0.0-onewayanova),
the [distributions index](Stats-1.0.0-tails).

## Members

| Member | What it does |
| --- | --- |
| [`Distributions.ChiSquaredCdf`](Stats-1.0.0-distributions-chisquaredcdf) | The lower tail of the chi-squared distribution. |
| [`Distributions.ChiSquaredIsf`](Stats-1.0.0-distributions-chisquaredisf) | The inverse of the chi-squared upper tail. |
| [`Distributions.ChiSquaredPdf`](Stats-1.0.0-distributions-chisquaredpdf) | The chi-squared density. |
| [`Distributions.ChiSquaredQuantile`](Stats-1.0.0-distributions-chisquaredquantile) | The value a chi-squared falls below with a given probability. |
| [`Distributions.ChiSquaredSf`](Stats-1.0.0-distributions-chisquaredsf) | The upper tail of the chi-squared distribution. |
| [`Distributions.FisherSnedecorCdf`](Stats-1.0.0-distributions-fishersnedecorcdf) | The lower tail of the *F* distribution. |
| [`Distributions.FisherSnedecorIsf`](Stats-1.0.0-distributions-fishersnedecorisf) | The inverse of the *F* upper tail. |
| [`Distributions.FisherSnedecorPdf`](Stats-1.0.0-distributions-fishersnedecorpdf) | The *F* density. |
| [`Distributions.FisherSnedecorQuantile`](Stats-1.0.0-distributions-fishersnedecorquantile) | The value an *F* falls below with a given probability. |
| [`Distributions.FisherSnedecorSf`](Stats-1.0.0-distributions-fishersnedecorsf) | The upper tail of the *F* distribution. |
| [`Distributions.NormalCdf`](Stats-1.0.0-distributions-normalcdf) | The lower tail of the standard normal. |
| [`Distributions.NormalIsf`](Stats-1.0.0-distributions-normalisf) | The inverse of the standard normal's upper tail. |
| [`Distributions.NormalPdf`](Stats-1.0.0-distributions-normalpdf) | The standard normal density. |
| [`Distributions.NormalQuantile`](Stats-1.0.0-distributions-normalquantile) | The value a standard normal falls below with a given probability. |
| [`Distributions.NormalSf`](Stats-1.0.0-distributions-normalsf) | The upper tail of the standard normal. |
| [`Distributions.StudentCdf`](Stats-1.0.0-distributions-studentcdf) | The lower tail of Student's *t*. |
| [`Distributions.StudentIsf`](Stats-1.0.0-distributions-studentisf) | The inverse of Student's *t* upper tail. |
| [`Distributions.StudentPdf`](Stats-1.0.0-distributions-studentpdf) | Student's *t* density. |
| [`Distributions.StudentQuantile`](Stats-1.0.0-distributions-studentquantile) | The value a Student's *t* falls below with a given probability. |
| [`Distributions.StudentSf`](Stats-1.0.0-distributions-studentsf) | The upper tail of Student's *t*. |
