> **Lodestar.Survival 1.0.0.** This page is frozen at that release. Read [the current documentation](Survival) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Survival estimators](Survival-1.0.0-estimators)

# ParametricOptions.GetHashCode

A hash consistent with the equality, in constant time.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over the confidence level, the iteration budget and the number of breakpoints.

**Example** — equal options hash alike.

```csharp
using Lodestar.Survival;

ParametricOptions left = new() { Breakpoints = [2.0, 5.0] };
ParametricOptions right = new() { Breakpoints = [2.0, 5.0] };

bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — the breakpoints contribute their count, never their values: equal options agree on the
count, and unequal ones are allowed to collide.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`ParametricOptions.Equals`](Survival-1.0.0-parametricoptions-equals),
[`ParametricOptions`](Survival-1.0.0-parametricoptions).
