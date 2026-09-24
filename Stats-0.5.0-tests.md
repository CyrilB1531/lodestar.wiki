> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Overview](Stats-0.5.0-stats)

# Hypothesis tests — `Lodestar.Stats`

Eighteen families of classical hypothesis test, at `scipy.stats` 1.18.1 parity.
Arrays in, a statistic and a p-value out; nothing is fitted, so every entry
point is static.

| test | what it asks | entry point |
| --- | --- | --- |
| Student / Welch *t* | do two samples have the same mean? | [`TTest`](Stats-0.5.0-ttest) |
| Mann-Whitney *U* | the same question, assuming no shape | [`MannWhitney`](Stats-0.5.0-mannwhitney) |
| Wilcoxon signed-rank | the same, on paired measurements | [`Wilcoxon`](Stats-0.5.0-wilcoxon) |
| χ² | do counts match an expected distribution, or are two factors independent? | [`ChiSquare`](Stats-0.5.0-chisquare) |
| Fisher exact | the same for a 2×2 table, at any sample size | [`FisherExact`](Stats-0.5.0-fisherexact) |
| Kolmogorov-Smirnov | do two samples share a distribution? | [`KolmogorovSmirnov`](Stats-0.5.0-kolmogorovsmirnov) |
| one-way ANOVA | do several groups share one mean? | [`OneWayAnova`](Stats-0.5.0-onewayanova) |
| Kruskal-Wallis | the same, assuming no shape | [`KruskalWallis`](Stats-0.5.0-kruskalwallis) |
| Shapiro-Wilk | could this sample be normal? | [`ShapiroWilk`](Stats-0.5.0-shapirowilk) |
| Bonferroni / BH / BY | how many of these results are chance? | [`MultipleComparisons`](Stats-0.5.0-multiplecomparisons) |
| Pearson *r* | are these two variables related, along a line? | [`Pearson`](Stats-0.5.0-pearson) |
| Spearman rho | the same, along any rising or falling curve | [`Spearman`](Stats-0.5.0-spearman) |
| Kendall tau | the same, counted pair by pair | [`KendallTau`](Stats-0.5.0-kendalltau) |
| Levene | do several groups share one variance? | [`Levene`](Stats-0.5.0-levene) |
| Bartlett | the same, assuming each group is normal | [`Bartlett`](Stats-0.5.0-bartlett) |
| Friedman | do several treatments differ on the same subjects? | [`Friedman`](Stats-0.5.0-friedman) |
| binomial | is this proportion what it was said to be? | [`Binomial`](Stats-0.5.0-binomial) |
| Anderson-Darling | could this sample be normal? | [`AndersonDarling`](Stats-0.5.0-andersondarling) |

Every family but six returns the same two numbers, [`TestResult`](Stats-0.5.0-testresult); a
t-test also carries its degrees of freedom ([`TTestResult`](Stats-0.5.0-ttestresult)), a
contingency table also carries the table independence would have produced
([`Chi2ContingencyResult`](Stats-0.5.0-chi2contingencyresult)), Kolmogorov-Smirnov also carries
where and in which direction the two samples parted furthest ([`KsResult`](Stats-0.5.0-ksresult)),
a Pearson correlation and a binomial test each carry what their intervals need
([`PearsonResult`](Stats-0.5.0-pearsonresult), [`BinomialResult`](Stats-0.5.0-binomialresult)), and
Anderson-Darling carries the table its statistic is read against
([`AndersonResult`](Stats-0.5.0-andersonresult)).

| result | carries | returned by |
| --- | --- | --- |
| [`TestResult`](Stats-0.5.0-testresult) | a statistic, a p-value | twelve of the eighteen families |
| [`TTestResult`](Stats-0.5.0-ttestresult) | + degrees of freedom, a confidence interval | [`TTest`](Stats-0.5.0-ttest) |
| [`Chi2ContingencyResult`](Stats-0.5.0-chi2contingencyresult) | + degrees of freedom, the expected table | [`ChiSquare.Contingency`](Stats-0.5.0-chisquare-contingency) |
| [`KsResult`](Stats-0.5.0-ksresult) | + where the gap was reached, and its sign | [`KolmogorovSmirnov`](Stats-0.5.0-kolmogorovsmirnov) |
| [`PearsonResult`](Stats-0.5.0-pearsonresult) | + a confidence interval for the correlation | [`Pearson`](Stats-0.5.0-pearson) |
| [`BinomialResult`](Stats-0.5.0-binomialresult) | + a confidence interval for the proportion | [`Binomial`](Stats-0.5.0-binomial) |
| [`AndersonResult`](Stats-0.5.0-andersonresult) | + the critical values and their significance levels | [`AndersonDarling`](Stats-0.5.0-andersondarling) |

Eight small enums choose what a test asks, and how it answers when the exact and the approximate
route disagree.

| option | chooses |
| --- | --- |
| [`Alternative`](Stats-0.5.0-alternative) | which tail the p-value covers |
| [`Variance`](Stats-0.5.0-variance) | whether an independent-samples *t*-test pools the two variances |
| [`Continuity`](Stats-0.5.0-continuity) | whether a discrete statistic's normal approximation gets the half-unit correction |
| [`ExactMethod`](Stats-0.5.0-exactmethod) | the exact null distribution, its normal approximation, or a choice between them |
| [`ZeroMethod`](Stats-0.5.0-zeromethod) | what Wilcoxon does with a pair whose difference is exactly zero |
| [`KendallVariant`](Stats-0.5.0-kendallvariant) | which normalisation Kendall's tau carries; the p-value is the same either way |
| [`Center`](Stats-0.5.0-center) | which centre Levene's test measures each group's spread around |
| [`ProportionInterval`](Stats-0.5.0-proportioninterval) | which interval a binomial proportion is reported with |

The [hypothesis-testing guide](Stats-0.5.0-hypothesis-testing) says which
test answers which question, and the
[Python equivalence table](equivalence) maps each `scipy` call to its
counterpart here.
