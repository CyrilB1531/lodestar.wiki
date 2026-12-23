> **Development build.** This page describes `main`, not a released package.
> The latest published Lodestar.Text is **1.0.1** — read [its documentation](Text-1.0.1-quickstart).

[Home](Home) › [Text](Text) › [String indexing](Text-indexing)

# BkTreeMatch

One hit from a `BkTree` query: the item, and how far it is.

<!-- docs-declaration -->

```csharp
public readonly record struct BkTreeMatch(string Item, int Distance)
```

**Parameters** — `Item` is the indexed string. `Distance` is what the tree's own metric returned
for it against the query.

**Example** — the exact match itself, at distance zero.

```csharp
using Lodestar.Text.Indexing;

BkTree tree = BkTree.OverLevenshtein();
tree.AddRange(["book", "cook"]);

BkTreeMatch hit = tree.WithinDistance("book", 1)[0];
string item = hit.Item;       // => book
int distance = hit.Distance;  // => 0
```

**Remarks** — `Distance` is an integer edit distance, not a normalized score. Comparing it against
a similarity in `[0, 100]` — a `Fuzz` ratio, say — is comparing two different quantities.

A `record struct`, so equality is by value and two hits with the same item and distance compare
equal.

**Applies to** — net10.0, netstandard2.0.

**See also** — [`BkTree.WithinDistance`](Text-bktree-withindistance),
[`BkTree.Nearest`](Text-bktree-nearest).
