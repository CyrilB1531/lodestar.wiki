> **Lodestar.Text 0.7.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Keyword extraction](Text-0.7.0-keywords)

# KeywordMatch

One extracted phrase and the score that ranked it.

<!-- docs-declaration -->

```csharp
public readonly record struct KeywordMatch(string Phrase, double Score)
```

**Example** — reading a hit apart.

```csharp
using Lodestar.Text.Keywords;

var rake = new Rake();
var hits = rake.Extract("linear constraints and linear constraints");

KeywordMatch hit = hits[0];
string phrase = hit.Phrase;  // => linear constraints
```

**Remarks** — `Phrase` is the extractor's own assembly of the source text — a RAKE run verbatim, or
a TextRank glue of adjacent survivors. `Score` is higher-is-better and on a scale specific to the
extractor that produced it: a `Rake` score and a `TextRank` score are never comparable, even on the
same document.

Being a `record struct`, it compares by value and deconstructs — `var (phrase, score) = hit;` works.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`Rake.Extract`](Text-0.7.0-rake-extract), [`TextRank.Extract`](Text-0.7.0-textrank-extract),
[the keyword extraction guide](Text-0.7.0-keyword-extraction).
