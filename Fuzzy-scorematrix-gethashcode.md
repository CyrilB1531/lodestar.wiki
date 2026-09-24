> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Fuzzy is **0.5.0** — read [its documentation](Fuzzy-0.5.0-migrating-from-rapidfuzz).

[Home](Home) › [Fuzzy](Fuzzy) › [Fuzzy matching](Fuzzy-matching)

# ScoreMatrix.GetHashCode

The shape's hash.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash combining [`Rows`](Fuzzy-scorematrix) and [`Columns`](Fuzzy-scorematrix).

**Example** — the same handle hashes the same.

```csharp
using Lodestar.Fuzzy;

ScoreMatrix scores = Process.Cdist(["new york"], ["new york mets", "boston red sox"]);
ScoreMatrix sameHandle = scores;

bool agree = scores.GetHashCode() == sameHandle.GetHashCode();   // => True
```

**Remarks — the shape alone, on purpose.** Two matrices of the same shape collide, which costs a
hash bucket and never a wrong answer:
[`Equals`](Fuzzy-scorematrix-equals) settles it on the storage. Hashing the cells would walk the
whole matrix to place it in a dictionary, which is work a caller of this type is not asking for.

Hand-rolled rather than `HashCode.Combine`, which netstandard2.0 does not carry and no polyfill
in this repository supplies.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`ScoreMatrix`](Fuzzy-scorematrix), [`ScoreMatrix.Equals`](Fuzzy-scorematrix-equals).
