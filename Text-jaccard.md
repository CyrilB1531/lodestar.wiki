> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **0.7.0** — read [its documentation](Text-0.7.0-quickstart).

[Home](Home) › [Text](Text) › [Set similarity](Text-similarity)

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

It ranks identically to [`SorensenDice`](Text-sorensendice) — the two are a monotone function of one
another — so the choice between them is a choice of scale, not of order. It is also
[`Tversky`](Text-tversky) with `α = β = 1`.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SorensenDice`](Text-sorensendice), [`Tversky`](Text-tversky),
[the set-similarity index](Text-similarity).

## Members

| Member | What it does |
| --- | --- |
| [`Jaccard.Similarity`](Text-jaccard-similarity) | Shared grams over the union of both bags. |
