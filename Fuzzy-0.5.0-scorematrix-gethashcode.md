> **Lodestar.Fuzzy 0.5.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Fuzzy matching](Fuzzy-0.5.0-matching)

# ScoreMatrix.GetHashCode

The shape's hash.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash combining [`Rows`](Fuzzy-0.5.0-scorematrix) and [`Columns`](Fuzzy-0.5.0-scorematrix).

**Example** — the same handle hashes the same.

```csharp
using Lodestar.Fuzzy;

ScoreMatrix scores = Process.Cdist(["new york"], ["new york mets", "boston red sox"]);
ScoreMatrix sameHandle = scores;

bool agree = scores.GetHashCode() == sameHandle.GetHashCode();   // => True
```

**Remarks — the shape alone, on purpose.** Two matrices of the same shape collide, which costs a
hash bucket and never a wrong answer:
[`Equals`](Fuzzy-0.5.0-scorematrix-equals) settles it on the storage. Hashing the cells would walk the
whole matrix to place it in a dictionary, which is work a caller of this type is not asking for.

Hand-rolled rather than `HashCode.Combine`, which netstandard2.0 does not carry and no polyfill
in this repository supplies.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`ScoreMatrix`](Fuzzy-0.5.0-scorematrix), [`ScoreMatrix.Equals`](Fuzzy-0.5.0-scorematrix-equals).
