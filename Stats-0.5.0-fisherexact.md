> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-0.5.0-tests)

# FisherExact

Fisher's exact test on a 2x2 contingency table.

Exact rather than asymptotic: the p-value is a sum of hypergeometric probabilities over the
tables with the same margins, so it is right at any sample size, where the chi-square
approximation needs the cells to be large.

## Members

| Member | What it does |
| --- | --- |
| [`FisherExact.Test`](Stats-0.5.0-fisherexact-test) | Tests a 2x2 table for association. |
