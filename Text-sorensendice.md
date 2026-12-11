> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **1.0.1** — read [its documentation](Text-1.0.1-quickstart).

[Home](Home) › [Text](Text) › [Set similarity](Text-similarity)

# SorensenDice

Shared q-grams counted twice, over the two bag sizes added: `2·|A∩B| / (|A| + |B|)`.

<!-- docs-declaration -->

```csharp
public static class SorensenDice
```

**Example** — the same pair [`Jaccard`](Text-jaccard) scores, read on this scale.

```csharp
using Lodestar.Text.Similarity;

double related = SorensenDice.Similarity("apple", "pineapple");  // => 0.7142…
```

**Remarks** — the same comparison as [`Jaccard`](Text-jaccard), on a more forgiving scale.
`Dice = 2·Jaccard / (1 + Jaccard)`, which rises with `Jaccard` across the whole of `[0, 1]`, so
the two produce the **same ranking** and differ only in the number. Sorting candidates by one
gives the order the other would; a threshold tuned against one has to be re-tuned for the other.

Reach for it when a human reads the score and `Jaccard`'s numbers feel unduly harsh. It is
[`Tversky`](Text-tversky) with `α = β = 0.5`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Jaccard`](Text-jaccard), [`Tversky`](Text-tversky),
[the set-similarity index](Text-similarity).

## Members

| Member | What it does |
| --- | --- |
| [`SorensenDice.Similarity`](Text-sorensendice-similarity) | Shared grams counted twice, over both bag sizes. |
