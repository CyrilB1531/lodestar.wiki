> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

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

**See also** — [`NelsonAalenCurve.Equals`](Survival-1.0.0-nelsonaalencurve-equals),
[`NelsonAalenCurve`](Survival-1.0.0-nelsonaalencurve).
