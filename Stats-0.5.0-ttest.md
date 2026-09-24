> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-0.5.0-tests)

# TTest

Student's and Welch's *t*-tests: independent, paired and one-sample.

Arrays in, a statistic and a p-value out; every entry point is static.
[`Independent`](Stats-0.5.0-ttest-independent) defaults to [`Variance.Welch`](Stats-0.5.0-variance), where
`scipy.stats.ttest_ind` defaults to Student's `equal_var=True` — pooling is only correct when
the two populations really share a variance, so the safer default costs a word at the call site
rather than a wrong answer.

## Members

| Member | What it does |
| --- | --- |
| [`TTest.Independent`](Stats-0.5.0-ttest-independent) | Compares the means of two independent samples. |
| [`TTest.Paired`](Stats-0.5.0-ttest-paired) | The paired *t*-test: a one-sample test on the differences. |
| [`TTest.OneSample`](Stats-0.5.0-ttest-onesample) | Compares a sample's mean against a stated population mean. |
