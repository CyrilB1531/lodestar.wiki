> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Ranking metrics](Metrics-ranking)

# Dcg

The unnormalized half of the pair. It answers "how much relevance is near the top?" in the units the
relevance was given in, so it grows with those values and has no upper bound — two rows are
comparable only when their relevance judgements are on the same scale.

That is the reason it is rarely the number reported, and the reason it is here anyway:
[`Ndcg`](Metrics-ndcg) is this divided by its own ideal, and a surprising NDCG is usually explained by
looking at the two halves separately.

Alone among the four types on this page it takes a `logBase`, because `dcg_score` does — the
discount does not cancel here, so changing its base changes the answer.

## Members

| Member | What it does |
| --- | --- |
| [`Dcg.Score`](Metrics-dcg-score) | The mean discounted gain over the rows. |
