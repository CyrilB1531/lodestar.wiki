> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **1.0.0** — read [its documentation](Stats-1.0.0-hypothesis-testing).

# Stats

## Start here

- [Hypothesis testing](Stats-hypothesis-testing)
- [Lodestar.Stats](Stats-Lodestar.Stats)
- [Performance — Lodestar.Stats](Stats-performance)

## Namespaces

- [Overview — `Lodestar.Stats`](Stats-stats) — The package-level reference for `Lodestar.Stats`: the ten families of hypothesis test live in [their own section](Stats-tests), and the tail distributions they lean on in [theirs](Stats-tails).
- [NanPolicy](Stats-nanpolicy) — What a test does with a `NaN` in its input; scipy's `nan_policy`.
- [Hypothesis tests — `Lodestar.Stats`](Stats-tests) — Eighteen families of classical hypothesis test, at `scipy.stats` 1.18.1 parity.
- [Distribution tails — `Lodestar.Stats`](Stats-tails) — One type, [`Distributions`](Stats-distributions): the density, both tails and both inverses of the standard normal, Student's *t*, *F* and chi-squared laws, for a caller holding its own statistic, without going through a hypothesis test to reach them.

