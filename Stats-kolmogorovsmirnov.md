> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# KolmogorovSmirnov

The two-sample Kolmogorov-Smirnov test.

**Two-sample only.** The one-sample test compares a sample against a named distribution, which
means passing a cumulative distribution function; `Distributions` publishes four laws' tails, not the catalogue
that takes, and building one to serve a single test is a second package's worth of surface.

## Members

| Member | What it does |
| --- | --- |
| [`KolmogorovSmirnov.TwoSample`](Stats-kolmogorovsmirnov-twosample) | Compares two samples by the largest gap between their empirical distributions. |
