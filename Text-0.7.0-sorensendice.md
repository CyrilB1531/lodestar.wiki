> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Set similarity](Text-0.7.0-similarity)

# SorensenDice

Shared q-grams counted twice, over the two bag sizes added: `2·|A∩B| / (|A| + |B|)`.

<!-- docs-declaration -->

```csharp
public static class SorensenDice
```

**Example** — the same pair [`Jaccard`](Text-0.7.0-jaccard) scores, read on this scale.

```csharp
using Lodestar.Text.Similarity;

double related = SorensenDice.Similarity("apple", "pineapple");  // => 0.7142…
```

**Remarks** — the same comparison as [`Jaccard`](Text-0.7.0-jaccard), on a more forgiving scale.
`Dice = 2·Jaccard / (1 + Jaccard)`, which rises with `Jaccard` across the whole of `[0, 1]`, so
the two produce the **same ranking** and differ only in the number. Sorting candidates by one
gives the order the other would; a threshold tuned against one has to be re-tuned for the other.

Reach for it when a human reads the score and `Jaccard`'s numbers feel unduly harsh. It is
[`Tversky`](Text-0.7.0-tversky) with `α = β = 0.5`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Jaccard`](Text-0.7.0-jaccard), [`Tversky`](Text-0.7.0-tversky),
[the set-similarity index](Text-0.7.0-similarity).

## Members

| Member | What it does |
| --- | --- |
| [`SorensenDice.Similarity`](Text-0.7.0-sorensendice-similarity) | Shared grams counted twice, over both bag sizes. |
