> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **0.4.0** — read [its documentation](Metrics-0.4.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Classification metrics](Metrics-classification)

# FBeta

F1 with the balance turned by hand: how many times more a miss costs than a false alarm.

## Members

| Member | What it does |
| --- | --- |
| [`FBeta.Score`](Metrics-fbeta-score) | The weighted harmonic mean of precision and recall, `beta` being what recall is worth relative to |
| [`FBeta.PerClass`](Metrics-fbeta-perclass) | F-beta for every class, in label order. |
