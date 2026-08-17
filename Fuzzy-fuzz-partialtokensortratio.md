> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Fuzzy is **0.3.1** — read [its documentation](Fuzzy-0.3.1-migrating-from-rapidfuzz).

# Fuzz.PartialTokenSortRatio

Sorted words, compared over the best-matching window.

<!-- docs-declaration -->

```csharp
public static double PartialTokenSortRatio(string a, string b)
```

**Parameters** — `a` and `b` are the strings to compare.

**Returns** — `double` in `[0, 100]`: the words are sorted, then
[`PartialRatio`](Fuzzy-fuzz-partialratio) is applied.

**Example** — reordered words, scored as a fragment.

```csharp
using Lodestar.Fuzzy;

double score = Fuzz.PartialTokenSortRatio("new york mets", "mets new york");  // => 100
```

**Remarks** — both transformations at once: order stops counting **and** one side may be a
fragment of the other. That is two kinds of forgiveness compounded, so it scores high on pairs a
person would call unrelated — which is why it is worth choosing deliberately rather than reaching
for as a default.

When the input is not known in advance, [`WRatio`](Fuzzy-fuzz-wratio) chooses among the scorers
instead of applying the most forgiving one unconditionally.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Fuzz.TokenSortRatio`](Fuzzy-fuzz-tokensortratio),
[`Fuzz.PartialRatio`](Fuzzy-fuzz-partialratio).
