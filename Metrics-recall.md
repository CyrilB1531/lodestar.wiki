> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.2.0** — read [its documentation](Metrics-0.2.0-accuracy).

# Recall

Of everything that belonged to a class, how much the model found — the metric for the cost of a
miss.

## Members

| Member | What it does |
| --- | --- |
| [`Recall.Score`](Metrics-recall-score) | True positives over the true size of the class, reduced to one number by `average`. |
| [`Recall.PerClass`](Metrics-recall-perclass) | Recall for every class, in label order. |
