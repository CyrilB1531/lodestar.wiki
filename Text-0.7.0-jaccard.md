> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Set similarity](Text-0.7.0-similarity)

# Jaccard

Shared q-grams over the grams either side holds at all: `|A∩B| / |A∪B|`.

<!-- docs-declaration -->

```csharp
public static class Jaccard
```

**Example** — a word against one that contains it.

```csharp
using Lodestar.Text.Similarity;

double related = Jaccard.Similarity("apple", "pineapple");  // => 0.5555…
```

**Remarks** — the strictest of the five, and the usual default. Every gram either input holds
alone lands in the denominator, so `Jaccard` is the one that notices a size gap most sharply:
`"apple"` scores barely over a half against `"pineapple"` even though every one of its own grams
is present.

It ranks identically to [`SorensenDice`](Text-0.7.0-sorensendice) — the two are a monotone function of one
another — so the choice between them is a choice of scale, not of order. It is also
[`Tversky`](Text-0.7.0-tversky) with `α = β = 1`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SorensenDice`](Text-0.7.0-sorensendice), [`Tversky`](Text-0.7.0-tversky),
[the set-similarity index](Text-0.7.0-similarity).

## Members

| Member | What it does |
| --- | --- |
| [`Jaccard.Similarity`](Text-0.7.0-jaccard-similarity) | Shared grams over the union of both bags. |
