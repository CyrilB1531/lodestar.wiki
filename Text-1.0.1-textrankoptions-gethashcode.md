> **Lodestar.Text 1.0.1.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Keyword extraction](Text-1.0.1-keywords)

# TextRankOptions.GetHashCode

A hash consistent with the equality, in constant time.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over the scalars and whether stop words are present.

**Example** — options equal as sets hash alike.

```csharp
using Lodestar.Text.Keywords;

TextRankOptions left = new() { StopWords = ["the", "the"] };
TextRankOptions right = new() { StopWords = ["the"] };

bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — the stop words contribute only their presence, never their count, because set
equality does not preserve a count and equal objects must hash alike. An absent `Words` limit
contributes `-1`, so it does not collide with a limit of zero.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`TextRankOptions.Equals`](Text-1.0.1-textrankoptions-equals),
[`TextRankOptions`](Text-1.0.1-textrankoptions).
