> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# FisherExact

Fisher's exact test on a 2x2 contingency table.

Exact rather than asymptotic: the p-value is a sum of hypergeometric probabilities over the
tables with the same margins, so it is right at any sample size, where the chi-square
approximation needs the cells to be large.

## Members

| Member | What it does |
| --- | --- |
| [`FisherExact.Test`](Stats-fisherexact-test) | Tests a 2x2 table for association. |
