> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Wilcoxon

The Wilcoxon signed-rank test on paired measurements.

The rank-based counterpart to [`TTest.Paired`](Stats-1.0.0-ttest-paired). What it does with a pair whose
difference is exactly zero is not a detail but part of the test's definition, which is why
[`ZeroMethod`](Stats-1.0.0-zeromethod) is a parameter and not a hidden convention.

## Members

| Member | What it does |
| --- | --- |
| [`Wilcoxon.Paired`](Stats-1.0.0-wilcoxon-paired) | Compares two paired samples by the ranks of their differences. |
| [`Wilcoxon.OneSample`](Stats-1.0.0-wilcoxon-onesample) | Compares a sample of differences against a median of zero. |
