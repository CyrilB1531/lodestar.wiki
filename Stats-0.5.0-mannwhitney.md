> **Lodestar.Stats 0.5.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-0.5.0-tests)

# MannWhitney

The Mann-Whitney *U* test: do two independent samples come from one distribution?

The rank-based counterpart to [`TTest.Independent`](Stats-0.5.0-ttest-independent): it assumes nothing
about the shape of either distribution, only that a value from one can be compared with a value
from the other.

## Members

| Member | What it does |
| --- | --- |
| [`MannWhitney.Test`](Stats-0.5.0-mannwhitney-test) | Compares two independent samples by their ranks. |
