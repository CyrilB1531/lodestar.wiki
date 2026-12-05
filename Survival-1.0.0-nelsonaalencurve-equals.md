> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

# NelsonAalenCurve.Equals

Compares the steps and the cumulative hazard, element by element.

<!-- docs-declaration -->

```csharp
public bool Equals(NelsonAalenCurve other)
```

**Parameters** — `other` is the curve to compare against, or `null`.

**Returns** — `true` when the steps and the hazard hold the same values.

**Example** — the same curve, built twice.

```csharp
using Lodestar.Survival;

NelsonAalenCurve left = new([new(0.0, 4, 0, 0), new(1.0, 4, 1, 0)], [0.0, 0.25]);
NelsonAalenCurve right = new([new(0.0, 4, 0, 0), new(1.0, 4, 1, 0)], [0.0, 0.25]);

bool same = left == right;  // => True
```

**Remarks** — a record's generated equality compares both arrays by reference, so the two above
would be unequal without this. the equality rule
has the rule.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`NelsonAalenCurve.GetHashCode`](Survival-1.0.0-nelsonaalencurve-gethashcode),
[`NelsonAalenCurve`](Survival-1.0.0-nelsonaalencurve).
