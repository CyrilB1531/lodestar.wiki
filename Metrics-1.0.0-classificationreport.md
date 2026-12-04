> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-1.0.0-classification)

# ClassificationReport

The table people actually paste into a pull request: precision, recall, F1 and support, per class,
plus the averages — available both as objects and as scikit-learn's own text, character for
character.

## Members

| Member | What it does |
| --- | --- |
| [`ClassificationReport.Compute`](Metrics-1.0.0-classificationreport-compute) | Builds the report: one row per class, the accuracy, and two or three averaged rows. |
| [`ClassificationReport.ToText`](Metrics-1.0.0-classificationreport-totext) | Renders the table the way `sklearn.metrics.classification_report` prints it, to the character. |
| [`ClassificationReport.ToString`](Metrics-1.0.0-classificationreport-tostring) | The two-digit table, so that printing a report does something useful. |
