> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Overview](Stats-stats)

# Hypothesis tests — `Lodestar.Stats`

Eighteen families of classical hypothesis test, at `scipy.stats` 1.18.1 parity.
Arrays in, a statistic and a p-value out; nothing is fitted, so every entry
point is static.

| test | what it asks | entry point |
| --- | --- | --- |
| Student / Welch *t* | do two samples have the same mean? | [`TTest`](Stats-ttest) |
| Mann-Whitney *U* | the same question, assuming no shape | [`MannWhitney`](Stats-mannwhitney) |
| Wilcoxon signed-rank | the same, on paired measurements | [`Wilcoxon`](Stats-wilcoxon) |
| χ² | do counts match an expected distribution, or are two factors independent? | [`ChiSquared`](Stats-chisquared) |
| Fisher exact | the same for a 2×2 table, at any sample size | [`FisherExact`](Stats-fisherexact) |
| Kolmogorov-Smirnov | do two samples share a distribution? | [`KolmogorovSmirnov`](Stats-kolmogorovsmirnov) |
| one-way ANOVA | do several groups share one mean? | [`OneWayAnova`](Stats-onewayanova) |
| Kruskal-Wallis | the same, assuming no shape | [`KruskalWallis`](Stats-kruskalwallis) |
| Shapiro-Wilk | could this sample be normal? | [`ShapiroWilk`](Stats-shapirowilk) |
| Bonferroni / BH / BY | how many of these results are chance? | [`MultipleComparisons`](Stats-multiplecomparisons) |
| Pearson *r* | are these two variables related, along a line? | [`Pearson`](Stats-pearson) |
| Spearman rho | the same, along any rising or falling curve | [`Spearman`](Stats-spearman) |
| point-biserial | how a variable differs between the two sides of a binary one | [`PointBiserial`](Stats-pointbiserial) |
| Kendall tau | the same, counted pair by pair | [`KendallTau`](Stats-kendalltau) |
| Levene | do several groups share one variance? | [`Levene`](Stats-levene) |
| Bartlett | the same, assuming each group is normal | [`Bartlett`](Stats-bartlett) |
| Fligner-Killeen | the same, by ranks | [`Fligner`](Stats-fligner) |
| Friedman | do several treatments differ on the same subjects? | [`Friedman`](Stats-friedman) |
| binomial | is this proportion what it was said to be? | [`Binomial`](Stats-binomial) |
| Anderson-Darling | could this sample be normal, or do several share a distribution? | [`AndersonDarling`](Stats-andersondarling) |

Every family but six returns the same two numbers, [`TestResult`](Stats-testresult); a
t-test also carries its degrees of freedom ([`TTestResult`](Stats-ttestresult)), a
contingency table also carries the table independence would have produced
([`ChiSquaredContingencyResult`](Stats-chisquaredcontingencyresult)), Kolmogorov-Smirnov also carries
where and in which direction the two samples parted furthest ([`KsResult`](Stats-ksresult)),
a Pearson correlation and a binomial test each carry what their intervals need
([`PearsonResult`](Stats-pearsonresult), [`BinomialResult`](Stats-binomialresult)), and
Anderson-Darling carries the table its statistic is read against
([`AndersonResult`](Stats-andersonresult)). Spearman's rho over every pair of variables returns
both matrices ([`CorrelationMatrix`](Stats-correlationmatrix)).

| result | carries | returned by |
| --- | --- | --- |
| [`TestResult`](Stats-testresult) | a statistic, a p-value | fourteen of the twenty families |
| [`TTestResult`](Stats-ttestresult) | + degrees of freedom, a confidence interval | [`TTest`](Stats-ttest) |
| [`ChiSquaredContingencyResult`](Stats-chisquaredcontingencyresult) | + degrees of freedom, the expected table | [`ChiSquared.Contingency`](Stats-chisquared-contingency) |
| [`KsResult`](Stats-ksresult) | + where the gap was reached, and its sign | [`KolmogorovSmirnov`](Stats-kolmogorovsmirnov) |
| [`PearsonResult`](Stats-pearsonresult) | + a confidence interval for the correlation | [`Pearson`](Stats-pearson) |
| [`BinomialResult`](Stats-binomialresult) | + a confidence interval for the proportion | [`Binomial`](Stats-binomial) |
| [`AndersonResult`](Stats-andersonresult) | + the critical values and their significance levels | [`AndersonDarling`](Stats-andersondarling) |
| [`CorrelationMatrix`](Stats-correlationmatrix) | a statistic and a p-value for every pair of variables | [`Spearman.Matrix`](Stats-spearman-matrix) |

Nine small enums choose what a test asks, and how it answers when the exact and the approximate
route disagree.

| option | chooses |
| --- | --- |
| [`Alternative`](Stats-alternative) | which tail the p-value covers |
| [`Variance`](Stats-variance) | whether an independent-samples *t*-test pools the two variances |
| [`Continuity`](Stats-continuity) | whether a discrete statistic's normal approximation gets the half-unit correction |
| [`ExactMethod`](Stats-exactmethod) | the exact null distribution, its normal approximation, or a choice between them |
| [`ZeroMethod`](Stats-zeromethod) | what Wilcoxon does with a pair whose difference is exactly zero |
| [`KendallVariant`](Stats-kendallvariant) | which normalisation Kendall's tau carries; the p-value is the same either way |
| [`Center`](Stats-center) | which centre Levene's and Fligner-Killeen's tests measure each group's spread around |
| [`AndersonKSampleVariant`](Stats-andersonksamplevariant) | which form of the k-sample Anderson-Darling statistic is computed |
| [`ProportionInterval`](Stats-proportioninterval) | which interval a binomial proportion is reported with |

The [hypothesis-testing guide](Stats-hypothesis-testing) says which
test answers which question, and the
[Python equivalence table](equivalence) maps each `scipy` call to its
counterpart here.
