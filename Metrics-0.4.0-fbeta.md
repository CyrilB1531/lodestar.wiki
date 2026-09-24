> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-0.4.0-classification)

# FBeta

F1 with the balance turned by hand: how many times more a miss costs than a false alarm.

## Members

| Member | What it does |
| --- | --- |
| [`FBeta.Score`](Metrics-0.4.0-fbeta-score) | The weighted harmonic mean of precision and recall, `beta` being what recall is worth relative to |
| [`FBeta.PerClass`](Metrics-0.4.0-fbeta-perclass) | F-beta for every class, in label order. |
