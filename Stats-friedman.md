> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# Friedman

The Friedman test: do several treatments differ, measured on the same subjects?

What [`Wilcoxon`](Stats-wilcoxon) is to [`MannWhitney`](Stats-mannwhitney), this is to
[`KruskalWallis`](Stats-kruskalwallis): the same rank-based comparison of several groups, but with
the groups measured on one set of subjects rather than on independent ones. Each subject is ranked
against itself, which removes whatever made that subject high or low to begin with — the reason it
sees differences a between-subjects test would lose in the noise.

## Members

| Member | What it does |
| --- | --- |
| [`Friedman.Test`](Stats-friedman-test) | Compares three or more treatments measured on the same blocks. |
