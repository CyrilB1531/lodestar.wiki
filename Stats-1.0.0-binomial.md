> **Lodestar.Stats 1.0.0.** This page is frozen at that release. Read [the current documentation](Stats) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Hypothesis tests](Stats-1.0.0-tests)

# Binomial

The binomial test: is this proportion of successes consistent with a stated one?

The exact counterpart of what [`ChiSquared.GoodnessOfFit`](Stats-1.0.0-chisquared-goodnessoffit) answers
asymptotically over two categories. Exact means the p-value is a sum of binomial probabilities
rather than a chi-squared approximation of one, so it is right at any number of trials — which is
the point, because the approximation is worst exactly where a proportion is most often tested: few
trials, or a probability near zero or one.

## Members

| Member | What it does |
| --- | --- |
| [`Binomial.Test`](Stats-1.0.0-binomial-test) | Tests a count of successes against a stated probability. |
