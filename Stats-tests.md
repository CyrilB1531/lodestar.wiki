> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.4.0** — read [its documentation](Stats-0.4.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Overview](Stats-stats)

# Hypothesis tests — `Lodestar.Stats`

Thirteen families of classical hypothesis test, at `scipy.stats` 1.18.1 parity.
Arrays in, a statistic and a p-value out; nothing is fitted, so every entry
point is static.

| test | what it asks | entry point |
| --- | --- | --- |
| Student / Welch *t* | do two samples have the same mean? | [`TTest`](Stats-ttest) |
| Mann-Whitney *U* | the same question, assuming no shape | [`MannWhitney`](Stats-mannwhitney) |
| Wilcoxon signed-rank | the same, on paired measurements | [`Wilcoxon`](Stats-wilcoxon) |
| χ² | do counts match an expected distribution, or are two factors independent? | [`ChiSquare`](Stats-chisquare) |
| Fisher exact | the same for a 2×2 table, at any sample size | [`FisherExact`](Stats-fisherexact) |
| Kolmogorov-Smirnov | do two samples share a distribution? | [`KolmogorovSmirnov`](Stats-kolmogorovsmirnov) |
| one-way ANOVA | do several groups share one mean? | [`OneWayAnova`](Stats-onewayanova) |
| Kruskal-Wallis | the same, assuming no shape | [`KruskalWallis`](Stats-kruskalwallis) |
| Shapiro-Wilk | could this sample be normal? | [`ShapiroWilk`](Stats-shapirowilk) |
| Bonferroni / BH / BY | how many of these results are chance? | [`MultipleComparisons`](Stats-multiplecomparisons) |
| Pearson *r* | are these two variables related, along a line? | [`Pearson`](Stats-pearson) |
| Spearman rho | the same, along any rising or falling curve | [`Spearman`](Stats-spearman) |
| Kendall tau | the same, counted pair by pair | [`KendallTau`](Stats-kendalltau) |

Every family but four returns the same two numbers, [`TestResult`](Stats-testresult); a
t-test also carries its degrees of freedom ([`TTestResult`](Stats-ttestresult)), a
contingency table also carries the table independence would have produced
([`Chi2ContingencyResult`](Stats-chi2contingencyresult)), Kolmogorov-Smirnov also carries
where and in which direction the two samples parted furthest ([`KsResult`](Stats-ksresult)),
and a Pearson correlation carries what its interval needs
([`PearsonResult`](Stats-pearsonresult)).

| result | carries | returned by |
| --- | --- | --- |
| [`TestResult`](Stats-testresult) | a statistic, a p-value | ten of the thirteen families |
| [`TTestResult`](Stats-ttestresult) | + degrees of freedom, a confidence interval | [`TTest`](Stats-ttest) |
| [`Chi2ContingencyResult`](Stats-chi2contingencyresult) | + degrees of freedom, the expected table | [`ChiSquare.Contingency`](Stats-chisquare-contingency) |
| [`KsResult`](Stats-ksresult) | + where the gap was reached, and its sign | [`KolmogorovSmirnov`](Stats-kolmogorovsmirnov) |
| [`PearsonResult`](Stats-pearsonresult) | + a confidence interval for the correlation | [`Pearson`](Stats-pearson) |

Six small enums choose what a test asks, and how it answers when the exact and the approximate
route disagree.

| option | chooses |
| --- | --- |
| [`Alternative`](Stats-alternative) | which tail the p-value covers |
| [`Variance`](Stats-variance) | whether an independent-samples *t*-test pools the two variances |
| [`Continuity`](Stats-continuity) | whether a discrete statistic's normal approximation gets the half-unit correction |
| [`ExactMethod`](Stats-exactmethod) | the exact null distribution, its normal approximation, or a choice between them |
| [`ZeroMethod`](Stats-zeromethod) | what Wilcoxon does with a pair whose difference is exactly zero |
| [`KendallVariant`](Stats-kendallvariant) | which normalisation Kendall's tau carries; the p-value is the same either way |

The [hypothesis-testing guide](Stats-hypothesis-testing) says which
test answers which question, and the
[Python equivalence table](equivalence) maps each `scipy` call to its
counterpart here.
