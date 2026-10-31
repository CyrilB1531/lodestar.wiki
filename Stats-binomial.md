> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Stats is **0.5.0** — read [its documentation](Stats-0.5.0-hypothesis-testing).

[Home](Home) › [Stats](Stats) › [Hypothesis tests](Stats-tests)

# Binomial

The binomial test: is this proportion of successes consistent with a stated one?

The exact counterpart of what [`ChiSquared.GoodnessOfFit`](Stats-chisquared-goodnessoffit) answers
asymptotically over two categories. Exact means the p-value is a sum of binomial probabilities
rather than a chi-squared approximation of one, so it is right at any number of trials — which is
the point, because the approximation is worst exactly where a proportion is most often tested: few
trials, or a probability near zero or one.

## Members

| Member | What it does |
| --- | --- |
| [`Binomial.Test`](Stats-binomial-test) | Tests a count of successes against a stated probability. |
