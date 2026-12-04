> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Friedman

The Friedman test: do several treatments differ, measured on the same subjects?

What [`Wilcoxon`](Stats-1.0.0-wilcoxon) is to [`MannWhitney`](Stats-1.0.0-mannwhitney), this is to
[`KruskalWallis`](Stats-1.0.0-kruskalwallis): the same rank-based comparison of several groups, but with
the groups measured on one set of subjects rather than on independent ones. Each subject is ranked
against itself, which removes whatever made that subject high or low to begin with — the reason it
sees differences a between-subjects test would lose in the noise.

## Members

| Member | What it does |
| --- | --- |
| [`Friedman.Test`](Stats-1.0.0-friedman-test) | Compares three or more treatments measured on the same blocks. |
