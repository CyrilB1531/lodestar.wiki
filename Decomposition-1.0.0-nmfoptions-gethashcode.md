> **Lodestar.Decomposition 1.0.0.** This page is frozen at that release. Read [the current documentation](Decomposition) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Factorization](Decomposition-1.0.0-factorization)

# NmfOptions.GetHashCode

A hash consistent with the equality, in constant time.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over the scalars and the length of Ω.

**Example** — equal options hash alike.

```csharp
using Lodestar.Decomposition;

NmfOptions left = new() { RandomMatrix = [1.0, 2.0], Seed = 3 };
NmfOptions right = new() { RandomMatrix = [1.0, 2.0], Seed = 3 };

bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — Ω contributes its length, never its values: equal options necessarily agree on the
length, and hashing a `features × (components + 10)` block would make the cheap
operation the expensive one. Unequal options are allowed to collide. An absent Ω contributes `-1`
rather than `0`, so it does not collide with an empty one.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`NmfOptions.Equals`](Decomposition-1.0.0-nmfoptions-equals),
[`NmfOptions`](Decomposition-1.0.0-nmfoptions).
