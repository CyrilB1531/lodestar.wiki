> **Lodestar.Text 1.0.0.** This page is frozen at that release. Read [the current documentation](Text) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Distances](Text-1.0.0-distances)

# IndelPattern.Distance

The Indel distance between the held pattern and a text.

<!-- docs-declaration -->

```csharp
public int Distance(ReadOnlySpan<char> text)
```

**Parameters** — `text` is the string to scan against the pattern.

**Returns** — the fewest insertions and deletions that turn one into the other, the number
[`Indel.Distance`](Text-1.0.0-indel-distance) gives for the same pair over UTF-16 units.

**Exceptions** — `ObjectDisposedException` when the handle has been disposed.

**Example** — the same answer as the pairwise call, with the table built once.

```csharp
using Lodestar.Text.Distances;

using IndelPattern query = IndelPattern.For("kitten");

int held = query.Distance("sitting".AsSpan());          // => 5
int pairwise = Indel.Distance("kitten", "sitting");     // => 5
```

**Remarks** — a substitution costs two here as it does everywhere in
[`Indel`](Text-1.0.0-indel): this counts insertions and deletions, never replacements.

Scanning is thread-safe — the table is only read — but disposal is not, so do not dispose a handle
another thread is still scanning with.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`IndelPattern`](Text-1.0.0-indelpattern), [`Indel.Distance`](Text-1.0.0-indel-distance),
[`IndelPattern.NormalizedSimilarity`](Text-1.0.0-indelpattern-normalizedsimilarity).
