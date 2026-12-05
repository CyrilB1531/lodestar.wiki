> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

# CoxBaseline.GetHashCode

A hash consistent with the equality, in constant time.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over the stratum label and the number of times.

**Example** — equal baselines hash alike.

```csharp
using Lodestar.Survival;

CoxBaseline left = new(1, [1.0, 2.0], [0.1, 0.2], [0.1, 0.3], [0.9, 0.74]);
CoxBaseline right = new(1, [1.0, 2.0], [0.1, 0.2], [0.1, 0.3], [0.9, 0.74]);

bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — the four arrays share one index, so the time count stands for all of them; unequal
baselines may collide.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`CoxBaseline.Equals`](Survival-1.0.0-coxbaseline-equals), [`CoxBaseline`](Survival-1.0.0-coxbaseline).
