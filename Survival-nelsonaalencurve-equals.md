> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Survival is **0.1.0** — read [its documentation](Survival-0.1.0-survival-analysis).

[Home](Home) › [Survival](Survival) › [Survival estimators](Survival-estimators)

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

**See also** — [`NelsonAalenCurve.GetHashCode`](Survival-nelsonaalencurve-gethashcode),
[`NelsonAalenCurve`](Survival-nelsonaalencurve).
