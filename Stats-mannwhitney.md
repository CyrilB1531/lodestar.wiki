> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# MannWhitney

The Mann-Whitney *U* test: do two independent samples come from one distribution?

The rank-based counterpart to [`TTest.Independent`](Stats-ttest-independent): it assumes nothing
about the shape of either distribution, only that a value from one can be compared with a value
from the other.

## Members

| Member | What it does |
| --- | --- |
| [`MannWhitney.Test`](Stats-mannwhitney-test) | Compares two independent samples by their ranks. |
