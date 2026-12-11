> **Lodestar.Text 1.0.1.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Distances](Text-1.0.1-distances)

# Indel

Edits that may only add or remove, never replace — which is what makes it the measure behind
rapidfuzz's `fuzz.ratio`.

Insertions and deletions only, never substitutions, so a substitution costs two.
`NormalizedSimilarity` × 100 **is** rapidfuzz's `fuzz.ratio`, which is the reason this type is
here rather than folded into `Levenshtein`.

## Members

| Member | What it does |
| --- | --- |
| [`Indel.Distance`](Text-1.0.1-indel-distance) | Counts the fewest insertions and deletions that turn one string into the other, with substitution |
| [`Indel.NormalizedDistance`](Text-1.0.1-indel-normalizeddistance) | Scales the distance into `[0, 1]` by dividing it by the sum of the two lengths. |
| [`Indel.NormalizedSimilarity`](Text-1.0.1-indel-normalizedsimilarity) | `1 - NormalizedDistance`, and — multiplied by 100 — exactly rapidfuzz's `fuzz.ratio`. |

One query against a list pays the bit-parallel table once per call here. [`IndelPattern`](Text-1.0.1-indelpattern)
pays it once in total, at the same answers — it is this type's bulk form, and the page says where
it is worth having.
