> **Lodestar.Text 1.0.1.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Set similarity](Text-1.0.1-similarity)

# MinHashPermutations.Addend

The `b` coefficient of one permutation.

<!-- docs-declaration -->

```csharp
public ulong Addend(int index)
```

**Parameters** — `index` is which permutation, from zero.

**Returns** — `ulong`, the addend supplied for it.

**Exceptions** — `ArgumentOutOfRangeException` when `index` is outside the set.

**Example** — the shape a caller writes.

```csharp
using Lodestar.Text.Similarity;

var permutations = new MinHashPermutations([3UL, 5UL], [13UL, 17UL]);

ulong second = permutations.Addend(1);  // => 17
```

**Applies to** — net10.0, netstandard2.0.

**See also** — [`MinHashPermutations.Multiplier`](Text-1.0.1-minhashpermutations-multiplier).
