> **Lodestar.Embeddings 1.0.1.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-1.0.1-tokenization)

# SentencePiece.GetHashCode

A hash consistent with the generated equality, with every `NaN` hashed alike.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — a hash over every member, each `double` through one rule that sends every `NaN` to
the same value.

**Example** — a `NaN` and its negation are different bit patterns, and still equal and hash alike.

```csharp
using Lodestar.Embeddings.Tokenization;

SentencePiece left = new("▁the", double.NaN, 3);
SentencePiece right = new("▁the", -double.NaN, 3);

bool equal = left.Equals(right);                          // => True
bool alike = left.GetHashCode() == right.GetHashCode();  // => True
```

**Remarks** — the equality stays the one the compiler generates, under which every `NaN` equals
every other. .NET Framework, Mono and Unity hash a `NaN`'s sign and payload bits, so without this
override two equal values could hash apart there and miss each other in a `Dictionary` or a
`HashSet` ([#1285](https://github.com/CyrilB1531/lodestar/issues/1285)).

**Applies to** — net10.0, netstandard2.0.

**See also** — [`SentencePiece`](Embeddings-1.0.1-sentencepiece).
