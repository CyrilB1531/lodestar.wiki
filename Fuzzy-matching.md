> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Fuzzy is **0.4.0** — read [its documentation](Fuzzy-0.4.0-migrating-from-rapidfuzz).

[Home](Home) › [Fuzzy](Fuzzy)

# Fuzzy matching — `Lodestar.Fuzzy`

Two strings that are nearly the same, and the question of how nearly.
`Lodestar.Fuzzy` reproduces `rapidfuzz`: `fuzz.*` scorers in `[0, 100]`, `process.extract` over a
list of candidates, and blocking deduplication over a whole dataset.

## Which scorer?

```mermaid
flowchart TD
    A["What are you comparing?"] --> B{"Two strings of<br/>similar length?"}
    B -->|yes| C["Fuzz.Ratio"]
    B -->|"no — one is much longer,<br/>and may contain the other"| D["Fuzz.PartialRatio"]
    A --> E{"Are the words the same<br/>but the order different?"}
    E -->|yes| F["Fuzz.TokenSortRatio"]
    E -->|"and one side has extra words"| G["Fuzz.TokenSetRatio"]
    A --> H["Don't know, or mixed input"] --> I["Fuzz.WRatio"]
```

[`Fuzz.Ratio`](Fuzzy-fuzz-ratio) is the base: an edit-distance similarity over the whole of
both strings. Everything else is that scorer applied to something other than the raw pair.

**Length is what breaks `Ratio`.** Comparing `apple` to `an apple a day` scores poorly, not
because they disagree but because most of the second string is absent from the first.
[`PartialRatio`](Fuzzy-fuzz-partialratio) scores the best-matching window instead, and
answers `100` there.

**Word order is what breaks both.** `new york mets` and `mets new york` are the same words,
and [`TokenSortRatio`](Fuzzy-fuzz-tokensortratio) sorts the words before comparing, giving
`100`. [`TokenSetRatio`](Fuzzy-fuzz-tokensetratio) goes further and compares the *sets*, so
extra words on one side stop counting against it.

[`WRatio`](Fuzzy-fuzz-wratio) picks among these by inspecting the input, which is what to
use when the input is not known in advance.

## Scoring one string against many

[`Process.Extract`](Fuzzy-process-extract) ranks a list of candidates and
[`Process.ExtractOne`](Fuzzy-process-extractone) returns the best, or **nothing** when
none clears the cutoff — a `null` that is the honest answer to "which of these is it" when the
answer is "none of them".

Both hand back [`ExtractResult`](Fuzzy-extractresult), which carries the index as well as
the score, so the match can be traced back to the row it came from.

## Scoring many strings against many

[`Process.Cdist`](Fuzzy-process-cdist) is the same question with two lists instead of one
query: every query against every choice, in a [`ScoreMatrix`](Fuzzy-scorematrix). It
**defaults to [`Ratio`](Fuzzy-fuzz-ratio) where `Extract` defaults to
[`WRatio`](Fuzzy-fuzz-wratio)**, because the reference's two calls default that way too;
pass the scorer explicitly to make them agree. Its cutoff zeroes a cell rather than dropping it,
which is the only thing a matrix can do.

## Deduplicating a dataset

[`Deduplicator.FindClusters`](Fuzzy-deduplicator-findclusters) groups records that are
near-duplicates of each other. Comparing every pair is quadratic and unusable past a few thousand
rows, so it **blocks** first: records sharing a key are compared, records that do not are never
considered. Choosing that key is the whole performance question, and it is the caller's.

## Types

| Type | What it is |
| --- | --- |
| [`Deduplicator`](Fuzzy-deduplicator) | Near-duplicate clustering over a dataset, with blocking. |
| [`ExtractResult`](Fuzzy-extractresult) | One candidate's choice, score and index. |
| [`Fuzz`](Fuzzy-fuzz) | The seven scorers, all in `[0, 100]`. |
| [`Process`](Fuzzy-process) | One query against many candidates. |
| [`ScoreMatrix`](Fuzzy-scorematrix) | A score for every pair of two collections. |

## See also

- [Migrating from rapidfuzz](Fuzzy-migrating-from-rapidfuzz) — the guide, call by call.
- [Python → C# equivalence](equivalence).
