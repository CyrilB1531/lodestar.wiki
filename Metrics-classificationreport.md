> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Metrics is **1.0.0** — read [its documentation](Metrics-1.0.0-metrics).

[Home](Home) › [Metrics](Metrics) › [Classification metrics](Metrics-classification)

# ClassificationReport

The table people actually paste into a pull request: precision, recall, F1 and support, per class,
plus the averages — available both as objects and as scikit-learn's own text, character for
character.

## Members

| Member | What it does |
| --- | --- |
| [`ClassificationReport.Compute`](Metrics-classificationreport-compute) | Builds the report: one row per class, the accuracy, and two or three averaged rows. |
| [`ClassificationReport.ToText`](Metrics-classificationreport-totext) | Renders the table the way `sklearn.metrics.classification_report` prints it, to the character. |
| [`ClassificationReport.ToString`](Metrics-classificationreport-tostring) | The two-digit table, so that printing a report does something useful. |
