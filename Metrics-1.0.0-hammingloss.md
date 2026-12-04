> **Lodestar.Metrics 1.0.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Classification metrics](Metrics-1.0.0-classification)

# HammingLoss

The fraction of **labels** predicted wrongly.

On single-label input that is one minus [`Accuracy`](Metrics-1.0.0-accuracy), and it agrees with
[`ZeroOneLoss`](Metrics-1.0.0-zerooneloss) exactly. On a label matrix the three part company, and the
difference is the reason both of these exist: this counts wrong **labels** where `ZeroOneLoss`
counts wrong **rows**, so one wrong label out of three costs a third of a sample here and a whole
sample there.

Measured on two samples over three labels with two labels wrong: `0.3333…` here and `1` there.

## Members

| Member | What it does |
| --- | --- |
| [`HammingLoss.Score`](Metrics-1.0.0-hammingloss-score) | The share of labels that disagree, from labels or from a matrix. |
