> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# KolmogorovSmirnov

The two-sample Kolmogorov-Smirnov test.

**Two-sample only.** The one-sample test compares a sample against a named distribution, which
means passing a cumulative distribution function; `Distributions` publishes four laws' tails, not the catalogue
that takes, and building one to serve a single test is a second package's worth of surface.

## Members

| Member | What it does |
| --- | --- |
| [`KolmogorovSmirnov.TwoSample`](Stats-1.0.0-kolmogorovsmirnov-twosample) | Compares two samples by the largest gap between their empirical distributions. |
