> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

# SurvivalCurve.Equals

Compares the steps, the estimate and both bounds, element by element.

<!-- docs-declaration -->

```csharp
public bool Equals(SurvivalCurve other)
```

**Parameters** — `other` is the curve to compare against, or `null`.

**Returns** — `true` when the confidence level matches and the steps, estimates and both bounds
hold the same values.

**Example** — the same curve, estimated twice.

```csharp
using Lodestar.Survival;

SurvivalCurve left = BreslowFlemingHarrington.Estimate([1, 2, 3], [true, false, true]);
SurvivalCurve right = BreslowFlemingHarrington.Estimate([1, 2, 3], [true, false, true]);

bool same = left == right;  // => True
```

**Remarks** — the equality a record generates would compare the arrays by reference, so two curves
estimated from the same sample would differ. The level is compared by its bits, so a `NaN` level
still equals itself.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SurvivalCurve.GetHashCode`](Survival-1.0.0-survivalcurve-gethashcode),
[`SurvivalCurve`](Survival-1.0.0-survivalcurve).
