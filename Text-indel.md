> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **0.6.0** — read [its documentation](Text-0.6.0-quickstart).

[Home](Home) › [Text](Text) › [Distances](Text-distances)

# Indel

Edits that may only add or remove, never replace — which is what makes it the measure behind
rapidfuzz's `fuzz.ratio`.

Insertions and deletions only, never substitutions, so a substitution costs two.
`NormalizedSimilarity` × 100 **is** rapidfuzz's `fuzz.ratio`, which is the reason this type is
here rather than folded into `Levenshtein`.

## Members

| Member | What it does |
| --- | --- |
| [`Indel.Distance`](Text-indel-distance) | Counts the fewest insertions and deletions that turn one string into the other, with substitution |
| [`Indel.NormalizedDistance`](Text-indel-normalizeddistance) | Scales the distance into `[0, 1]` by dividing it by the sum of the two lengths. |
| [`Indel.NormalizedSimilarity`](Text-indel-normalizedsimilarity) | `1 - NormalizedDistance`, and — multiplied by 100 — exactly rapidfuzz's `fuzz.ratio`. |

One query against a list pays the bit-parallel table once per call here. [`IndelPattern`](Text-indelpattern)
pays it once in total, at the same answers — it is this type's bulk form, and the page says where
it is worth having.
