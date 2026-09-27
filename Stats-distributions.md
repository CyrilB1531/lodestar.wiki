> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Distribution tails](Stats-tails)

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
double multiplier = Distributions.StudentQuantile(0.975, 12.0); // => 2.1788128296672298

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
inverses stay internal. The [index page](Stats-tails) has the history.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TTest`](Stats-ttest), [`OneWayAnova`](Stats-onewayanova),
the [distributions index](Stats-tails).

## Members

| Member | What it does |
| --- | --- |
| [`Distributions.ChiSquaredCdf`](Stats-distributions-chisquaredcdf) | The lower tail of the chi-squared distribution. |
| [`Distributions.ChiSquaredIsf`](Stats-distributions-chisquaredisf) | The inverse of the chi-squared upper tail. |
| [`Distributions.ChiSquaredPdf`](Stats-distributions-chisquaredpdf) | The chi-squared density. |
| [`Distributions.ChiSquaredQuantile`](Stats-distributions-chisquaredquantile) | The value a chi-squared falls below with a given probability. |
| [`Distributions.ChiSquaredSf`](Stats-distributions-chisquaredsf) | The upper tail of the chi-squared distribution. |
| [`Distributions.FisherSnedecorCdf`](Stats-distributions-fishersnedecorcdf) | The lower tail of the *F* distribution. |
| [`Distributions.FisherSnedecorIsf`](Stats-distributions-fishersnedecorisf) | The inverse of the *F* upper tail. |
| [`Distributions.FisherSnedecorPdf`](Stats-distributions-fishersnedecorpdf) | The *F* density. |
| [`Distributions.FisherSnedecorQuantile`](Stats-distributions-fishersnedecorquantile) | The value an *F* falls below with a given probability. |
| [`Distributions.FisherSnedecorSf`](Stats-distributions-fishersnedecorsf) | The upper tail of the *F* distribution. |
| [`Distributions.FisherSf`](Stats-distributions-fishersf) | Its former name, obsolete, kept for binaries compiled against 0.5.0. |
| [`Distributions.NormalCdf`](Stats-distributions-normalcdf) | The lower tail of the standard normal. |
| [`Distributions.NormalIsf`](Stats-distributions-normalisf) | The inverse of the standard normal's upper tail. |
| [`Distributions.NormalPdf`](Stats-distributions-normalpdf) | The standard normal density. |
| [`Distributions.NormalQuantile`](Stats-distributions-normalquantile) | The value a standard normal falls below with a given probability. |
| [`Distributions.NormalSf`](Stats-distributions-normalsf) | The upper tail of the standard normal. |
| [`Distributions.StudentCdf`](Stats-distributions-studentcdf) | The lower tail of Student's *t*. |
| [`Distributions.StudentIsf`](Stats-distributions-studentisf) | The inverse of Student's *t* upper tail. |
| [`Distributions.StudentPdf`](Stats-distributions-studentpdf) | Student's *t* density. |
| [`Distributions.StudentQuantile`](Stats-distributions-studentquantile) | The value a Student's *t* falls below with a given probability. |
| [`Distributions.StudentSf`](Stats-distributions-studentsf) | The upper tail of Student's *t*. |
