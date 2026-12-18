> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Survival is **1.0.0** — read [its documentation](Survival-1.0.0-survival-analysis).

[Home](Home) › [Survival](Survival) › [Survival estimators](Survival-estimators)

# NelsonAalenCurve.GetHashCode

A hash consistent with the equality, in constant time.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over the number of steps.

**Example** — equal curves hash alike.

```csharp
using Lodestar.Survival;

NelsonAalenCurve left = new([new(0.0, 4, 0, 0), new(1.0, 4, 1, 0)], [0.0, 0.25]);
NelsonAalenCurve right = new([new(0.0, 4, 0, 0), new(1.0, 4, 1, 0)], [0.0, 0.25]);

bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — both arrays share one index, so the step count stands for both. Equal curves agree
on it; unequal ones are allowed to collide rather than pay for a walk.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`NelsonAalenCurve.Equals`](Survival-nelsonaalencurve-equals),
[`NelsonAalenCurve`](Survival-nelsonaalencurve).
