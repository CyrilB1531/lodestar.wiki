> **Lodestar.Metrics 0.4.0.** This page is frozen at that release. Read [the current documentation](Metrics) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home)

# Classification metrics — `Lodestar.Metrics`

Your model looked at some things and put a label on each one. How well did it do? Every type on this
page answers that, and they disagree — not about the arithmetic, but about what "well" is worth
measuring. One number can hide a model that never predicts the rare class; another can be near zero
for a model that is right nine times in ten. Reporting the wrong one is the usual reason a model
looks fine on a slide and useless in production.

Almost everything here is built on one object, so it is worth reading first.

A **confusion matrix** is a table with one row per true class and one column per predicted class,
and each cell holds how many samples fell there. The diagonal is what the model got right; every
other cell is a specific mistake — "this class, mistaken for that one". For two classes the table
has four cells, and they have names: **true positives** (said yes, was yes), **false positives**
(said yes, was no), **false negatives** (said no, was yes) and **true negatives** (said no, was no).
Precision, recall and F1 are three different divisions of those four numbers.

```mermaid
flowchart LR
    subgraph M["The four cells, for one class"]
      direction TB
      TP["<b>TP</b><br/>said yes, was yes"]
      FP["<b>FP</b><br/>said yes, was no"]
      FN["<b>FN</b><br/>said no, was yes"]
      TN["<b>TN</b><br/>said no, was no"]
    end
    TP --> P["<b>Precision</b> = TP / (TP + FP)<br/><i>of what I flagged, how much belonged</i>"]
    FP --> P
    TP --> R["<b>Recall</b> = TP / (TP + FN)<br/><i>of what belonged, how much I found</i>"]
    FN --> R
    P --> F["<b>F1</b><br/>harmonic mean of the two"]
    R --> F
    TP -.-> A["<b>Accuracy</b> = (TP + TN) / everything"]
    TN -.-> A
    TN -.-x|"never read"| P
    TN -.-x|"never read"| R
```

The dotted lines are the point: **`TN` is invisible to precision, recall and F1.** A model that says
"no" to everything scores perfectly on the true-negative cell and zero on all three of them, which
is why a rare-disease detector can be 99% accurate and worthless.

Three conventions run through the whole namespace.

- **Every metric has two ways in.** One overload takes `yTrue` and `yPred` and counts the matrix on
  the way; the other takes a `ConfusionMatrix` you already have. They give the same number, and the
  second is what you want when you are reporting five metrics over one dataset — the counting
  happens once. The one place they can differ is an explicit `labels` subset, and each entry says so.
- **Labels are `int`.** A `string` class name is the caller's mapping to make, and
  `ClassificationReport`'s `targetNames` is where readable names go back on.
- **Undefined is a real answer, not a crash.** A class nothing was predicted into has no precision;
  a class with no true samples has no recall. `ZeroDivision` says what comes back, and the default
  reproduces scikit-learn's `0.0`.

Regression metrics — how far a number is from another number — are on the
[regression page](Metrics-0.4.0-regression), not here.

## Which one do I report?

```mermaid
flowchart TD
    A["What are you reporting?"] --> B{"Are you scoring a decision,<br/>or a ranking?"}
    B -->|a ranking, or a probability| C["RocAuc"]
    B -->|a decision| D{"Are the classes<br/>roughly balanced?"}
    D -->|yes, and every mistake costs the same| E["Accuracy"]
    D -->|no| F{"Is one class the one<br/>you actually care about?"}
    F -->|yes| G{"Which mistake hurts more?"}
    G -->|a false alarm| H["Precision"]
    G -->|a miss| I["Recall"]
    G -->|both, and equally| J["F1"]
    G -->|both, unequally| K["FBeta"]
    F -->|no, every class matters| L{"Should a rare class count<br/>as much as a common one?"}
    L -->|yes| M["BalancedAccuracy,<br/>or Averaging.Macro"]
    L -->|no| N["Averaging.Weighted"]
    A --> O{"Do you want one number<br/>that already discounts luck?"}
    O -->|against chance agreement| P["CohenKappa"]
    O -->|as a correlation| Q["MatthewsCorrelation"]
    A --> R["Looking rather than reporting:<br/>ConfusionMatrix, then ClassificationReport"]
```

## Two of them ask about the confidence, not the answer

[`Accuracy`](Metrics-0.4.0-accuracy) and its relatives ask whether the prediction was right, and
[`RocAuc`](Metrics-0.4.0-rocauc) asks whether the ranking was. [`LogLoss`](Metrics-0.4.0-logloss)
and [`BrierScore`](Metrics-0.4.0-brierscore) ask whether the *confidence* was honest, which is
the question worth asking before a threshold is chosen — a model can be accurate and badly
calibrated at once, and neither of the first two would say so.

Both are proper scoring rules, so neither can be gamed by shading a probability toward the safer
answer. They disagree only about how much one overconfident sample should matter: a probability of
`0` for a class that occurred costs at most `1` on the Brier score and about `36` on the log loss,
which is where its clip lands.

| Type | What it is |
| --- | --- |
| [`Accuracy`](Metrics-0.4.0-accuracy) | The share of samples the model got right. |
| [`Auc`](Metrics-0.4.0-auc) | The area under a curve you already have, by the trapezoidal rule. |
| [`AverageRow`](Metrics-0.4.0-averagerow) | One averaged line of a `ClassificationReport`. |
| [`BinStrategy`](Metrics-0.4.0-binstrategy) | Where a calibration curve gets its bin edges. |
| [`Averaging`](Metrics-0.4.0-averaging) | How per-class scores are reduced to one number. |
| [`BalancedAccuracy`](Metrics-0.4.0-balancedaccuracy) | Accuracy that counts every class equally, however rare. |
| [`BrierScore`](Metrics-0.4.0-brierscore) | The mean squared error of a probabilistic prediction — a confident mistake costs at most 1. |
| [`ClassificationReport`](Metrics-0.4.0-classificationreport) | The per-class table, structured and as printable text. |
| [`ClassRow`](Metrics-0.4.0-classrow) | One class's line of a `ClassificationReport`. |
| [`CohenKappa`](Metrics-0.4.0-cohenkappa) | Agreement between two raters, with chance agreement subtracted. |
| [`ConfusionMatrix`](Metrics-0.4.0-confusionmatrix) | Predictions counted against truth — the table everything else reads. |
| [`DetCurve`](Metrics-0.4.0-detcurve) | The detection error tradeoff curve as plot data — both axes are errors. |
| [`F1`](Metrics-0.4.0-f1) | The harmonic mean of precision and recall. |
| [`FBeta`](Metrics-0.4.0-fbeta) | The same, with the balance between the two turned by hand. |
| [`HammingLoss`](Metrics-0.4.0-hammingloss) | The share of labels predicted wrongly — on a matrix, labels rather than samples. |
| [`HingeLoss`](Metrics-0.4.0-hingeloss) | The loss a support vector machine minimises — a decision function, and a margin of one. |
| [`JaccardScore`](Metrics-0.4.0-jaccardscore) | Intersection over union, the strictest of the three ratios precision and recall sit either side of. |
| [`KappaWeighting`](Metrics-0.4.0-kappaweighting) | How far apart two classes count as being, for `CohenKappa`. |
| [`LikelihoodRatios`](Metrics-0.4.0-likelihoodratios) | How far a prediction should move a belief — the one pair that does not move with the base rate. |
| [`LogLoss`](Metrics-0.4.0-logloss) | The cross-entropy of a probabilistic prediction — unbounded, and dominated by one confident mistake. |
| [`MatthewsCorrelation`](Metrics-0.4.0-matthewscorrelation) | The correlation between prediction and truth, in `[-1, 1]`. |
| [`MultiClassRocOptions`](Metrics-0.4.0-multiclassrocoptions) | The optional settings of multiclass ROC-AUC. |
| [`MultiClassStrategy`](Metrics-0.4.0-multiclassstrategy) | One class against the rest, or every pair. |
| [`MultilabelConfusionMatrix`](Metrics-0.4.0-multilabelconfusionmatrix) | One 2×2 matrix per label, or per sample — a stack of `ConfusionMatrix`, not a new type. |
| [`Normalization`](Metrics-0.4.0-normalization) | Which sum a confusion matrix's cells are divided by. |
| [`Precision`](Metrics-0.4.0-precision) | Of everything flagged as a class, how much belonged there. |
| [`CalibrationCurve`](Metrics-0.4.0-calibrationcurve) | The reliability curve as plot data; its arrays are as long as the bins that held something. |
| [`PrecisionRecallCurve`](Metrics-0.4.0-precisionrecallcurve) | The precision-recall curve as plot data; its thresholds array is one shorter. |
| [`Recall`](Metrics-0.4.0-recall) | Of everything that belonged to a class, how much was found. |
| [`RocAuc`](Metrics-0.4.0-rocauc) | How well the scores rank a positive above a negative. |
| [`RocCurve`](Metrics-0.4.0-roccurve) | The ROC curve as plot data, where `RocAuc` gives only its area. |
| [`UndefinedMetricException`](Metrics-0.4.0-undefinedmetricexception) | Thrown when a metric is undefined and you asked to be told. |
| [`ZeroDivision`](Metrics-0.4.0-zerodivision) | What an undefined metric returns instead of throwing. |
| [`ZeroOneLoss`](Metrics-0.4.0-zerooneloss) | The share of samples predicted wrongly — on a matrix, a row is wrong if any label is. |
