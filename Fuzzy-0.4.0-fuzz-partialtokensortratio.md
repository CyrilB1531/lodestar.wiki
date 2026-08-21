> **Lodestar.Fuzzy 0.4.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

# Fuzz.PartialTokenSortRatio

Sorted words, compared over the best-matching window.

<!-- docs-declaration -->

```csharp
public static double PartialTokenSortRatio(string a, string b)
```

**Parameters** — `a` and `b` are the strings to compare.

**Returns** — `double` in `[0, 100]`: the words are sorted, then
[`PartialRatio`](Fuzzy-0.4.0-fuzz-partialratio) is applied.

**Example** — reordered words, scored as a fragment.

```csharp
using Lodestar.Fuzzy;

double score = Fuzz.PartialTokenSortRatio("new york mets", "mets new york");  // => 100
```

**Remarks** — both transformations at once: order stops counting **and** one side may be a
fragment of the other. That is two kinds of forgiveness compounded, so it scores high on pairs a
person would call unrelated — which is why it is worth choosing deliberately rather than reaching
for as a default.

When the input is not known in advance, [`WRatio`](Fuzzy-0.4.0-fuzz-wratio) chooses among the scorers
instead of applying the most forgiving one unconditionally.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Fuzz.TokenSortRatio`](Fuzzy-0.4.0-fuzz-tokensortratio),
[`Fuzz.PartialRatio`](Fuzzy-0.4.0-fuzz-partialratio).
