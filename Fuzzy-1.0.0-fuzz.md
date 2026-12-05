> **Lodestar.Fuzzy 1.0.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Fuzzy matching](Fuzzy-1.0.0-matching)

# Fuzz

The seven scorers, all returning a similarity in `[0, 100]`.

<!-- docs-declaration -->

```csharp
public static class Fuzz
```

**Example** — the base scorer on a typo.

```csharp
using Lodestar.Fuzzy;

double score = Fuzz.Ratio("apple pie", "appel pie");  // => 88.88888888888889
```

**Remarks** — `100` is identical and `0` shares nothing; the scale is rapidfuzz's, and the values
match it. They are `double` rather than `int` because rapidfuzz's are, and rounding them here would
make a ported comparison disagree at the boundary of a cutoff.

The seven are one scorer applied to different things: `Ratio` compares the strings, `PartialRatio`
the best window, the `Token*` family the words after sorting or setting, and the `PartialToken*`
pair both transformations at once. `WRatio` chooses among them.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Process`](Fuzzy-1.0.0-process), [the matching index](Fuzzy-1.0.0-matching), the
[rapidfuzz guide](Fuzzy-1.0.0-migrating-from-rapidfuzz).

## Members

| Member | What it does |
| --- | --- |
| [`Fuzz.PartialRatio`](Fuzzy-1.0.0-fuzz-partialratio) | The best-matching window of the longer string. |
| [`Fuzz.PartialTokenSetRatio`](Fuzzy-1.0.0-fuzz-partialtokensetratio) | Set comparison over the best window. |
| [`Fuzz.PartialTokenSortRatio`](Fuzzy-1.0.0-fuzz-partialtokensortratio) | Sorted comparison over the best window. |
| [`Fuzz.Ratio`](Fuzzy-1.0.0-fuzz-ratio) | Edit-distance similarity over the whole of both. |
| [`Fuzz.TokenSetRatio`](Fuzzy-1.0.0-fuzz-tokensetratio) | The words as sets, so extras stop counting. |
| [`Fuzz.TokenSortRatio`](Fuzzy-1.0.0-fuzz-tokensortratio) | The words sorted, so order stops counting. |
| [`Fuzz.WRatio`](Fuzzy-1.0.0-fuzz-wratio) | Picks among the others by inspecting the input. |
