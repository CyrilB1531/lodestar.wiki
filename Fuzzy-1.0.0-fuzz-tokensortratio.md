> **Lodestar.Fuzzy 1.0.0.** This page is frozen at that release. Read [the current documentation](Fuzzy) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Fuzzy matching](Fuzzy-1.0.0-matching)

# Fuzz.TokenSortRatio

The words sorted before comparing, so their order stops counting.

<!-- docs-declaration -->

```csharp
public static double TokenSortRatio(string a, string b)
```

<!-- docs-declaration -->

```csharp
public static double TokenSortRatio(string a, string b, TextElement element)
```

The second overload compares over `element`. At `TextElement.CodePoint` a character outside the
Basic Multilingual Plane counts once, tokens split on rapidfuzz's own whitespace and sort by code
point, which is rapidfuzz's score on any string; `TextElement.Utf16Unit` is the first overload.

**Parameters** — `a` and `b` are the strings to compare. `element` is the unit compared, in the second overload only. A null string scores `0`, on either side or both, as rapidfuzz scores `None` ([#1611](https://github.com/CyrilB1531/lodestar/issues/1611)).

**Returns** — `double` in `[0, 100]`, the [`Ratio`](Fuzzy-1.0.0-fuzz-ratio) of the two strings after each
is split into words, sorted and rejoined.

**Exceptions** — `ArgumentOutOfRangeException` when `element` is not a declared value. `ArgumentException` when the two strings hold more than 63,455 distinct code points above U+0020, which is what a `char` can rank one unit per code point; [`Fuzz.Ratio`](Fuzzy-1.0.0-fuzz-ratio) answers such a pair, these scorers do not yet.

**Example** — the same words in a different order.

```csharp
using Lodestar.Fuzzy;

double reordered = Fuzz.TokenSortRatio("new york mets", "mets new york");  // => 100
```

**Remarks** — `100`, where [`Ratio`](Fuzzy-1.0.0-fuzz-ratio) on the same pair is much lower. Word order is
the difference, and for names, addresses and titles it usually carries no meaning — "Smith, John"
and "John Smith" are one person.

It still counts **extra** words against you: a side with a word the other lacks scores lower, which
is the difference from [`TokenSetRatio`](Fuzzy-1.0.0-fuzz-tokensetratio).

An emoji is two UTF-16 units, so the first overload scores two different emoji that share a high
surrogate as half alike, where rapidfuzz scores them `0`; pass `TextElement.CodePoint` when the text
can leave the BMP, as [decision 0001](0001-the-foundations-target-frameworks-comparison-unit-persistence-and-versioning) offers on
every algorithm it affects.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Fuzz.TokenSetRatio`](Fuzzy-1.0.0-fuzz-tokensetratio), [`Fuzz.Ratio`](Fuzzy-1.0.0-fuzz-ratio).
