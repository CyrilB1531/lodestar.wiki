> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

# Concordance

Harrell's concordance index on any predicted scores: lifelines' `utils.concordance_index`.

<!-- docs-declaration -->

```csharp
public static class Concordance
```

**Example** — scores that order four of five pairs correctly.

```csharp
using Lodestar.Survival;

double c = Concordance.Index([1, 2, 3, 4, 5], [2, 1, 3, 5, 4]);   // => 0.8
```

**Remarks** — the index [`CoxSummary`](Survival-1.0.0-coxsummary) reports for its own fit, opened to any score: a
survival model's prediction, a risk score negated, a biomarker. Reference behaviour is
`lifelines.utils.concordance_index` 0.30.3.

**Applies to** — net10.0, netstandard2.0.

**See also** — [the estimators index](Survival-1.0.0-estimators), [`CoxSummary`](Survival-1.0.0-coxsummary).

## Members

| Member | What it does |
| --- | --- |
| [`Concordance.Index`](Survival-1.0.0-concordance-index) | The share of comparable pairs the scores order correctly. |
