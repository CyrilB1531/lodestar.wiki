> **Lodestar.Fuzzy 0.4.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

# Fuzz.TokenSortRatio

The words sorted before comparing, so their order stops counting.

<!-- docs-declaration -->

```csharp
public static double TokenSortRatio(string a, string b)
```

**Parameters** — `a` and `b` are the strings to compare.

**Returns** — `double` in `[0, 100]`, the [`Ratio`](Fuzzy-0.4.0-fuzz-ratio) of the two strings after each
is split into words, sorted and rejoined.

**Example** — the same words in a different order.

```csharp
using Lodestar.Fuzzy;

double reordered = Fuzz.TokenSortRatio("new york mets", "mets new york");  // => 100
```

**Remarks** — `100`, where [`Ratio`](Fuzzy-0.4.0-fuzz-ratio) on the same pair is much lower. Word order is
the difference, and for names, addresses and titles it usually carries no meaning — "Smith, John"
and "John Smith" are one person.

It still counts **extra** words against you: a side with a word the other lacks scores lower, which
is the difference from [`TokenSetRatio`](Fuzzy-0.4.0-fuzz-tokensetratio).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Fuzz.TokenSetRatio`](Fuzzy-0.4.0-fuzz-tokensetratio), [`Fuzz.Ratio`](Fuzzy-0.4.0-fuzz-ratio).
