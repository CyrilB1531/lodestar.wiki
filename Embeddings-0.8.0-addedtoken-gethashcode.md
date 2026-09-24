> **Lodestar.Embeddings 0.8.0.** This page is frozen at that release. Read [the current documentation](Embeddings) for what `main` says now.
> A link to a decision or a migration page follows `main`, and leaves the archive.

[Home](Home) › [Tokenization](Embeddings-0.8.0-tokenization)

# AddedToken.GetHashCode

A hash consistent with that equality.

<!-- docs-declaration -->

```csharp
public int GetHashCode()
```

**Returns** — `int`, over the content, the id and the flags.

**Example** — equal tokens hash alike.

```csharp
using Lodestar.Embeddings.Tokenization;

var first = new AddedToken("[MASK]", 103) { Special = true };
var second = new AddedToken("[MASK]", 103) { Special = true };

bool consistent = first.Equals(second) && first.GetHashCode() == second.GetHashCode();  // => True
```

**Remarks** — every field that [`Equals`](Embeddings-0.8.0-addedtoken-equals) reads contributes, which is what
the contract requires and what makes an `AddedToken` safe as a dictionary key or in a set — the
shape a vocabulary's added-token list is usually searched as.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`AddedToken.Equals`](Embeddings-0.8.0-addedtoken-equals).
